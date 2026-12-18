<!--
  "Copy Docs" button: copies the current page as Markdown, so it can be pasted into an
  AI chat, a support reply or a notes app. Ported from the FluentCart docs, plus tables,
  full URLs for links and images, and no leftover text from heading anchors or code boxes.
-->
<script setup>
import { onBeforeUnmount, ref } from 'vue'
import TurndownService from 'turndown'
import { tables } from 'turndown-plugin-gfm'

const status = ref('idle') // idle | copied | failed
const labels = { idle: 'Copy Docs', copied: 'Copied!', failed: "Couldn't copy" }

let timer = null

const turndown = new TurndownService({
  headingStyle: 'atx',
  codeBlockStyle: 'fenced',
  bulletListMarker: '-'
})
turndown.use(tables)
turndown.addRule('fencedCodeBlock', {
  filter: (node) => node.nodeName === 'PRE' && node.querySelector('code') !== null,
  replacement(content, node) {
    const lang = node.getAttribute('data-lang') || ''
    return `\n\n\`\`\`${lang}\n${node.querySelector('code').textContent.trimEnd()}\n\`\`\`\n\n`
  }
})

function pageToMarkdown() {
  const doc = document.querySelector('.vp-doc')
  if (!doc) throw new Error('No page content to copy')

  const copy = doc.cloneNode(true)

  // The language sits on the wrapper VitePress adds; keep it with the code itself
  copy.querySelectorAll('div[class*="language-"]').forEach((box) => {
    const lang = box.className.match(/language-(\S+)/)?.[1]
    box.querySelector('pre')?.setAttribute('data-lang', lang || '')
  })
  // Tabbed code: put each tab's name above its code
  copy.querySelectorAll('.vp-code-group').forEach((group) => {
    const names = [...group.querySelectorAll('.tabs label')].map((label) => label.textContent.trim())
    group.querySelectorAll('.blocks > div').forEach((block, index) => {
      if (!names[index]) return
      const title = document.createElement('p')
      title.innerHTML = '<strong></strong>'
      title.firstChild.textContent = names[index]
      block.before(title)
    })
    group.querySelector('.tabs')?.remove()
  })
  copy
    .querySelectorAll('.header-anchor, button.copy, span.lang, .line-numbers-wrapper, .overlay, style, script')
    .forEach((node) => node.remove())

  // Full URLs, so links and images still work outside this site
  copy.querySelectorAll('a[href]').forEach((link) => {
    link.setAttribute('href', new URL(link.getAttribute('href'), location.href).href)
  })
  copy.querySelectorAll('img[src]').forEach((image) => {
    image.setAttribute('src', new URL(image.getAttribute('src'), location.href).href)
  })
  // <VideoEmbed> already prints a link to the video; any other player becomes a link
  copy.querySelectorAll('iframe[src]').forEach((frame) => {
    if (frame.closest('figure, .video-embed')?.querySelector('a[href]')) {
      frame.remove()
      return
    }
    const link = document.createElement('a')
    link.href = frame.src
    link.textContent = frame.title || 'Video'
    frame.replaceWith(link)
  })

  return `${turndown.turndown(copy.innerHTML).trim()}\n`
}

// navigator.clipboard is missing on plain http (such as a local network address) and can
// be refused by the browser, so fall back to copying from a hidden text box
async function writeText(text) {
  try {
    await navigator.clipboard.writeText(text)
  } catch {
    const box = document.createElement('textarea')
    box.value = text
    box.style.cssText = 'position:fixed;opacity:0'
    document.body.appendChild(box)
    box.select()
    const done = document.execCommand('copy')
    box.remove()
    if (!done) throw new Error('Copy was refused')
  }
}

async function copyPage() {
  clearTimeout(timer)
  try {
    await writeText(pageToMarkdown())
    status.value = 'copied'
  } catch {
    status.value = 'failed'
  }
  timer = setTimeout(() => {
    status.value = 'idle'
  }, 2000)
}

onBeforeUnmount(() => clearTimeout(timer))
</script>

<template>
  <div class="copy-page-wrapper">
    <button
      type="button"
      class="copy-page-btn"
      :class="{ copied: status === 'copied' }"
      title="Copy this page as Markdown"
      @click="copyPage"
    >
      <svg
        width="16"
        height="16"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <polyline v-if="status === 'copied'" points="20 6 9 17 4 12" />
        <template v-else>
          <rect x="9" y="9" width="13" height="13" rx="2" ry="2" />
          <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
        </template>
      </svg>
      <span aria-live="polite">{{ labels[status] }}</span>
    </button>
  </div>
</template>

<style scoped>
.copy-page-wrapper {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 8px;
}

.copy-page-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg-soft);
  color: var(--vp-c-text-2);
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.copy-page-btn:hover {
  color: var(--vp-c-text-1);
  border-color: var(--vp-c-brand-1);
  background: var(--vp-c-bg);
}

.copy-page-btn.copied {
  color: var(--vp-c-brand-1);
  border-color: var(--vp-c-brand-1);
}

@media print {
  .copy-page-wrapper {
    display: none;
  }
}
</style>
