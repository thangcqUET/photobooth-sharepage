<template>
  <q-page class="event-page">

    <!-- Fatal error: manifest unreachable after max retries -->
    <div v-if="loadingPhase === 'error_fatal'" class="state-view">
      <div class="state-icon">&#x1F4E1;</div>
      <div class="state-text">{{ fatalErrorText }}</div>
      <div class="state-sub">{{ fatalErrorSub }}</div>
      <q-btn rounded unelevated color="grey-8" text-color="white" label="Thử lại" @click="restartLoading" />
    </div>

    <div v-show="loadingPhase !== 'error_fatal'" class="gallery-view">

      <!-- Header -->
      <header class="gallery-header">
        <template v-if="brandLoaded">
          <img v-if="brand.logo.image_url" :src="brand.logo.image_url" :style="{ width: brand.logo.width + 'px', height: brand.logo.height + 'px' }" class="header-logo" />
          <div class="header-brand">
            <div v-if="brand.partner_name" class="header-partner">{{ brand.partner_name }}</div>
            <div class="header-name">{{ brand.brand_name }}</div>
          </div>
        </template>
        <template v-else>
          <div class="header-logo-placeholder shimmer" style="width:48px;height:48px;border-radius:12px;flex-shrink:0;" />
          <div class="header-brand">
            <div class="header-partner"><span class="shimmer" style="display:inline-block;width:120px;height:20px;border-radius:4px;" /></div>
            <div class="header-name"><span class="shimmer" style="display:inline-block;width:80px;height:14px;border-radius:4px;" /></div>
          </div>
        </template>
      </header>

      <!-- Event title + bulk download -->
      <div class="event-title">
        <div class="event-name">{{ manifest?.event.name || 'Sự kiện' }}</div>
        <div v-if="manifest" class="event-meta">{{ formatDate(manifest.event.started_at, displayTimezone) }} · {{ totalItems }} mục</div>
        <div v-if="manifest?.event.description" class="event-description">{{ manifest.event.description }}</div>

        <!-- Bulk zip download: one part or several parts -->
        <div v-if="manifestLoaded && totalItems > 0" class="bulk-section">
          <template v-if="zipParts.length <= 1">
            <a v-if="zipState[0]?.url" class="btn-download btn-download-wide" :href="zipState[0].url" :download="zipState[0].filename">
              <DownloadIcon /> Tải tất cả file · {{ humanSize(zipTotalSize) }}
            </a>
            <button v-else class="btn-download btn-download-wide" :disabled="zipState[0]?.state === 'building'" @click="prepareZip(0)">
              <q-spinner-dots v-if="zipState[0]?.state === 'building'" size="18px" />
              <PackageIcon v-else />
              {{ zipState[0]?.state === 'building' ? `Đang chuẩn bị file... ${zipState[0]?.progress ?? 0}/${eventZipItems.length}` : `Chuẩn bị file · ${humanSize(zipTotalSize)}` }}
            </button>
            <div v-if="zipState[0]?.state === 'building'" class="zip-hint">Đang chuẩn bị file, quá trình tải sẽ tự bắt đầu.</div>
            <div v-if="zipError[0]" class="zip-error">{{ zipError[0] }}</div>
          </template>

          <template v-else>
            <div class="zip-parts-label">File lớn — tải theo từng phần ({{ zipParts.length }} phần):</div>
            <div class="zip-parts">
              <div v-for="(part, idx) in zipParts" :key="idx" class="zip-part">
                <a v-if="zipState[idx]?.url" class="btn-download" :href="zipState[idx].url" :download="zipState[idx].filename">
                  <DownloadIcon /> Tải phần {{ idx + 1 }} · {{ humanSize(partSize(part)) }}
                </a>
                <button v-else class="btn-download" :disabled="zipState[idx]?.state === 'building'" @click="prepareZip(idx)">
                  <q-spinner-dots v-if="zipState[idx]?.state === 'building'" size="18px" />
                  <PackageIcon v-else />
                  {{ zipState[idx]?.state === 'building' ? `Đang chuẩn bị phần ${idx + 1}... ${zipState[idx]?.progress ?? 0}/${part.length}` : `Chuẩn bị phần ${idx + 1} · ${humanSize(partSize(part))}` }}
                </button>
                <div v-if="zipError[idx]" class="zip-error">{{ zipError[idx] }}</div>
              </div>
            </div>
          </template>
          <div class="zip-note">File ZIP — cần giải nén sau khi tải về.</div>
        </div>
      </div>

      <!-- Loading skeleton -->
      <div v-if="!manifestLoaded" class="grid">
        <div v-for="n in 4" :key="'skel-' + n" class="grid-card">
          <div class="shimmer" style="width:100%;aspect-ratio:1;border-radius:10px;" />
        </div>
      </div>

      <!-- Session collage list -->
      <template v-else>
        <div v-for="(session, si) in sessions" :key="session.job_identifier" class="session-card">
          <!-- Collage representative (lazy loaded) -->
          <div class="collage-wrap">
            <video
              v-if="repFor(session).media_type === 'video'"
              :src="mediaUrl(repFor(session))"
              :poster="thumbUrl(repFor(session)) || undefined"
              controls
              muted
              playsinline
              preload="metadata"
              class="collage-media"
            />
            <template v-else>
              <img
                :src="mediaUrl(repFor(session))"
                :data-img-id="repFor(session).id"
                class="collage-media viewable"
                :class="{ 'is-loaded': getImageState(repFor(session)) === 'loaded' }"
                loading="lazy"
                @click="openPreview(repFor(session))"
                @load="onImgLoaded(repFor(session))"
                @error="onImgError(repFor(session))"
              />
              <div v-if="getImageState(repFor(session)) === 'loading'" class="img-placeholder shimmer collage-placeholder" />
              <div v-else-if="getImageState(repFor(session)) === 'placeholder'" class="img-placeholder collage-placeholder">
                <span>Đang đồng bộ...</span>
                <q-btn size="xs" flat dense label="Thử lại" @click="retryImage(repFor(session))" />
              </div>
            </template>
            <button class="expand-btn" type="button" aria-label="Xem lớn" @click="openPreview(repFor(session))">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M7 14H5v5h5v-2H7v-3zm-2-4h2V7h3V5H5v5zm12 7h-3v2h5v-5h-2v3zM14 5v2h3v3h2V5h-5z"/></svg>
            </button>
          </div>

          <div class="session-meta">
            <span class="session-label">Lượt chụp {{ sessions.length - si }}</span>
            <span v-if="session.created_at" class="session-time">{{ formatTime(session.created_at, displayTimezone) }}</span>
          </div>

          <div class="session-actions">
            <a class="btn-download" :href="mediaUrl(repFor(session))" :download="downloadName(repFor(session))" @click="onDownloadClick($event, repFor(session))">
              <DownloadIcon /> Tải về
            </a>
            <button
              v-if="editedFor(session).length > 0 || originalsFor(session).length > 0 || detailVideosFor(session).length > 0"
              class="btn-secondary"
              @click="toggleDetails(session.job_identifier)"
            >
              {{ isExpanded(session.job_identifier) ? 'Thu gọn' : 'Xem chi tiết' }}
            </button>
          </div>

          <!-- Details: processed (edited) photos and raw originals in one panel -->
          <div v-if="isExpanded(session.job_identifier)" class="session-details">
            <template v-if="detailVideosFor(session).length > 0">
              <div class="session-details-label">Video</div>
              <div class="event-video-list">
                <div v-for="item in detailVideosFor(session)" :key="'video-' + item.id" class="event-video-card">
                  <video
                    :src="mediaUrl(item)"
                    :poster="thumbUrl(item) || undefined"
                    controls
                    muted
                    playsinline
                    preload="metadata"
                    class="event-video"
                  />
                  <button class="expand-btn" type="button" aria-label="Xem lớn" @click="openPreview(item, videosFor(session))">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M7 14H5v5h5v-2H7v-3zm-2-4h2V7h3V5H5v5zm12 7h-3v2h5v-5h-2v3zM14 5v2h3v3h2V5h-5z"/></svg>
                  </button>
                  <a class="btn-download btn-download-small" :href="mediaUrl(item)" :download="downloadName(item)" @click="onDownloadClick($event, item)">
                    <DownloadIcon /> Tải về
                  </a>
                </div>
              </div>
            </template>

            <template v-if="editedFor(session).length > 0">
              <div class="session-details-label">Ảnh chỉnh sửa</div>
              <div class="details-grid">
                <div v-for="item in editedFor(session)" :key="item.id" class="detail-card">
                  <video
                    v-if="item.media_type === 'video'"
                    :src="mediaUrl(item)"
                    :poster="thumbUrl(item) || undefined"
                    controls
                    muted
                    playsinline
                    preload="metadata"
                    class="detail-media"
                  />
                  <template v-else>
                    <div class="detail-media-wrap">
                      <img
                        :src="mediaUrl(item)"
                        :data-img-id="item.id"
                        class="detail-media viewable"
                        :class="{ 'is-loaded': getImageState(item) === 'loaded' }"
                        loading="lazy"
                        @click="openPreview(item, editedFor(session))"
                        @load="onImgLoaded(item)"
                        @error="onImgError(item)"
                      />
                      <div v-if="getImageState(item) === 'loading'" class="img-placeholder shimmer detail-placeholder" />
                      <div v-else-if="getImageState(item) === 'placeholder'" class="img-placeholder detail-placeholder">
                        <span>Đang đồng bộ...</span>
                        <q-btn size="xs" flat dense label="Thử lại" @click="retryImage(item)" />
                      </div>
                    </div>
                  </template>
                  <a class="btn-download btn-download-small" :href="mediaUrl(item)" :download="downloadName(item)" @click="onDownloadClick($event, item)">
                    <DownloadIcon /> Tải về
                  </a>
                </div>
              </div>
            </template>

            <template v-if="originalsFor(session).length > 0">
              <div class="session-details-label">Ảnh gốc</div>
              <div class="details-grid">
                <div v-for="item in originalsFor(session)" :key="'orig-' + item.id" class="detail-card">
                  <template v-if="item.media_type === 'video' || item.media_type === 'animation'">
                    <div class="detail-media-wrap">
                      <video
                        :src="origPreviewUrl(item, session)"
                        :poster="thumbUrl(item) || undefined"
                        controls
                        muted
                        playsinline
                        preload="metadata"
                        class="detail-media detail-media--visible"
                      />
                    </div>
                    <button class="orig-view-btn" type="button" @click="openOriginal(item, originalsFor(session))">Xem bản gốc</button>
                  </template>
                  <template v-else>
                    <div class="detail-media-wrap">
                      <img
                        :src="origPreviewUrl(item, session)"
                        :data-orig-id="item.id"
                        class="detail-media orig-clickable"
                        :class="{ 'is-loaded': getOrigState(item) === 'loaded' }"
                        loading="lazy"
                        @click="openOriginal(item, originalsFor(session))"
                        @load="onOrigLoaded(item)"
                        @error="onOrigError(item, session)"
                      />
                      <div v-if="getOrigState(item) === 'loading'" class="img-placeholder shimmer detail-placeholder" />
                      <div v-else-if="getOrigState(item) === 'placeholder'" class="img-placeholder detail-placeholder">
                        <span>Đang đồng bộ...</span>
                        <q-btn size="xs" flat dense label="Thử lại" @click="retryOrig(item, session)" />
                      </div>
                    </div>
                  </template>
                  <a class="btn-download btn-download-small" :href="originalUrl(item)" :download="originalDownloadName(item)" @click="onOrigDownloadClick($event, item)">
                    <DownloadIcon /> Tải về
                  </a>
                </div>
              </div>
            </template>
          </div>
        </div>

        <div v-if="totalItems === 0" class="state-sub" style="padding:24px 4px;text-align:center;">Chưa có ảnh trong sự kiện này.</div>

        <div v-if="pendingImageCount > 0" class="sync-status">
          <q-spinner-dots color="grey-5" size="16px" />
          <span>{{ pendingImageCount }} ảnh đang được đồng bộ...</span>
        </div>
      </template>

      <!-- Footer -->
      <footer class="gallery-footer">
        <div v-if="brandLoaded" class="footer-social">
          <a v-if="brand.social.facebook" :href="fixUrl(brand.social.facebook)" target="_blank" rel="noopener" class="footer-link">Facebook</a>
          <a v-if="brand.social.instagram" :href="fixUrl(brand.social.instagram)" target="_blank" rel="noopener" class="footer-link">Instagram</a>
          <a v-if="brand.social.tiktok" :href="fixUrl(brand.social.tiktok)" target="_blank" rel="noopener" class="footer-link">TikTok</a>
          <a v-if="brand.social.website" :href="fixUrl(brand.social.website)" target="_blank" rel="noopener" class="footer-link">Website</a>
        </div>
        <div class="footer-text">{{ brandLoaded ? brand.footer_text : '&nbsp;' }}</div>
      </footer>
    </div>

    <!-- Media lightbox: preview (processed) or raw original, swipe/arrows to browse -->
    <q-dialog v-model="lightboxOpen" maximized transition-show="fade" transition-hide="fade">
      <div
        class="orig-lightbox"
        @click.self="lightboxOpen = false"
        @touchstart.passive="onLightboxTouchStart"
        @touchend.passive="onLightboxTouchEnd"
      >
        <button class="orig-lightbox-close" type="button" aria-label="Close" @click="lightboxOpen = false">&times;</button>
        <button
          v-if="lightboxList.length > 1"
          class="orig-lightbox-nav orig-lightbox-nav--prev"
          type="button"
          aria-label="Ảnh trước"
          @click.stop="lightboxPrev"
        >&#8249;</button>
        <button
          v-if="lightboxList.length > 1"
          class="orig-lightbox-nav orig-lightbox-nav--next"
          type="button"
          aria-label="Ảnh tiếp theo"
          @click.stop="lightboxNext"
        >&#8250;</button>
        <template v-if="lightboxCurrent">
          <video
            v-if="lightboxCurrent.media_type === 'video' || lightboxCurrent.media_type === 'animation'"
            :key="'v-' + lightboxUrl(lightboxCurrent)"
            :src="lightboxUrl(lightboxCurrent)"
            controls
            autoplay
            muted
            playsinline
            class="orig-lightbox-media"
          />
          <img v-else :key="'i-' + lightboxUrl(lightboxCurrent)" :src="lightboxUrl(lightboxCurrent)" class="orig-lightbox-media" alt="" />
          <a
            class="orig-lightbox-download"
            :href="lightboxDownloadUrl"
            :download="lightboxDownloadName"
            @click="lightboxUseOriginal ? onOrigDownloadClick($event, lightboxCurrent) : onDownloadClick($event, lightboxCurrent)"
          >
            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
            Tải về
          </a>
        </template>
      </div>
    </q-dialog>

    <div class="version-badge">{{ BUILD_TIME }}</div>
  </q-page>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount, h } from 'vue'
