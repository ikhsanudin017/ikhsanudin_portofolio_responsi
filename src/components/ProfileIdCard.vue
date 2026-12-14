<template>
  <div ref="stageEl" class="id-stage">
    <!-- Reactive ambient spotlight -->
    <div ref="spotlightEl" class="id-spotlight" aria-hidden="true"></div>

    <!-- Navbar anchor mount -->
    <div class="lanyard-mount" aria-hidden="true">
      <span class="mount-plate"></span>
      <span class="mount-pin"></span>
    </div>

    <!-- Dynamic floor shadow -->
    <div ref="shadowEl" class="id-shadow" aria-hidden="true"></div>

    <!-- Double-ribbon V-loop designer lanyard SVG & industrial swivel clasp -->
    <svg class="lanyard-svg" aria-hidden="true">
      <defs>
        <linearGradient :id="gradMainId" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="var(--lanyard-main-top)" />
          <stop offset="52%" stop-color="var(--lanyard-main)" />
          <stop offset="100%" stop-color="var(--lanyard-main-end)" />
        </linearGradient>
        <linearGradient :id="gradBackId" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="var(--lanyard-back)" />
          <stop offset="100%" stop-color="var(--lanyard-back-end)" />
        </linearGradient>
        <linearGradient :id="gradClaspId" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="var(--clasp-light)" />
          <stop offset="48%" stop-color="var(--clasp-mid)" />
          <stop offset="100%" stop-color="var(--clasp-dark)" />
        </linearGradient>
        <clipPath :id="strapClipId">
          <rect x="-300" y="5" width="1600" height="1000" />
        </clipPath>
        <path :id="strapTextPathId" ref="strapTextPathEl" fill="none" />
      </defs>

      <!-- Tapered closed-polygon V-loop ribbons clipped cleanly behind top mount & terminated inside keeper -->
      <g :clip-path="`url(#${strapClipId})`">
        <path ref="strapBackEl" :fill="`url(#${gradBackId})`" />
        <path
          ref="strapBackPatternEl"
          fill="none"
          stroke="var(--lanyard-back-stripe)"
          stroke-width="14"
          stroke-dasharray="3 9"
          stroke-linecap="butt"
        />

        <path ref="strapFrontEl" :fill="`url(#${gradMainId})`" />
        <path
          ref="strapLeftEdgeEl"
          fill="none"
          stroke="var(--lanyard-edge)"
          stroke-width="1.2"
          stroke-linecap="butt"
        />
        <path
          ref="strapRightEdgeEl"
          fill="none"
          stroke="var(--lanyard-edge)"
          stroke-width="1.2"
          stroke-linecap="butt"
        />
        <path
          ref="strapPatternEl"
          fill="none"
          stroke="var(--lanyard-pattern)"
          stroke-width="14"
          stroke-dasharray="2 7"
          stroke-linecap="butt"
        />

        <!-- Live curved printed lanyard typography -->
        <text class="lanyard-print" dominant-baseline="central">
          <textPath :href="`#${strapTextPathId}`" startOffset="50%" text-anchor="middle">
            ✦ IKHSANUDIN · DEV ✦
          </textPath>
        </text>
      </g>

      <!-- Multi-part stitched keeper collar & brushed metal swivel hardware -->
      <g ref="claspGroupEl">
        <!-- Opaque stitched keeper collar clamping the V-loop -->
        <rect x="-14" y="-41" width="28" height="12" rx="3.5" fill="var(--keeper-bg)" stroke="var(--keeper-border)" stroke-width="1" />
        <line x1="-10" y1="-35" x2="10" y2="-35" stroke="var(--keeper-accent)" stroke-width="1.6" stroke-linecap="round" />
        <!-- Brushed metallic crimp collar -->
        <rect x="-11.5" y="-29" width="23" height="9" rx="2.5" :fill="`url(#${gradClaspId})`" stroke="var(--clasp-stroke)" stroke-width="1" />
        <line x1="-8" y1="-26" x2="8" y2="-26" stroke="#ffffff70" stroke-width="1" stroke-linecap="round" />
        <!-- Sculpted swivel housing & rivet -->
        <path d="M-8 -20 L-5 -10 L5 -10 L8 -20 Z" :fill="`url(#${gradClaspId})`" stroke="var(--clasp-stroke)" stroke-width="1" />
        <circle cx="0" cy="-15" r="2.1" fill="var(--clasp-light)" stroke="var(--clasp-stroke)" stroke-width="0.7" />
        <!-- Split ring hooking through card slot -->
        <circle cx="0" cy="-4.5" r="6" fill="none" :stroke="`url(#${gradClaspId})`" stroke-width="2.5" />
        <path d="M-2 -1 C-2 5 2 5 2 -1" fill="none" :stroke="`url(#${gradClaspId})`" stroke-width="2.3" stroke-linecap="round" />
      </g>
    </svg>

    <!-- Physics-driven hanging ID card -->
    <div
      ref="cardRigEl"
      class="id-card-rig"
      :class="{ 'is-dragging': isDragging, 'is-paused': !motionEnabled }"
      role="button"
      tabindex="0"
      :aria-pressed="isFlipped"
      aria-label="Kartu profil interaktif Ikhsanudin. Tarik untuk mengayunkan atau klik untuk membalik kartu."
      @pointerdown="onPointerDown"
      @pointermove="onPointerMove"
      @pointerup="onPointerUp"
      @pointercancel="onPointerUp"
      @pointerleave="onPointerLeave"
      @keydown="onKeyDown"
    >
      <div class="id-card-flipper" :class="{ 'is-flipped': isFlipped }">
        <!-- FRONT FACE -->
        <div class="id-card-face id-card-front">
          <!-- Full-bleed graphic art backdrop -->
          <svg class="id-art-bg" viewBox="0 0 290 438" preserveAspectRatio="none" aria-hidden="true">
            <polygon points="180,0 290,0 290,115 240,115" fill="currentColor" fill-opacity="0.06" />
            <circle cx="268" cy="86" r="96" fill="none" stroke="currentColor" stroke-opacity="0.11" stroke-width="1" />
            <circle cx="268" cy="86" r="126" fill="none" stroke="currentColor" stroke-opacity="0.07" stroke-width="1" stroke-dasharray="4 6" />
            <path d="M-10 356 Q 92 316 178 362 T 310 342" fill="none" stroke="currentColor" stroke-opacity="0.11" stroke-width="1" />
            <path d="M-10 374 Q 98 334 184 380 T 310 360" fill="none" stroke="currentColor" stroke-opacity="0.07" stroke-width="1" />
            <text x="274" y="422" text-anchor="end" font-size="68" font-weight="800" letter-spacing="-4" fill="currentColor" fill-opacity="0.055">01</text>
          </svg>

          <!-- Left vertical graphic spine -->
          <div class="id-spine" aria-hidden="true">
            <span class="id-spine-slashes">///</span>
            <span class="id-spine-text">ID.001 // CREATIVE PASS</span>
            <span class="id-spine-dot"></span>
          </div>

          <div class="id-slot" aria-hidden="true"><span></span></div>

          <div class="id-front-content">
            <!-- Asymmetric graphic top band -->
            <div class="id-top-band">
              <div class="id-band-row">
                <div class="id-brand">
                  <svg class="id-emblem" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                    <polygon points="12,1.5 22,7 22,17 12,22.5 2,17 2,7" stroke="currentColor" stroke-width="1.6" />
                    <path d="M8.5 8v8M12 8v8M12 12l4-4M12 12l4 4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
                  </svg>
                  <div class="id-brand-copy">
                    <span class="id-monogram">IKHSANUDIN</span>
                    <span class="id-pass-tag">CREATIVE PASS</span>
                  </div>
                </div>
                <div class="id-band-right">
                  <span class="id-slashes" aria-hidden="true">///</span>
                  <span class="id-serial-top">2026</span>
                  <span class="id-badge-dot" aria-hidden="true"></span>
                </div>
              </div>
            </div>

            <!-- Chamfered studio poster portrait -->
            <div class="id-card-body">
              <div class="id-photo-shell">
                <div class="id-photo-frame">
                  <svg class="id-photo-art" viewBox="0 0 240 210" preserveAspectRatio="none" aria-hidden="true">
                    <circle cx="195" cy="36" r="46" fill="none" stroke="currentColor" stroke-opacity="0.16" stroke-width="1.2" />
                    <circle cx="42" cy="166" r="54" fill="none" stroke="currentColor" stroke-opacity="0.12" stroke-width="1" stroke-dasharray="3 5" />
                    <path d="M12 28h18M12 28v18" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.5" stroke-linecap="round" />
                  </svg>
                  <img
                    src="/ikhsanudin.png"
                    alt="Foto profil Ikhsanudin"
                    class="id-photo"
                    draggable="false"
                    fetchpriority="high"
                    width="400"
                    height="416"
                  />
                  <div class="id-photo-fade" aria-hidden="true"></div>
                  <span class="id-photo-side" aria-hidden="true">PORTFOLIO // 01</span>
                  <span class="id-status-pill">
                    <span class="id-status-pulse" aria-hidden="true"></span>
                    AVAILABLE
                  </span>
                </div>
              </div>

              <!-- Identity + Metallic EMV Chip + NFC -->
              <div class="id-identity-row">
                <div class="id-identity">
                  <span class="id-overline">CREATIVE · DEVELOPER</span>
                  <h2 class="id-card-name">Ikhsanudin</h2>
                  <p class="id-card-role">Content Creator &amp; Web Developer</p>
                </div>
                <div class="id-hardware-group" aria-hidden="true">
                  <svg class="id-nfc" viewBox="0 0 18 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round">
                    <path d="M4 9.5a5 5 0 0 1 0 5" />
                    <path d="M7.5 6.8a9 9 0 0 1 0 10.4" />
                    <path d="M11 4.2a13 13 0 0 1 0 15.6" />
                  </svg>
                  <svg class="id-chip" viewBox="0 0 36 28" fill="none">
                    <rect x="0.75" y="0.75" width="34.5" height="26.5" rx="5.25" stroke="currentColor" stroke-opacity="0.65" stroke-width="1.2" />
                    <path d="M12 1v26M24 1v26M1 9.5h11M24 9.5h11M1 18.5h11M24 18.5h11M12 14h12" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.1" />
                    <rect x="14.5" y="10.5" width="7" height="7" rx="1.5" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.1" />
                  </svg>
                </div>
              </div>

              <!-- Prismatic security ribbon -->
              <div class="id-holo-strip" aria-hidden="true"></div>

              <!-- Barcode & Crest Seal Footer -->
              <div class="id-card-foot">
                <div class="id-foot-left">
                  <svg class="id-barcode" viewBox="0 0 112 14" fill="currentColor" aria-hidden="true">
                    <rect x="0" y="1" width="2" height="12" />
                    <rect x="4" y="1" width="3.5" height="12" />
                    <rect x="10" y="1" width="1.5" height="12" />
                    <rect x="14" y="1" width="3" height="12" />
                    <rect x="19.5" y="1" width="2" height="12" />
                    <rect x="24" y="1" width="4.5" height="12" />
                    <rect x="31" y="1" width="1.5" height="12" />
                    <rect x="35" y="1" width="3" height="12" />
                    <rect x="41" y="1" width="2" height="12" />
                    <rect x="46" y="1" width="4" height="12" />
                    <rect x="53" y="1" width="1.5" height="12" />
                    <rect x="57" y="1" width="2.5" height="12" />
                    <rect x="62" y="1" width="3.5" height="12" />
                    <rect x="68" y="1" width="1.5" height="12" />
                    <rect x="72" y="1" width="3" height="12" />
                    <rect x="78" y="1" width="2" height="12" />
                    <rect x="83" y="1" width="4" height="12" />
                    <rect x="90" y="1" width="1.5" height="12" />
                    <rect x="94" y="1" width="3" height="12" />
                    <rect x="100" y="1" width="2" height="12" />
                    <rect x="105" y="1" width="4" height="12" />
                  </svg>
                  <span class="id-foot-serial">IKH-2026-001</span>
                </div>
                <div class="id-seal" aria-hidden="true">
                  <svg viewBox="0 0 28 28" fill="none" stroke="currentColor" stroke-width="1.3">
                    <circle cx="14" cy="14" r="11.5" stroke-opacity="0.4" stroke-dasharray="2.5 2.5" />
                    <circle cx="14" cy="14" r="8.5" stroke-opacity="0.65" />
                    <path d="M14 7.5l1.5 4.9 4.9 1.6-4.9 1.6-1.5 4.9-1.6-4.9-4.9-1.6 4.9-1.6L14 7.5z" fill="currentColor" fill-opacity="0.9" stroke="none" />
                  </svg>
                </div>
              </div>
            </div>
          </div>

          <div class="id-foil" aria-hidden="true"></div>
          <div class="id-glare" aria-hidden="true"></div>
        </div>

        <!-- BACK FACE -->
        <div class="id-card-face id-card-back">
          <svg class="id-art-bg" viewBox="0 0 290 438" preserveAspectRatio="none" aria-hidden="true">
            <circle cx="34" cy="390" r="105" fill="none" stroke="currentColor" stroke-opacity="0.09" stroke-width="1" />
            <circle cx="256" cy="140" r="85" fill="none" stroke="currentColor" stroke-opacity="0.07" stroke-width="1" stroke-dasharray="4 6" />
          </svg>

          <div class="id-slot" aria-hidden="true"><span></span></div>

          <div class="id-back-top"></div>
          <div class="id-magstrip" aria-hidden="true">
            <span class="id-magstrip-code">IKHSANUDIN ✦ CREATIVE STUDIO ✦ 2026</span>
          </div>

          <div class="id-back-body">
            <div class="id-band-row">
              <span class="id-pass-tag">PROFILE SPEC // VERIFIED</span>
              <span class="id-serial-top">IKH-01</span>
            </div>

            <p class="id-back-motto">“Dari rasa ingin tahu, menjadi karya.”</p>

            <div class="id-spec-list">
              <div class="id-spec-item">
                <span class="id-spec-icon" aria-hidden="true">&lt;/&gt;</span>
                <div>
                  <small class="id-spec-label">DEVELOPMENT</small>
                  <strong class="id-spec-value">Built with passion.</strong>
                </div>
              </div>
              <div class="id-spec-item">
                <span class="id-spec-icon id-spec-icon--alt" aria-hidden="true">✳</span>
                <div>
                  <small class="id-spec-label">CREATIVE THINKING</small>
                  <strong class="id-spec-value">Ide jadi nyata.</strong>
                </div>
              </div>
            </div>

            <div class="id-back-pills">
              <span class="id-pill">Vue.js</span>
              <span class="id-pill">Web UI</span>
              <span class="id-pill">Content</span>
              <span class="id-pill">Motion</span>
            </div>

            <div class="id-signature-row" aria-hidden="true">
              <span class="id-sig-label">AUTHORIZED SIGNATURE</span>
              <svg class="id-signature" viewBox="0 0 130 28" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                <path d="M6 21 C 14 7, 18 24, 24 14 C 28 8, 31 20, 39 14 C 45 9, 49 21, 56 13 C 62 7, 67 20, 74 14 C 81 8, 86 19, 95 14 C 103 10, 112 16, 124 12" />
                <path d="M4 25 L 122 22" stroke-opacity="0.3" stroke-width="1" />
              </svg>
            </div>

            <div class="id-card-foot id-card-foot--back">
              <span class="id-exploring"><span class="id-exploring-dot" aria-hidden="true"></span>ALWAYS EXPLORING ↗</span>
              <svg class="id-qr-mini" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                <path d="M2 2h8v8H2V2zm2 2v4h4V4H4zm10-2h8v8h-8V2zm2 2v4h4V4h-4zM2 14h8v8H2v-8zm2 2v4h4v-4H4zm10 0h2v2h-2v-2zm4 0h4v2h-4v-2zm-4 4h4v2h-4v-2zm6-2h2v4h-2v-4zm-4-4h2v2h-2v-2z" />
              </svg>
            </div>
          </div>

          <div class="id-foil" aria-hidden="true"></div>
          <div class="id-glare" aria-hidden="true"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted, ref, watch } from 'vue'
