<script setup>
import logo from './assets/ISELCONNECT.png'
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const REPO = 'dynl/ISELCONNECT_APK_WEBSITE'
const APK_URL = '/app-debug.apk'
const COMMIT_CACHE_KEY = 'iselconnect_latest_commit_v1'
const COMMIT_CACHE_TTL_MS = 15 * 60 * 1000 // 15 minutes
const FETCH_TIMEOUT_MS = 6000

const latest = ref(null)
const state = ref('loading') // 'loading' | 'ready' | 'error'
const commitErrorReason = ref('')
const fileSize = ref('') // e.g. "76.0 MB"; stays empty if it can't be verified
const apkCheckWarning = ref(false)
const apkChecking = ref(false)

const downloadTapped = ref(false)
const showDownloadHelp = ref(false)
const showStickyBar = ref(false)
const heroCtaRef = ref(null)

// Environment & connectivity resilience
const isOffline = ref(false)
const isInAppBrowser = ref(false)
const inAppBrowserName = ref('an in-app browser')
const devicePlatform = ref('android') // 'android' | 'ios' | 'desktop'

// Share / copy resilience (no silent failures)
const shareStatus = ref('') // '' | 'copied' | 'shared' | 'error'
const shareAnnouncement = ref('')
const manualCopyUrl = ref('')

const completedSteps = ref([false, false, false, false])

let shareTimer = null
let ctaObserver = null
let activeController = null

const steps = [
  {
    id: 'download',
    title: 'Download the file',
    body: 'Tap the yellow button to save ISELCONNECT.apk. Your browser may ask you to confirm.',
    icon: 'download',
  },
  {
    id: 'open',
    title: 'Open the .apk',
    body: 'Tap the finished file in your notification shade or find it in your Downloads folder.',
    icon: 'file',
  },
  {
    id: 'allow',
    title: 'Allow unknown sources',
    body: 'If a security prompt appears, tap Settings and turn on Allow from this source.',
    icon: 'shield',
  },
  {
    id: 'install',
    title: 'Install and log in',
    body: 'Tap Install, wait a few seconds, then open ISELCONNECT and sign in.',
    icon: 'phone',
  },
]

const highlights = [
  { label: 'Report Issues', icon: 'bolt' },
  { label: 'Account Status', icon: 'card' },
  { label: 'Lineman Portal', icon: 'signal' },
]

const completedCount = computed(() => completedSteps.value.filter(Boolean).length)
const progressPercent = computed(() => Math.round((completedCount.value / steps.length) * 100))

const activeStepIndex = computed(() => {
  const idx = completedSteps.value.findIndex((done) => !done)
  return idx === -1 ? -1 : idx
})

const canNativeShare = computed(
  () => typeof navigator !== 'undefined' && typeof navigator.share === 'function'
)

const shareButtonLabel = computed(() => {
  if (shareStatus.value === 'copied') return 'Copied'
  if (shareStatus.value === 'shared') return 'Shared'
  return canNativeShare.value ? 'Share' : 'Copy link'
})

function formatSize(bytes) {
  if (!Number.isFinite(bytes) || bytes <= 0) return ''
  const mb = bytes / (1024 * 1024)
  return mb >= 1 ? `${mb.toFixed(1)} MB` : `${Math.max(1, Math.round(bytes / 1024))} KB`
}

function formatCommitDate(rawDate) {
  const parsed = new Date(rawDate)
  if (Number.isNaN(parsed.getTime())) return ''
  try {
    return new Intl.DateTimeFormat(undefined, {
      year: 'numeric',
      month: 'short',
      day: 'numeric',
    }).format(parsed)
  } catch {
    return parsed.toISOString().slice(0, 10)
  }
}

function detectEnvironment() {
  if (typeof navigator === 'undefined') return
  const ua = navigator.userAgent || ''

  isOffline.value = navigator.onLine === false

  // Detect Facebook / Messenger / Instagram in-app WebViews where APK downloads frequently stall
  if (/Messenger/i.test(ua)) {
    isInAppBrowser.value = true
    inAppBrowserName.value = 'Messenger'
  } else if (/FBAN|FBAV|FB_IAB/i.test(ua)) {
    isInAppBrowser.value = true
    inAppBrowserName.value = 'Facebook'
  } else if (/Instagram/i.test(ua)) {
    isInAppBrowser.value = true
    inAppBrowserName.value = 'Instagram'
  }

  const isIPadOS =
    navigator.platform === 'MacIntel' && typeof navigator.maxTouchPoints === 'number' && navigator.maxTouchPoints > 1

  if (/iPhone|iPad|iPod/i.test(ua) || isIPadOS) {
    devicePlatform.value = 'ios'
  } else if (/Android/i.test(ua)) {
    devicePlatform.value = 'android'
  } else {
    devicePlatform.value = 'desktop'
  }
}

function handleDownloadClick() {
  downloadTapped.value = true
  // If user is inside an in-app browser, immediately expose recovery options
  if (isInAppBrowser.value) {
    showDownloadHelp.value = true
  }
}

function dismissDownloadNotice() {
  downloadTapped.value = false
  showDownloadHelp.value = false
}

function toggleStep(index) {
  completedSteps.value[index] = !completedSteps.value[index]
}

function setShareFeedback(status, announcement) {
  shareStatus.value = status
  shareAnnouncement.value = announcement
  clearTimeout(shareTimer)
  if (status === 'copied' || status === 'shared') {
    shareTimer = setTimeout(() => {
      shareStatus.value = ''
    }, 2600)
  }
}

async function copyUrlToClipboard(url) {
  if (navigator.clipboard?.writeText) {
    await navigator.clipboard.writeText(url)
    return true
  }
  const textarea = document.createElement('textarea')
  textarea.value = url
  textarea.setAttribute('readonly', '')
  textarea.style.position = 'fixed'
  textarea.style.opacity = '0'
  document.body.appendChild(textarea)
  textarea.select()
  const ok = document.execCommand('copy')
  document.body.removeChild(textarea)
  if (!ok) throw new Error('execCommand copy returned false')
  return true
}

async function handleShareOrCopy({ forceCopy = false } = {}) {
  const url = window.location.href
  manualCopyUrl.value = ''

  // Use native Android share sheet when available unless explicit copy was requested
  if (!forceCopy && canNativeShare.value) {
    try {
      await navigator.share({
        title: 'ISELCONNECT for Android',
        text: 'Download the official ISELCONNECT Android app:',
        url,
      })
      setShareFeedback('shared', 'Download page link shared.')
      return
    } catch (err) {
      // User dismissed share sheet intentionally — no error
      if (err && err.name === 'AbortError') return
      // Fall through to clipboard copy if share failed
    }
  }

  try {
    await copyUrlToClipboard(url)
    setShareFeedback('copied', 'Download page link copied to clipboard.')
  } catch {
    // Never fail silently: reveal a selectable URL field for manual copy
    manualCopyUrl.value = url
    setShareFeedback('error', 'Could not copy automatically. Select the link below to copy.')
  }
}

