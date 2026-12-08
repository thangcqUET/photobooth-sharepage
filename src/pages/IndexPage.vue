<template>
  <q-page class="session-page">

    <!-- Fatal error: manifest unreachable after max retries -->
    <div v-if="loadingPhase === 'error_fatal'" class="state-view">
      <div class="state-icon">&#x1F4E1;</div>
      <div class="state-text">{{ fatalErrorText }}</div>
      <div class="state-sub">{{ fatalErrorSub }}</div>
      <q-btn rounded unelevated color="grey-8" text-color="white" :label="$t('BTN_RETRY')" @click="restartLoading" />
    </div>

    <!-- Skeleton / Progressive gallery (always rendered unless fatal error) -->
    <div v-show="loadingPhase !== 'error_fatal'" class="gallery-view">

      <!-- Header -->
      <header class="gallery-header">
        <template v-if="brandLoaded">
          <img v-if="brand.logo.image_url" :src="brand.logo.image_url" :style="{width:brand.logo.width+'px',height:brand.logo.height+'px'}" class="header-logo" />
          <div class="header-brand">
            <div v-if="brand.partner_name" class="header-partner">{{ brand.partner_name }}</div>
            <div class="header-name">{{ brand.brand_name }}</div>
          </div>
        </template>
        <template v-else>
          <div class="header-logo-placeholder shimmer" style="width:48px;height:48px;border-radius:12px;flex-shrink:0;" />
          <div class="header-brand">
            <div class="header-partner">
              <span class="shimmer" style="display:inline-block;width:120px;height:20px;border-radius:4px;" />
            </div>
            <div class="header-name">
              <span class="shimmer" style="display:inline-block;width:80px;height:14px;border-radius:4px;" />
            </div>
          </div>
        </template>
      </header>

      <!-- Bulk ZIP download of the whole session (collage/edited/video/originals) -->
      <div v-if="manifestLoaded && sessionZipItems.length > 0" class="bulk-section">
        <template v-if="zipParts.length <= 1">
          <a v-if="zipState[0]?.url" class="btn-primary btn-bulk" :href="zipState[0].url" :download="zipState[0].filename">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
            {{ $t('BTN_DOWNLOAD_ALL') }} · {{ humanSize(zipTotalSize) }}
          </a>
          <button v-else class="btn-primary btn-bulk" type="button" :disabled="zipState[0]?.state === 'building'" @click="prepareZip(0)">
            <q-spinner-dots v-if="zipState[0]?.state === 'building'" color="grey-5" size="18px" />
            <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
            {{ zipState[0]?.state === 'building'
              ? $t('MSG_ZIP_PREPARING', { done: zipState[0]?.progress ?? 0, total: sessionZipItems.length })
              : `${$t('BTN_DOWNLOAD_ALL')} · ${humanSize(zipTotalSize)}` }}
          </button>
          <div v-if="zipState[0]?.state === 'building'" class="zip-hint">{{ $t('MSG_ZIP_HINT') }}</div>
          <div v-if="zipError[0]" class="zip-error">{{ zipError[0] }}</div>
        </template>

        <template v-else>
          <div class="zip-parts-label">{{ $t('MSG_ZIP_PARTS_LABEL', { count: zipParts.length }) }}</div>
          <div class="zip-parts">
            <div v-for="(part, idx) in zipParts" :key="idx" class="zip-part">
              <a v-if="zipState[idx]?.url" class="btn-primary btn-bulk" :href="zipState[idx].url" :download="zipState[idx].filename">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
                {{ $t('BTN_DOWNLOAD_PART', { index: idx + 1 }) }} · {{ humanSize(partSize(part)) }}
              </a>
              <button v-else class="btn-primary btn-bulk" type="button" :disabled="zipState[idx]?.state === 'building'" @click="prepareZip(idx)">
                <q-spinner-dots v-if="zipState[idx]?.state === 'building'" color="grey-5" size="18px" />
                <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
                {{ zipState[idx]?.state === 'building'
                  ? $t('MSG_ZIP_PREPARING', { done: zipState[idx]?.progress ?? 0, total: part.length })
                  : `${$t('BTN_DOWNLOAD_PART', { index: idx + 1 })} · ${humanSize(partSize(part))}` }}
              </button>
              <div v-if="zipError[idx]" class="zip-error">{{ zipError[idx] }}</div>
            </div>
          </div>
        </template>
        <div class="zip-note">{{ $t('MSG_ZIP_UNZIP_NOTE') }}</div>
      </div>

      <!-- Collage / animation blocks (only when present in the manifest) -->
      <div v-if="!originalsOnly && (!manifestLoaded || collageItems.length > 0)" class="hero-section">
        <div v-if="!manifestLoaded" class="hero-block">
          <div class="hero-skeleton shimmer" style="width:100%; aspect-ratio:1/1; border-radius:12px; border:4px solid #fff; box-sizing:border-box;" />
        </div>

        <div v-for="item in collageItems" :key="item.id" class="hero-block">
          <video
            v-if="item.media_type === 'video' || item.media_type === 'animation'"
            :src="mediaUrl(item)"
            controls
            playsinline
            preload="metadata"
            class="hero-video"
          />
          <template v-else>
            <img
              v-show="getImageState(item) === 'loaded'"
              :src="mediaUrl(item)"
              :data-img-id="item.id"
              class="hero-image viewable"
              @click="openPreview(item, collageItems)"
              @load="onImgLoaded(item)"
              @error="onImgError(item)"
            />
            <div v-if="getImageState(item) === 'loading'" class="img-placeholder shimmer">
              <q-spinner-dots color="grey-5" size="32px" />
            </div>
            <div v-else-if="getImageState(item) === 'placeholder'" class="img-placeholder">
              <span>{{ $t('MSG_IMAGE_SYNCING') }}</span>
              <q-btn size="sm" flat dense :label="$t('BTN_RETRY')" @click="retryImage(item)" />
            </div>
          </template>
          <button
            v-if="item.media_type === 'video' || item.media_type === 'animation'"
            class="expand-btn"
            type="button"
            :aria-label="$t('BTN_VIEW_LARGE')"
            @click="openPreview(item, collageItems)"
          >
            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M7 14H5v5h5v-2H7v-3zm-2-4h2V7h3V5H5v5zm12 7h-3v2h5v-5h-2v3zM14 5v2h3v3h2V5h-5z"/></svg>
          </button>
          <div class="hero-actions">
            <a class="btn-primary" :href="mediaUrl(item)" :download="downloadName(item)" @click="onDownloadClick($event, item)">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg> {{ $t('BTN_DOWNLOAD') }}
            </a>
          </div>
        </div>
      </div>

      <!-- Banner -->
      <div v-if="brandLoaded && brand.banner.enabled" class="banner-section">
        <img v-if="brand.banner.image_url" :src="brand.banner.image_url" class="banner-image" />
        <div class="banner-content">
          <div class="banner-text">{{ brand.banner.text }}</div>
          <a v-if="brand.banner.link" :href="fixUrl(brand.banner.link)" target="_blank" rel="noopener" class="btn-banner" @click="trackEvent('banner_click', { link_url: brand.banner.link })">{{ brand.banner.cta_text }}</a>
        </div>
      </div>

      <!-- Videos (always visible, independent of edited/original logic) -->
      <div v-if="videoItems.length > 0" class="video-section">
        <div class="section-label">{{ $t('LABEL_VIDEO') }}</div>
        <div class="video-list">
          <div v-for="item in videoItems" :key="'video-' + item.id" class="video-card">
            <video
              :src="mediaUrl(item)"
              :poster="thumbUrl(item) || undefined"
              controls
              playsinline
              preload="metadata"
              class="video-player"
            />
            <button class="expand-btn" type="button" :aria-label="$t('BTN_VIEW_LARGE')" @click="openPreview(item, videoItems)">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M7 14H5v5h5v-2H7v-3zm-2-4h2V7h3V5H5v5zm12 7h-3v2h5v-5h-2v3zM14 5v2h3v3h2V5h-5z"/></svg>
            </button>
            <a class="strip-download-btn" :href="mediaUrl(item)" :download="downloadName(item)" @click="onDownloadClick($event, item)">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
              {{ $t('BTN_DOWNLOAD') }}
            </a>
          </div>
        </div>
      </div>

      <!-- Edited individual photos -->
      <div v-if="!originalsOnly && (!manifestLoaded || stripItems.length > 0)" class="strip-section">
        <div class="section-label">{{ $t('LABEL_EDITED_PHOTOS') }}</div>

        <!-- Skeleton placeholder strips -->
        <div v-if="!manifestLoaded" class="photo-grid">
          <div v-for="n in 4" :key="'skel-'+n" class="photo-card">
            <div class="shimmer" style="width:100%;aspect-ratio:1;border-radius:8px;" />
          </div>
        </div>

        <!-- Real photos -->
        <div v-else-if="stripItems.length > 0" class="photo-grid">
          <div v-for="item in stripItems" :key="item.id" class="photo-card">
            <!-- Video thumbnail -->
            <div v-if="item.media_type === 'video'" class="strip-video-thumb viewable" @click="openPreview(item, stripItems)">
              <img v-if="item.thumbnail" :src="'./' + item.thumbnail" class="strip-image" loading="lazy" @error="(e: Event) => { (e.target as HTMLElement).style.display='none' }" />
              <div class="strip-video-icon">
                <svg width="28" height="28" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
              </div>
            </div>
            <!-- Image with states -->
            <template v-else>
              <img
                :src="mediaUrl(item)"
                :data-img-id="item.id"
                class="strip-image viewable"
                :class="{ 'is-loaded': getImageState(item) === 'loaded' }"
                loading="lazy"
                @click="openPreview(item, stripItems)"
                @load="onImgLoaded(item)"
                @error="onImgError(item)"
              />
              <div v-if="getImageState(item) === 'loading'" class="img-placeholder shimmer strip-placeholder" />
              <div v-else-if="getImageState(item) === 'placeholder'" class="img-placeholder strip-placeholder strip-placeholder--text">
                <span>{{ $t('MSG_IMAGE_SYNCING_SHORT') }}</span>
                <q-btn size="xs" flat dense :label="$t('BTN_RETRY')" @click="retryImage(item)" style="margin-top:4px;" />
              </div>
            </template>
            <a class="strip-download-btn" :href="mediaUrl(item)" :download="downloadName(item)" @click="onDownloadClick($event, item)">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
              {{ $t('BTN_DOWNLOAD') }}
            </a>
          </div>
        </div>

        <!-- Manifest loaded but no strip items -->
        <div v-else class="state-sub" style="padding:12px 4px;">{{ $t('MSG_NO_ADDITIONAL_PHOTOS') }}</div>

        <!-- Syncing indicator: still waiting for images -->
        <div v-if="manifestLoaded && pendingImageCount > 0" class="sync-status">
          <q-spinner-dots color="grey-5" size="16px" />
          <span>{{ $t('MSG_IMAGES_STILL_SYNCING', { count: pendingImageCount }) }}</span>
        </div>
      </div>

      <!-- Original photos (grid previews processed/thumbnail, tap opens the raw original) -->
      <div v-if="manifestLoaded && originalItems.length > 0" class="originals-section">
        <div class="section-label">{{ $t('LABEL_ORIGINAL_PHOTOS') }}</div>
        <div class="photo-grid">
          <div v-for="item in originalItems" :key="'orig-' + item.id" class="photo-card">
            <template v-if="item.media_type === 'video' || item.media_type === 'animation'">
              <video
                :src="origPreviewUrl(item)"
                :poster="thumbUrl(item) || undefined"
                controls
                playsinline
                preload="metadata"
                class="strip-image orig-video"
              />
              <button class="orig-view-btn" type="button" @click="openOriginal(item, originalItems)">{{ $t('BTN_VIEW_ORIGINAL') }}</button>
            </template>
            <template v-else>
              <img
                :src="origPreviewUrl(item)"
                :data-orig-id="item.id"
                class="strip-image orig-clickable"
                :class="{ 'is-loaded': getOrigState(item) === 'loaded' }"
                loading="lazy"
                @click="openOriginal(item, originalItems)"
                @load="onOrigLoaded(item)"
                @error="onOrigError(item)"
              />
              <div v-if="getOrigState(item) === 'loading'" class="img-placeholder shimmer strip-placeholder" />
              <div v-else-if="getOrigState(item) === 'placeholder'" class="img-placeholder strip-placeholder strip-placeholder--text">
                <span>{{ $t('MSG_IMAGE_SYNCING_SHORT') }}</span>
                <q-btn size="xs" flat dense :label="$t('BTN_RETRY')" @click="retryOrig(item)" style="margin-top:4px;" />
              </div>
            </template>
            <a class="strip-download-btn" :href="originalUrl(item)" :download="originalDownloadName(item)" @click="onOrigDownloadClick($event, item)">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
              {{ $t('BTN_DOWNLOAD') }}
            </a>
          </div>
        </div>
        <div v-if="pendingOrigCount > 0" class="sync-status">
          <q-spinner-dots color="grey-5" size="16px" />
          <span>{{ $t('MSG_IMAGES_STILL_SYNCING', { count: pendingOrigCount }) }}</span>
        </div>
      </div>

      <!-- Share section -->
      <div v-if="brandLoaded && brand.share.enabled" class="share-section">
        <div class="section-label">{{ brand.messages.share_cta || $t('BTN_SHARE') }}</div>
        <div class="share-actions">
          <button class="btn-primary btn-share" @click="shareNative">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M18 16.08c-.76 0-1.44.3-1.96.77L8.91 12.7c.05-.23.09-.46.09-.7s-.04-.47-.09-.7l7.05-4.11c.54.5 1.25.81 2.04.81 1.66 0 3-1.34 3-3s-1.34-3-3-3-3 1.34-3 3c0 .24.04.47.09.7L8.04 9.81C7.5 9.31 6.79 9 6 9c-1.66 0-3 1.34-3 3s1.34 3 3 3c.79 0 1.5-.31 2.04-.81l7.12 4.16c-.05.21-.08.43-.08.65 0 1.61 1.31 2.92 2.92 2.92s2.92-1.31 2.92-2.92-1.31-2.92-2.92-2.92z"/></svg> {{ brand.share.title || $t('MSG_SHARE_TITLE') }}
          </button>
        </div>
        <div class="share-row">
          <button v-if="brand.share.show_facebook" class="btn-social" @click="shareFacebook">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
            Facebook
          </button>
          <button v-if="brand.share.show_messenger" class="btn-social" @click="shareMessenger">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2z"/></svg> Messenger
          </button>
          <button class="btn-social" @click="shareCopyLink">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17 7h-4v2h4c1.65 0 3 1.35 3 3s-1.35 3-3 3h-4v2h4c2.76 0 5-2.24 5-5s-2.24-5-5-5zm-6 8H7c-1.65 0-3-1.35-3-3s1.35-3 3-3h4V7H7c-2.76 0-5 2.24-5 5s2.24 5 5 5h4v-2zm-3-4h8v2H8v-2z"/></svg> {{ copiedText || $t('MSG_COPY_LINK') }}
          </button>
        </div>
      </div>

      <!-- Footer -->
      <footer class="gallery-footer">
        <div v-if="brandLoaded" class="footer-social">
          <a v-if="brand.social.facebook" :href="fixUrl(brand.social.facebook)" target="_blank" rel="noopener" class="footer-link" @click="trackEvent('social_click', { platform: 'facebook' })"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg></a>
          <a v-if="brand.social.instagram" :href="fixUrl(brand.social.instagram)" target="_blank" rel="noopener" class="footer-link" @click="trackEvent('social_click', { platform: 'instagram' })"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 23.986 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zM12 16a4 4 0 110-8 4 4 0 010 8zm6.406-11.845a1.44 1.44 0 100 2.881 1.44 1.44 0 000-2.881z"/></svg></a>
          <a v-if="brand.social.tiktok" :href="fixUrl(brand.social.tiktok)" target="_blank" rel="noopener" class="footer-link" @click="trackEvent('social_click', { platform: 'tiktok' })"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12.525.02c1.31-.02 2.61-.01 3.91-.02.08 1.53.63 3.09 1.75 4.17 1.12 1.11 2.7 1.62 4.24 1.79v4.03c-1.44-.05-2.89-.35-4.2-.97-.57-.26-1.1-.59-1.62-.93-.01 2.92.01 5.84-.02 8.75-.08 1.4-.54 2.79-1.35 3.94-1.31 1.92-3.58 3.17-5.91 3.21-1.43.08-2.86-.31-4.08-1.03-2.02-1.19-3.44-3.37-3.65-5.71-.02-.5-.03-1-.01-1.49.18-1.9 1.12-3.72 2.58-4.96 1.66-1.44 3.98-2.13 6.15-1.72.02 1.48-.04 2.96-.04 4.44-.99-.32-2.15-.23-3.02.37-.63.41-1.11 1.04-1.36 1.75-.21.51-.15 1.07-.14 1.61.24 1.64 1.82 3.02 3.5 2.87 1.12-.01 2.19-.66 2.77-1.61.19-.33.4-.67.41-1.06.1-1.79.06-3.57.07-5.36.01-4.03-.01-8.05.02-12.07z"/></svg></a>
          <a v-if="brand.social.website" :href="fixUrl(brand.social.website)" target="_blank" rel="noopener" class="footer-link" @click="trackEvent('social_click', { platform: 'website' })"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z"/></svg></a>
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
          :aria-label="$t('BTN_PREV')"
          @click.stop="lightboxPrev"
        >&#8249;</button>
        <button
          v-if="lightboxList.length > 1"
          class="orig-lightbox-nav orig-lightbox-nav--next"
          type="button"
          :aria-label="$t('BTN_NEXT')"
          @click.stop="lightboxNext"
        >&#8250;</button>
        <template v-if="lightboxCurrent">
          <video
            v-if="lightboxCurrent.media_type === 'video' || lightboxCurrent.media_type === 'animation'"
            :key="'v-' + lightboxUrl(lightboxCurrent)"
            :src="lightboxUrl(lightboxCurrent)"
            controls
            autoplay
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
            {{ $t('BTN_DOWNLOAD') }}
          </a>
        </template>
      </div>
    </q-dialog>

    <!-- Version badge -->
    <div class="version-badge">{{ BUILD_TIME }}</div>
  </q-page>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { buildZip, ensureSizes, humanSize, partSize, splitIntoParts, triggerDownload, uniqueEntryName, type ZipItem } from 'src/util/downloadZip'

