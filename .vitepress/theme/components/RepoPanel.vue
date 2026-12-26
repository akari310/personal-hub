<script setup>
import { onMounted, onUnmounted } from 'vue'
import { showRepoPanel } from './store.js'

const repos = [
  {
    name: 'Vertex',
    slug: 'akari310/Vertex-Site',
    description: 'Handwritten math notebook, function graphing & 2D/3D dynamic geometry for Windows.',
    icon: '/assets/img/vertex-logo.png',
    repoUrl: 'https://github.com/akari310/Vertex-Site',
    liveUrl: 'https://akari310.github.io/Vertex-Site/',
    liveLabel: 'Website',
  },
  {
    name: 'YouTube Ultimate Tools',
    slug: 'akari310/youtube-tools',
    description: 'Downloads, ambient lighting, comment translation & 20+ tweaks for YouTube and YT Music.',
    icon: '/assets/img/youtube-logo.svg',
    repoUrl: 'https://github.com/akari310/youtube-tools',
    liveUrl: 'https://greasyfork.org/scripts/576162',
    liveLabel: 'Greasy Fork',
  },
  {
    name: 'TikTok Streak Keeper',
    slug: 'akari310/tiktok-streak-keeper',
    description: 'Lightweight Playwright TikTok streak bot with O(n) inbox pass, GitHub Actions & Pages status dashboard.',
    icon: '/assets/img/tiktok-streak-logo.png',
    repoUrl: 'https://github.com/akari310/tiktok-streak-keeper',
    liveUrl: 'https://akari310.github.io/tiktok-streak-keeper/',
    liveLabel: 'Dashboard',
  },
  {
    name: 'Limusic iOS',
    slug: 'akari310/limusic-ios',
    description: 'SwiftUI & Kotlin Multiplatform YouTube Music client for iOS with anonymous InnerTube playback.',
    icon: '/assets/img/limusic-logo.png',
    repoUrl: 'https://github.com/akari310/limusic-ios',
    liveUrl: 'https://github.com/akari310/limusic-ios/actions/workflows/ios.yml',
    liveLabel: 'iOS Builds',
  },
]

function onKeydown(e) {
  if (e.key === 'Escape' && showRepoPanel.value) {
    showRepoPanel.value = false
  }
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onUnmounted(() => window.removeEventListener('keydown', onKeydown))
</script>

<template>
  <ClientOnly>
    <Teleport to="body">
      <transition name="repo-fade">
        <div
          v-if="showRepoPanel"
          class="repo-modal-overlay"
          role="dialog"
          aria-modal="true"
          aria-labelledby="repo-modal-title"
          @click.self="showRepoPanel = false"
        >
          <div class="repo-modal">
            <div class="repo-modal-header">
              <div class="repo-modal-heading">
                <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="6" y1="3" x2="6" y2="15"/><circle cx="18" cy="6" r="3"/><circle cx="6" cy="18" r="3"/><path d="M18 9a9 9 0 0 1-9 9"/></svg>
                <h2 id="repo-modal-title">Repositories</h2>
              </div>
              <button type="button" class="repo-close-btn" @click="showRepoPanel = false" aria-label="Close repositories">
                <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
              </button>
            </div>

            <div class="repo-list">
              <article v-for="item in repos" :key="item.slug" class="repo-card">
                <a
                  :href="item.repoUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="repo-card-stretch"
                  :aria-label="`Open ${item.name} on GitHub`"
                ></a>
                <div class="repo-top">
                  <img :src="item.icon" :alt="`${item.name} logo`" class="repo-logo" />
                  <div class="repo-identity">
                    <h3 class="repo-title">{{ item.name }}</h3>
                    <span class="repo-slug">{{ item.slug }}</span>
                  </div>
                </div>
                <p class="repo-desc">{{ item.description }}</p>
                <div class="repo-links">
                  <a :href="item.repoUrl" target="_blank" rel="noopener noreferrer" class="repo-pill">
                    GitHub <span aria-hidden="true">↗</span>
                  </a>
                  <a v-if="item.liveUrl" :href="item.liveUrl" target="_blank" rel="noopener noreferrer" class="repo-pill repo-pill-accent">
                    {{ item.liveLabel }} <span aria-hidden="true">↗</span>
                  </a>
                </div>
              </article>
            </div>
          </div>
        </div>
      </transition>
    </Teleport>
  </ClientOnly>
</template>

<style scoped>
.repo-modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(10, 10, 18, 0.72);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  z-index: 10050;
}