async function fetchWithTimeout(url, options, parentSignal) {
  const timeoutController = new AbortController()
  const onParentAbort = () => timeoutController.abort()
  parentSignal?.addEventListener('abort', onParentAbort, { once: true })
  const timer = setTimeout(() => timeoutController.abort(), FETCH_TIMEOUT_MS)

  try {
    return await fetch(url, { ...options, signal: timeoutController.signal })
  } finally {
    clearTimeout(timer)
    parentSignal?.removeEventListener('abort', onParentAbort)
  }
}

async function checkApkMetadata(signal) {
  apkChecking.value = true
  apkCheckWarning.value = false
  try {
    const head = await fetchWithTimeout(APK_URL, { method: 'HEAD', cache: 'no-store' }, signal)
    const contentType = (head.headers.get('content-type') || '').toLowerCase()
    const bytes = Number(head.headers.get('content-length'))

    // Guard against SPA hosts that rewrite missing files to 200 OK text/html
    if (!head.ok || contentType.includes('text/html')) {
      fileSize.value = ''
      apkCheckWarning.value = true
      return
    }

    if (Number.isFinite(bytes) && bytes > 0) {
      fileSize.value = formatSize(bytes)
    }
  } catch (err) {
    if (err?.name === 'AbortError' && signal?.aborted) return
    // Keep download usable even if HEAD timed out or was blocked
    fileSize.value = ''
  } finally {
    apkChecking.value = false
  }
}

function readCachedCommit() {
  try {
    const raw = sessionStorage.getItem(COMMIT_CACHE_KEY)
    if (!raw) return null
    const parsed = JSON.parse(raw)
    if (
      parsed &&
      typeof parsed.savedAt === 'number' &&
      Date.now() - parsed.savedAt < COMMIT_CACHE_TTL_MS &&
      parsed.data?.url &&
      parsed.data?.message
    ) {
      return parsed.data
    }
  } catch {
    /* ignore storage restrictions in private WebViews */
  }
  return null
}

function writeCachedCommit(data) {
  try {
    sessionStorage.setItem(COMMIT_CACHE_KEY, JSON.stringify({ savedAt: Date.now(), data }))
  } catch {
    /* ignore storage quota/privacy restrictions */
  }
}

async function fetchLatestCommit(signal, { bypassCache = false } = {}) {
  if (!bypassCache) {
    const cached = readCachedCommit()
    if (cached) {
      latest.value = cached
      state.value = 'ready'
      return
    }
  }

  state.value = 'loading'
  commitErrorReason.value = ''

  try {
    const res = await fetchWithTimeout(
      `https://api.github.com/repos/${REPO}/commits?per_page=1`,
      { headers: { Accept: 'application/vnd.github+json' } },
      signal
    )
    if (res.status === 403 || res.status === 429) {
      commitErrorReason.value = 'Update check temporarily limited on this network.'
      state.value = 'error'
      return
    }
    if (!res.ok) throw new Error(`HTTP ${res.status}`)

    const data = await res.json()
    const first = Array.isArray(data) ? data[0] : null
    const rawMsg = typeof first?.commit?.message === 'string' ? first.commit.message : ''
    const firstLine = rawMsg.split('\n')[0].trim()
    const dateStr = formatCommitDate(first?.commit?.author?.date)

    if (!first?.html_url || !firstLine) {
      throw new Error('Unexpected commit payload')
    }

    const record = {
      url: first.html_url,
      message: firstLine,
      date: dateStr,
    }
    latest.value = record
    writeCachedCommit(record)
    state.value = 'ready'
  } catch (err) {
    if (err?.name === 'AbortError' && signal?.aborted) return
    commitErrorReason.value = isOffline.value
      ? 'Offline — connect to check latest update.'
      : 'Could not check latest update right now.'
    state.value = 'error'
  }
}

async function retryMetadataChecks() {
  activeController?.abort()
  activeController = new AbortController()
  await Promise.allSettled([
    checkApkMetadata(activeController.signal),
    fetchLatestCommit(activeController.signal, { bypassCache: true }),
  ])
}

function handleOnline() {
  isOffline.value = false
  if (state.value === 'error' || apkCheckWarning.value) {
    retryMetadataChecks()
  }
}

function handleOffline() {
  isOffline.value = true
}

onMounted(async () => {
  detectEnvironment()

  window.addEventListener('online', handleOnline)
  window.addEventListener('offline', handleOffline)

  // Show sticky mobile download dock only after the main hero CTA scrolls out of view
  if (typeof IntersectionObserver !== 'undefined' && heroCtaRef.value) {
    ctaObserver = new IntersectionObserver(
      ([entry]) => {
        showStickyBar.value = !entry.isIntersecting
      },
      { threshold: 0.15 }
    )
    ctaObserver.observe(heroCtaRef.value)
  }

  activeController = new AbortController()
  await Promise.allSettled([
    checkApkMetadata(activeController.signal),
    fetchLatestCommit(activeController.signal),
  ])
})

onBeforeUnmount(() => {
  clearTimeout(shareTimer)
  ctaObserver?.disconnect()
  activeController?.abort()
  window.removeEventListener('online', handleOnline)
  window.removeEventListener('offline', handleOffline)
})
</script>