import { motionEnabled } from '../composables/useMotion'

const uid = Math.random().toString(36).slice(2, 8)
const gradMainId = `lanyard-main-${uid}`
const gradBackId = `lanyard-back-${uid}`
const gradClaspId = `lanyard-clasp-${uid}`
const strapClipId = `lanyard-clip-${uid}`
const strapTextPathId = `lanyard-textpath-${uid}`

const stageEl = ref(null)
const spotlightEl = ref(null)
const shadowEl = ref(null)
const cardRigEl = ref(null)
const strapBackEl = ref(null)
const strapBackPatternEl = ref(null)
const strapFrontEl = ref(null)
const strapLeftEdgeEl = ref(null)
const strapRightEdgeEl = ref(null)
const strapPatternEl = ref(null)
const strapTextPathEl = ref(null)
const claspGroupEl = ref(null)

const isDragging = ref(false)
const isFlipped = ref(false)

// Stage metrics & physics state (non-reactive for steady 60fps loop)
let stageW = 480
let stageH = 580
let anchorX = 240
let restLength = 122

let x = 0
let y = 122
let vx = 0
let vy = 0
let angle = 0
let angVel = 0
let tiltX = 0
let tiltY = 0
let targetTiltX = 0
let targetTiltY = 0

let dragTargetX = 0
let dragTargetY = 122
let grabOffsetX = 0
let grabOffsetY = 0
let startClientX = 0
let startClientY = 0
let lastClientX = 0
let lastClientY = 0
let lastMoveTime = 0
let flingVx = 0
let flingVy = 0
let hasDragged = false
let activePointerId = null