.repo-modal {
  width: 100%;
  max-width: 520px;
  background: rgba(24, 24, 37, 0.92);
  border: 1px solid rgba(180, 190, 254, 0.18);
  border-radius: 18px;
  box-shadow: 0 24px 56px rgba(0, 0, 0, 0.65);
  padding: 22px;
  color: #cdd6f4;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.repo-modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 14px;
  margin-bottom: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.repo-modal-heading {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #cba6f7;
}

.repo-modal-heading h2 {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 700;
  color: #fff;
  letter-spacing: -0.01em;
}

.repo-close-btn {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  color: #a6adc8;
  width: 32px;
  height: 32px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s ease;
}

.repo-close-btn:hover {
  background: rgba(255, 255, 255, 0.12);
  color: #fff;
}

.repo-list {
  display: flex;
  flex-direction: column;
  gap: 14px;
  max-height: min(62vh, 410px);
  overflow-y: auto;
  padding-right: 6px;
  scrollbar-width: thin;
  scrollbar-color: rgba(203, 166, 247, 0.35) transparent;
}

.repo-list::-webkit-scrollbar {
  width: 5px;
}

.repo-list::-webkit-scrollbar-track {
  background: transparent;
}

.repo-list::-webkit-scrollbar-thumb {
  background: rgba(203, 166, 247, 0.35);
  border-radius: 999px;
}

.repo-list::-webkit-scrollbar-thumb:hover {
  background: rgba(203, 166, 247, 0.65);
}

.repo-card {
  position: relative;
  padding: 16px 18px;
  border-radius: 14px;
  background: rgba(17, 17, 27, 0.72);
  border: 1px solid rgba(255, 255, 255, 0.08);
  transition: transform 0.2s ease, border-color 0.2s ease, background 0.2s ease, box-shadow 0.2s ease;
}

.repo-card:hover {
  transform: translateY(-2px);
  border-color: rgba(203, 166, 247, 0.45);
  background: rgba(30, 30, 46, 0.85);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.4);
}

.repo-card-stretch {
  position: absolute;
  inset: 0;
  border-radius: 14px;
  z-index: 1;
}

.repo-top {
  display: flex;
  align-items: center;
  gap: 16px;
}

.repo-logo {
  width: 58px;
  height: 58px;
  border-radius: 14px;
  object-fit: cover;
  flex-shrink: 0;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.45);
}

.repo-identity {
  min-width: 0;
  flex: 1;
}

.repo-title {
  margin: 0;
  font-size: 1.35rem;
  font-weight: 800;
  color: #fff;
  line-height: 1.2;
  letter-spacing: -0.015em;
}

.repo-slug {
  display: inline-block;
  margin-top: 4px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.88rem;
  color: #a6adc8;
}

.repo-desc {
  margin: 12px 0 0;
  font-size: 0.92rem;
  line-height: 1.45;
  color: #bac2de;
}

.repo-links {
  position: relative;
  z-index: 2;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
}

.repo-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 0.76rem;
  font-weight: 600;
  color: #cdd6f4;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
  text-decoration: none;
  transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.repo-pill:hover {
  background: rgba(255, 255, 255, 0.14);
  border-color: rgba(255, 255, 255, 0.28);
  color: #fff;
}

.repo-pill-accent {
  color: #cba6f7;
  border-color: rgba(203, 166, 247, 0.3);
  background: rgba(203, 166, 247, 0.1);
}

.repo-pill-accent:hover {
  background: rgba(203, 166, 247, 0.22);
  border-color: rgba(203, 166, 247, 0.6);
  color: #fff;
}

.repo-fade-enter-active,
.repo-fade-leave-active {
  transition: opacity 0.2s ease;
}

.repo-fade-enter-from,
.repo-fade-leave-to {
  opacity: 0;
}
</style>