<template>
  <main class="page">
    <div class="shell">
      <!-- Top Hero: Full-bleed native mobile header -->
      <section class="hero" aria-labelledby="app-title">
        <svg
          class="grid-lines"
          viewBox="0 0 420 460"
          preserveAspectRatio="xMidYMid slice"
          aria-hidden="true"
        >
          <defs>
            <linearGradient id="line-fade" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#ffde59" stop-opacity="0.04" />
              <stop offset="50%" stop-color="#ffde59" stop-opacity="0.22" />
              <stop offset="100%" stop-color="#ffde59" stop-opacity="0.05" />
            </linearGradient>
          </defs>
          <path d="M-20 85 Q 210 30 440 105" stroke="url(#line-fade)" />
          <path d="M-20 128 Q 210 72 440 148" stroke="url(#line-fade)" />
          <path d="M-20 172 Q 210 116 440 192" stroke="url(#line-fade)" />
          <line x1="56" y1="44" x2="56" y2="460" class="pole-line" />
          <line x1="364" y1="64" x2="364" y2="460" class="pole-line" />
          <circle cx="56" cy="70" r="2.8" class="insulator" />
          <circle cx="56" cy="113" r="2.8" class="insulator" />
          <circle cx="364" cy="90" r="2.8" class="insulator" />
          <circle cx="364" cy="133" r="2.8" class="insulator" />
        </svg>

        <div class="hero-glow" aria-hidden="true"></div>

        <div class="hero-inner">
          <!-- Compact mobile top bar: trust pill + resilient share/copy -->
          <header class="top-bar">
            <span class="status-pill">
              <span class="status-dot" aria-hidden="true"></span>
              Official Android App
            </span>

            <button
              type="button"
              class="copy-btn"
              :class="{ 'is-copied': shareStatus === 'copied' || shareStatus === 'shared' }"
              @click="handleShareOrCopy()"
            >
              <svg
                v-if="shareStatus === 'copied' || shareStatus === 'shared'"
                viewBox="0 0 24 24"
                width="15"
                height="15"
                aria-hidden="true"
              >
                <path
                  d="M20 6 9 17l-5-5"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2.4"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
              <svg
                v-else-if="canNativeShare"
                viewBox="0 0 24 24"
                width="15"
                height="15"
                aria-hidden="true"
              >
                <circle cx="18" cy="5" r="2.5" fill="none" stroke="currentColor" stroke-width="2" />
                <circle cx="6" cy="12" r="2.5" fill="none" stroke="currentColor" stroke-width="2" />
                <circle cx="18" cy="19" r="2.5" fill="none" stroke="currentColor" stroke-width="2" />
                <path
                  d="m8.3 10.9 7.4-4.7m-7.4 6.9 7.4 4.7"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                />
              </svg>
              <svg
                v-else
                viewBox="0 0 24 24"
                width="15"
                height="15"
                aria-hidden="true"
              >
                <rect
                  x="9"
                  y="9"
                  width="11"
                  height="11"
                  rx="2"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                />
                <path
                  d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                />
              </svg>
              <span>{{ shareButtonLabel }}</span>
            </button>
          </header>

          <!-- Screen-reader live region for share/copy status -->
          <span class="sr-only" aria-live="polite">{{ shareAnnouncement }}</span>

          <!-- Manual copy fallback if browser blocks clipboard access -->
          <div v-if="manualCopyUrl" class="manual-copy-box" role="region" aria-label="Manual link copy">
            <label for="manual-url-input" class="manual-copy-label">
              Copy this link manually to open in Chrome:
            </label>
            <div class="manual-copy-row">
              <input
                id="manual-url-input"
                type="text"
                readonly
                :value="manualCopyUrl"
                class="manual-copy-input"
                @focus="$event.target.select()"
              />
              <button
                type="button"
                class="manual-copy-close"
                aria-label="Close manual copy box"
                @click="manualCopyUrl = ''"
              >
                Done
              </button>
            </div>
          </div>

          <!-- Offline banner -->
          <div v-if="isOffline" class="alert-banner alert-danger" role="alert">
            <svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
              <path
                d="M2 2l20 20M8.5 16.5a5 5 0 0 1 7 0M5 13a10 10 0 0 1 5.2-2.6m4.4.4A10 10 0 0 1 19 13M12 20h.01"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
            <div class="alert-body">
              <strong>You appear to be offline.</strong>
              <span>Reconnect to mobile data or Wi-Fi to download ISELCONNECT.</span>
            </div>
          </div>

          <!-- Upfront in-app browser warning (Facebook / Messenger / Instagram) -->
          <div v-if="isInAppBrowser" class="alert-banner alert-warn" role="status">
            <svg viewBox="0 0 24 24" width="20" height="20" aria-hidden="true">
              <path
                d="M12 9v4m0 4h.01M10.3 3.9 2.4 17.6A2 2 0 0 0 4.1 20.5h15.8a2 2 0 0 0 1.7-2.9L13.7 3.9a2 2 0 0 0-3.4 0Z"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
            <div class="alert-body">
              <strong>Opened inside {{ inAppBrowserName }}</strong>
              <span>
                Downloads often stall here. Tap <strong>⋮</strong> in the top-right corner
                and choose <strong>Open in Chrome</strong>, or copy the link below.
              </span>
              <button
                type="button"
                class="alert-action"
                @click="handleShareOrCopy({ forceCopy: true })"
              >
                {{ shareStatus === 'copied' ? 'Link copied — paste in Chrome' : 'Copy link for Chrome' }}
              </button>
            </div>
          </div>

          <!-- Brand card + concise summary -->
          <div class="brand-block">
            <div class="logo-card">
              <img :src="logo" alt="ISELCONNECT logo" class="logo" />
            </div>

            <h1 id="app-title" class="sr-only">ISELCONNECT</h1>
            <p class="subtitle">
              The official portal for residents and linemen. Report issues, check
              your account status, and stay connected.
            </p>

            <!-- Compact capability pills -->
            <ul class="highlights" aria-label="App highlights">
              <li v-for="item in highlights" :key="item.label" class="highlight-chip">
                <svg
                  v-if="item.icon === 'bolt'"
                  viewBox="0 0 24 24"
                  width="13"
                  height="13"
                  aria-hidden="true"
                >
                  <path
                    d="M13 2 4.5 13H12l-1 9 8.5-11H12l1-9Z"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
                <svg
                  v-else-if="item.icon === 'card'"
                  viewBox="0 0 24 24"
                  width="13"
                  height="13"
                  aria-hidden="true"
                >
                  <rect
                    x="3"
                    y="5"
                    width="18"
                    height="14"
                    rx="2.5"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                  />
                  <path
                    d="M3 10h18M7 15h4"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                </svg>
                <svg
                  v-else
                  viewBox="0 0 24 24"
                  width="13"
                  height="13"
                  aria-hidden="true"
                >
                  <path
                    d="M12 12a1.5 1.5 0 1 0 0 .01M8.5 8.5a5 5 0 0 0 0 7m7-7a5 5 0 0 1 0 7M5.5 5.5a9.2 9.2 0 0 0 0 13m13-13a9.2 9.2 0 0 1 0 13"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
                <span>{{ item.label }}</span>
              </li>
            </ul>
          </div>

          <!-- Primary thumb-friendly Download CTA (above the fold on phones) -->
          <div class="cta-zone" ref="heroCtaRef">
            <!-- Device heads-up for non-Android visitors (iOS / desktop) -->
            <div v-if="devicePlatform === 'ios'" class="platform-notice" role="status">
              <strong>Android phone required.</strong>
              This app cannot be installed on iPhone or iPad. Copy the link to open on an Android device.
            </div>
            <div v-else-if="devicePlatform === 'desktop'" class="platform-notice" role="status">
              <strong>Viewing on a computer?</strong>
              ISELCONNECT is for Android phones — share or copy this link to open it on your phone.
            </div>

            <!-- APK verification warning (only if HEAD explicitly failed / returned HTML) -->
            <div v-if="apkCheckWarning" class="alert-banner alert-danger" role="alert">
              <svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                <circle cx="12" cy="12" r="9" fill="none" stroke="currentColor" stroke-width="2" />
                <path
                  d="M12 8v5m0 3.5h.01"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2.2"
                  stroke-linecap="round"
                />
              </svg>
              <div class="alert-body">
                <strong>Could not verify the app file right now.</strong>
                <span>You can retry the check or tap Download below to try directly.</span>
                <button
                  type="button"
                  class="alert-action alert-action-danger"
                  :disabled="apkChecking"
                  @click="retryMetadataChecks"
                >
                  {{ apkChecking ? 'Checking…' : 'Retry check' }}
                </button>
              </div>
            </div>

            <a
              :href="APK_URL"
              download="ISELCONNECT.apk"
              class="btn"
              @click="handleDownloadClick"
            >
              <span class="btn-icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" width="22" height="22">
                  <path
                    d="M12 3v12m0 0-4.5-4.5M12 15l4.5-4.5M4 20h16"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </span>
              <span class="btn-label">Download for Android</span>
              <span v-if="fileSize" class="btn-size">{{ fileSize }}</span>
            </a>

            <!-- Honest post-tap guidance + inline recovery escape hatch -->
            <div aria-live="polite">
              <div v-if="downloadTapped" class="download-feedback">
                <div class="download-feedback-top">
                  <p class="download-toast">
                    <svg viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
                      <path
                        d="M12 8v4m0 4h.01M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                      />
                    </svg>
                    <span>Check the top of your screen for the download, then scroll down to Step 2.</span>
                  </p>
                  <button
                    type="button"
                    class="toast-dismiss"
                    aria-label="Dismiss download message"
                    @click="dismissDownloadNotice"
                  >
                    <svg viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
                      <path
                        d="M6 6l12 12M18 6 6 18"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2.2"
                        stroke-linecap="round"
                      />
                    </svg>
                  </button>
                </div>

                <button
                  type="button"
                  class="help-toggle"
                  :aria-expanded="showDownloadHelp"
                  @click="showDownloadHelp = !showDownloadHelp"
                >
                  {{ showDownloadHelp ? 'Hide troubleshooting' : "Download didn't start?" }}
                </button>

                <div v-if="showDownloadHelp" class="help-panel">
                  <ol class="help-list">
                    <li>
                      If opened from <strong>Facebook or Messenger</strong>, tap <strong>⋮</strong> in the
                      top-right corner and choose <strong>Open in Chrome</strong>.
                    </li>
                    <li>
                      If Chrome warns that the file might be harmful, tap <strong>Download anyway</strong>.
                    </li>
                  </ol>
                  <div class="help-actions">
                    <a :href="APK_URL" download="ISELCONNECT.apk" class="help-action-btn">
                      Try download again
                    </a>
                    <button
                      type="button"
                      class="help-action-btn help-action-secondary"
                      @click="handleShareOrCopy({ forceCopy: true })"
                    >
                      {{ shareStatus === 'copied' ? 'Link copied' : 'Copy link' }}
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <!-- Compact APK specs strip -->
            <div class="spec-row" role="group" aria-label="Package details">
              <span class="spec-pill">
                <svg viewBox="0 0 24 24" width="13" height="13" aria-hidden="true">
                  <path
                    d="M7.5 8.5h9a2 2 0 0 1 2 2v6a1.5 1.5 0 0 1-1.5 1.5h-10A1.5 1.5 0 0 1 5.5 16.5v-6a2 2 0 0 1 2-2Zm1.3-3.2 1 1.7m5.4-1.7-1 1.7M9.5 12h.01M14.5 12h.01"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.9"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
                Android only
              </span>
              <span class="spec-sep" aria-hidden="true">•</span>
              <span class="spec-pill">Direct .apk</span>
              <template v-if="fileSize">
                <span class="spec-sep" aria-hidden="true">•</span>
                <span class="spec-pill">{{ fileSize }}</span>
              </template>
            </div>

            <!-- Latest GitHub commit info with non-collapsing error recovery -->
            <div v-if="state === 'ready' && latest" class="release-card">
              <div class="release-meta">
                <span class="release-tag">
                  <svg viewBox="0 0 24 24" width="13" height="13" aria-hidden="true">
                    <circle
                      cx="12"
                      cy="12"
                      r="3.2"
                      fill="none"
                      stroke="currentColor"
                      stroke-width="2"
                    />
                    <path
                      d="M3 12h5.8M15.2 12H21"
                      fill="none"
                      stroke="currentColor"
                      stroke-width="2"
                      stroke-linecap="round"
                    />
                  </svg>
                  Latest update
                </span>
                <span v-if="latest.date" class="release-date">{{ latest.date }}</span>
              </div>
              <a
                :href="latest.url"
                target="_blank"
                rel="noopener noreferrer"
                class="release-link"
                :title="latest.message"
              >
                <span class="release-msg">{{ latest.message }}</span>
                <span class="sr-only"> (opens in new tab)</span>
                <svg
                  class="release-arrow"
                  viewBox="0 0 24 24"
                  width="14"
                  height="14"
                  aria-hidden="true"
                >
                  <path
                    d="M7 17 17 7M9 7h8v8"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </a>
            </div>

            <div
              v-else-if="state === 'loading'"
              class="release-card release-skeleton"
              aria-hidden="true"
            >
              <div class="skeleton-line short"></div>
              <div class="skeleton-line long"></div>
            </div>

            <div v-else-if="state === 'error'" class="release-card release-error">
              <span class="release-error-text">{{ commitErrorReason }}</span>
              <button
                type="button"
                class="release-retry"
                @click="retryMetadataChecks"
              >
                Retry
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- Bottom Sheet: Mobile-first 4-Step Install Guide -->
      <section class="sheet" aria-labelledby="steps-title">
        <div class="sheet-handle" aria-hidden="true"></div>

        <header class="steps-header">
          <h2 id="steps-title" class="steps-title">Install in four steps</h2>

          <div
            class="progress-pill"
            :class="{ 'is-complete': completedCount === steps.length }"
            aria-live="polite"
          >
            {{ completedCount === steps.length ? 'All done!' : `${completedCount} / ${steps.length}` }}
          </div>
        </header>

        <!-- Slim live progress bar -->
        <div class="progress-track" aria-hidden="true">
          <div class="progress-fill" :style="{ width: `${progressPercent}%` }"></div>
        </div>

        <ol class="steps">
          <li
            v-for="(step, i) in steps"
            :key="step.id"
            class="step"
            :class="{
              'is-done': completedSteps[i],
              'is-active': activeStepIndex === i,
            }"
          >
            <button
              type="button"
              class="step-card"
              :aria-pressed="completedSteps[i]"
              @click="toggleStep(i)"
            >
              <span class="step-num" aria-hidden="true">
                <svg
                  v-if="completedSteps[i]"
                  viewBox="0 0 24 24"
                  width="16"
                  height="16"
                >
                  <path
                    d="M20 6 9 17l-5-5"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.8"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
                <template v-else>{{ i + 1 }}</template>
              </span>

              <div class="step-body">
                <div class="step-top">
                  <h3>{{ step.title }}</h3>
                  <span class="step-glyph" aria-hidden="true">
                    <svg
                      v-if="step.icon === 'download'"
                      viewBox="0 0 24 24"
                      width="15"
                      height="15"
                    >
                      <path
                        d="M12 4v11m0 0-4-4m4 4 4-4M5 20h14"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                      />
                    </svg>
                    <svg
                      v-else-if="step.icon === 'file'"
                      viewBox="0 0 24 24"
                      width="15"
                      height="15"
                    >
                      <path
                        d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8l-5-5Z"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linejoin="round"
                      />
                      <path
                        d="M14 3v5h5"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linejoin="round"
                      />
                    </svg>
                    <svg
                      v-else-if="step.icon === 'shield'"
                      viewBox="0 0 24 24"
                      width="15"
                      height="15"
                    >
                      <path
                        d="M12 3 5 6v6c0 4.5 3 8.1 7 9 4-.9 7-4.5 7-9V6l-7-3Z"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linejoin="round"
                      />
                      <path
                        d="M9.5 12.2 11.2 14l3.5-3.8"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                      />
                    </svg>
                    <svg
                      v-else
                      viewBox="0 0 24 24"
                      width="15"
                      height="15"
                    >
                      <rect
                        x="6"
                        y="2.5"
                        width="12"
                        height="19"
                        rx="2.5"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                      />
                      <path
                        d="M10.5 18h3"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                      />
                    </svg>
                  </span>
                </div>
                <p>{{ step.body }}</p>
              </div>
            </button>
          </li>
        </ol>

        <p class="steps-hint">Tap any step to check it off as you install.</p>

        <!-- Helpful mobile browser & security notes -->
        <aside class="note" aria-label="Installation security note">
          <div class="note-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" width="19" height="19">
              <path
                d="M12 3 5 6v6c0 4.5 3 8.1 7 9 4-.9 7-4.5 7-9V6l-7-3Z"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linejoin="round"
              />
              <path
                d="M12 8.5v4M12 16h.01"
                fill="none"
                stroke="currentColor"
                stroke-width="2.2"
                stroke-linecap="round"
              />
            </svg>
          </div>
          <div class="note-content">
            <strong>Why does Android show a warning?</strong>
            <p>
              ISELCONNECT is installed directly from this official page instead of
              the Play Store, so Android asks you to confirm. Only install files
              from this trusted portal.
            </p>
          </div>
        </aside>

        <div class="browser-tip">
          <svg viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
            <circle cx="12" cy="12" r="9" fill="none" stroke="currentColor" stroke-width="2" />
            <path
              d="M12 11v5M12 8h.01"
              fill="none"
              stroke="currentColor"
              stroke-width="2.2"
              stroke-linecap="round"
            />
          </svg>
          <span>
            Opened from Messenger or Facebook? Tap <strong>⋮</strong> in the top-right corner
            and choose <strong>Open in Chrome</strong> if the download doesn’t start.
          </span>
        </div>
      </section>
    </div>

    <!-- Sticky mobile bottom download bar (appears only after scrolling past hero CTA) -->
    <div
      class="sticky-dock"
      :class="{ 'is-visible': showStickyBar }"
      :aria-hidden="!showStickyBar"
    >
      <div class="sticky-dock-inner">
        <div class="sticky-info">
          <span class="sticky-name">
            {{ downloadTapped ? 'Check top of screen' : 'ISELCONNECT.apk' }}
          </span>
          <span class="sticky-sub">
            <template v-if="downloadTapped">
              Didn’t start? Open in Chrome or tap again
            </template>
            <template v-else>
              Android app<template v-if="fileSize"> · {{ fileSize }}</template>
            </template>
          </span>
        </div>
        <a
          :href="APK_URL"
          download="ISELCONNECT.apk"
          class="sticky-btn"
          :class="{ 'is-secondary': downloadTapped }"
          :tabindex="showStickyBar ? 0 : -1"
          @click="handleDownloadClick"
        >
          <svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
            <path
              d="M12 3v12m0 0-4.5-4.5M12 15l4.5-4.5M4 20h16"
              fill="none"
              stroke="currentColor"
              stroke-width="2.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
          {{ downloadTapped ? 'Again' : 'Download' }}
        </a>
      </div>
    </div>
  </main>