let hoverLastX = 0
let hoverLastTime = 0
let lastScrollY = typeof window !== 'undefined' ? window.scrollY : 0

let rafId = 0
let lastTick = 0
let elapsed = 0
let resizeObserver = null

function computeMetrics() {
  if (!stageEl.value) return
  const rect = stageEl.value.getBoundingClientRect()
  stageW = rect.width || 480
  stageH = rect.height || 580
  anchorX = stageW / 2
  if (window.innerWidth < 768) {
    restLength = 82
  } else if (window.innerWidth < 1024) {
    restLength = 102
  } else {
    restLength = Math.max(114, Math.min(134, stageH * 0.22))
  }
}

function clamp(val, min, max) {
  return Math.max(min, Math.min(max, val))
}

function makeRibbon(topX, topHalfW, midX, midY, midHalfW, endX, endY, botHalfW, perpX, perpY) {
  const tL = { x: topX - topHalfW, y: 4 }
  const tR = { x: topX + topHalfW, y: 4 }
  const bL = { x: endX - perpX * botHalfW, y: endY - perpY * botHalfW }
  const bR = { x: endX + perpX * botHalfW, y: endY + perpY * botHalfW }
  const mL = { x: midX - midHalfW, y: midY }
  const mR = { x: midX + midHalfW, y: midY }

  return {
    polygonD: `M ${tL.x.toFixed(1)} ${tL.y.toFixed(1)} Q ${mL.x.toFixed(1)} ${mL.y.toFixed(1)} ${bL.x.toFixed(1)} ${bL.y.toFixed(1)} L ${bR.x.toFixed(1)} ${bR.y.toFixed(1)} Q ${mR.x.toFixed(1)} ${mR.y.toFixed(1)} ${tR.x.toFixed(1)} ${tR.y.toFixed(1)} Z`,
    leftEdgeD: `M ${tL.x.toFixed(1)} ${tL.y.toFixed(1)} Q ${mL.x.toFixed(1)} ${mL.y.toFixed(1)} ${bL.x.toFixed(1)} ${bL.y.toFixed(1)}`,
    rightEdgeD: `M ${tR.x.toFixed(1)} ${tR.y.toFixed(1)} Q ${mR.x.toFixed(1)} ${mR.y.toFixed(1)} ${bR.x.toFixed(1)} ${bR.y.toFixed(1)}`,
    centerD: `M ${topX.toFixed(1)} 6 Q ${midX.toFixed(1)} ${midY.toFixed(1)} ${endX.toFixed(1)} ${endY.toFixed(1)}`,
  }
}

