<template>
  <v-app>
    <v-app-bar app color="wite" elevate-on-scroll>
      <v-icon
        class="mx-3"
        icon="mdi-table-of-contents"
        size="30"
        @click.stop="openOptionChapter"
      />
      <v-icon
        icon="mdi-message-bulleted"
        size="25"
        @click.stop="openOptionAnotation"
      />
      <v-spacer />

      <!-- Botão para alternar modo claro/escuro -->
      <v-btn
        class="mx-2"
        icon
        :title="darkMode ? 'Modo claro' : 'Modo escuro'"
        @click="toggleDarkMode"
      >
        <v-icon>
          {{ darkMode ? 'mdi-weather-sunny' : 'mdi-weather-night' }}
        </v-icon>
      </v-btn>

      <v-icon
        v-if="coverUrl"
        class="mx-2"
        icon="mdi-image-text"
        size="30"
        @click.stop="showCover = !showCover"
      />

      <!-- Botão para menu de configurações de texto -->
      <v-menu>
        <template #activator="{ props }">
          <v-icon
            class="mx-2"
            icon="mdi-format-font"
            size="30"
            v-bind="props"
          />
        </template>
        <v-list density="compact">
          <v-list-subheader>TAMANHO DO TEXTO</v-list-subheader>
          <v-list-item @click="decreaseFontSize">
            <v-list-item-title>
              <v-icon class="mr-2" icon="mdi-minus" /> Diminuir fonte
            </v-list-item-title>
          </v-list-item>
          <v-list-item @click="increaseFontSize">
            <v-list-item-title>
              <v-icon class="mr-2" icon="mdi-plus" /> Aumentar fonte
            </v-list-item-title>
          </v-list-item>
          <v-list-item @click="resetFontSize">
            <v-list-item-title>
              <v-icon class="mr-2" icon="mdi-refresh" /> Tamanho padrão
            </v-list-item-title>
          </v-list-item>

          <!-- Separador -->
          <v-divider class="my-2" />

          <!-- Opção de modo escuro no menu também -->
          <v-list-item @click="toggleDarkMode">
            <v-list-item-title>
              <v-icon class="mr-2" :icon="darkMode ? 'mdi-weather-sunny' : 'mdi-weather-night'" />
              {{ darkMode ? 'Modo claro' : 'Modo escuro' }}
            </v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>
    </v-app-bar>

    <!-- Barra de progresso em percentual FIXA -->
    <div v-if="progressPercentage > 0" class="progress-bar-container fixed-progress">
      <div class="progress-bar" :style="{ width: progressPercentage + '%' }" />
      <div class="progress-text">{{ Math.round(progressPercentage) }}% lido</div>
    </div>

    <!-- CORREÇÃO: Adicionar verificação para undefined -->
    <v-navigation-drawer
      v-if="toc && toc.length > 0"
      v-model="drawer"
      :location="$vuetify.display.mobile ? 'bottom' : undefined"
      temporary
    >
      <v-list density="compact">
        <v-list-subheader>CAPÍTULOS</v-list-subheader>
        <v-list-item
          v-for="item in toc"
          :key="item.href"
          color="primary"
          :value="item.href"
          @click="goTo(item.href)"
        >
          <v-list-item-title>{{ item.label }}</v-list-item-title>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- CORREÇÃO: Adicionar verificação para undefined -->
    <v-navigation-drawer
      v-if="annotations && annotations.length > 0"
      v-model="open"
      :width="300"
    >
      <v-list density="compact" lines="three">
        <v-list-subheader>ANOTAÇÕES</v-list-subheader>
        <v-list-item
          v-for="a in annotations"
          :key="a.id"
          color="primary"
          :value="a.id"
          @click="goToAnnotation(a)"
        >
          <v-list-item-title>{{
            a.type == "highlight" ? "Destaque" : "Sublinhado"
          }}</v-list-item-title>

          <v-list-item-subtitle class="mb-1 text-high-emphasis opacity-100">{{
            a.markedText || "(sem texto)"
          }}</v-list-item-subtitle>

          <v-list-item-subtitle class="text-high-emphasis"><b>Nota:</b> {{ a.text || "(nenhuma nota)" }}</v-list-item-subtitle>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-navigation-drawer
      v-if="coverUrl"
      v-model="showCover"
      temporary
      :width="400"
    >
      <v-card class="cover-card">
        <v-img
          alt="Capa do livro"
          class="cover-image"
          cover
          height="500"
          :src="coverUrl"
        />
        <v-card-title class="text-center">Capa do Livro</v-card-title>
      </v-card>
    </v-navigation-drawer>

    <v-main :class="{'bg-dark': darkMode, 'bg-white': !darkMode}">
      <main class="reader" style="border: none;">
        <header class="topbar" :class="{'dark-mode': darkMode}">
          <h2 :class="{'text-white': darkMode}">{{ book?.title }}</h2>
          <div class="actions">
            <!-- Indicador de tamanho de fonte -->
            <span
              v-if="fontSize !== defaultFontSize"
              class="font-size-indicator"
              :class="{'dark-mode': darkMode}"
            >
              Tamanho: {{ fontSize }}px
            </span>
            <button :class="{'dark-mode': darkMode}" @click="prev">◀</button>
            <button :class="{'dark-mode': darkMode}" @click="next">▶</button>
          </div>
        </header>

        <div id="viewer" ref="viewer" class="viewer" :class="{'dark-mode': darkMode}" />
      </main>
    </v-main>

    <!-- Footer com indicador de página -->
    <v-footer app class="page-indicator-footer" :class="{'dark-mode': darkMode}" height="40">
      <v-container class="d-flex justify-center align-center">
        <span class="page-indicator-text" :class="{'text-white': darkMode}">Página {{ currentPage }} de {{ totalPages }}</span>
      </v-container>
    </v-footer>

    <!-- Tooltip customizado para anotação -->
    <div
      v-if="showTooltip"
      class="annotation-tooltip"
      :style="{
        left: tooltipX + 'px',
        top: tooltipY + 'px',
      }"
    >
      <v-card class="tooltip-card">
        <v-card-title class="tooltip-title">
          {{
            currentAnnotation?.type === "highlight" ? "Destaque" : "Sublinhado"
          }}
        </v-card-title>
        <v-card-text class="tooltip-text">
          {{ currentAnnotation?.text || "Sem texto" }}
        </v-card-text>
        <v-card-actions>
          <v-btn color="error" small @click="showTooltip = false">Fechar</v-btn>
        </v-card-actions>
      </v-card>
    </div>

    <!-- Diálogo para seleção de tipo de anotação -->
    <v-dialog v-model="annotationTypeDialog" max-width="400">
      <v-card>
        <v-card-title class="headline">Tipo de Marcação</v-card-title>
        <v-card-text>
          <v-radio-group v-model="selectedAnnotationType">
            <v-radio label="Destaque" value="highlight" />
            <v-radio label="Sublinhado" value="underline" />
          </v-radio-group>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn
            color="primary"
            @click="confirmAnnotationType"
          >Confirmar</v-btn>
          <v-btn
            color="error"
            @click="annotationTypeDialog = false"
          >Cancelar</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Diálogo para texto da anotação -->
    <v-dialog v-model="annotationTextDialog" max-width="500">
      <v-card>
        <v-card-title class="headline">Adicionar Anotação</v-card-title>
        <v-card-text>
          <v-textarea
            v-model="annotationText"
            auto-grow
            label="Texto da anotação (opcional)"
            placeholder="Digite sua anotação aqui..."
            rows="3"
          />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn
            color="primary"
            @click="confirmAnnotationText"
          >Confirmar</v-btn>
          <v-btn color="error" @click="cancelAnnotation">Cancelar</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-app>