</template>

<style scoped>
/* =========================================
   Mobile-First Design Tokens & Base Canvas
   ========================================= */
.page {
  --blue: #1b0b8c;
  --blue-mid: #2311a8;
  --blue-deep: #0f0452;
  --blue-ink: #1e1c42;
  --yellow: #ffde59;
  --yellow-bright: #ffe985;
  --yellow-deep: #d4ae20;
  --yellow-tint: #fff9db;
  --yellow-border: #f3dc79;
  --emerald: #047857;
  --emerald-soft: #e6f9f1;
  --white: #ffffff;
  --surface: #f6f6fc;
  --page-bg: #f1f2fa;
  --muted: #58557e;
  --line: #e2e0f2;
  --display: 'Bricolage Grotesque', 'Segoe UI', system-ui, sans-serif;
  --body: 'Public Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;

  min-height: 100vh;
  min-height: 100dvh;
  width: 100%;
  background: var(--white);
  font-family: var(--body);
  color: var(--blue-ink);
  text-align: left;
}

/* Mobile-first full-bleed column layout */
.shell {
  display: flex;
  flex-direction: column;
  width: 100%;
  min-height: 100vh;
  min-height: 100dvh;
  background: var(--blue-deep);
}

/* =========================================
   Hero Section (Full-bleed mobile header)
   ========================================= */