function renderVisuals() {
  const cx = anchorX + x
  const cy = y

  if (cardRigEl.value) {
    cardRigEl.value.style.transform = `translate3d(${x.toFixed(2)}px, ${(y - 18).toFixed(2)}px, 0) rotateZ(${angle.toFixed(2)}deg) rotateX(${tiltX.toFixed(2)}deg) rotateY(${tiltY.toFixed(2)}deg)`
    const gx = clamp(50 + tiltY * 2.5 + angle * 0.9, 8, 92)
    const gy = clamp(38 - tiltX * 2.5 + (y - restLength) * 0.2, 8, 92)
    const glareOpacity = clamp((Math.abs(tiltX) + Math.abs(tiltY) + Math.abs(angle) * 0.45) / 26, 0.12, 0.65)
    cardRigEl.value.style.setProperty('--glare-x', `${gx.toFixed(1)}%`)
    cardRigEl.value.style.setProperty('--glare-y', `${gy.toFixed(1)}%`)
    cardRigEl.value.style.setProperty('--glare-opacity', glareOpacity.toFixed(2))
  }

  if (spotlightEl.value) {
    spotlightEl.value.style.transform = `translate3d(${(x * 0.28).toFixed(1)}px, ${((y - restLength) * 0.22).toFixed(1)}px, 0)`
  }

  if (shadowEl.value) {
    const stretch = clamp((y - restLength) / 100, -0.3, 0.8)
    const sx = clamp(1 - stretch * 0.22, 0.72, 1.18)
    const op = clamp(0.45 - stretch * 0.14, 0.2, 0.55)
    shadowEl.value.style.transform = `translate3d(${(x * 0.85).toFixed(1)}px, 0, 0) scaleX(${sx.toFixed(2)})`
    shadowEl.value.style.opacity = op.toFixed(2)
  }

  // Elastic V-loop tapered ribbon geometry locked inside top housing & bottom keeper collar
  const dx = cx - anchorX
  const dy = cy
  const dist = Math.hypot(dx, dy) || 1
  const slack = Math.max(0, restLength - dist)
  const sagSide = (dx >= 0 ? 1 : -1) * Math.sqrt(slack) * 4.4

  const midX = anchorX + dx * 0.48 + sagSide - vx * 0.014
  const midY = dy * 0.5 + slack * 0.55

  const approxTx = cx - (midX + 6)
  const approxTy = (cy - 35) - midY
  const strapAngle = (Math.atan2(approxTy, approxTx) * 180) / Math.PI - 90
  const blendedAngle = strapAngle * 0.55 + angle * 0.45
  const rad = (blendedAngle * Math.PI) / 180
  const endX = cx + Math.sin(rad) * 35
  const endY = cy - Math.cos(rad) * 35
  const perpX = Math.cos(rad)
  const perpY = Math.sin(rad)

  const back = makeRibbon(anchorX - 14, 10.5, midX - 8 - sagSide * 0.25, midY * 0.94, 10.5, endX, endY, 9.5, perpX, perpY)
  const front = makeRibbon(anchorX + 13, 11, midX + 7, midY, 11, endX, endY, 10, perpX, perpY)

  strapBackEl.value?.setAttribute('d', back.polygonD)
  strapBackPatternEl.value?.setAttribute('d', back.centerD)
  strapFrontEl.value?.setAttribute('d', front.polygonD)
  strapLeftEdgeEl.value?.setAttribute('d', front.leftEdgeD)
  strapRightEdgeEl.value?.setAttribute('d', front.rightEdgeD)
  strapPatternEl.value?.setAttribute('d', front.centerD)
  strapTextPathEl.value?.setAttribute('d', front.centerD)

  if (claspGroupEl.value) {
    claspGroupEl.value.setAttribute('transform', `translate(${cx.toFixed(1)}, ${cy.toFixed(1)}) rotate(${blendedAngle.toFixed(2)})`)
  }
}