import { useRoute } from 'vue-router'
import { buildZip, ensureSizes, humanSize, partSize, splitIntoParts, triggerDownload, uniqueEntryName, type ZipItem } from '../util/downloadZip'

declare global { interface Window { dataLayer?: Record<string, unknown>[] } }

const BUILD_TIME = __BUILD_TIME__
const route = useRoute()

const eventId = computed(() => (route.query.event as string) || null)

function fixUrl(url: string): string {
  if (!url) return url
  if (/^https?:\/\//i.test(url)) return url
  return `https://${url}`
}

interface EventManifestItem extends ZipItem {
  urls?: string[]
  thumbnail?: string
  unprocessed_path?: string
  original_path?: string
  original_size?: number
  original_urls?: string[]
  edited?: boolean
  filter?: { image_filter?: string; filter_intensity?: number }
}

interface EventManifestSession {
  job_identifier: string
  created_at: string | null
  items: EventManifestItem[]
}

interface EventManifest {
  event: {
    id: string
    name: string
    description?: string
    status: string
    started_at: string
    ended_at: string | null
    timezone?: string
  }
  generated_at?: string | null
  sessions: EventManifestSession[]
}

interface BrandData {
  brand_name: string
  partner_name: string
  timezone?: string
  logo: { image_url: string; width: number; height: number }
  social: { facebook: string; instagram: string; tiktok: string; website: string }
  footer_text: string
}

const DEFAULT_BRAND: BrandData = {
  brand_name: 'Mộc Photobooth',
  partner_name: '',
  timezone: 'Asia/Ho_Chi_Minh',
  logo: { image_url: '', width: 48, height: 48 },
  social: { facebook: '', instagram: '', tiktok: '', website: '' },
  footer_text: 'Powered by Mộc Photobooth',
}

const brand = ref<BrandData>({ ...DEFAULT_BRAND })
const brandLoaded = ref(false)

const manifest = ref<EventManifest | null>(null)
const manifestLoaded = ref(false)
const loadingPhase = ref<'skeleton' | 'retrying' | 'gallery' | 'error_fatal'>('skeleton')
const retryCount = ref(0)
const MAX_RETRIES = 40
const POLL_INTERVAL_MS = 10000
let refreshTimer: ReturnType<typeof setInterval> | null = null

type ImageState = 'loading' | 'loaded' | 'placeholder'
const imageStates = ref<Record<string, { state: ImageState; retries: number }>>({})
const origFallback = ref<Record<string, boolean>>({})
const IMAGE_QUICK_RETRIES = 3
const IMAGE_RETRY_DELAYS = [2000, 5000, 10000]
const IMAGE_RETRY_INTERVAL_MS = 15000
const retryTimers = new Map<string, ReturnType<typeof setTimeout>>()

const fatalErrorText = ref('')
const fatalErrorSub = ref('')

const expanded = ref<Record<string, boolean>>({})

const lightboxOpen = ref(false)
const lightboxList = ref<EventManifestItem[]>([])
const lightboxIndex = ref(0)
const lightboxUseOriginal = ref(false)
const lightboxTouchStartX = ref<number | null>(null)

type ZipPartState = { state: 'idle' | 'building' | 'ready'; progress: number; url?: string; filename?: string }
const zipState = ref<Record<number, ZipPartState>>({})
const zipError = ref<Record<number, string>>({})
const objectUrls: string[] = []

const sessions = computed<EventManifestSession[]>(() => manifest.value?.sessions ?? [])
const allItems = computed<EventManifestItem[]>(() => sessions.value.flatMap((s) => s.items))
const totalItems = computed(() => allItems.value.length)

function isItemEdited(item: { edited?: boolean; filter?: { image_filter?: string; filter_intensity?: number } }): boolean {
  if (typeof item.edited === 'boolean') return item.edited
  if (item.filter) {
    const name = item.filter.image_filter
    if (!name) return true
    const intensity = item.filter.filter_intensity ?? 1
    return name !== 'original' && intensity > 0
  }
  return true
}

/** Event ZIP grouped like the session ZIP: collage/edited/video/originals. */
const eventZipItems = computed<ZipItem[]>(() => {
  const used = new Set<string>()
  const out: ZipItem[] = []
  const add = (
    item: EventManifestItem,
    folder: string,
    path: string | undefined,
    size: number | undefined,
    name: string,
    fallbackPaths?: string[],
  ) => {
    if (!path) return
    const entry: ZipItem = {
      id: `${folder}:${item.id}`,
      path,
      media_type: item.media_type,
      entryPath: uniqueEntryName(used, folder, name, item.id),
    }
    const fallbacks = (fallbackPaths || []).filter((fallback) => fallback && fallback !== path)
    if (fallbacks.length > 0) entry.fallbackPaths = [...new Set(fallbacks)]
    if (size !== undefined) entry.size = size
    out.push(entry)
  }

  for (const session of sessions.value) {
    for (const item of session.items) {
      if (item.media_type === 'collage' || item.media_type === 'animation') {
        add(item, 'collage', item.path, item.size, downloadName(item))
        continue
      }
      if (item.media_type === 'video') {
        add(item, 'video', item.path, item.size, downloadName(item))
        continue
      }

      const edited = isItemEdited(item)
      if (edited) add(item, 'edited', item.path, item.size, downloadName(item))

      // Originals are added independently of the edited/processed entry.
      // If the camera original has not been uploaded yet, fall back to the
      // full-resolution processed input so the bulk ZIP never silently loses photos.
      if (item.original_path) {
        add(
          item,
          'originals',
          item.original_path,
          item.original_size,
          originalDownloadName(item),
          [item.unprocessed_path, item.path].filter((path): path is string => Boolean(path)),
        )
      } else if (item.unprocessed_path) {
        add(item, 'originals', item.unprocessed_path, undefined, downloadName({ ...item, path: item.unprocessed_path }), [item.path])
      } else if (!edited) {
        add(item, 'originals', item.path, item.size, downloadName(item))
      }
    }
  }
  return out
})

const zipParts = computed(() => splitIntoParts(eventZipItems.value))
const zipTotalSize = computed(() => eventZipItems.value.reduce((sum, item) => sum + (item.size ?? 0), 0))

const pendingImageCount = computed(() => {
  if (!manifestLoaded.value) return 0
  return allItems.value.filter((item) => {
    if (item.media_type === 'video' || item.media_type === 'animation') return false
    const s = imageStates.value[item.id]
    return s !== undefined && s.state !== 'loaded'
  }).length
})

const DownloadIcon = () => h('svg', { width: 20, height: 20, viewBox: '0 0 24 24', fill: 'currentColor', 'aria-hidden': 'true' }, [
  h('path', { d: 'M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z' }),
])

const PackageIcon = () => h('svg', { width: 20, height: 20, viewBox: '0 0 24 24', fill: 'currentColor', 'aria-hidden': 'true' }, [
  h('path', { d: 'M20 2H4c-1 0-2 .9-2 2v3.01c0 .72.43 1.34 1 1.69V20c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V8.7c.57-.35 1-.97 1-1.69V4c0-1.1-1-2-2-2zm-5 12H9v-2h6v2zm5-7H4V4h16v3z' }),
])

function isExpanded(id: string): boolean {
  return expanded.value[id] === true
}

function toggleDetails(id: string) {
  expanded.value[id] = !expanded.value[id]
}

function originalsFor(session: EventManifestSession): EventManifestItem[] {
  return session.items.filter((i) => !!i.original_path && i.media_type !== 'video' && i.media_type !== 'animation')
}

function videosFor(session: EventManifestSession): EventManifestItem[] {
  return session.items.filter((i) => i.media_type === 'video')
}

/** Videos for the details panel; skip the one already shown as the session representative. */
function detailVideosFor(session: EventManifestSession): EventManifestItem[] {
  const rep = repFor(session)
  return videosFor(session).filter((i) => i.id !== rep.id)
}

function editedFor(session: EventManifestSession): EventManifestItem[] {
  const candidates = session.items.filter(
    (i) => i.media_type !== 'collage' && i.media_type !== 'animation' && i.media_type !== 'video',
  )
  return candidates.filter((i) => isItemEdited(i))
}

function repFor(session: EventManifestSession): EventManifestItem {
  const rep =
    session.items.find((i) => i.media_type === 'collage' || i.media_type === 'animation') ??
    session.items.find((i) => i.media_type === 'image') ??
    session.items[0]
  return rep as EventManifestItem
}

function getImageState(item: EventManifestItem): ImageState {
  return imageStates.value[item.id]?.state ?? 'loading'
}

function clearRetryTimer(key: string) {
  const timer = retryTimers.get(key)
  if (timer !== undefined) {
    clearTimeout(timer)
    retryTimers.delete(key)
  }
}

function clearAllRetryTimers() {
  for (const timer of retryTimers.values()) clearTimeout(timer)
  retryTimers.clear()
}

function scheduleRetry(key: string, url: string, selector: string, delay: number) {
  clearRetryTimer(key)
  const timer = setTimeout(() => {
    retryTimers.delete(key)
    const el = document.querySelector<HTMLImageElement>(selector)
    if (el) el.src = withCacheBust(url)
  }, delay)
  retryTimers.set(key, timer)
}

const displayTimezone = computed(() => manifest.value?.event.timezone || brand.value.timezone || 'Asia/Ho_Chi_Minh')

function formatDate(value: string | null, timezone?: string): string {
  if (!value) return ''
  const d = new Date(value)
  if (Number.isNaN(d.getTime())) return ''
  try {
    return new Intl.DateTimeFormat('vi-VN', { timeZone: timezone || displayTimezone.value, dateStyle: 'short' }).format(d)
  } catch {
    return d.toLocaleDateString('vi-VN')
  }
}

function formatTime(value: string | null, timezone?: string): string {
  if (!value) return ''
  const d = new Date(value)
  if (Number.isNaN(d.getTime())) return ''
  try {
    return new Intl.DateTimeFormat('vi-VN', { timeZone: timezone || displayTimezone.value, hour: '2-digit', minute: '2-digit' }).format(d)
  } catch {
    return d.toLocaleTimeString('vi-VN', { hour: '2-digit', minute: '2-digit' })
  }
}

async function loadBrand() {
  try {
    const resp = await fetch(`brand/brand.json?v=${Date.now()}`)
    if (resp.ok) {
      const data = await resp.json()
      if (data.logo?.image_url) data.logo.image_url = `brand/${data.logo.image_url.split('/').pop()}`
      brand.value = { ...DEFAULT_BRAND, ...data, social: { ...DEFAULT_BRAND.social, ...(data.social || {}) } }
    }
  } catch { /* brand.json not available, use defaults */ }
  brandLoaded.value = true
}

async function fetchEvent() {
  if (!eventId.value) return
  try {
    // No per-poll query-string bust: CloudFront serves the manifest from its short-lived
    // edge cache (Cache-Control max-age set by the backend) and refreshes automatically.
    const resp = await fetch(`events/event_${eventId.value}.json`, { cache: 'no-store' })

    if (resp.ok) {
      const data = (await resp.json()) as EventManifest
      const items = data.sessions?.flatMap((s) => s.items) ?? []
      if (items.length > 0 || (data.event && data.sessions)) {
        manifest.value = data
        manifestLoaded.value = true
        loadingPhase.value = 'gallery'
        retryCount.value = 0
        void ensureSizes(eventZipItems.value)
        // Keep polling while the event is active so new photos appear automatically.
        if (data.event?.status !== 'active') stopPolling()
        return
      }
      if (manifestLoaded.value) return
      loadingPhase.value = 'retrying'
      retryCount.value++
      return
    }

    if (resp.status === 404 || resp.status === 403) {
      if (manifestLoaded.value) return
      if (retryCount.value < MAX_RETRIES) {
        loadingPhase.value = 'retrying'
        retryCount.value++
        fatalErrorText.value = 'Ảnh đang được đồng bộ lên máy chủ...'
        fatalErrorSub.value = `Vui lòng đợi (đã thử ${retryCount.value}/${MAX_RETRIES} lần)`
      } else {
        loadingPhase.value = 'error_fatal'
        fatalErrorText.value = 'Không thể tải ảnh'
        fatalErrorSub.value = 'Sự kiện chưa được xuất bản hoặc ảnh đang xử lý, vui lòng thử lại sau.'
        stopPolling()
      }
      return
    }

    throw new Error(`HTTP ${resp.status}`)
  } catch (err) {
    if (manifestLoaded.value) return
    if (retryCount.value < MAX_RETRIES) {
      loadingPhase.value = 'retrying'
      retryCount.value++
      fatalErrorText.value = 'Đang kết nối...'
      fatalErrorSub.value = `Vui lòng đợi (đã thử ${retryCount.value}/${MAX_RETRIES} lần)`
    } else {
      loadingPhase.value = 'error_fatal'
      fatalErrorText.value = 'Không thể kết nối'
      fatalErrorSub.value = 'Vui lòng kiểm tra kết nối mạng và thử lại.'
      void err
      stopPolling()
    }
  }
}

function mediaUrl(item: EventManifestItem): string {
  if (item.path) return `./${item.path}`
  return item.urls?.[0] || ''
}

function downloadName(item: EventManifestItem): string {
  const source = item.path || item.urls?.[0] || ''
  const base = source.split('?')[0] ?? ''
  return base.split('/').pop() || `moc-${item.id}.jpg`
}

function withCacheBust(url: string): string {
  if (!url) return url
  if (url.includes('X-Amz-Signature=') || url.includes('X-Amz-Credential=')) return url
  return url + (url.includes('?') ? '&' : '?') + 'retry=' + Date.now()
}

function thumbUrl(item: EventManifestItem): string {
  if (item.thumbnail) return `./${item.thumbnail}`
  const source = item.path || item.urls?.[0] || ''
  const base = source.split('?')[0] ?? ''
  if (!base) return ''
  return `./${base.replace(/\.[^./]+$/, '.thumb.jpg')}`
}

function originalUrl(item: EventManifestItem): string {
  return `./${item.original_path}`
}

/** Grid preview: selfbooth sessions use their thumbnail; collage uses unprocessed, else processed when not edited, else the raw original. */
function sessionIsSelfbooth(session: EventManifestSession): boolean {
  return !session.items.some(
    (i) => i.media_type === 'collage' || i.media_type === 'animation' || !!i.unprocessed_path,
  )
}

function origPreviewUrl(item: EventManifestItem, session: EventManifestSession): string {
  if (sessionIsSelfbooth(session)) {
    if (item.thumbnail) return `./${item.thumbnail}`
    if (item.original_path) return `./${item.original_path}`
    return mediaUrl(item)
  }
  if (item.unprocessed_path && !origFallback.value[item.id]) return `./${item.unprocessed_path}`
  if (item.original_path) return `./${item.original_path}`
  return mediaUrl(item)
}

function originalDownloadName(item: EventManifestItem): string {
  return item.original_path?.split('/').pop() || downloadName(item)
}

const lightboxCurrent = computed(() => lightboxList.value[lightboxIndex.value] ?? null)

const lightboxDownloadUrl = computed(() => {
  const item = lightboxCurrent.value
  if (!item) return ''
  return lightboxUseOriginal.value ? originalUrl(item) : mediaUrl(item)
})

const lightboxDownloadName = computed(() => {
  const item = lightboxCurrent.value
  if (!item) return 'download'
  return lightboxUseOriginal.value ? originalDownloadName(item) : downloadName(item)
})

function lightboxUrl(item: EventManifestItem | null): string {
  if (!item) return ''
  return lightboxUseOriginal.value ? originalUrl(item) : mediaUrl(item)
}

function openViewer(item: EventManifestItem, useOriginal: boolean, list: EventManifestItem[] = []) {
  const items = list.length > 0 ? list : [item]
  const index = items.findIndex((entry) => entry.id === item.id)
  lightboxUseOriginal.value = useOriginal
  lightboxList.value = items
  lightboxIndex.value = index >= 0 ? index : 0
  lightboxOpen.value = true
}

function openPreview(item: EventManifestItem, list: EventManifestItem[] = []) {
  openViewer(item, false, list)
}

function openOriginal(item: EventManifestItem, list: EventManifestItem[] = []) {
  openViewer(item, true, list)
}

function lightboxNext() {
  if (lightboxList.value.length < 2) return
  lightboxIndex.value = (lightboxIndex.value + 1) % lightboxList.value.length
}

function lightboxPrev() {
  if (lightboxList.value.length < 2) return
  lightboxIndex.value = (lightboxIndex.value - 1 + lightboxList.value.length) % lightboxList.value.length
}

function onLightboxTouchStart(event: TouchEvent) {
  lightboxTouchStartX.value = event.changedTouches[0]?.clientX ?? null
}

function onLightboxTouchEnd(event: TouchEvent) {
  const startX = lightboxTouchStartX.value
  lightboxTouchStartX.value = null
  if (startX === null) return
  const endX = event.changedTouches[0]?.clientX ?? startX
  const deltaX = endX - startX
  if (Math.abs(deltaX) < 50) return
  if (deltaX < 0) lightboxNext()
  else lightboxPrev()
}

function onLightboxKeydown(event: KeyboardEvent) {
  if (!lightboxOpen.value) return
  if (event.key === 'ArrowRight') lightboxNext()
  else if (event.key === 'ArrowLeft') lightboxPrev()
  else if (event.key === 'Escape') lightboxOpen.value = false
}

function isIOS(): boolean {
  return /iPad|iPhone|iPod/.test(navigator.userAgent)
    || (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1)
}

/** iOS: keep the share sheet (save to Photos); other platforms let the real <a download> handle it. */
function onDownloadClick(event: MouseEvent, item: EventManifestItem) {
  if (!isIOS()) return
  event.preventDefault()
  void shareFile(mediaUrl(item), downloadName(item))
}

function onOrigDownloadClick(event: MouseEvent, item: EventManifestItem) {
  if (!isIOS()) return
  event.preventDefault()
  void shareFile(originalUrl(item), originalDownloadName(item))
}

async function shareFile(url: string, name: string) {
  try {
    const resp = await fetch(url)
    const blob = await resp.blob()
    const file = new File([blob], name, { type: blob.type || 'image/jpeg' })
    if (navigator.canShare({ files: [file] })) {
      await navigator.share({ files: [file] })
      return
    }
  } catch { /* fall through */ }
  window.open(url, '_blank')
}

async function prepareZip(partIndex: number) {
  const part = zipParts.value[partIndex]
  if (!part) return

  zipState.value[partIndex] = { state: 'building', progress: 0 }
  delete zipError.value[partIndex]

  try {
    const { data, failed } = await buildZip(part, (done) => {
      zipState.value[partIndex] = { state: 'building', progress: done }
    })

    const blob = new Blob([data as BlobPart], { type: 'application/zip' })
    const url = URL.createObjectURL(blob)
    objectUrls.push(url)
    const suffix = zipParts.value.length > 1 ? `_part${partIndex + 1}` : ''
    const filename = `moc-event_${eventId.value ?? 'event'}${suffix}.zip`
    zipState.value[partIndex] = { state: 'ready', progress: part.length, url, filename }
    triggerDownload(url, filename)
    if (failed > 0) zipError.value[partIndex] = `${failed} tệp không tải được và đã bỏ qua.`
  } catch (err) {
    console.error('zip build failed', err)
    zipState.value[partIndex] = { state: 'idle', progress: 0 }
    zipError.value[partIndex] = 'Không tạo được ZIP, vui lòng thử lại.'
  }
}

function onImgLoaded(item: EventManifestItem) {
  clearRetryTimer(item.id)
  imageStates.value[item.id] = { state: 'loaded', retries: 0 }
}

function onImgError(item: EventManifestItem) {
  const current = imageStates.value[item.id] ?? { state: 'loading' as ImageState, retries: 0 }
  const nextRetry = current.retries + 1
  const state: ImageState = nextRetry <= IMAGE_QUICK_RETRIES ? 'loading' : 'placeholder'
  imageStates.value[item.id] = { state, retries: nextRetry }

  const delay = IMAGE_RETRY_DELAYS[nextRetry - 1] ?? IMAGE_RETRY_INTERVAL_MS
  scheduleRetry(item.id, mediaUrl(item), `img[data-img-id="${item.id}"]`, delay)
}

function retryImage(item: EventManifestItem) {
  clearRetryTimer(item.id)
  imageStates.value[item.id] = { state: 'loading', retries: 0 }
  const el = document.querySelector<HTMLImageElement>(`img[data-img-id="${item.id}"]`)
  if (el) el.src = withCacheBust(mediaUrl(item))
}

function getOrigState(item: EventManifestItem): ImageState {
  return imageStates.value['orig:' + item.id]?.state ?? 'loading'
}

function onOrigLoaded(item: EventManifestItem) {
  const key = 'orig:' + item.id
  clearRetryTimer(key)
  imageStates.value[key] = { state: 'loaded', retries: 0 }
}

function onOrigError(item: EventManifestItem, session: EventManifestSession) {
  const key = 'orig:' + item.id
  if (!sessionIsSelfbooth(session) && !origFallback.value[item.id] && item.unprocessed_path && item.original_path) {
    origFallback.value[item.id] = true
    clearRetryTimer(key)
    imageStates.value[key] = { state: 'loading', retries: 0 }
    const el = document.querySelector<HTMLImageElement>(`img[data-orig-id="${item.id}"]`)
    if (el) el.src = withCacheBust(origPreviewUrl(item, session))
    return
  }

  const current = imageStates.value[key] ?? { state: 'loading' as ImageState, retries: 0 }
  const nextRetry = current.retries + 1
  const state: ImageState = nextRetry <= IMAGE_QUICK_RETRIES ? 'loading' : 'placeholder'
  imageStates.value[key] = { state, retries: nextRetry }

  const delay = IMAGE_RETRY_DELAYS[nextRetry - 1] ?? IMAGE_RETRY_INTERVAL_MS
  scheduleRetry(key, origPreviewUrl(item, session), `img[data-orig-id="${item.id}"]`, delay)
}

function retryOrig(item: EventManifestItem, session: EventManifestSession) {
  const key = 'orig:' + item.id
  clearRetryTimer(key)
  imageStates.value[key] = { state: 'loading', retries: 0 }
  const el = document.querySelector<HTMLImageElement>(`img[data-orig-id="${item.id}"]`)
  if (el) el.src = withCacheBust(origPreviewUrl(item, session))
}

function restartLoading() {
  retryCount.value = 0
  loadingPhase.value = 'skeleton'
  manifestLoaded.value = false
  manifest.value = null
  imageStates.value = {}
  origFallback.value = {}
  expanded.value = {}
  clearAllRetryTimers()
  if (!refreshTimer) {
    void fetchEvent()
    refreshTimer = setInterval(() => void fetchEvent(), POLL_INTERVAL_MS)
  }
}

function stopPolling() {
  if (refreshTimer) { clearInterval(refreshTimer); refreshTimer = null }
}

onMounted(() => {
  window.addEventListener('keydown', onLightboxKeydown)
  void loadBrand()
  if (eventId.value) {
    void fetchEvent()
    refreshTimer = setInterval(() => void fetchEvent(), POLL_INTERVAL_MS)
  }
})

onBeforeUnmount(() => {
  stopPolling()
  clearAllRetryTimers()
  window.removeEventListener('keydown', onLightboxKeydown)
  for (const url of objectUrls) URL.revokeObjectURL(url)
})
</script>

<style scoped>
.event-page {
  background: #F0F4F8;
  color: #2D2D2D;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  -webkit-font-smoothing: antialiased;
}

.state-view {
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  min-height: 100vh; gap: 12px; padding: 24px; text-align: center;
}
.state-icon { font-size: 64px; opacity: 0.6; }
.state-text { font-size: 1rem; font-weight: 500; opacity: 0.7; }
.state-sub { font-size: 0.8rem; opacity: 0.45; color: #6B8299; }

.shimmer {
  background: linear-gradient(90deg, #e2e8f0 25%, #f0f4f8 50%, #e2e8f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}
@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.gallery-view { max-width: 640px; margin: 0 auto; padding: 24px 16px 40px; }

.gallery-header {
  display: flex; align-items: center; justify-content: center; gap: 12px;
  background: rgba(255,255,255,0.7); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
  border-radius: 16px; border: 1px solid rgba(0,0,0,0.05);
  padding: 16px 20px; margin-bottom: 16px;
  box-shadow: 0 2px 16px rgba(169,204,227,0.15);
}
.header-logo { border-radius: 12px; object-fit: contain; flex-shrink: 0; }
.header-brand { text-align: left; }
.header-partner { font-size: 1.2rem; font-weight: 700; line-height: 1.2; }
.header-name { font-size: 0.75rem; font-weight: 400; color: #6B8299; line-height: 1.3; }

.event-title { text-align: center; margin-bottom: 20px; }
.event-name { font-size: 1.3rem; font-weight: 700; }
.event-meta { font-size: 0.8rem; color: #6B8299; margin-top: 4px; }
.event-description { font-size: 0.92rem; color: #4B5563; margin-top: 8px; white-space: pre-line; }

/* ── Buttons ── */
.btn-download {
  display: inline-flex; align-items: center; justify-content: center; gap: 8px;
  padding: 14px 26px; border: none; border-radius: 26px;
  background: linear-gradient(135deg, #A9CCE3, #FED7C3);
  color: #2D2D2D; font-size: 1rem; font-weight: 700;
  cursor: pointer; transition: all .2s; text-decoration: none;
  box-shadow: 0 2px 16px rgba(169,204,227,0.35);
}
.btn-download svg { flex-shrink: 0; }
.btn-download:active { opacity: 0.85; transform: scale(0.97); }
.btn-download:disabled { opacity: 0.7; cursor: wait; }
.btn-download-wide { width: 100%; }
.btn-download-small { padding: 10px 18px; font-size: 0.9rem; width: 100%; margin-top: 8px; }

.btn-secondary {
  padding: 14px 22px; border: 1px solid rgba(169,204,227,0.5); border-radius: 26px;
  background: rgba(255,255,255,0.7); color: #2D2D2D; font-size: 0.95rem; font-weight: 600;
  cursor: pointer; transition: all .2s;
}
.btn-secondary:active { background: rgba(169,204,227,0.25); }

/* ── Bulk zip ── */
.bulk-section { margin-top: 14px; }
.zip-parts-label { font-size: 0.8rem; color: #6B8299; margin-bottom: 8px; }
.zip-parts { display: flex; flex-direction: column; gap: 8px; }
.zip-part { display: flex; flex-direction: column; align-items: stretch; }
.zip-hint { color: #6B8299; font-size: 0.75rem; margin-top: 6px; text-align: center; }
.zip-error { color: #B23A3A; font-size: 0.75rem; margin-top: 4px; }
.zip-note { color: #6B8299; font-size: 0.75rem; margin-top: 8px; text-align: center; }

/* ── Session card ── */
.session-card {
  background: #fff; border-radius: 16px; padding: 12px; margin-bottom: 18px;
  box-shadow: 0 2px 14px rgba(169,204,227,0.16);
}
.collage-wrap { position: relative; min-height: 180px; border-radius: 12px; overflow: hidden; background: #e8ecf1; }
.collage-media { width: 100%; height: auto; display: block; background: #e8ecf1; opacity: 0; transition: opacity .2s; }
.collage-media.is-loaded { opacity: 1; }
.collage-placeholder {
  position: absolute; inset: 0; min-height: 0; border: none; border-radius: 12px;
  background: #e8ecf1;
}
.collage-placeholder.shimmer { background: linear-gradient(90deg, #e2e8f0 25%, #f0f4f8 50%, #e2e8f0 75%); background-size: 200% 100%; }
.img-placeholder {
  width: 100%; min-height: 180px; display: flex; flex-direction: column; gap: 4px;
  align-items: center; justify-content: center; color: #6B8299; font-size: 0.75rem; text-align: center; padding: 8px; box-sizing: border-box;
}
.session-meta { display: flex; align-items: baseline; gap: 8px; margin: 10px 4px 8px; }
.session-label { font-size: 0.85rem; font-weight: 700; letter-spacing: 0.3px; color: #2D2D2D; text-transform: uppercase; }
.session-time { font-size: 0.78rem; color: #6B8299; }
.session-actions { display: flex; gap: 10px; }
.session-actions .btn-download { flex: 1; }
.session-actions .btn-secondary { flex: 1; }
.event-video-list { display: flex; flex-direction: column; gap: 10px; margin: 8px 0 12px; }
.event-video-card { position: relative; display: flex; flex-direction: column; gap: 8px; }
.event-video { width: 100%; display: block; border-radius: 12px; background: #000; }

/* ── Details grid ── */
.session-details {
  margin-top: 12px; padding-top: 12px; border-top: 1px dashed rgba(169,204,227,0.5);
}
.session-details-label {
  font-size: 0.8rem; font-weight: 600; letter-spacing: 0.3px;
  color: #6B8299; text-transform: uppercase; margin-bottom: 8px;
}
.session-details-label:not(:first-child) { margin-top: 14px; }
.details-grid {
  display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 10px;
}
.detail-card { display: flex; flex-direction: column; }
.detail-media-wrap { position: relative; min-height: 120px; }
.detail-media { width: 100%; height: auto; border-radius: 10px; display: block; background: #e8ecf1; opacity: 0; transition: opacity .2s; }
.detail-media.is-loaded { opacity: 1; }
.detail-placeholder {
  position: absolute; inset: 0; min-height: 0; border: none; border-radius: 10px;
  background: #e8ecf1;
}
.detail-placeholder.shimmer { background: linear-gradient(90deg, #e2e8f0 25%, #f0f4f8 50%, #e2e8f0 75%); background-size: 200% 100%; }
.detail-media--visible { opacity: 1; }

/* ── Originals preview / lightbox ── */
.orig-clickable, .viewable { cursor: zoom-in; }
.expand-btn {
  position: absolute; top: 12px; right: 12px; z-index: 3;
  width: 36px; height: 36px; border-radius: 50%; border: none;
  background: rgba(0,0,0,0.45); color: #fff; cursor: pointer;
  display: flex; align-items: center; justify-content: center;
}
.expand-btn:active { opacity: 0.8; }
.orig-view-btn {
  margin-top: 6px; padding: 6px 10px; border: 1px solid rgba(169,204,227,0.5);
  border-radius: 16px; background: rgba(255,255,255,0.8); color: #2D2D2D;
  font-size: 0.75rem; font-weight: 600; cursor: pointer;
}
.orig-lightbox {
  position: relative;
  width: 100vw; height: 100vh; background: rgba(0,0,0,0.92);
  display: flex; align-items: center; justify-content: center; padding: 16px 16px 84px; box-sizing: border-box;
  touch-action: pan-y;
}
.orig-lightbox-media { max-width: 100%; max-height: 100%; object-fit: contain; border-radius: 8px; }
.orig-lightbox-close {
  position: absolute; top: 12px; right: 16px; z-index: 2;
  width: 40px; height: 40px; border-radius: 50%; border: none;
  background: rgba(255,255,255,0.15); color: #fff; font-size: 26px; line-height: 1;
  cursor: pointer;
}
.orig-lightbox-nav {
  position: absolute; top: 50%; transform: translateY(-50%); z-index: 2;
  width: 44px; height: 44px; border-radius: 50%; border: none;
  background: rgba(255,255,255,0.15); color: #fff; font-size: 30px; line-height: 1;
  display: flex; align-items: center; justify-content: center; cursor: pointer;
}
.orig-lightbox-nav--prev { left: 12px; }
.orig-lightbox-nav--next { right: 12px; }
.orig-lightbox-download {
  position: absolute; bottom: 22px; left: 50%; transform: translateX(-50%);
  display: inline-flex; align-items: center; gap: 6px;
  padding: 11px 26px; border-radius: 24px; text-decoration: none;
  background: linear-gradient(135deg, #A9CCE3, #FED7C3); color: #2D2D2D;
  font-size: 0.95rem; font-weight: 700; box-shadow: 0 2px 16px rgba(169,204,227,0.35);
}
.orig-lightbox-download:active { opacity: 0.85; transform: translateX(-50%) scale(0.97); }

.sync-status {
  display: flex; align-items: center; gap: 8px; justify-content: center;
  padding: 10px 12px; margin-top: 12px; background: rgba(255,255,255,0.6);
  border-radius: 10px; font-size: 0.78rem; color: #6B8299;
}

.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 10px; }
.grid-card { position: relative; background: #fff; border-radius: 12px; padding: 6px; box-shadow: 0 2px 12px rgba(169,204,227,0.12); }

.gallery-footer {
  padding: 24px 0 32px; margin-top: 16px; text-align: center;
  border-top: 1px solid rgba(169,204,227,0.2);
}
.footer-social { display: flex; gap: 20px; justify-content: center; margin-bottom: 10px; }
.footer-link { color: #6B8299; text-decoration: none; font-size: 0.85rem; font-weight: 500; }
.footer-link:active { color: #2D2D2D; }
.footer-text { font-size: 0.7rem; opacity: 0.3; color: #6B8299; }

.version-badge {
  position: fixed; bottom: 4px; right: 6px; font-size: 10px;
  color: rgba(0,0,0,0.12); z-index: 9999; pointer-events: none;
}
</style>