.hero {
  position: relative;
  width: 100%;
  padding-top: calc(14px + env(safe-area-inset-top));
  padding-inline-start: max(clamp(16px, 5vw, 24px), env(safe-area-inset-left));
  padding-inline-end: max(clamp(16px, 5vw, 24px), env(safe-area-inset-right));
  padding-bottom: 42px;
  background: linear-gradient(160deg, var(--blue-mid) 0%, var(--blue) 52%, var(--blue-deep) 100%);
  color: var(--white);
  overflow: hidden;
}

.grid-lines {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.grid-lines path {
  fill: none;
  stroke-width: 1.4;
}

.grid-lines .pole-line {
  stroke: rgba(255, 222, 89, 0.12);
  stroke-width: 1.4;
}

.grid-lines .insulator {
  fill: rgba(255, 222, 89, 0.35);
}

.hero-glow {
  position: absolute;
  top: -70px;
  right: -70px;
  width: 240px;
  height: 240px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 222, 89, 0.2), transparent 68%);
  pointer-events: none;
}

.hero-inner {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
  width: 100%;
  max-width: 480px;
  margin: 0 auto;
}

/* Top bar: status pill + share button (wraps safely at 320px / 200% zoom) */
.top-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px 10px;
}

.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 6px 11px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.18);
  color: var(--white);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.03em;
  text-transform: uppercase;
}

.status-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--yellow);
}

.copy-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  min-height: 44px;
  padding: 8px 14px;
  border: 1px solid rgba(255, 255, 255, 0.24);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  color: var(--white);
  font-family: var(--body);
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease, transform 0.12s ease, border-color 0.15s ease;
  -webkit-tap-highlight-color: transparent;
}

.copy-btn:active {
  transform: scale(0.96);
  background: rgba(255, 255, 255, 0.22);
}

.copy-btn.is-copied {
  background: rgba(16, 185, 129, 0.24);
  border-color: rgba(16, 185, 129, 0.55);
  color: #bcf7df;
}

.copy-btn:focus-visible {
  outline: 2px solid var(--yellow);
  outline-offset: 2px;
}

/* Manual copy fallback when clipboard is restricted */
.manual-copy-box {
  padding: 12px;
  border-radius: 13px;
  background: var(--white);
  color: var(--blue-ink);
  box-shadow: 0 10px 24px -10px rgba(5, 2, 34, 0.45);
}

.manual-copy-label {
  display: block;
  margin-bottom: 8px;
  font-size: 0.82rem;
  font-weight: 700;
  color: var(--blue);
}

.manual-copy-row {
  display: flex;
  gap: 8px;
  align-items: center;
}

.manual-copy-input {
  flex: 1;
  min-width: 0;
  min-height: 44px;
  padding: 8px 10px;
  border: 1px solid var(--line);
  border-radius: 9px;
  background: var(--surface);
  color: var(--blue-ink);
  font-family: var(--body);
  font-size: 1rem; /* >=16px prevents iOS Safari auto-zoom */
}