function stepPhysics(dt) {
  elapsed += dt

  if (isDragging.value) {
    const maxHoriz = stageW < 420 ? 105 : 185
    const clampedTargetX = clamp(dragTargetX, -maxHoriz, maxHoriz)
    const clampedTargetY = clamp(dragTargetY, 38, restLength + 90)

    const prevVx = vx
    vx = (clampedTargetX - x) / Math.max(dt, 0.012)
    vy = (clampedTargetY - y) / Math.max(dt, 0.012)
    x = clampedTargetX
    y = clampedTargetY

    const accelX = clamp((vx - prevVx) * 0.015, -35, 35)
    const desiredAngle = clamp(-vx * 0.028 - accelX * 0.4 + x * 0.06, -34, 34)
    angVel += (desiredAngle - angle) * 28 * dt
    angVel *= Math.pow(0.08, dt)
    angle += angVel * dt
  } else {
    const speedMag = Math.abs(vx) + Math.abs(vy) + Math.abs(angVel)
    const breeze = speedMag < 25 ? Math.sin(elapsed * 1.15) * 16 + Math.cos(elapsed * 0.65) * 6 : 0

    const horizSpring = -16.5 * x + breeze
    const vertSpring = -28 * (y - restLength)

    const dist = Math.hypot(x, y)
    let cordAx = 0
    let cordAy = 0
    if (dist > restLength && dist > 0.001) {
      const over = dist - restLength
      const cordPull = over * 42
      cordAx = -(x / dist) * cordPull
      cordAy = -(y / dist) * cordPull
    }

    const ax = horizSpring + cordAx
    const ay = vertSpring + cordAy

    vx = (vx + ax * dt) * Math.pow(0.11, dt)
    vy = (vy + ay * dt) * Math.pow(0.09, dt)

    x += vx * dt
    y += vy * dt

    const angTorque = -34 * angle - vx * 0.42 + x * 1.6
    angVel = (angVel + angTorque * dt) * Math.pow(0.13, dt)
    angle = clamp(angle + angVel * dt, -42, 42)
  }

  if (!isDragging.value) {
    targetTiltX = clamp(-vy * 0.025, -10, 10)
    targetTiltY = clamp(vx * 0.03 + Math.sin(elapsed * 0.9) * 1.8, -14, 14)
  }
  const tiltLerp = 1 - Math.pow(0.002, dt)
  tiltX += (targetTiltX - tiltX) * tiltLerp
  tiltY += (targetTiltY - tiltY) * tiltLerp

  renderVisuals()
}

function tick(now) {
  if (!motionEnabled.value) return
  const dt = Math.min((now - lastTick) / 1000, 0.032)
  lastTick = now
  if (dt > 0) {
    stepPhysics(dt)
  }
  rafId = requestAnimationFrame(tick)
}

function startLoop() {
  cancelAnimationFrame(rafId)
  if (!motionEnabled.value || document.hidden) {
    resetToRest()
    return
  }
  lastTick = performance.now()
  rafId = requestAnimationFrame(tick)
}

function resetToRest() {
  cancelAnimationFrame(rafId)
  x = 0
  y = restLength
  vx = 0
  vy = 0
  angle = 0
  angVel = 0
  tiltX = 0
  tiltY = 0
  targetTiltX = 0
  targetTiltY = 0
  renderVisuals()
}

function onPointerDown(event) {
  if (event.button !== 0 && event.pointerType === 'mouse') return

  if (!motionEnabled.value) {
    isFlipped.value = !isFlipped.value
    return
  }

  const stageRect = stageEl.value?.getBoundingClientRect()
  if (!stageRect) return

  activePointerId = event.pointerId
  cardRigEl.value?.setPointerCapture(event.pointerId)

  isDragging.value = true
  hasDragged = false
  startClientX = event.clientX
  startClientY = event.clientY
  lastClientX = event.clientX
  lastClientY = event.clientY
  lastMoveTime = performance.now()
  flingVx = 0
  flingVy = 0

  const localX = event.clientX - stageRect.left - anchorX
  const localY = event.clientY - stageRect.top
  grabOffsetX = localX - x
  grabOffsetY = localY - y
  dragTargetX = x
  dragTargetY = y
}

function onPointerMove(event) {
  if (!motionEnabled.value) return

  if (isDragging.value && event.pointerId === activePointerId) {
    const stageRect = stageEl.value?.getBoundingClientRect()
    if (!stageRect) return

    const moved = Math.hypot(event.clientX - startClientX, event.clientY - startClientY)
    if (moved > 8) hasDragged = true

    const now = performance.now()
    const dt = Math.max((now - lastMoveTime) / 1000, 0.008)
    const instVx = (event.clientX - lastClientX) / dt
    const instVy = (event.clientY - lastClientY) / dt
    flingVx = flingVx * 0.55 + clamp(instVx, -1400, 1400) * 0.45
    flingVy = flingVy * 0.55 + clamp(instVy, -1200, 1200) * 0.45

    lastClientX = event.clientX
    lastClientY = event.clientY
    lastMoveTime = now

    dragTargetX = event.clientX - stageRect.left - anchorX - grabOffsetX
    dragTargetY = event.clientY - stageRect.top - grabOffsetY
    targetTiltY = clamp((event.clientX - startClientX) * 0.14, -18, 18)
    targetTiltX = clamp(-(event.clientY - startClientY) * 0.11, -15, 15)
    return
  }

  if (event.pointerType === 'mouse' && cardRigEl.value) {
    const rect = cardRigEl.value.getBoundingClientRect()
    const nx = (event.clientX - rect.left) / rect.width - 0.5
    const ny = (event.clientY - rect.top) / rect.height - 0.5
    targetTiltY = clamp(nx * 22, -14, 14)
    targetTiltX = clamp(-ny * 18, -12, 12)

    const now = performance.now()
    if (hoverLastTime && now - hoverLastTime < 60) {
      const deltaX = event.clientX - hoverLastX
      if (Math.abs(deltaX) > 4) {
        vx = clamp(vx + deltaX * 2.6, -520, 520)
        angVel = clamp(angVel - deltaX * 1.4, -180, 180)
      }
    }
    hoverLastX = event.clientX
    hoverLastTime = now
  }
}

function onPointerUp(event) {
  if (!isDragging.value || event.pointerId !== activePointerId) return

  if (cardRigEl.value?.hasPointerCapture(event.pointerId)) {
    cardRigEl.value.releasePointerCapture(event.pointerId)
  }

  isDragging.value = false
  activePointerId = null

  if (!hasDragged) {
    isFlipped.value = !isFlipped.value
    const dir = isFlipped.value ? 1 : -1
    vx = clamp(vx + dir * 210, -700, 700)
    angVel = clamp(angVel - dir * 85, -220, 220)
  } else {
    vx = clamp(flingVx * 0.85, -1200, 1200)
    vy = clamp(flingVy * 0.75, -900, 900)
    angVel = clamp(angVel - flingVx * 0.12, -260, 260)
  }

  targetTiltX = 0
  targetTiltY = 0
}

