<template>
  <div class="reader-layout">
    <aside v-if="toc.length > 0 || annotations.length > 0" class="toc">
      <h3>Capítulos</h3>
      <ul v-if="toc.length > 0">
        <li v-for="item in toc" :key="item.href">
          <button @click="goTo(item.href)">{{ item.label }}</button>
        </li>
      </ul>

      <h3 v-if="annotations.length > 0" style="margin-top: 12px">Anotações</h3>
      <ul v-if="annotations.length > 0">
        <li v-for="a in annotations" :key="a.id" style="margin: 6px 0">
          <div>
            <strong>{{ a.type }}</strong>
            <button
              style="margin-left: 8px"
              @click="goToAnnotation(a.cfiRange)"
            >
              Ir
            </button>
          </div>
          <div style="font-size: 0.9em; color: #333">
            {{ a.text || "(sem texto)" }}
          </div>
        </li>
      </ul>
    </aside>

    <main class="reader">
      <header class="topbar">
        <h2>{{ book?.title }}</h2>
        <div class="actions">
          <button @click="prev">◀ Página</button>
          <button @click="next">Página ▶</button>
        </div>
      </header>

      <div id="reader" ref="viewer" class="canvas" :class="'viewer'" />
    </main>
  </div>
</template>

<script setup>
  import ePub from 'epubjs'
  import { onMounted, ref } from 'vue'
  import { useRoute } from 'vue-router'

  const route = useRoute()
  const bookId = route.params.id

  const book = ref(null)
  const rendition = ref(null)
  const toc = ref([])
  const annotations = ref([]) // <-- nova ref para armazenar anotações

  onMounted(async () => {
    // Metadados
    const res = await fetch(`http://localhost:3000/books/2`)
    book.value = await res.json()

    // Instanciar e renderizar
    const bookEpub = ePub(`http://localhost:3000${book.value.file}`)
    rendition.value = bookEpub.renderTo('reader', {
      width: '100%',
      height: '100%',
      spread: 'none',
    })
    rendition.value.flow('paginated')
    // Patch iframe sandbox to allow scripts
    setTimeout(async () => {
      const iframe = document.querySelector('#reader iframe')
      if (iframe) {
        iframe.setAttribute('sandbox', 'allow-scripts allow-same-origin')
      }
      await rendition.value.display()
    }, 500)

    // Carregar TOC
    const nav = await bookEpub.loaded.navigation
    toc.value = nav.toc || []

    // Progresso salvo
    const progressRes = await fetch(`http://localhost:3000/progress/${bookId}`)
    const progress = await progressRes.json()
    await (progress?.cfi
      ? rendition.value.display(progress.cfi)
      : rendition.value.display())

    // Salvar progresso ao navegar
    rendition.value.on('relocated', location => {
      if (location?.start?.cfi) {
        fetch(`http://localhost:3000/progress/${bookId}`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ cfi: location.start.cfi }),
        })
      }
    })

    // Carregar anotações existentes (AGORA preenche a ref `annotations`)
    const annotationsRes = await fetch(
      `http://localhost:3000/annotations/${bookId}`,
    )
    const remoteAnnotations = await annotationsRes.json()
    annotations.value = remoteAnnotations || []
    for (const a of annotations.value) {
      addAnnotationLocal(a.type, a.cfiRange)
    }

    // Criar seleção → destacar/sub-linhar + anotação
    rendition.value.on('selected', async (cfiRange, contents) => {
      try {
        const type
          = prompt('Tipo de marcação: "highlight" ou "underline"?', 'highlight')
            || 'highlight'
        const note = prompt('Adicionar anotação? (opcional)', '') || ''

        const resp = await fetch(`http://localhost:3000/annotations/${bookId}`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ cfiRange, text: note, type }),
        })
        const created = await resp.json()

        // Atualiza a lista local e injeta o destaque
        annotations.value.push(created)
        addAnnotationLocal(type, cfiRange)
        contents.window.getSelection().removeAllRanges()
      } catch (error) {
        console.error(error)
      }
    })

    // Injeta estilos de anotação nas páginas carregadas
    const annotationCSS = `
    .anno-highlight { background: yellow !important; opacity: 0.35 !important; }
    .anno-underline { text-decoration: underline !important; text-decoration-color: rgba(0,0,0,0.6) !important; text-decoration-thickness: 1px !important; }
  `
    rendition.value.on('rendered', section => {
      try {
        const doc = section?.document
        if (doc && !doc.querySelector('#epub-annotations-style')) {
          const style = doc.createElement('style')
          style.id = 'epub-annotations-style'
          style.textContent = annotationCSS
          doc.head.append(style)
        }
      } catch (error) {
        // não interrompe leitura se não for possível injetar
        console.warn('Não foi possível injetar estilos de anotação', error)
      }
    })
  })

  function addAnnotationLocal (type, cfiRange) {
    // usar uma classe (string) — NÃO passar objeto (causa InvalidCharacterError)
    const className = type === 'underline' ? 'anno-underline' : 'anno-highlight'
    rendition.value.annotations.add(type, cfiRange, {}, null, className)
  }

  function goTo (href) {
    rendition.value.display(href)
  }

  function goToAnnotation (cfiRange) {
    rendition.value.display(cfiRange)
  }

  function next () {
    rendition.value.next()
  }

  function prev () {
    rendition.value.prev()
  }
</script>

<style>
.viewer {
  width: 100%;
  height: 90vh;
  border: 1px solid #ddd;
  background: white;
  overflow: hidden;
}
.controls {
  margin-top: 10px;
  display: flex;
  justify-content: center;
  gap: 20px;
}
.reader-layout {
  display: grid;
  grid-template-columns: 260px 1fr;
  gap: 12px;
  height: 100vh;
  /* overflow: hidden */

  flex-direction: column;
  width: 100%;
  background: #f9f9f9;
}
.toc {
  overflow: auto;
  border-right: 1px solid #ddd;
  padding: 12px;
}
.toc h3 {
  margin: 0 0 8px;
}
.toc ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
.toc li {
  margin: 6px 0;
}
.toc button {
  border: none;
  background: transparent;
  cursor: pointer;
  text-align: left;
}

.reader {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  border: 1px solid #ddd;
  background: white;
  overflow: hidden;
}
.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  border-bottom: 1px solid #ddd;
}
.canvas {
  flex: 1;
  min-height: 0;
}
</style>