.manual-copy-close {
  flex-shrink: 0;
  min-height: 44px;
  padding: 0 14px;
  border: 0;
  border-radius: 9px;
  background: var(--blue);
  color: var(--white);
  font-family: var(--body);
  font-size: 0.86rem;
  font-weight: 700;
  cursor: pointer;
}

.manual-copy-close:focus-visible {
  outline: 2px solid var(--yellow);
  outline-offset: 2px;
}

/* Hardened alert banners (Offline, In-App Browser, APK check warning) */
.alert-banner {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  padding: 12px 14px;
  border-radius: 14px;
  font-size: 0.85rem;
  line-height: 1.48;
}

.alert-banner svg {
  flex-shrink: 0;
  margin-top: 2px;
}

.alert-warn {
  background: var(--yellow-tint);
  border: 1px solid var(--yellow-border);
  color: #3d3308;
}

.alert-warn strong {
  color: var(--blue-deep);
}

.alert-danger {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #7f1d1d;
}

.alert-danger strong {
  color: #7f1d1d;
}

.alert-body {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
}

.alert-action {
  align-self: flex-start;
  margin-top: 6px;
  min-height: 40px;
  padding: 8px 13px;
  border: 0;
  border-radius: 9px;
  background: var(--blue);
  color: var(--yellow);
  font-family: var(--body);
  font-size: 0.82rem;
  font-weight: 700;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}

.alert-action-danger {
  background: #991b1b;
  color: var(--white);
}

.alert-action:disabled {
  opacity: 0.65;
  cursor: wait;
}

.alert-action:focus-visible {
  outline: 2px solid var(--blue-deep);
  outline-offset: 2px;
}

/* Platform heads-up for iOS / Desktop visitors */
.platform-notice {
  padding: 11px 13px;
  border-radius: 12px;
  background: rgba(8, 3, 44, 0.45);
  border: 1px solid rgba(255, 222, 89, 0.36);
  color: #f3f1ff;
  font-size: 0.83rem;
  line-height: 1.48;
}

.platform-notice strong {
  color: var(--yellow);
}

/* Brand block */
.brand-block {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.logo-card {
  width: 100%;
  max-width: 340px;
  margin-bottom: 14px;
  padding: 4px 12px;
  border-radius: 16px;
  background: var(--white);
  box-shadow:
    0 0 0 3px rgba(255, 222, 89, 0.92),
    0 14px 28px -12px rgba(5, 2, 34, 0.52);
}

.logo {
  display: block;
  width: 100%;
  height: auto;
  max-height: clamp(92px, 24vw, 138px);
  object-fit: contain;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}

.subtitle {
  margin: 0;
  max-width: 36ch;
  font-size: clamp(0.92rem, 3.6vw, 1rem);
  line-height: 1.5;
  color: #dfdcfa;
  overflow-wrap: break-word;
}

.highlights {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 6px;
  margin: 12px 0 0;
  padding: 0;
  list-style: none;
}

.highlight-chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 5px 10px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.09);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: #eeecff;
  font-size: 0.74rem;
  font-weight: 500;
}

.highlight-chip svg {
  color: var(--yellow);
  flex-shrink: 0;
}

/* Primary Download CTA Zone */
.cta-zone {
  display: flex;
  flex-direction: column;
  gap: 11px;
}

.btn {
  position: relative;
  overflow: hidden;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 6px 10px;
  width: 100%;
  min-height: 56px;
  padding: 14px 16px;
  border-radius: 15px;
  background: linear-gradient(180deg, var(--yellow-bright) 0%, var(--yellow) 100%);
  color: var(--blue-deep);
  font-family: var(--display);
  font-size: clamp(1rem, 4.2vw, 1.1rem);
  font-weight: 800;
  letter-spacing: -0.01em;
  text-align: center;
  text-decoration: none;
  box-shadow:
    0 5px 0 var(--yellow-deep),
    0 14px 28px -10px rgba(0, 0, 0, 0.45);
  transition: transform 0.12s ease, box-shadow 0.12s ease;
  -webkit-tap-highlight-color: transparent;
}

.btn:active {
  transform: translateY(4px);
  box-shadow: 0 1px 0 var(--yellow-deep);
}

.btn:focus-visible {
  outline: 3px solid var(--white);
  outline-offset: 3px;
}

.btn-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.btn-size {
  padding: 3px 8px;
  border-radius: 999px;
  background: rgba(15, 4, 82, 0.12);
  font-family: var(--body);
  font-size: 0.76rem;
  font-weight: 700;
  flex-shrink: 0;
  font-variant-numeric: tabular-nums;
}

/* Honest post-tap feedback & inline troubleshooting */
.download-feedback {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 11px 12px;
  border-radius: 13px;
  background: rgba(8, 3, 44, 0.44);
  border: 1px solid rgba(255, 222, 89, 0.34);
  animation: fade-slide 0.22s ease both;
}

.download-feedback-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 8px;
}

.download-toast {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  margin: 0;
  color: #f3f1ff;
  font-size: 0.84rem;
  line-height: 1.45;
}

.download-toast svg {
  flex-shrink: 0;
  margin-top: 2px;
  color: var(--yellow);
}

.toast-dismiss {
  flex-shrink: 0;
  display: grid;
  place-items: center;
  width: 32px;
  height: 32px;
  margin: -4px -4px 0 0;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: #d6d2f8;
  cursor: pointer;
}

.toast-dismiss:focus-visible {
  outline: 2px solid var(--yellow);
  outline-offset: 2px;
}

.help-toggle {
  align-self: flex-start;
  min-height: 36px;
  padding: 4px 2px;
  border: 0;
  background: transparent;
  color: var(--yellow);
  font-family: var(--body);
  font-size: 0.84rem;
  font-weight: 700;
  text-decoration: underline;
  text-underline-offset: 3px;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}

.help-toggle:focus-visible {
  outline: 2px solid var(--yellow);
  outline-offset: 2px;
  border-radius: 4px;
}

.help-panel {
  padding-top: 8px;
  border-top: 1px solid rgba(255, 255, 255, 0.14);
}

.help-list {
  margin: 0 0 10px;
  padding-inline-start: 18px;
  color: #e6e3fc;
  font-size: 0.82rem;
  line-height: 1.5;
}

.help-list li + li {
  margin-top: 5px;
}

.help-list strong {
  color: var(--white);
}

.help-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.help-action-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 40px;
  padding: 8px 13px;
  border: 0;
  border-radius: 9px;
  background: var(--yellow);
  color: var(--blue-deep);
  font-family: var(--body);
  font-size: 0.82rem;
  font-weight: 700;
  text-decoration: none;
  cursor: pointer;
}

.help-action-secondary {
  background: rgba(255, 255, 255, 0.14);
  border: 1px solid rgba(255, 255, 255, 0.24);
  color: var(--white);
}

.help-action-btn:focus-visible {
  outline: 2px solid var(--white);
  outline-offset: 2px;
}

@keyframes fade-slide {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Compact APK metadata row */
.spec-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 7px;
  font-size: 0.78rem;
  font-weight: 500;
  color: #cbc6f2;
}

.spec-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.spec-sep {
  color: rgba(255, 222, 89, 0.6);
}

/* Latest commit info card */
.release-card {
  padding: 10px 13px;
  border-radius: 12px;
  background: rgba(8, 3, 44, 0.34);
  border: 1px solid rgba(255, 255, 255, 0.13);
}