function onPointerLeave() {
  hoverLastTime = 0
  if (!isDragging.value) {
    targetTiltX = 0
    targetTiltY = 0
  }
}

function onKeyDown(event) {
  if (event.key === 'Enter' || event.key === ' ') {
    event.preventDefault()
    isFlipped.value = !isFlipped.value
    if (motionEnabled.value) {
      const dir = isFlipped.value ? 1 : -1
      vx = clamp(vx + dir * 220, -700, 700)
      angVel = clamp(angVel - dir * 90, -220, 220)
    }
  } else if (event.key === 'ArrowLeft' && motionEnabled.value) {
    event.preventDefault()
    vx = clamp(vx - 340, -900, 900)
    angVel = clamp(angVel + 110, -240, 240)
  } else if (event.key === 'ArrowRight' && motionEnabled.value) {
    event.preventDefault()
    vx = clamp(vx + 340, -900, 900)
    angVel = clamp(angVel - 110, -240, 240)
  }
}

function onWindowScroll() {
  if (!motionEnabled.value || isDragging.value) {
    lastScrollY = window.scrollY
    return
  }
  const dy = window.scrollY - lastScrollY
  lastScrollY = window.scrollY
  if (window.scrollY < 700 && Math.abs(dy) > 1) {
    vy = clamp(vy + dy * 1.15, -240, 240)
    vx = clamp(vx + dy * 0.45, -200, 200)
  }
}

function handleResize() {
  const prevRest = restLength
  computeMetrics()
  if (!isDragging.value) {
    y += restLength - prevRest
  }
  renderVisuals()
}

watch(motionEnabled, (enabled) => {
  if (enabled) {
    startLoop()
  } else {
    resetToRest()
  }
})

onMounted(() => {
  computeMetrics()
  if (motionEnabled.value) {
    x = 46
    y = Math.max(46, restLength - 38)
    vx = -70
    vy = 130
    angle = -11
    angVel = 28
  } else {
    x = 0
    y = restLength
    angle = 0
  }
  renderVisuals()

  resizeObserver = new ResizeObserver(handleResize)
  if (stageEl.value) resizeObserver.observe(stageEl.value)
  window.addEventListener('resize', handleResize, { passive: true })
  window.addEventListener('scroll', onWindowScroll, { passive: true })
  document.addEventListener('visibilitychange', startLoop)

  startLoop()
})

onUnmounted(() => {
  cancelAnimationFrame(rafId)
  resizeObserver?.disconnect()
  window.removeEventListener('resize', handleResize)
  window.removeEventListener('scroll', onWindowScroll)
  document.removeEventListener('visibilitychange', startLoop)
})
</script>

<style scoped>
.id-stage {
  --card-w: 290px;
  --lanyard-main: #0e3b50;
  --lanyard-main-top: #175c78;
  --lanyard-main-end: #092434;
  --lanyard-back: #061824;
  --lanyard-back-end: #0a2a3b;
  --lanyard-back-stripe: #67e8f914;
  --lanyard-edge: #67e8f952;
  --lanyard-pattern: #9eeaf21e;
  --lanyard-rail: #6ee7b744;
  --lanyard-text: #d7fafe;
  --keeper-bg: #081e2c;
  --keeper-border: #67e8f959;
  --keeper-accent: #6ee7b7;
  --clasp-light: #f0fbff;
  --clasp-mid: #92b8c9;
  --clasp-dark: #385566;
  --clasp-stroke: #132c3a;

  position: relative;
  width: 100%;
  height: 580px;
  perspective: 1200px;
  overflow: visible;
  user-select: none;
}

