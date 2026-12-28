<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { showSettingsPanel, showRepoPanel } from './store.js'

const showReadMenu = ref(false)
const readMenuRef = ref(null)

function toggleRead() {
  showReadMenu.value = !showReadMenu.value
  if (showReadMenu.value) {
    showRepoPanel.value = false
    showSettingsPanel.value = false
  }
}

function closeRead() {
  showReadMenu.value = false
}

function toggleRepo() {
  showReadMenu.value = false
  showRepoPanel.value = !showRepoPanel.value
  if (showRepoPanel.value) showSettingsPanel.value = false
}

function openSettings() {
  showReadMenu.value = false
  showSettingsPanel.value = true
  showRepoPanel.value = false
}

function onClickOutside(e) {
  if (showReadMenu.value && readMenuRef.value && !readMenuRef.value.contains(e.target)) {
    showReadMenu.value = false
  }
}

function onKeydown(e) {
  if (e.key === 'Escape' && showReadMenu.value) {
    showReadMenu.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', onClickOutside)
  window.addEventListener('keydown', onKeydown)
})

onUnmounted(() => {
  document.removeEventListener('click', onClickOutside)
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <div class="hub-nav">
    <a href="https://akari.nx.kg" class="hub-btn">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
      Bio
    </a>
    <a href="https://music.akari.nx.kg/" class="hub-btn" title="Lossless Music">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="3"/></svg>
      Music
    </a>
    <div class="nav-dropdown" ref="readMenuRef">
      <button
        type="button"
        @click="toggleRead"
        class="hub-btn"
        :class="{ 'hub-btn-active': showReadMenu }"
        :aria-expanded="showReadMenu"
        aria-haspopup="menu"
        title="Mực — Read"
      >
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg>
        Read
        <svg class="nav-chevron" :class="{ open: showReadMenu }" xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
      </button>
      <transition name="read-pop">
        <div v-if="showReadMenu" class="nav-popover" role="menu" aria-label="Mực Read links">
          <a
            href="https://dash.akari.indevs.in/"
            target="_blank"
            rel="noopener noreferrer"
            class="nav-popover-item"
            role="menuitem"
            @click="closeRead"
          >
            <span class="nav-popover-icon is-dash">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 14 4-4"/><path d="M3.34 19a10 10 0 1 1 17.32 0"/></svg>
            </span>
            <span class="nav-popover-text">
              <span class="nav-popover-title">Dashboard</span>
              <span class="nav-popover-sub">dash.akari.indevs.in</span>
            </span>
          </a>
          <a
            href="https://read.akari.nx.kg/"
            target="_blank"
            rel="noopener noreferrer"
            class="nav-popover-item"
            role="menuitem"
            @click="closeRead"
          >
            <span class="nav-popover-icon is-read">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg>
            </span>
            <span class="nav-popover-text">
              <span class="nav-popover-title">Web đọc truyện</span>
              <span class="nav-popover-sub">read.akari.nx.kg</span>
            </span>
          </a>
        </div>
      </transition>
    </div>
    <button type="button" @click="toggleRepo" class="hub-btn" :class="{ 'hub-btn-active': showRepoPanel }" title="Repositories">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="6" y1="3" x2="6" y2="15"/><circle cx="18" cy="6" r="3"/><circle cx="6" cy="18" r="3"/><path d="M18 9a9 9 0 0 1-9 9"/></svg>
      Repo
    </button>
    <a href="/notes/" class="hub-btn">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5v-15A2.5 2.5 0 0 1 6.5 2H20v20H6.5a2.5 2.5 0 0 1 0-5H20"/></svg>
      Notes
    </a>
    <button type="button" @click="openSettings" class="hub-btn icon-btn" title="Page Settings">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
    </button>
  </div>
</template>

<style scoped>
.nav-dropdown {
  position: relative;
}

.nav-chevron {
  opacity: 0.72;
  transition: transform 0.2s ease;
}

.nav-chevron.open {
  transform: rotate(180deg);
}

.nav-popover {
  position: absolute;
  top: calc(100% + 10px);
  right: 0;
  min-width: 228px;
  padding: 6px;
  border-radius: 14px;
  background: rgba(24, 24, 37, 0.94);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  border: 1px solid rgba(180, 190, 254, 0.2);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.55);
  display: flex;
  flex-direction: column;
  gap: 4px;
  z-index: 200;
}

.nav-popover-item {
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 10px 12px;
  border-radius: 10px;
  text-decoration: none;
  color: #cdd6f4;
  transition: background 0.18s ease, color 0.18s ease, transform 0.18s ease;
}

.nav-popover-item:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
  transform: translateX(1px);
}

.nav-popover-icon {
  width: 34px;
  height: 34px;
  border-radius: 9px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.nav-popover-icon.is-dash {
  background: rgba(255, 106, 69, 0.16);
  color: #ff8b6b;
  border: 1px solid rgba(255, 106, 69, 0.28);
}

.nav-popover-icon.is-read {
  background: rgba(203, 166, 247, 0.16);
  color: #cba6f7;
  border: 1px solid rgba(203, 166, 247, 0.28);
}

.nav-popover-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
  line-height: 1.25;
}

.nav-popover-title {
  font-size: 0.88rem;
  font-weight: 700;
  color: inherit;
}

.nav-popover-sub {
  margin-top: 2px;
  font-size: 0.72rem;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  color: #a6adc8;
}

.read-pop-enter-active,
.read-pop-leave-active {
  transition: opacity 0.16s ease, transform 0.16s ease;
}

.read-pop-enter-from,
.read-pop-leave-to {
  opacity: 0;
  transform: translateY(-6px) scale(0.98);
}
</style>