declare global { interface Window { dataLayer?: Record<string, unknown>[] } }

const BUILD_TIME = __BUILD_TIME__
const route = useRoute()
const { t } = useI18n()
const GTM_ID = (import.meta.env.VITE_GTM_ID as string) || ''

function trackEvent(event: string, data: Record<string, unknown> = {}) {
  if (GTM_ID && window.dataLayer) {
    window.dataLayer.push({ event, ...data })
  }
}

function initGTM() {
  if (!GTM_ID) return
  const s = document.createElement('script')
  s.innerHTML = `(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src='https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);})(window,document,'script','dataLayer','${GTM_ID}')`
  document.head.appendChild(s)
  const n = document.createElement('noscript')
  n.innerHTML = `<iframe src="https://www.googletagmanager.com/ns.html?id=${GTM_ID}" height="0" width="0" style="display:none;visibility:hidden"></iframe>`
  document.body.appendChild(n)
}

const sessionId = computed(() => (route.query.session as string) || null)

function fixUrl(url: string): string {
  if (!url) return url
  if (/^https?:\/\//i.test(url)) return url
  return `https://${url}`
}

interface SessionManifestItem {
  id: string
  media_type: string
  path: string
  size?: number
  thumbnail?: string
  urls?: string[]
  unprocessed_path?: string
  original_path?: string
  original_size?: number
  original_urls?: string[]
  session_mode?: string
  edited?: boolean
  filter?: { image_filter?: string; filter_intensity?: number }
}

interface BrandData {
  brand_name: string
  partner_name: string
  logo: { image_url: string; width: number; height: number }
  banner: { enabled: boolean; image_url: string; text: string; cta_text: string; link: string }
  share: { enabled: boolean; title: string; text: string; show_facebook: boolean; show_messenger: boolean }
  social: { facebook: string; instagram: string; tiktok: string; website: string }
  footer_text: string
  messages: Record<string, string>
}

const DEFAULT_BRAND: BrandData = {
  brand_name: 'Mộc Photobooth',
  partner_name: '',
  logo: { image_url: '', width: 48, height: 48 },
  banner: { enabled: false, image_url: '', text: '', cta_text: 'Xem ngay', link: '' },
  share: { enabled: false, title: 'Xem ảnh chụp của tôi tại Mộc Photobooth!', text: 'Ghé Mộc Photobooth để có những bức ảnh đẹp nhé!', show_facebook: true, show_messenger: false },
  social: { facebook: 'https://www.facebook.com/profile.php?id=61558483040026', instagram: 'https://www.instagram.com/moc_photobooth/', tiktok: 'https://www.tiktok.com/@mocptb_sukien', website: 'https://moc-photobooth.mocphotobooth.workers.dev/' },
  footer_text: 'Powered by Mộc Photobooth',
  messages: {},
}

const brand = ref<BrandData>({ ...DEFAULT_BRAND })
const brandLoaded = ref(false)

const sessionItems = ref<SessionManifestItem[]>([])
const manifestLoaded = ref(false)
const loadingPhase = ref<'skeleton' | 'retrying' | 'gallery' | 'error_fatal'>('skeleton')
const retryCount = ref(0)
const MAX_RETRIES = 20
const copiedText = ref<string | null>(null)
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

const POLL_INTERVAL_MS = 3000

type ZipPartState = { state: 'idle' | 'building' | 'ready'; progress: number; url?: string; filename?: string }
const zipState = ref<Record<number, ZipPartState>>({})
const zipError = ref<Record<number, string>>({})
const objectUrls: string[] = []

const lightboxOpen = ref(false)
const lightboxList = ref<SessionManifestItem[]>([])
const lightboxIndex = ref(0)
const lightboxUseOriginal = ref(false)
const lightboxTouchStartX = ref<number | null>(null)

function getImageState(item: SessionManifestItem): ImageState {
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

const collageItems = computed(() => sessionItems.value.filter(i => i.media_type === 'collage' || i.media_type === 'animation'))
const videoItems = computed(() => sessionItems.value.filter(i => i.media_type === 'video'))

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

const stripItems = computed(() => {
  const candidates = sessionItems.value.filter(
    (i) => i.media_type !== 'collage' && i.media_type !== 'animation' && i.media_type !== 'video',
  )
  return candidates.filter((i) => isItemEdited(i))
})

const pendingImageCount = computed(() => {
  if (!manifestLoaded.value) return 0
  return stripItems.value.filter(item => {
    const s = imageStates.value[item.id]
    return s !== undefined && s.state !== 'loaded'
  }).length
})

const originalItems = computed(() => sessionItems.value.filter(i => !!i.original_path && i.media_type !== 'video' && i.media_type !== 'animation'))

/**
 * Selfbooth manifests only contain still captures. Show/download the camera
 * originals there; collage/animation/video sessions keep the existing gallery.
 */
const originalsOnly = computed(
  () =>
    sessionItems.value.length > 0 &&
    sessionItems.value.every(i => i.session_mode === 'selfbooth' && !!i.original_path),
)

const pendingOrigCount = computed(() => {
  if (!manifestLoaded.value) return 0
  return originalItems.value
    .filter(i => i.media_type !== 'video' && i.media_type !== 'animation')
    .filter(item => {
      const s = imageStates.value['orig:' + item.id]
      return s !== undefined && s.state !== 'loaded'
    }).length
})

/** Whole-session ZIP grouped into collage/edited/video/originals folders. */
const sessionZipItems = computed<ZipItem[]>(() => {
  const used = new Set<string>()
  const out: ZipItem[] = []
  const add = (item: SessionManifestItem, folder: string, path: string | undefined, size: number | undefined, name: string) => {
    if (!path) return
    const entry: ZipItem = {
      id: `${folder}:${item.id}`,
      path,
      media_type: item.media_type,
      entryPath: uniqueEntryName(used, folder, name, item.id),
    }
    if (size !== undefined) entry.size = size
    out.push(entry)
  }

  for (const item of collageItems.value) add(item, 'collage', item.path, item.size, downloadName(item))
  for (const item of stripItems.value) add(item, 'edited', item.path, item.size, downloadName(item))
  for (const item of videoItems.value) add(item, 'video', item.path, item.size, downloadName(item))
  for (const item of originalItems.value) {
    add(item, 'originals', item.original_path, item.original_size, originalDownloadName(item))
  }
  return out
})

const zipParts = computed(() => splitIntoParts(sessionZipItems.value))
const zipTotalSize = computed(() => sessionZipItems.value.reduce((sum, item) => sum + (item.size ?? 0), 0))

async function loadBrand() {
  try {
    const resp = await fetch(`brand/brand.json?v=${Date.now()}`)
    if (resp.ok) {
      const data = await resp.json()
      if (data.logo?.image_url) data.logo.image_url = `brand/${data.logo.image_url.split('/').pop()}`
      if (data.banner?.image_url) data.banner.image_url = `brand/${data.banner.image_url.split('/').pop()}`
      brand.value = { ...DEFAULT_BRAND, ...data, messages: { ...DEFAULT_BRAND.messages, ...(data.messages || {}) } }
    }
  } catch { /* brand.json not available, use defaults */ }
  brandLoaded.value = true
}

async function fetchSession() {
  if (!sessionId.value) return
  try {
    const resp = await fetch(`sessions/session_${sessionId.value}.json?v=${Date.now()}`, { cache: 'no-store' })

    if (resp.ok) {
      const data = await resp.json()
      if (Array.isArray(data) && data.length > 0) {
        sessionItems.value = data
        manifestLoaded.value = true
        loadingPhase.value = 'gallery'
        if (refreshTimer) { clearInterval(refreshTimer); refreshTimer = null }
        void ensureSizes(sessionZipItems.value)
        trackEvent('page_view', { session_id: sessionId.value, item_count: sessionItems.value.length, brand_name: brand.value.brand_name })
        return
      }

      if (Array.isArray(data) && data.length === 0) {
        loadingPhase.value = 'retrying'
        retryCount.value++
        return
      }
    }

    if (resp.status === 404 || resp.status === 403) {
      if (retryCount.value < MAX_RETRIES) {
        loadingPhase.value = 'retrying'
        retryCount.value++
        fatalErrorText.value = 'Ảnh đang được đồng bộ lên máy chủ...'
        fatalErrorSub.value = `Vui lòng đợi (đã thử ${retryCount.value}/${MAX_RETRIES} lần)`
      } else {
        loadingPhase.value = 'error_fatal'
        fatalErrorText.value = 'Không thể tải ảnh'
        fatalErrorSub.value = 'Ảnh vẫn đang được xử lý, vui lòng thử lại sau vài phút.'
        trackEvent('session_error', { error: `HTTP ${resp.status}`, session_id: sessionId.value })
        stopPolling()
      }
      return
    }

    throw new Error(`HTTP ${resp.status}`)
  } catch (err) {
    if (retryCount.value < MAX_RETRIES) {
      loadingPhase.value = 'retrying'
      retryCount.value++
      fatalErrorText.value = 'Đang kết nối...'
      fatalErrorSub.value = `Vui lòng đợi (đã thử ${retryCount.value}/${MAX_RETRIES} lần)`
    } else {
      loadingPhase.value = 'error_fatal'
      fatalErrorText.value = 'Không thể kết nối'
      fatalErrorSub.value = 'Vui lòng kiểm tra kết nối mạng và thử lại.'
      trackEvent('session_error', { error: String(err), session_id: sessionId.value })
      stopPolling()
    }
  }
}

function mediaUrl(item: SessionManifestItem): string {
  if (item.path) return `./${item.path}`
  return item.urls?.[0] || ''
}

function downloadName(item: SessionManifestItem): string {
  const source = item.path || item.urls?.[0] || ''
  const base = source.split('?')[0] ?? ''
  return base.split('/').pop() || 'photo.jpg'
}

function withCacheBust(url: string): string {
  if (!url) return url
  if (url.includes('X-Amz-Signature=') || url.includes('X-Amz-Credential=')) return url
  return url + (url.includes('?') ? '&' : '?') + 'retry=' + Date.now()
}

function thumbUrl(item: SessionManifestItem): string {
  if (item.thumbnail) return `./${item.thumbnail}`
  const source = item.path || item.urls?.[0] || ''
  const base = source.split('?')[0] ?? ''
  if (!base) return ''
  return `./${base.replace(/\.[^./]+$/, '.thumb.jpg')}`
}

function originalUrl(item: SessionManifestItem): string {
  return `./${item.original_path}`
}

/** Grid preview: selfbooth uses its thumbnail; other modes use unprocessed, else processed when not edited, else the raw original. */
function origPreviewUrl(item: SessionManifestItem): string {
  if (item.session_mode === 'selfbooth') {
    if (item.thumbnail) return `./${item.thumbnail}`
    if (item.original_path) return `./${item.original_path}`
    return mediaUrl(item)
  }
  if (item.unprocessed_path && !origFallback.value[item.id]) return `./${item.unprocessed_path}`
  if (item.original_path) return `./${item.original_path}`
  return mediaUrl(item)
}

function originalDownloadName(item: SessionManifestItem): string {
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

function lightboxUrl(item: SessionManifestItem | null): string {
  if (!item) return ''
  return lightboxUseOriginal.value ? originalUrl(item) : mediaUrl(item)
}

function openViewer(item: SessionManifestItem, useOriginal: boolean, list: SessionManifestItem[] = []) {
  trackEvent(useOriginal ? 'view_original' : 'view_photo', { media_type: item.media_type, item_id: item.id })
  const items = list.length > 0 ? list : [item]
  const index = items.findIndex((entry) => entry.id === item.id)
  lightboxUseOriginal.value = useOriginal
  lightboxList.value = items
  lightboxIndex.value = index >= 0 ? index : 0
  lightboxOpen.value = true
}

function openPreview(item: SessionManifestItem, list: SessionManifestItem[] = []) {
  openViewer(item, false, list)
}

function openOriginal(item: SessionManifestItem, list: SessionManifestItem[] = []) {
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
function onDownloadClick(event: MouseEvent, item: SessionManifestItem) {
  trackEvent('download_photo', { media_type: item.media_type, item_id: item.id })
  if (!isIOS()) return
  event.preventDefault()
  void shareFile(mediaUrl(item), downloadName(item))
}

function onOrigDownloadClick(event: MouseEvent, item: SessionManifestItem) {
  trackEvent('download_photo', { media_type: item.media_type, item_id: item.id, original: true })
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

function onImgLoaded(item: SessionManifestItem) {
  clearRetryTimer(item.id)
  imageStates.value[item.id] = { state: 'loaded', retries: 0 }
}

function onImgError(item: SessionManifestItem) {
  const current = imageStates.value[item.id] ?? { state: 'loading' as ImageState, retries: 0 }
  const nextRetry = current.retries + 1
  const state: ImageState = nextRetry <= IMAGE_QUICK_RETRIES ? 'loading' : 'placeholder'
  imageStates.value[item.id] = { state, retries: nextRetry }

  const delay = IMAGE_RETRY_DELAYS[nextRetry - 1] ?? IMAGE_RETRY_INTERVAL_MS
  scheduleRetry(item.id, mediaUrl(item), `img[data-img-id="${item.id}"]`, delay)
}

function retryImage(item: SessionManifestItem) {
  clearRetryTimer(item.id)
  imageStates.value[item.id] = { state: 'loading', retries: 0 }
  const el = document.querySelector<HTMLImageElement>(`img[data-img-id="${item.id}"]`)
  if (el) {
    el.src = withCacheBust(mediaUrl(item))
  }
}

function getOrigState(item: SessionManifestItem): ImageState {
  return imageStates.value['orig:' + item.id]?.state ?? 'loading'
}

function onOrigLoaded(item: SessionManifestItem) {
  const key = 'orig:' + item.id
  clearRetryTimer(key)
  imageStates.value[key] = { state: 'loaded', retries: 0 }
}

function onOrigError(item: SessionManifestItem) {
  const key = 'orig:' + item.id
  if (item.session_mode !== 'selfbooth' && !origFallback.value[item.id] && item.unprocessed_path && item.original_path) {
    origFallback.value[item.id] = true
    clearRetryTimer(key)
    imageStates.value[key] = { state: 'loading', retries: 0 }
    const el = document.querySelector<HTMLImageElement>(`img[data-orig-id="${item.id}"]`)
    if (el) el.src = withCacheBust(origPreviewUrl(item))
    return
  }

  const current = imageStates.value[key] ?? { state: 'loading' as ImageState, retries: 0 }
  const nextRetry = current.retries + 1
  const state: ImageState = nextRetry <= IMAGE_QUICK_RETRIES ? 'loading' : 'placeholder'
  imageStates.value[key] = { state, retries: nextRetry }

  const delay = IMAGE_RETRY_DELAYS[nextRetry - 1] ?? IMAGE_RETRY_INTERVAL_MS
  scheduleRetry(key, origPreviewUrl(item), `img[data-orig-id="${item.id}"]`, delay)
}

function retryOrig(item: SessionManifestItem) {
  const key = 'orig:' + item.id
  clearRetryTimer(key)
  imageStates.value[key] = { state: 'loading', retries: 0 }
  const el = document.querySelector<HTMLImageElement>(`img[data-orig-id="${item.id}"]`)
  if (el) {
    el.src = withCacheBust(origPreviewUrl(item))
  }
}

async function prepareZip(partIndex: number) {
  const part = zipParts.value[partIndex]
  if (!part) return

  zipState.value[partIndex] = { state: 'building', progress: 0 }
  delete zipError.value[partIndex]

  try {
    await ensureSizes(part)
    const { data, failed } = await buildZip(part, (done) => {
      zipState.value[partIndex] = { state: 'building', progress: done }
    })

    const blob = new Blob([data as BlobPart], { type: 'application/zip' })
    const url = URL.createObjectURL(blob)
    objectUrls.push(url)
    const suffix = zipParts.value.length > 1 ? `_part${partIndex + 1}` : ''
    const filename = `moc-session_${sessionId.value ?? 'session'}${suffix}.zip`
    zipState.value[partIndex] = { state: 'ready', progress: part.length, url, filename }
    triggerDownload(url, filename)
    if (failed > 0) zipError.value[partIndex] = t('MSG_ZIP_SKIPPED', { count: failed })
  } catch (err) {
    console.error('zip build failed', err)
    zipState.value[partIndex] = { state: 'idle', progress: 0 }
    zipError.value[partIndex] = t('MSG_ZIP_ERROR')
  }
}

function restartLoading() {
  retryCount.value = 0
  loadingPhase.value = 'skeleton'
  manifestLoaded.value = false
  sessionItems.value = []
  imageStates.value = {}
  origFallback.value = {}
  zipState.value = {}
  zipError.value = {}
  for (const url of objectUrls) URL.revokeObjectURL(url)
  objectUrls.length = 0
  clearAllRetryTimers()
  if (!refreshTimer) {
    void fetchSession()
    refreshTimer = setInterval(() => {
      if (!manifestLoaded.value) void fetchSession()
    }, POLL_INTERVAL_MS)
  }
}

function stopPolling() {
  if (refreshTimer) { clearInterval(refreshTimer); refreshTimer = null }
}

async function shareNative() {
  trackEvent('share_click', { method: 'native' })
  const pageUrl = window.location.href
  try {
    await navigator.share({ title: brand.value.share.title, text: brand.value.share.text, url: pageUrl })
  } catch {
    void shareCopyLink()
  }
}

function shareFacebook() {
  trackEvent('share_click', { method: 'facebook' })
  window.open(`https://facebook.com/sharer/sharer.php?u=${encodeURIComponent(window.location.href)}`, '_blank')
}

function shareMessenger() {
  trackEvent('share_click', { method: 'messenger' })
  window.open(`fb-messenger://share/?link=${encodeURIComponent(window.location.href)}`, '_blank')
}

async function shareCopyLink() {
  trackEvent('share_click', { method: 'copy_link' })
  try {
    await navigator.clipboard.writeText(window.location.href)
    copiedText.value = 'Đã copy!'
    setTimeout(() => { copiedText.value = null }, 2000)
  } catch { /* clipboard not available */ }
}

onMounted(() => {
  initGTM()
  console.log('[sharepage] build:', BUILD_TIME)
  window.addEventListener('keydown', onLightboxKeydown)
  void loadBrand()
  if (sessionId.value) {
    void fetchSession()
    refreshTimer = setInterval(() => {
      if (!manifestLoaded.value) void fetchSession()
    }, POLL_INTERVAL_MS)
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
.session-page {
  background: #F0F4F8;
  color: #2D2D2D;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  -webkit-font-smoothing: antialiased;
}

.handwritten { font-family: Caveat, cursive; font-weight: 500; unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02BB-02BC, U+02C6, U+02DA, U+02DC, U+0304, U+0308, U+0329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD; }

/* ── States ── */

.state-view {
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  min-height: 100vh; gap: 12px; padding: 24px; text-align: center;
  background: #F0F4F8;
}
.state-icon { font-size: 64px; opacity: 0.6; }
.state-text { font-size: 1rem; font-weight: 500; color: #2D2D2D; opacity: 0.7; }
.state-sub { font-size: 0.8rem; opacity: 0.45; color: #6B8299; }

/* ── Shimmer skeleton animation ── */

.shimmer {
  background: linear-gradient(90deg, #e2e8f0 25%, #f0f4f8 50%, #e2e8f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}
@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

/* ── Gallery ── */

.gallery-view { max-width: 420px; margin: 0 auto; padding: 24px 16px 40px; }

/* ── Header ── */

.gallery-header {
  display: flex; align-items: center; justify-content: center; gap: 12px;
  background: rgba(255,255,255,0.7); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
  border-radius: 16px; border: 1px solid rgba(0,0,0,0.05);
  padding: 16px 20px; margin-bottom: 20px;
  box-shadow: 0 2px 16px rgba(169,204,227,0.15);
}
.header-logo { border-radius: 12px; object-fit: contain; flex-shrink: 0; }
.header-brand { text-align: left; }
.header-partner { font-size: 1.2rem; color: #2D2D2D; font-weight: 700; line-height: 1.2; }
.header-name { font-size: 0.75rem; font-weight: 400; color: #6B8299; line-height: 1.3; }

/* ── Hero ── */

.hero-section { margin-bottom: 20px; }
.hero-block + .hero-block { margin-top: 20px; }
.hero-image {
  width: 100%; display: block; border-radius: 12px;
  box-shadow: 0 4px 32px rgba(169,204,227,0.2);
  border: 4px solid #fff; box-sizing: border-box;
}
.hero-video {
  width: 100%; display: block; border-radius: 12px;
  box-shadow: 0 4px 32px rgba(169,204,227,0.2);
  border: 4px solid #fff; box-sizing: border-box;
}
.hero-actions { display: flex; justify-content: center; margin-top: 14px; }

/* ── Image placeholder ── */

.img-placeholder {
  display: flex; align-items: center; justify-content: center;
  background: #e8ecf1; border-radius: 12px;
  min-height: 80px; color: #6B8299; font-size: 0.85rem;
  gap: 8px; border: 4px solid #fff; box-sizing: border-box;
}

/* ── Buttons ── */

.btn-primary {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 12px 28px; border: none; border-radius: 24px;
  background: linear-gradient(135deg, #A9CCE3, #FED7C3);
  color: #2D2D2D; font-size: 0.95rem; font-weight: 600;
  cursor: pointer; transition: all .2s; text-decoration: none;
  box-shadow: 0 2px 16px rgba(169,204,227,0.35);
}
.btn-primary svg { flex-shrink: 0; }
.btn-primary:active { opacity: 0.85; transform: scale(0.97); }

/* ── Banner ── */

.banner-section {
  margin-bottom: 24px; border-radius: 12px; overflow: hidden; position: relative;
  background: linear-gradient(135deg, #A9CCE3, #FED7C3);
  box-shadow: 0 2px 16px rgba(169,204,227,0.15);
}
.banner-image {
  width: 100%; display: block; opacity: 0.35; position: absolute;
  top: 0; left: 0; height: 100%; object-fit: cover;
}
.banner-content { position: relative; padding: 20px 16px; text-align: center; }
.banner-text { font-size: 0.9rem; font-weight: 500; margin-bottom: 10px; color: #2D2D2D; }
.btn-banner {
  display: inline-block; padding: 8px 24px; border-radius: 20px;
  background: #fff; color: #2D2D2D; font-size: 0.85rem; font-weight: 600;
  text-decoration: none; box-shadow: 0 1px 8px rgba(0,0,0,0.06); transition: all .2s;
}
.btn-banner:active { opacity: 0.8; }

/* ── Strip ── */

.video-section { margin-bottom: 24px; }
.video-list { display: flex; flex-direction: column; gap: 12px; }
.video-card {
  background: #fff; border-radius: 12px; box-shadow: 0 2px 12px rgba(169,204,227,0.12);
  padding: 8px;
}
.video-player {
  width: 100%; display: block; border-radius: 8px; background: #000;
}
.strip-section { margin-bottom: 24px; overflow: hidden; }
.originals-section { margin-bottom: 24px; overflow: hidden; }
.section-label {
  font-size: 0.8rem; font-weight: 600; letter-spacing: 0.5px;
  margin-bottom: 10px; padding-left: 4px; color: #6B8299;
  text-transform: uppercase;
}
.photo-grid {
  display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 10px;
}
.photo-card {
  position: relative;
  background: #fff; border-radius: 12px; box-shadow: 0 2px 12px rgba(169,204,227,0.12);
  padding: 7px; display: flex; flex-direction: column;
}
.strip-image { width: 100%; height: auto; aspect-ratio: 1; object-fit: cover; border-radius: 8px; display: block; opacity: 0; transition: opacity .2s; }
.strip-image.is-loaded { opacity: 1; }
.strip-placeholder {
  position: absolute; top: 7px; left: 7px; right: 7px;
  aspect-ratio: 1; min-height: 0; border: none; border-radius: 8px; padding: 0;
}
.strip-placeholder--text {
  flex-direction: column; font-size: 0.7rem; text-align: center;
  padding: 8px; box-sizing: border-box;
}
.strip-video-thumb {
  width: 100%; aspect-ratio: 1; border-radius: 8px; position: relative;
  display: flex; align-items: center; justify-content: center;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  overflow: hidden;
}
.strip-video-thumb .strip-image {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%;
  object-fit: cover; border-radius: 8px;
}
.strip-video-icon {
  width: 44px; height: 44px; border-radius: 50%;
  background: rgba(0,0,0,0.5);
  display: flex; align-items: center; justify-content: center;
  color: rgba(255,255,255,0.9); z-index: 1;
}
.strip-download-btn {
  margin-top: 8px; width: 100%;
  display: inline-flex; align-items: center; justify-content: center; gap: 6px;
  padding: 10px 8px; border: none; border-radius: 20px;
  background: linear-gradient(135deg, #A9CCE3, #FED7C3); color: #2D2D2D;
  font-size: 0.85rem; font-weight: 700; cursor: pointer; transition: all .2s; text-decoration: none;
  box-shadow: 0 2px 12px rgba(169,204,227,0.3);
}
.strip-download-btn:active { opacity: 0.85; transform: scale(0.97); }

/* ── Originals preview / lightbox ── */

.orig-clickable { cursor: zoom-in; }
.orig-video { opacity: 1; }
.viewable { cursor: zoom-in; }
.hero-block, .video-card { position: relative; }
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
.orig-lightbox-media {
  max-width: 100%; max-height: 100%; object-fit: contain; border-radius: 8px;
}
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

/* ── Bulk ZIP ── */

.bulk-section { margin-bottom: 20px; }
.btn-bulk { width: 100%; justify-content: center; }
.zip-parts-label { font-size: 0.8rem; color: #6B8299; margin-bottom: 8px; }
.zip-parts { display: flex; flex-direction: column; gap: 8px; }
.zip-part { display: flex; flex-direction: column; align-items: stretch; }
.zip-hint { color: #6B8299; font-size: 0.75rem; margin-top: 6px; text-align: center; }
.zip-error { color: #B23A3A; font-size: 0.75rem; margin-top: 4px; text-align: center; }
.zip-note { color: #6B8299; font-size: 0.75rem; margin-top: 8px; text-align: center; }

/* ── Sync status ── */

.sync-status {
  display: flex; align-items: center; gap: 8px; justify-content: center;
  padding: 10px 12px; margin-top: 12px;
  background: rgba(255,255,255,0.6); border-radius: 10px;
  font-size: 0.78rem; color: #6B8299;
}

/* ── Share ── */

.share-section {
  background: rgba(255,255,255,0.7); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
  border-radius: 16px; border: 1px solid rgba(0,0,0,0.05);
  padding: 20px; margin-bottom: 24px; text-align: center;
  box-shadow: 0 2px 16px rgba(169,204,227,0.15);
}
.share-actions { margin: 10px 0 12px; }
.btn-share { background: linear-gradient(135deg, #A9CCE3, #FED7C3); color: #2D2D2D; }
.share-row { display: flex; gap: 8px; justify-content: center; flex-wrap: wrap; }
.btn-social {
  padding: 8px 16px; border: 1px solid rgba(169,204,227,0.3); border-radius: 20px;
  background: rgba(255,255,255,0.6); color: #2D2D2D; font-size: 0.8rem;
  cursor: pointer; display: inline-flex; align-items: center; gap: 4px;
  transition: all .2s; backdrop-filter: blur(8px);
}
.btn-social svg { flex-shrink: 0; }
.btn-social:active { background: rgba(169,204,227,0.25); }

/* ── Footer ── */

.gallery-footer {
  padding: 24px 0 32px; text-align: center;
  border-top: 1px solid rgba(169,204,227,0.2);
}
.footer-social { display: flex; gap: 20px; justify-content: center; margin-bottom: 10px; }
.footer-link {
  color: #6B8299; text-decoration: none; font-size: 0.85rem; font-weight: 500;
  transition: color .2s; display: inline-flex; align-items: center;
}
.footer-link svg { display: block; }
.footer-link:active { color: #2D2D2D; }
.footer-text { font-size: 0.7rem; opacity: 0.3; color: #6B8299; }

/* ── Version badge ── */

.version-badge {
  position: fixed; bottom: 4px; right: 6px; font-size: 10px;
  color: rgba(0,0,0,0.12); z-index: 9999; pointer-events: none;
}
</style>