.id-spotlight {
  position: absolute;
  top: 84px;
  left: 50%;
  width: 410px;
  height: 430px;
  margin-left: -205px;
  border-radius: 50%;
  background: radial-gradient(circle, #22d3ee28 0%, #6ee7b712 44%, transparent 72%);
  filter: blur(22px);
  pointer-events: none;
  will-change: transform;
}

.lanyard-mount {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 82px;
  height: 12px;
  z-index: 6;
  pointer-events: none;
}

.mount-plate {
  display: block;
  width: 100%;
  height: 10px;
  border-radius: 0 0 7px 7px;
  background: linear-gradient(180deg, #1f4158, #0c1d2c);
  border: 1px solid #67e8f959;
  border-top: 0;
  box-shadow: 0 4px 14px #0006, 0 0 14px #22d3ee28;
}

.mount-pin {
  position: absolute;
  top: 3px;
  left: 50%;
  width: 34px;
  height: 2px;
  transform: translateX(-50%);
  border-radius: 2px;
  background: #6ee7b7aa;
}

.id-shadow {
  position: absolute;
  bottom: 18px;
  left: 50%;
  width: 232px;
  height: 24px;
  margin-left: -116px;
  border-radius: 50%;
  background: radial-gradient(ellipse at center, #020812cc 0%, transparent 72%);
  filter: blur(8px);
  pointer-events: none;
  will-change: transform, opacity;
}

.lanyard-svg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
  pointer-events: none;
  z-index: 5;
}

.lanyard-print {
  fill: var(--lanyard-text);
  font: 700 7.2px/1 ui-monospace, monospace;
  letter-spacing: 0.14em;
  opacity: 0.92;
}

.id-card-rig {
  position: absolute;
  top: 0;
  left: 50%;
  width: var(--card-w);
  height: 438px;
  margin-left: calc(var(--card-w) / -2);
  transform-origin: 50% 18px;
  transform-style: preserve-3d;
  will-change: transform;
  cursor: grab;
  touch-action: none;
  z-index: 4;
  outline: none;
}

.id-card-rig.is-dragging {
  cursor: grabbing;
}

.id-card-rig:focus-visible .id-card-face {
  box-shadow: 0 0 0 2px #67e8f9, 0 28px 58px #0009;
}

.id-card-flipper {
  position: relative;
  width: 100%;
  height: 100%;
  transform-style: preserve-3d;
  transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
}

.id-card-flipper.is-flipped {
  transform: rotateY(180deg);
}

.id-card-face {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  border-radius: 22px;
  background: linear-gradient(160deg, #0f253bf5 0%, #071422fa 56%, #0a1d2ef5 100%);
  border: 1px solid #72d5e459;
  box-shadow:
    0 28px 58px #020812c4,
    0 0 38px #22d3ee1c,
    inset 0 1px 0 #d5f9ff38;
  backdrop-filter: blur(16px);
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  overflow: hidden;
}

.id-card-back {
  transform: rotateY(180deg);
}

.id-art-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  color: #67e8f9;
  pointer-events: none;
  z-index: 0;
}

.id-spine {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  width: 18px;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: 16px 0 18px;
  background: linear-gradient(180deg, #1cc6dc 0%, #0e7a90 52%, #34d399 100%);
  border-right: 1px solid #9ff5ff44;
  color: #041923;
  pointer-events: none;
}

.id-spine-slashes {
  font: 800 8px/1 ui-monospace, monospace;
  letter-spacing: -0.05em;
}

.id-spine-text {
  writing-mode: vertical-rl;
  transform: rotate(180deg);
  font: 700 7.5px/1 ui-monospace, monospace;
  letter-spacing: 0.2em;
  white-space: nowrap;
}

.id-spine-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #041923;
}

.id-slot {
  position: absolute;
  top: 13px;
  left: 50%;
  transform: translateX(-50%);
  width: 48px;
  height: 10px;
  padding: 2px;
  border-radius: 999px;
  background: #06121d;
  border: 1px solid #88e6f25c;
  box-shadow: inset 0 2px 4px #000c, 0 1px 0 #ffffff1f;
  z-index: 3;
}

.id-slot span {
  display: block;
  width: 100%;
  height: 100%;
  border-radius: 999px;
  background: #030911;
}

.id-front-content {
  position: relative;
  z-index: 1;
  flex: 1;
  display: flex;
  flex-direction: column;
  padding-left: 18px;
}

.id-top-band {
  padding: 31px 14px 10px 14px;
  background:
    radial-gradient(#74d9ea22 1px, transparent 1px),
    linear-gradient(135deg, #10334b88 0%, #091d2f99 100%);
  background-size: 9px 9px, 100% 100%;
  border-bottom: 1px solid #67e8f92e;
}

.id-band-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.id-brand {
  display: flex;
  align-items: center;
  gap: 8px;
}

.id-emblem {
  width: 22px;
  height: 22px;
  color: #6ee7b7;
  flex: 0 0 22px;
}

.id-brand-copy {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.id-monogram {
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.08em;
  line-height: 1;
  color: #ecfeff;
}

.id-pass-tag {
  font: 600 7.5px/1 ui-monospace, monospace;
  letter-spacing: 0.14em;
  color: #7eeaf7;
}

.id-band-right {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.id-slashes {
  font: 700 9px/1 ui-monospace, monospace;
  letter-spacing: -0.05em;
  color: #6ee7b788;
}

.id-serial-top {
  font: 600 8.5px/1 ui-monospace, monospace;
  letter-spacing: 0.12em;
  color: #88aec0;
}

.id-badge-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #6ee7b7;
  box-shadow: 0 0 8px #6ee7b7;
}

.id-card-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 11px 14px 12px;
}

.id-photo-shell {
  padding: 1.5px;
  background: linear-gradient(140deg, #67e8f977 0%, #6ee7b744 55%, #67e8f922 100%);
  clip-path: polygon(0 0, calc(100% - 16px) 0, 100% 16px, 100% 100%, 14px 100%, 0 calc(100% - 14px));
  border-radius: 10px;
}

.id-photo-frame {
  position: relative;
  width: 100%;
  aspect-ratio: 1 / 0.85;
  overflow: hidden;
  background: radial-gradient(circle at 50% 34%, #f4fbff 0%, #d4e8f4 60%, #6596ad 100%);
  clip-path: polygon(0 0, calc(100% - 15px) 0, 100% 15px, 100% 100%, 13px 100%, 0 calc(100% - 13px));
  border-radius: 9px;
}

.id-photo-art {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  color: #0e7490;
  pointer-events: none;
}

.id-photo {
  position: relative;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 10%;
  mix-blend-mode: multiply;
  filter: contrast(1.04) saturate(0.96);
  pointer-events: none;
}

.id-photo-fade {
  position: absolute;
  inset: auto 0 0;
  height: 36%;
  background: linear-gradient(180deg, transparent 0%, #0918286b 72%, #081524cf 100%);
  pointer-events: none;
}

.id-photo-side {
  position: absolute;
  top: 18px;
  right: 7px;
  writing-mode: vertical-rl;
  font: 600 6.5px/1 ui-monospace, monospace;
  letter-spacing: 0.18em;
  color: #0e2e4088;
  pointer-events: none;
}

.id-status-pill {
  position: absolute;
  left: 12px;
  bottom: 9px;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 4px 8px;
  border-radius: 999px;
  background: #081624e0;
  border: 1px solid #67e8f94d;
  color: #def9ff;
  font: 600 7.5px/1 ui-monospace, monospace;
  letter-spacing: 0.12em;
  backdrop-filter: blur(6px);
}

.id-status-pulse {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #6ee7b7;
  animation: id-pulse 2.4s ease-out infinite;
}

.id-identity-row {
  margin-top: 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.id-identity {
  min-width: 0;
}

.id-overline {
  display: block;
  font: 600 7px/1 ui-monospace, monospace;
  letter-spacing: 0.16em;
  color: #6ee7b7cc;
  margin-bottom: 3px;
}

.id-card-name {
  font-size: 21px;
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.1;
  background: linear-gradient(100deg, #f3fdff 15%, #99f3ff 85%);
  background-clip: text;
  -webkit-background-clip: text;
  color: transparent;
}

.id-card-role {
  margin-top: 2px;
  font-size: 10px;
  font-weight: 500;
  color: #93b5c7;
}

.id-hardware-group {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}

.id-nfc {
  width: 14px;
  height: 18px;
  color: #67e8f988;
}

.id-chip {
  width: 33px;
  height: 25px;
  color: #f3d285;
  border-radius: 5.5px;
  background: linear-gradient(135deg, #d4a64a38 0%, #6b4e1844 100%);
}

.id-holo-strip {
  margin-top: 9px;
  height: 5px;
  border-radius: 999px;
  background: linear-gradient(
    90deg,
    #22d3ee33 0%,
    #6ee7b799 28%,
    #a5f3fcbb 50%,
    #c4b5fd88 74%,
    #22d3ee33 100%
  );
  background-size: 200% 100%;
  background-position: var(--glare-x, 50%) 0;
  opacity: 0.72;
}

.id-card-foot {
  margin-top: auto;
  padding-top: 9px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.id-foot-left {
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.id-barcode {
  width: 96px;
  height: 12px;
  color: #7ad8e79e;
}

.id-foot-serial {
  font: 500 7.5px/1 ui-monospace, monospace;
  letter-spacing: 0.14em;
  color: #7295a8;
}

.id-seal {
  width: 26px;
  height: 26px;
  color: #6ee7b7;
}

/* Back face */
.id-back-top {
  height: 31px;
  background: #0a1f32;
}

.id-magstrip {
  height: 27px;
  padding: 0 18px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  background: linear-gradient(110deg, #06111c 0%, #18445c 48%, #07131f 100%);
  border-top: 1px solid #67e8f92a;
  border-bottom: 1px solid #67e8f92a;
}

.id-magstrip-code {
  font: 600 7.2px/1 ui-monospace, monospace;
  letter-spacing: 0.14em;
  color: #8ee6f788;
}

.id-back-body {
  position: relative;
  z-index: 1;
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 13px 16px 14px;
}

.id-back-motto {
  margin: 10px 0 11px;
  padding: 9px 11px;
  border-left: 2px solid #6ee7b7;
  background: #0d233688;
  border-radius: 0 8px 8px 0;
  font-size: 11.5px;
  line-height: 1.45;
  color: #d1e7f0;
}

.id-spec-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.id-spec-item {
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 9px 11px;
  border-radius: 10px;
  border: 1px solid #74c6d22b;
  border-left: 2.5px solid #22d3ee88;
  background: #0d223699;
}

.id-spec-icon {
  display: grid;
  place-items: center;
  width: 28px;
  height: 28px;
  flex: 0 0 28px;
  border-radius: 7px;
  background: #22d3ee14;
  border: 1px solid #22d3ee2e;
  color: #67e8f9;
  font: 600 11px ui-monospace, monospace;
}

.id-spec-icon--alt {
  color: #6ee7b7;
  background: #6ee7b712;
  border-color: #6ee7b72e;
  font-size: 17px;
}

.id-spec-label {
  display: block;
  font: 500 7.5px/1.2 ui-monospace, monospace;
  letter-spacing: 0.14em;
  color: #7394a6;
  margin-bottom: 2px;
}

.id-spec-value {
  display: block;
  font-size: 11.5px;
  font-weight: 600;
  color: #e4f4f9;
}

.id-back-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 11px;
}

.id-pill {
  padding: 4px 9px;
  border-radius: 999px;
  border: 1px solid #67e8f92e;
  background: #102a3d99;
  color: #a9d3df;
  font: 500 9px/1.2 ui-monospace, monospace;
}

.id-signature-row {
  margin-top: 12px;
  padding: 7px 10px;
  border-radius: 8px;
  border: 1px dashed #67e8f92c;
  background: #08182666;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.id-sig-label {
  font: 600 6.8px/1.2 ui-monospace, monospace;
  letter-spacing: 0.13em;
  color: #6c8fa1;
}

.id-signature {
  width: 96px;
  height: 22px;
  color: #9ff3ff;
}

.id-card-foot--back {
  margin-top: auto;
  padding-top: 10px;
  border-top: 1px solid #74c6d224;
}

.id-exploring {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font: 600 8.5px/1 ui-monospace, monospace;
  letter-spacing: 0.13em;
  color: #82a7b8;
}

.id-exploring-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #6ee7b7;
}

.id-qr-mini {
  width: 22px;
  height: 22px;
  color: #67e8f999;
}

/* Iridescent foil & specular glare */
.id-foil {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: linear-gradient(
    125deg,
    transparent 20%,
    #67e8f918 38%,
    #a7f3d01e 50%,
    #c4b5fd14 62%,
    transparent 80%
  );
  background-size: 220% 220%;
  background-position: var(--glare-x, 50%) var(--glare-y, 50%);
  opacity: calc(var(--glare-opacity, 0.15) * 1.15);
  pointer-events: none;
  mix-blend-mode: screen;
  z-index: 4;
}

.id-glare {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: radial-gradient(
    circle at var(--glare-x, 50%) var(--glare-y, 35%),
    #ebfeff36 0%,
    #67e8f914 30%,
    transparent 62%
  );
  opacity: var(--glare-opacity, 0.15);
  pointer-events: none;
  mix-blend-mode: screen;
  z-index: 4;
}

@keyframes id-pulse {
  0%, 100% { box-shadow: 0 0 0 0 #6ee7b766; }
  70% { box-shadow: 0 0 0 6px #6ee7b700; }
}

@media (max-width: 1023px) {
  .id-stage {
    height: 540px;
    --card-w: 270px;
  }
  .id-card-rig {
    height: 414px;
  }
  .id-card-name {
    font-size: 19px;
  }
}

@media (max-width: 767px) {
  .id-stage {
    height: 498px;
    --card-w: 256px;
  }
  .lanyard-mount {
    width: 118px;
  }
  .mount-plate {
    height: 10px;
    border-radius: 999px;
    border-top: 1px solid #67e8f959;
  }
  .mount-pin {
    top: 4px;
    width: 42px;
  }
  .lanyard-print {
    display: none;
  }
  .id-card-rig {
    height: 396px;
  }
  .id-spine {
    width: 14px;
    padding: 14px 0 16px;
  }
  .id-spine-text {
    font-size: 6.5px;
  }
  .id-front-content {
    padding-left: 14px;
  }
  .id-photo-frame {
    aspect-ratio: 1 / 0.82;
  }
  .id-shadow {
    bottom: 10px;
    width: 196px;
    margin-left: -98px;
  }
  .id-card-body,
  .id-back-body {
    padding: 10px 12px 11px;
  }
  .id-card-name {
    font-size: 18px;
  }
}

@media (max-width: 359px) {
  .id-stage {
    height: 472px;
    --card-w: 238px;
  }
  .id-card-rig {
    height: 374px;
  }
}
</style>