.release-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 6px 8px;
  margin-bottom: 4px;
  font-size: 0.72rem;
  font-weight: 600;
  color: #bdb8ea;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.release-tag {
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.release-date {
  text-transform: none;
  letter-spacing: 0;
  font-weight: 500;
  color: #d7d3f8;
}

.release-link {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  min-height: 44px;
  margin: -4px -4px -6px;
  padding: 6px 4px;
  color: var(--yellow);
  font-size: 0.84rem;
  font-weight: 600;
  text-decoration: none;
}

.release-msg {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.release-arrow {
  flex-shrink: 0;
  opacity: 0.85;
}

.release-link:focus-visible {
  outline: 2px solid var(--yellow);
  outline-offset: 2px;
  border-radius: 6px;
}

/* Non-collapsing error state for GitHub API failures / rate limits */
.release-error {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px 12px;
  min-height: 54px;
}

.release-error-text {
  font-size: 0.8rem;
  color: #d6d2f8;
  line-height: 1.4;
}

.release-retry {
  flex-shrink: 0;
  min-height: 36px;
  padding: 6px 12px;
  border: 1px solid rgba(255, 222, 89, 0.45);
  border-radius: 8px;
  background: rgba(255, 222, 89, 0.12);
  color: var(--yellow);
  font-family: var(--body);
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
}

.release-retry:focus-visible {
  outline: 2px solid var(--yellow);
  outline-offset: 2px;
}

/* Loading shimmer */
.release-skeleton {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 8px;
  min-height: 54px;
}

.skeleton-line {
  height: 10px;
  border-radius: 999px;
  background: linear-gradient(
    90deg,
    rgba(255, 255, 255, 0.08) 25%,
    rgba(255, 255, 255, 0.2) 50%,
    rgba(255, 255, 255, 0.08) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite linear;
}

.skeleton-line.short {
  width: 36%;
}

.skeleton-line.long {
  width: 76%;
  height: 12px;
}

@keyframes shimmer {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}

/* =========================================
   Bottom Sheet: Mobile-first Install Guide
   ========================================= */
.sheet {
  position: relative;
  z-index: 2;
  flex: 1;
  margin-top: -22px;
  padding-top: 12px;
  padding-inline-start: max(clamp(16px, 5vw, 24px), env(safe-area-inset-left));
  padding-inline-end: max(clamp(16px, 5vw, 24px), env(safe-area-inset-right));
  padding-bottom: calc(96px + env(safe-area-inset-bottom));
  border-radius: 24px 24px 0 0;
  background: var(--white);
  box-shadow: 0 -10px 30px -12px rgba(7, 2, 42, 0.32);
}

.sheet-handle {
  width: 40px;
  height: 4px;
  margin: 0 auto 16px;
  border-radius: 999px;
  background: #dedcf0;
}

.sheet > * {
  max-width: 480px;
  margin-inline: auto;
}

.steps-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px 12px;
  margin-bottom: 12px;
}

.steps-title {
  margin: 0;
  font-family: var(--display);
  font-size: clamp(1.3rem, 5.2vw, 1.5rem);
  font-weight: 800;
  letter-spacing: -0.02em;
  color: var(--blue);
  line-height: 1.2;
}

.progress-pill {
  flex-shrink: 0;
  padding: 5px 11px;
  border-radius: 999px;
  background: var(--surface);
  border: 1px solid var(--line);
  color: var(--blue);
  font-size: 0.78rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.progress-pill.is-complete {
  background: var(--emerald-soft);
  border-color: rgba(4, 120, 87, 0.35);
  color: #047857;
}

/* Live completion progress track */
.progress-track {
  height: 4px;
  margin-bottom: 16px;
  border-radius: 999px;
  background: var(--line);
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--blue) 0%, var(--emerald) 100%);
  transition: width 0.28s cubic-bezier(0.22, 1, 0.36, 1);
}

/* Interactive Steps List */
.steps {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 0;
  list-style: none;
}

.step {
  position: relative;
}

.step:not(:last-child)::after {
  content: '';
  position: absolute;
  inset-inline-start: 29px;
  top: 44px;
  bottom: -14px;
  width: 2px;
  background: var(--line);
  pointer-events: none;
  z-index: 0;
  transition: background 0.2s ease;
}

.step.is-done:not(:last-child)::after {
  background: rgba(4, 120, 87, 0.45);
}

.step-card {
  position: relative;
  z-index: 1;
  width: 100%;
  display: flex;
  align-items: flex-start;
  gap: 13px;
  min-height: 64px;
  padding: 13px 14px;
  border: 1px solid var(--line);
  border-radius: 15px;
  background: var(--surface);
  text-align: left;
  font-family: inherit;
  cursor: pointer;
  transition:
    background 0.16s ease,
    border-color 0.16s ease,
    transform 0.12s ease,
    box-shadow 0.16s ease;
  -webkit-tap-highlight-color: transparent;
}

.step-card:active {
  transform: scale(0.985);
}

.step-card:focus-visible {
  outline: 2px solid var(--blue);
  outline-offset: 2px;
}

.step.is-active .step-card {
  background: var(--white);
  border-color: rgba(27, 11, 140, 0.28);
  box-shadow: 0 8px 20px -14px rgba(27, 11, 140, 0.32);
}

.step.is-done .step-card {
  background: #f4fcf8;
  border-color: rgba(4, 120, 87, 0.32);
}

.step-num {
  position: relative;
  flex: none;
  display: grid;
  place-items: center;
  width: 30px;
  height: 30px;
  margin-top: 1px;
  border-radius: 50%;
  background: var(--blue);
  color: var(--yellow);
  font-family: var(--display);
  font-size: 0.9rem;
  font-weight: 800;
  box-shadow: 0 0 0 3px var(--white);
  transition: background 0.2s ease, color 0.2s ease, box-shadow 0.2s ease;
}

.step.is-active .step-num {
  box-shadow:
    0 0 0 3px var(--white),
    0 0 0 5px rgba(255, 222, 89, 0.8);
}

.step.is-done .step-num {
  background: var(--emerald);
  color: var(--white);
}

.step-body {
  flex: 1;
  min-width: 0;
}

.step-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-bottom: 3px;
}

.step h3 {
  margin: 0;
  font-size: 0.96rem;
  font-weight: 700;
  color: var(--blue);
  overflow-wrap: break-word;
}

.step.is-done h3 {
  color: #065f46;
}

.step-glyph {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  border-radius: 8px;
  background: rgba(27, 11, 140, 0.06);
  color: var(--blue);
  flex-shrink: 0;
}

.step.is-done .step-glyph {
  background: rgba(4, 120, 87, 0.14);
  color: #047857;
}

.step p {
  margin: 0;
  font-size: 0.88rem;
  line-height: 1.5;
  color: var(--muted);
  overflow-wrap: break-word;
}

.steps-hint {
  margin-top: 10px;
  margin-bottom: 0;
  font-size: 0.8rem;
  color: var(--muted);
  text-align: center;
}