</template>

<script lang="ts" setup>
  import ePub, { Contents } from 'epubjs'
  import { onMounted, onUnmounted, ref, shallowRef, watch } from 'vue'
  import { useRoute } from 'vue-router'

  const route = useRoute()
  const bookId = 2

  // Variáveis para controle de paginação
  const currentPage = ref(1)
  const totalPages = ref(1)
  const totalPagesCalculated = ref(false)
  const progressPercentage = ref(0)

  // Variável para controle do modo escuro
  const darkMode = ref(false)

  const open = shallowRef(true)
  const drawer = ref(false)
  const showCover = ref(false)
  const group = ref(null)

  // Variáveis para tooltip de anotação
  const showTooltip = ref(false)
  const tooltipX = ref(0)
  const tooltipY = ref(0)
  const currentAnnotation = ref(null)
  const currentAnnotatedElement = ref(null)

  // Variáveis para os diálogos de anotação
  const annotationTypeDialog = ref(false)
  const annotationTextDialog = ref(false)
  const selectedAnnotationType = ref('highlight')
  const annotationText = ref('')
  const currentCfiRange = ref(null)
  const currentContents = ref(null)
  const currentMarkedText = ref(null)

  // Variáveis para controle de tamanho de fonte
  const fontSize = ref(16) // Tamanho padrão
  const defaultFontSize = 16
  const minFontSize = 10
  const maxFontSize = 24
  const fontSizeStep = 2

  // CORREÇÃO: Inicializar toc e annotations como arrays vazios
  const book = ref(null)
  const epub = ref(null)
  const rendition = ref(null)
  const toc = ref([]) // Já inicializado como array vazio
  const annotations = ref([]) // Já inicializado como array vazio
  const viewer = ref(null)
  const coverUrl = ref(null)

  watch(group, () => {
    drawer.value = false
  })

  const openOptionChapter = () => {
    drawer.value = !drawer.value
    open.value = false
    showCover.value = false
  }

  const openOptionAnotation = () => {
    drawer.value = false
    open.value = !open.value
    showCover.value = false
  }

  // Função para alternar entre modo claro e escuro
  const toggleDarkMode = () => {
    darkMode.value = !darkMode.value
    applyDarkMode()
    // Salvar preferência no localStorage
    localStorage.setItem(`book-${bookId}-darkMode`, darkMode.value.toString())
  }

  // Função para aplicar o modo escuro
  const applyDarkMode = () => {
    if (!rendition.value) return

    try {
      const iframe = viewer.value?.querySelector('iframe')
      if (iframe && iframe.contentWindow) {
        const doc = iframe.contentWindow.document
        if (doc) {
          // Criar ou atualizar o estilo para modo escuro
          let style = doc.querySelector('#epub-dark-mode-style')
          if (!style) {
            style = doc.createElement('style')
            style.id = 'epub-dark-mode-style'
            doc.head.append(style)
          }

          style.textContent = darkMode.value
            ? `
            body {
              background-color: #1e1e1e !important;
              color: #e0e0e0 !important;
            }
            p, div, span, li, td, th {
              color: #e0e0e0 !important;
            }
            h1, h2, h3, h4, h5, h6 {
              color: #ffffff !important;
            }
            a {
              color: #90caf9 !important;
            }
            .anno-highlight { 
              background: #ffeb3b !important; 
              color: #000000 !important;
              opacity: 0.4 !important;
            }
          `
            : `
            body {
              background-color: white !important;
              color: black !important;
            }
            .anno-highlight { 
              background: yellow !important; 
              opacity: 0.35 !important;
            }
          `
        }
      }
    } catch (error) {
      console.error('Erro ao aplicar modo escuro:', error)
    }
  }

  // Função para carregar preferência de modo escuro
  const loadDarkModePreference = () => {
    const savedDarkMode = localStorage.getItem(`book-${bookId}-darkMode`)
    if (savedDarkMode) {
      darkMode.value = savedDarkMode === 'true'
    }
  }

  // Função para obter o total de páginas do livro
  const getTotalPages = async () => {
    try {
      if (!epub.value) return 1

      await epub.value.ready
      const spine = epub.value.spine
      if (spine && spine.items) {
        // Soma as páginas de todos os itens do spine (todos os capítulos)
        let total = 0
        for (const item of spine.items) {
          if (item.pageCount) {
            total += item.pageCount
          }
        }
        return total > 0 ? total : 1
      }
      return 1
    } catch (error) {
      console.warn('Erro ao calcular total de páginas:', error)
      return 1
    }
  }

  // Função para atualizar a contagem de páginas e o progresso
  const updatePageCount = async () => {
    if (!rendition.value) return

    try {
      // Obtém a localização atual
      const currentLocation = rendition.value.currentLocation()
      if (currentLocation) {
        // Atualiza a página atual
        currentPage.value = currentLocation.start.displayed.page || 1

        // Se não temos um total de páginas válido ou se está tentando zerar
        if (
          !totalPagesCalculated.value
          || (currentLocation.start.displayed.total
            && currentLocation.start.displayed.total > totalPages.value)
        ) {
          totalPages.value
            = currentLocation.start.displayed.total || totalPages.value
        }

        // CORREÇÃO: Usar a API do EPUB.js para obter o progresso real
        if (epub.value && currentLocation.start.cfi) {
          // Obtém o progresso real baseado na CFI (EPUB position)
          if (epub.value.locations && typeof epub.value.locations.locationFromCfi === 'function') {
            const currentPosition = epub.value.locations.locationFromCfi(currentLocation.start.cfi)
            const totalLocations = epub.value.locations.total

            if (totalLocations > 0) {
              progressPercentage.value = (currentPosition / totalLocations) * 100
            }
          } else {
            // Se locations não estiver disponível, usa fallback baseado em páginas
            if (totalPages.value > 0) {
              progressPercentage.value = (currentPage.value / totalPages.value) * 100
            }
          }
        } else {
          // Fallback: cálculo baseado em páginas
          if (totalPages.value > 0) {
            progressPercentage.value = (currentPage.value / totalPages.value) * 100
          }
        }
      }
    } catch (error) {
      console.warn('Erro ao atualizar contagem de páginas:', error)
      // Fallback em caso de erro
      if (totalPages.value > 0) {
        progressPercentage.value = (currentPage.value / totalPages.value) * 100
      }
    }
  }

  // Função auxiliar para fetch com tratamento de erros
  async function safeFetch (url, options = {}) {
    try {
      const response = await fetch(url, options)

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`)
      }

      const text = await response.text()
      if (!text.trim()) {
        return null
      }

      return JSON.parse(text)
    } catch (error) {
      console.warn(`Erro ao buscar ${url}:`, error)
      return null
    }
  }

  // Função para extrair a capa do EPUB
  async function extractCover (epubInstance) {
    try {
      await epubInstance.ready
      try {
        const coverUrl = await epubInstance.coverUrl()
        if (coverUrl) {
          return coverUrl
        }
      } catch (error) {
        console.warn('Erro ao obter capa via coverUrl():', error)
      }

      try {
        const metadata = await epubInstance.loaded.metadata
        if (metadata.cover) {
          const cover = await epubInstance.archive.load(metadata.cover)
          return URL.createObjectURL(new Blob([cover], { type: 'image/jpeg' }))
        }
      } catch (error) {
        console.warn('Erro ao obter capa dos metadados:', error)
      }

      return null
    } catch (error) {
      console.error('Erro ao extrair capa:', error)
      return null
    }
  }

  function isMobileDevice () {
    // Verifica o user agent para dispositivos móveis comuns
    const mobileUserAgents = [
      /Android/i,
      /webOS/i,
      /iPhone/i,
      /iPad/i,
      /iPod/i,
      /BlackBerry/i,
      /Windows Phone/i,
    ]

    // Verifica se algum dos padrões de user agent corresponde
    if (mobileUserAgents.some(agent => navigator.userAgent.match(agent))) {
      return true
    }

    // Verifica a largura da tela (método adicional)
    if (window.innerWidth <= 768) {
      return true
    }

    // Verifica se o dispositivo tem capacidades de touch (método adicional)
    if ('maxTouchPoints' in navigator && navigator.maxTouchPoints > 0) {
      return true
    }

    // Verifica se o browser suporta eventos de pointer coarse (método adicional)
    if (window.matchMedia('(pointer: coarse)').matches) {
      return true
    }

    return false
  }

  // Função para ir para anotação e mostrar tooltip
  const goToAnnotation = async annotation => {
    if (!rendition.value) return

    try {
      // Navega para a posição da anotação
      await rendition.value.display(annotation.cfiRange)
      if (!isMobileDevice()) {
        open.value = false
      }

      // Aguarda a renderização completa da página
      await new Promise(resolve => setTimeout(resolve, 600))

      showTooltip.value = false

      currentAnnotatedElement.value = null

      // Tenta encontrar o elemento da anotação no iframe
      const iframe = viewer.value.querySelector('iframe')
      if (iframe && iframe.contentWindow) {
        const doc = iframe.contentWindow.document

        // Procura por todos os elementos com anotações
        const annotatedElements = doc.querySelectorAll(
          '.anno-highlight, .anno-underline',
        )

        let targetElement = null

        // Tenta encontrar o elemento mais provável que corresponda à anotação
        for (const element of annotatedElements) {
          if (element.textContent.trim()) {
            targetElement = element
            break
          }
        }

        if (targetElement) {
          currentAnnotatedElement.value = targetElement

          // Obtém a posição exata do elemento
          const rect = targetElement.getBoundingClientRect()
          const iframeRect = iframe.getBoundingClientRect()

          // Calcula a posição absoluta na página
          const absoluteX = iframeRect.left + rect.left
          const absoluteY = iframeRect.top + rect.top

          // Posiciona o tooltip exatamente em cima do texto marcado
          tooltipX.value = absoluteX + rect.width / 2
          tooltipY.value = absoluteY - 5 // 5px acima do elemento

          // Mostra o tooltip
          currentAnnotation.value = annotation
          showTooltip.value = true

          // Rolagem suave para centralizar o elemento
          targetElement.scrollIntoView({
            behavior: 'smooth',
            block: 'center',
            inline: 'center',
          })

          // Destaca visualmente o elemento
          highlightElement(targetElement)

          console.log('Tooltip posicionado em:', tooltipX.value, tooltipY.value)
          console.log('Elemento encontrado:', targetElement.textContent)
        } else {
          console.log('Elemento da anotação não encontrado')
          // Fallback: mostra tooltip no centro da viewport
          tooltipX.value = window.innerWidth / 2
          tooltipY.value = window.innerHeight / 2
          currentAnnotation.value = annotation
        // showTooltip.value = true;
        }
      }
    } catch (error) {
      console.error('Erro ao navegar para anotação:', error)
    }
  }

  // Função para destacar elemento
  const highlightElement = element => {
    const originalBoxShadow = element.style.boxShadow
    const originalOutline = element.style.outline

    // Adiciona um destaque vermelho ao redor do elemento
    element.style.boxShadow = '0 0 0 3px #ff4444'
    element.style.outline = '2px solid #ff4444'
    element.style.transition = 'all 0.3s ease'

    // Remove o destaque após 3 segundos
    setTimeout(() => {
      if (element) {
        element.style.boxShadow = originalBoxShadow
        element.style.outline = originalOutline
      }
    }, 3000)
  }

  // Fechar tooltip quando clicar fora
  const handleClickOutside = event => {
    const tooltip = document.querySelector('.annotation-tooltip')
    if (tooltip && !tooltip.contains(event.target)) {
      showTooltip.value = false
    }
  }

  // Função para extrair o texto marcado da seleção
  const getSelectedText = contents => {
    try {
      if (!contents || !contents.window) return ''

      const selection = contents.window.getSelection()
      // console.log('Texto selecionado:', selection.toString());

      if (!selection || selection.rangeCount === 0) return ''
      console.log('selection:', selection.toString().trim())

      return selection.toString().trim()
    } catch (error) {
      console.warn('Erro ao obter texto selecionado:', error)
      return ''
    }
  }
  // Funções para gerenciar anotações com diálogos
  const startAnnotation = (cfiRange, contents) => {
    // console.log('contents:', contents);

    currentCfiRange.value = cfiRange
    currentContents.value = contents

    // CORREÇÃO: Obter o texto marcado antes de abrir o diálogo
    const markedText = getSelectedText(contents)
    currentMarkedText.value = markedText

    annotationTypeDialog.value = true
  }

  const confirmAnnotationType = () => {
    annotationTypeDialog.value = false
    annotationTextDialog.value = true
    annotationText.value = ''
  }

  const confirmAnnotationText = async () => {
    annotationTextDialog.value = false

    try {
      const type = selectedAnnotationType.value
      const note = annotationText.value
      const markedText = currentMarkedText.value // Texto que foi marcado pelo usuário
      console.log('Texto marcado para anotação:', markedText)

      const resp = await fetch(`https://arturapi.mabulomidia.com/annotations/${bookId}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          cfiRange: currentCfiRange.value,
          text: note,
          type,
          markedText: markedText,
        }),
      })

      if (resp.ok) {
        const text = await resp.text()
        if (text.trim()) {
          const created = JSON.parse(text)
          annotations.value.push(created)
          addAnnotationLocal(type, currentCfiRange.value)
        }
      }

      if (currentContents.value && currentContents.value.window) {
        currentContents.value.window.getSelection().removeAllRanges()
      }
    } catch (error) {
      console.error('Erro ao criar anotação:', error)
    }

    currentCfiRange.value = null
    currentContents.value = null
    currentMarkedText.value = '' // Limpar o texto marcado
  }

  const cancelAnnotation = () => {
    annotationTypeDialog.value = false
    annotationTextDialog.value = false

    if (currentContents.value && currentContents.value.window) {
      currentContents.value.window.getSelection().removeAllRanges()
    }

    currentCfiRange.value = null
    currentContents.value = null
  }

  // Funções para controle de tamanho de fonte
  const increaseFontSize = () => {
    if (fontSize.value < maxFontSize) {
      fontSize.value += fontSizeStep
      applyFontSize()
    }
  }

  const decreaseFontSize = () => {
    if (fontSize.value > minFontSize) {
      fontSize.value -= fontSizeStep
      applyFontSize()
    }
  }

  const resetFontSize = () => {
    fontSize.value = defaultFontSize
    applyFontSize()
  }

  const applyFontSize = () => {
    if (!rendition.value) return

    try {
      // Aplica o tamanho de fonte ao iframe do leitor
      const iframe = viewer.value?.querySelector('iframe')
      if (iframe && iframe.contentWindow) {
        const doc = iframe.contentWindow.document
        if (doc) {
          // Cria ou atualiza o estilo para o tamanho da fonte
          let style = doc.querySelector('#epub-font-size-style')
          if (!style) {
            style = doc.createElement('style')
            style.id = 'epub-font-size-style'
            doc.head.append(style)
          }

          style.textContent = `
                body {
                  font-size: ${fontSize.value}px !important;
                  line-height: 1.6 !important;
                }
                p, div, span {
                  font-size: ${fontSize.value}px !important;
                }
                h1 { font-size: ${fontSize.value * 2}px !important; }
                h2 { font-size: ${fontSize.value * 1.8}px !important; }
                h3 { font-size: ${fontSize.value * 1.6}px !important; }
                h4 { font-size: ${fontSize.value * 1.4}px !important; }
                h5 { font-size: ${fontSize.value * 1.2}px !important; }
                h6 { font-size: ${fontSize.value}px !important; }
              `
        }
      }

      // Salva a preferência no localStorage
      localStorage.setItem(`book-${bookId}-fontSize`, fontSize.value.toString())
    } catch (error) {
      console.error('Erro ao aplicar tamanho de fonte:', error)
    }
  }

  // Função para carregar tamanho de fonte salvo
  const loadFontSizePreference = () => {
    const savedSize = localStorage.getItem(`book-${bookId}-fontSize`)
    if (savedSize) {
      const size = Number.parseInt(savedSize, 10)
      if (size >= minFontSize && size <= maxFontSize) {
        fontSize.value = size
      }
    }
  }

  onMounted(async () => {
    try {
      document.addEventListener('click', handleClickOutside)

      // Carrega preferências
      loadFontSizePreference()
      loadDarkModePreference() // Carregar preferência de modo escuro

      book.value = await safeFetch(`https://arturapi.mabulomidia.com/books/${bookId}`)
      if (!book.value) {
        console.error('Não foi possível carregar os metadados do livro')
        return
      }

      epub.value = ePub(`https://arturapi.mabulomidia.com${book.value.file}`)
      coverUrl.value = await extractCover(epub.value)

      rendition.value = epub.value.renderTo(viewer.value, {
        width: '100%',
        height: '100%',
        spread: 'none',
        manager: 'default',
      })

      const observer = new MutationObserver(mutations => {
        for (const mutation of mutations) {
          if (mutation.addedNodes.length > 0) {
            for (const node of mutation.addedNodes) {
              if (node.tagName === 'IFRAME') {
                node.setAttribute('sandbox', 'allow-scripts allow-same-origin')
                node.setAttribute('allow', 'scripts')
                observer.disconnect()
                break
              }
            }
          }
        }
      })

      if (viewer.value) {
        observer.observe(viewer.value, { childList: true, subtree: true })
      }

      await rendition.value.display()
      await epub.value.ready
      const navigation = await epub.value.loaded.navigation
      toc.value = navigation.toc || []

      // Inicializa o total de páginas
      totalPages.value = await getTotalPages()
      totalPagesCalculated.value = true

      const progress = await safeFetch(
        `https://arturapi.mabulomidia.com/progress/${bookId}`,
      )
      if (progress?.cfi) {
        await rendition.value.display(progress.cfi)
      }

      rendition.value.on('relocated', location => {
        if (location?.start?.cfi) {
          fetch(`https://arturapi.mabulomidia.com/progress/${bookId}`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ cfi: location.start.cfi }),
          }).catch(console.error)

          // Atualiza a contagem de páginas quando a localização muda
          updatePageCount()
        }
      })

      const remoteAnnotations = await safeFetch(
        `https://arturapi.mabulomidia.com/annotations/${bookId}`,
      )
      annotations.value = remoteAnnotations || []

      for (const a of annotations.value) {
        addAnnotationLocal(a.type, a.cfiRange)
      }

      rendition.value.on('selected', (cfiRange, contents) => {
        startAnnotation(cfiRange, contents)
      })

      const annotationCSS = `
            .anno-highlight { 
              background: yellow !important; 
              opacity: 0.35 !important; 
              position: relative;
            }
            .anno-underline { 
              text-decoration: underline !important; 
              text-decoration-color: rgba(0,0,0,0.6) !important; 
              text-decoration-thickness: 1px !important;
              position: relative;
            }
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

          // Aplica o tamanho de fonte quando a página é renderizada
          applyFontSize()

          // Aplica o modo escuro quando a página é renderizada
          applyDarkMode()
        } catch (error) {
          console.warn('Não foi possível injetar estilos', error)
        }
      })

      // Atualiza a contagem de páginas após carregar o livro
      setTimeout(updatePageCount, 1000)
    } catch (error) {
      console.error('Erro ao carregar o livro:', error)
    }
  })

  onUnmounted(() => {
    document.removeEventListener('click', handleClickOutside)

    if (rendition.value) {
      rendition.value.destroy()
    }
    if (epub.value) {
      epub.value.destroy()
    }
    if (coverUrl.value && coverUrl.value.startsWith('blob:')) {
      URL.revokeObjectURL(coverUrl.value)
    }
  })

  function addAnnotationLocal (type, cfiRange) {
    if (!rendition.value) return

    try {
      const className
        = type === 'underline' ? 'anno-underline' : 'anno-highlight'
      rendition.value.annotations.add(type, cfiRange, {}, null, className)
    } catch (error) {
      console.error('Erro ao adicionar anotação local:', error)
    }
  }

  function goTo (href) {
    if (rendition.value) {
      rendition.value.display(href)
      // Atualiza a contagem de páginas após navegar
      setTimeout(updatePageCount, 300)
    }
  }

  function next () {
    if (rendition.value) {
      rendition.value.next()
      // Atualiza a contagem de páginas após navegar
      setTimeout(updatePageCount, 300)
    }
  }

  function prev () {
    if (rendition.value) {
      rendition.value.prev()
      // Atualiza a contagem de páginas após navegar
      setTimeout(updatePageCount, 300)
    }
  }
</script>

<style>
.viewer {
  width: 100%;
  height: 90vh;
  /* border: 1px solid #ddd; */
  background: white;
  overflow: hidden;
}

.viewer.dark-mode {
  background-color: #1e1e1e !important;
  border: 1px solid #444 !important;
}

.viewer iframe {
  width: 100%;
  height: 100%;
  border: none;
}

.cover-card {
  margin: 16px;
}

.cover-image {
  object-fit: contain;
}

.reader {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  /* border: 1px solid #ddd; */
  background: white;
  overflow: hidden;
}

.reader.dark-mode {
  background-color: #1e1e1e !important;
  border: 1px solid #444 !important;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  border-bottom: 1px solid #ddd;
  background-color: white;
}

.topbar.dark-mode {
  background-color: #2d2d2d !important;
  border-bottom: 1px solid #444 !important;
}

.topbar.dark-mode h2 {
  color: #ffffff !important;
}

.actions {
  display: flex;
  gap: 10px;
  align-items: center;
}

.actions button {
  padding: 8px 16px;
  border: 1px solid #ddd;
  background: #f5f5f5;
  cursor: pointer;
  border-radius: 4px;
}

.actions button.dark-mode {
  background-color: #444 !important;
  color: #e0e0e0 !important;
  border: 1px solid #666 !important;
}

.actions button:hover {
  background: #e0e0e0;
}

.actions button.dark-mode:hover {
  background-color: #555 !important;
}

/* Indicador de tamanho de fonte */
.font-size-indicator {
  padding: 4px 12px;
  background: #f0f0f0;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 12px;
  margin-right: 10px;
  color: #666;
}

.font-size-indicator.dark-mode {
  background-color: #444 !important;
  color: #e0e0e0 !important;
  border: 1px solid #666 !important;
}

/* Estilos para a barra de progresso FIXA */
.progress-bar-container {
  position: relative;
  width: 100%;
  height: 24px;
  background-color: #f0f0f0;
  border-bottom: 1px solid #ddd;
}

.progress-bar-container.fixed-progress {
  position: fixed;
  top: 64px; /* Altura da app bar */
  left: 0;
  z-index: 999;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.progress-bar {
  height: 100%;
  background-color: #4CAF50;
  transition: width 0.3s ease;
}

.progress-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #333;
  font-size: 12px;
  font-weight: bold;
  text-shadow: 0 0 2px white;
}

/* Ajuste para o conteúdo principal - compensar a barra fixa */
.v-main {
  margin-top: 24px; /* Altura da barra de progresso */
}

/* Ajuste para dispositivos móveis */
@media (max-width: 768px) {
  .progress-bar-container.fixed-progress {
    top: 56px; /* Altura menor da app bar em mobile */
  }

  .font-size-indicator {
    display: none; /* Esconde o indicador em telas pequenas */
  }

  .actions button {
    padding: 6px 12px;
    font-size: 14px;
  }

  .page-indicator-text {
    font-size: 12px;
  }
}

/* Estilos para o modo escuro */
.bg-dark {
  background-color: #1e1e1e !important;
}

.dark-mode {
  background-color: #2d2d2d !important;
  color: #e0e0e0 !important;
  border-color: #444 !important;
}

.page-indicator-footer.dark-mode {
  background-color: #2d2d2d !important;
  border-top: 1px solid #444 !important;
}

.page-indicator-footer.dark-mode .page-indicator-text {
  color: #e0e0e0 !important;
}

/* Estilo para o footer com indicador de página */
.page-indicator-footer {
  background-color: #f5f5f5;
  border-top: 1px solid #ddd;
  box-shadow: 0 -2px 4px rgba(0, 0, 0, 0.1);
}

.page-indicator-text {
  font-size: 14px;
  font-weight: 500;
  color: #666;
}

/* Estilos para o tooltip de anotação */
.annotation-tooltip {
  position: fixed;
  z-index: 10000;
  pointer-events: none;
  transform: translateX(-50%) translateY(-100%);
}

.tooltip-card {
  max-width: 300px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  pointer-events: auto;
  border: 2px solid #1976d2;
}

.tooltip-title {
  font-size: 1rem;
  font-weight: bold;
  padding: 12px 16px 8px;
  color: #1976d2;
  background-color: #f5f5f5;
  border-radius: 6px 6px 0 0;
}

.tooltip-text {
  padding: 12px 16px;
  font-size: 0.9rem;
  color: #333;
  max-height: 200px;
  overflow-y: auto;
  line-height: 1.4;
}

.tooltip-card .v-card-actions {
  padding: 8px 16px 12px;
  justify-content: flex-end;
  border-top: 1px solid #eee;
}

/* Seta do tooltip */
.annotation-tooltip::after {
  content: "";
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  border-width: 10px 10px 0;
  border-style: solid;
  border-color: #1976d2 transparent transparent;
}

/* Melhora a responsividade do texto */
.viewer iframe body {
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>