/* Security reassurance card */
.note {
  display: flex;
  align-items: flex-start;
  gap: 11px;
  margin-top: 18px;
  padding: 14px;
  border-radius: 14px;
  border: 1px solid var(--yellow-border);
  background: linear-gradient(135deg, var(--yellow-tint) 0%, #fffdf2 100%);
  color: #4b4111;
}

.note-icon {
  flex: none;
  display: grid;
  place-items: center;
  width: 32px;
  height: 32px;
  border-radius: 10px;
  background: rgba(255, 222, 89, 0.45);
  color: var(--blue);
}

.note-content {
  min-width: 0;
}

.note strong {
  display: block;
  margin-bottom: 3px;
  font-size: 0.88rem;
  font-weight: 700;
  color: var(--blue);
}

.note p {
  margin: 0;
  font-size: 0.84rem;
  line-height: 1.5;
}

/* In-app browser tip (Messenger / Facebook) */
.browser-tip {
  display: flex;
  align-items: flex-start;
  gap: 9px;
  margin-top: 12px;
  padding: 12px 13px;
  border-radius: 12px;
  background: var(--surface);
  border: 1px solid var(--line);
  color: var(--muted);
  font-size: 0.82rem;
  line-height: 1.48;
}

.browser-tip svg {
  flex-shrink: 0;
  margin-top: 2px;
  color: var(--blue);
}

.browser-tip strong {
  color: var(--blue-ink);
  font-weight: 600;
}

/* =========================================
   Sticky Thumb-Zone Download Dock (Mobile)
   ========================================= */
.sticky-dock {
  position: fixed;
  inset-inline: 0;
  bottom: 0;
  z-index: 20;
  padding-top: 10px;
  padding-inline-start: max(14px, env(safe-area-inset-left));
  padding-inline-end: max(14px, env(safe-area-inset-right));
  padding-bottom: calc(10px + env(safe-area-inset-bottom));
  background: rgba(255, 255, 255, 0.97);
  border-top: 1px solid var(--line);
  box-shadow: 0 -8px 24px -10px rgba(27, 11, 140, 0.16);
  transform: translateY(115%);
  opacity: 0;
  pointer-events: none;
  transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.2s ease;
}

.sticky-dock.is-visible {
  transform: translateY(0);
  opacity: 1;
  pointer-events: auto;
}

.sticky-dock-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  max-width: 480px;
  margin: 0 auto;
}

.sticky-info {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.sticky-name {
  font-family: var(--display);
  font-size: 0.92rem;
  font-weight: 800;
  color: var(--blue);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.sticky-sub {
  font-size: 0.78rem;
  color: var(--muted);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.sticky-btn {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  min-height: 44px;
  padding: 10px 16px;
  border-radius: 12px;
  background: var(--yellow);
  color: var(--blue-deep);
  font-family: var(--display);
  font-size: 0.92rem;
  font-weight: 800;
  text-decoration: none;
  box-shadow: 0 3px 0 var(--yellow-deep);
  transition: transform 0.12s ease, box-shadow 0.12s ease;
  -webkit-tap-highlight-color: transparent;
}

.sticky-btn.is-secondary {
  background: var(--surface);
  color: var(--blue);
  border: 1px solid rgba(27, 11, 140, 0.24);
  box-shadow: none;
}

.sticky-btn:active {
  transform: translateY(2px);
  box-shadow: 0 1px 0 var(--yellow-deep);
}

.sticky-btn:focus-visible {
  outline: 3px solid var(--blue);
  outline-offset: 2px;
}

/* =========================================
   Ultra-Compact Phones (<= 359px)
   ========================================= */
@media (max-width: 359px) {
  .hero {
    padding-top: calc(12px + env(safe-area-inset-top));
    padding-inline-start: max(14px, env(safe-area-inset-left));
    padding-inline-end: max(14px, env(safe-area-inset-right));
    padding-bottom: 36px;
  }
  .hero-inner {
    gap: 14px;
  }
  .status-pill {
    font-size: 0.68rem;
    padding: 5px 9px;
  }
  .btn {
    min-height: 52px;
    padding: 13px 14px;
    gap: 6px 8px;
  }
  .step-card {
    padding: 11px 12px;
    gap: 11px;
  }
  .step:not(:last-child)::after {
    inset-inline-start: 27px;
  }
  .sticky-btn {
    padding: 9px 14px;
    font-size: 0.86rem;
  }
}

/* =========================================
   Landscape Phones (Short Viewport Height)
   ========================================= */
@media (max-height: 520px) and (orientation: landscape) {
  .hero {
    padding-top: calc(12px + env(safe-area-inset-top));
    padding-bottom: 34px;
  }
  .logo-card {
    max-width: 240px;
    margin-bottom: 10px;
  }
  .highlights {
    margin-top: 8px;
  }
}

/* =========================================
   Tablets & Occasional Desktop Visits
   ========================================= */
@media (min-width: 640px) {
  .page {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 28px 20px;
    background-color: var(--page-bg);
    background-image: radial-gradient(rgba(27, 11, 140, 0.06) 1px, transparent 1px);
    background-size: 24px 24px;
  }

  .shell {
    min-height: auto;
    max-width: 520px;
    border-radius: 28px;
    overflow: hidden;
    background: var(--white);
    box-shadow:
      0 26px 60px -22px rgba(20, 8, 108, 0.28),
      0 8px 22px -12px rgba(20, 8, 108, 0.14);
  }

  .hero {
    padding: 28px 28px 46px;
  }

  .sheet {
    padding: 14px 28px calc(92px + env(safe-area-inset-bottom));
  }
}

@media (min-width: 920px) {
  .shell {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.05fr);
    max-width: 960px;
  }

  .hero {
    display: flex;
    padding: 40px 36px;
  }

  .hero-inner {
    justify-content: space-between;
    max-width: none;
  }

  .brand-block {
    align-items: flex-start;
    text-align: left;
  }

  .highlights {
    justify-content: flex-start;
  }

  .spec-row {
    justify-content: flex-start;
  }

  .sheet {
    margin-top: 0;
    padding: 40px 36px;
    border-radius: 0;
    box-shadow: none;
  }

  .sheet-handle {
    display: none;
  }

  .sheet > * {
    max-width: none;
  }

  .steps-hint {
    text-align: left;
  }

  .sticky-dock {
    display: none;
  }
}

/* Hover-capable devices only (avoids sticky hover states on touchscreens) */
@media (hover: hover) {
  .btn:hover {
    transform: translateY(2px);
    box-shadow:
      0 3px 0 var(--yellow-deep),
      0 10px 20px -8px rgba(0, 0, 0, 0.42);
  }
  .copy-btn:hover {
    background: rgba(255, 255, 255, 0.2);
  }
  .step-card:hover {
    background: #f0effc;
    border-color: #d4d1ec;
  }
  .release-link:hover .release-msg {
    text-decoration: underline;
    text-underline-offset: 3px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .download-feedback,
  .skeleton-line {
    animation: none;
  }
  .btn,
  .copy-btn,
  .step-card,
  .step-num,
  .progress-pill,
  .progress-fill,
  .step:not(:last-child)::after,
  .sticky-dock,
  .sticky-btn {
    transition: none;
  }
  .btn:hover,
  .btn:active,
  .copy-btn:active,
  .step-card:active,
  .sticky-btn:active {
    transform: none;
  }
}
</style>
