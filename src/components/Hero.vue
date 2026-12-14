<template>
  <section id="hero" class="hero-section">
    <div class="hero-layout">
      <div class="hero-copy">
        <div class="hero-eyebrow hero-enter" style="--delay: 0ms">
          <span class="status-dot" aria-hidden="true"></span>
          IDE. KODE. KARYA.
          <span class="eyebrow-line" aria-hidden="true"></span>
        </div>
        <h1 class="hero-title hero-enter" style="--delay: 100ms">
          <span class="hero-greeting">Halo, saya</span>
          <span class="hero-name">Ikhsanudin<span class="name-period">.</span></span>
        </h1>
        <p class="hero-subtitle hero-enter" style="--delay: 200ms">Content Creator <span>&</span> Web Developer</p>
        <p class="hero-description hero-enter" style="--delay: 300ms">
          Saya mengubah ide dan desain menjadi aplikasi web yang fungsional, modern, dan ramah pengguna dengan teknologi masa depan.
        </p>
        <div class="hero-actions hero-enter" style="--delay: 400ms">
          <a href="#projects" class="hero-button hero-button--primary">
            Jelajahi karya
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true"><path d="M5 12h14M12 5l7 7-7 7" /></svg>
          </a>
          <a href="/portofolio_ikhsanudin.pdf" download="portofolio_ikhsanudin.pdf" class="hero-button hero-button--secondary">
            Download CV
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true"><path d="M12 3v12m-5-5 5 5 5-5M5 16v5h14v-5" /></svg>
          </a>
        </div>
        <a href="#contact" class="hero-contact hero-enter" style="--delay: 500ms">Punya ide menarik? <span>Mari berkolaborasi ↗</span></a>
      </div>

      <div class="hero-visual">
        <ProfileIdCard />
      </div>
    </div>

    <div class="hero-bottom hero-enter" style="--delay: 650ms">
      <a href="#education" class="scroll-cue"><span class="scroll-track" aria-hidden="true"><span></span></span> SCROLL UNTUK EKSPLORASI</a>
      <span class="hero-note">Dari rasa ingin tahu, menjadi karya.</span>
      <span class="hero-index" aria-hidden="true">01 — 06</span>
    </div>
    <div class="creative-strip" aria-hidden="true">
      <div class="creative-track">
        <div v-for="copy in 2" :key="copy" class="creative-sequence">
          <div v-for="word in ['CREATIVE THINKING', 'WEB DEVELOPMENT', 'CONTENT CREATION', 'CONTINUOUS LEARNING']" :key="word" class="creative-item">
            <span>{{ word }}</span>
            <svg class="strip-star" viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path d="M12 3v18M3 12h18M5.6 5.6l12.8 12.8M5.6 18.4 18.4 5.6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
            </svg>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import ProfileIdCard from './ProfileIdCard.vue'
</script>

<style scoped>
.hero-section { position: relative; overflow-x: clip; }
.hero-layout { max-width: 1280px; margin: 0 auto; padding: 0 48px 44px; min-height: min(740px, calc(100svh - 160px)); display: grid; grid-template-columns: 1.05fr 1fr; align-items: stretch; gap: 22px; }
.hero-copy { position: relative; z-index: 2; align-self: center; padding-top: 78px; padding-bottom: 24px; }
.hero-eyebrow { display: flex; align-items: center; gap: 12px; color: #a5c6cd; font: 10px/1.5 ui-monospace, monospace; letter-spacing: .22em; margin-bottom: 30px; }
.status-dot { height: 6px; width: 6px; border-radius: 50%; background: #6ee7b7; box-shadow: 0 0 12px #6ee7b760; position: relative; }
.status-dot::after { content: ''; position: absolute; inset: -5px; border: 1px solid #6ee7b7; border-radius: 50%; animation: status-pulse 3s ease-out infinite; }
.eyebrow-line { width: 54px; height: 1px; background: #6eabb04d; }
.hero-title { letter-spacing: -.065em; line-height: 1.06; font-weight: 650; margin-bottom: 24px; }
.hero-greeting { display: block; color: #e6edf4; font-size: clamp(36px, 4.5vw, 64px); font-weight: 400; letter-spacing: -.055em; margin-bottom: 10px; }
.hero-name { display: block; width: fit-content; font-size: clamp(48px, 6.3vw, 86px); padding-bottom: 8px; background: linear-gradient(110deg, #efffff 5%, #67e8f9 35%, #6ee7b7 60%, #efffff 85%); background-size: 240% 100%; background-clip: text; -webkit-background-clip: text; color: transparent; animation: name-shimmer 10s ease-in-out infinite; }
.name-period { color: #6ee7b7; }
.hero-subtitle { color: #cedae3; font-size: clamp(14px, 1.45vw, 19px); font-weight: 500; letter-spacing: -.02em; margin-bottom: 20px; }
.hero-subtitle span { color: #5f7d91; padding: 0 3px; }
.hero-description { max-width: 450px; color: #91a5b8; font-size: 15px; line-height: 1.9; }
.hero-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 32px; }
.hero-button { position: relative; overflow: hidden; display: inline-flex; align-items: center; justify-content: center; gap: 20px; border-radius: 8px; padding: 15px 23px; font-size: 13px; font-weight: 650; transition: transform .35s cubic-bezier(.22,1,.36,1), box-shadow .3s ease, border-color .25s ease; }
.hero-button svg { transition: transform .3s cubic-bezier(.22,1,.36,1); }
.hero-button:hover svg { transform: translateX(4px); }
.hero-button--primary { color: #08232a; background: #83ecd8; border: 1px solid #b6ffee80; box-shadow: 0 0 28px #6ee7b712; }
.hero-button--primary::after { content: ''; position: absolute; inset: 0; width: 45%; background: linear-gradient(105deg, transparent 10%, #ffffff70 50%, transparent 90%); transform: translateX(-160%) skewX(-18deg); transition: transform .65s cubic-bezier(.22,1,.36,1); pointer-events: none; }
.hero-button--primary:hover::after { transform: translateX(320%) skewX(-18deg); }
.hero-button--primary:hover { transform: translateY(-3px); box-shadow: 0 8px 32px #6ee7b72b; }
.hero-button--secondary { color: #c1d0dc; border: 1px solid #8daec530; background: #101c2c66; }
.hero-button--secondary:hover { transform: translateY(-3px); border-color: #67e8f980; }
.hero-contact { display: inline-block; color: #708a9d; font-size: 11px; margin-top: 24px; }
.hero-contact span { color: #b0c5d0; margin-left: 3px; transition: color .2s; }
.hero-contact:hover span { color: #6ee7b7; }
.hero-visual { min-width: 0; align-self: start; }
.hero-bottom { max-width: 1184px; margin: 0 auto; padding: 10px 0 35px; display: flex; align-items: center; justify-content: space-between; gap: 20px; }
.scroll-cue { display: flex; align-items: center; gap: 12px; font: 8px ui-monospace, monospace; letter-spacing: .18em; color: #8ba6b6; }
.scroll-track { width: 17px; height: 26px; display: grid; justify-items: center; padding-top: 5px; border: 1px solid #7696a64d; border-radius: 10px; }
.scroll-track span { width: 2px; height: 5px; border-radius: 2px; background: #67e8f9; animation: scroll-down 2s ease-in-out infinite; }
.hero-note { color: #718797; font-size: 10px; }
.hero-index { color: #5b7587; font: 9px ui-monospace, monospace; letter-spacing: .12em; }
.creative-strip { overflow: hidden; border-top: 1px solid #809bb71a; border-bottom: 1px solid #809bb71a; background: #101e2a66; mask-image: linear-gradient(90deg, transparent, #000 32px, #000 calc(100% - 32px), transparent); }
.creative-track { display: flex; width: max-content; animation: creative-marquee 42s linear infinite; }
.creative-sequence { display: flex; align-items: center; justify-content: space-around; min-width: 100vw; flex: 0 0 auto; }
.creative-item { display: flex; align-items: center; flex: 0 0 auto; gap: clamp(28px, 3vw, 56px); padding: 22px clamp(18px, 2.5vw, 48px); }
.creative-item > span { white-space: nowrap; font-size: 12px; line-height: 20px; letter-spacing: .16em; font-weight: 500; color: #94aebc; }
.strip-star { display: block; flex: 0 0 18px; width: 18px; height: 18px; color: #62c4b2; }
.hero-enter { animation: hero-arrive 1s cubic-bezier(.16,1,.3,1) both; animation-delay: var(--delay, 0ms); }
@keyframes hero-arrive { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: translateY(0); } }
@keyframes status-pulse { 0% { transform: scale(.6); opacity: .5; } 80%, 100% { transform: scale(1.5); opacity: 0; } }
@keyframes name-shimmer { 0%, 100% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } }
@keyframes scroll-down { 0%, 100% { transform: translateY(0); opacity: .5; } 50% { transform: translateY(7px); opacity: 1; } }
@keyframes creative-marquee { to { transform: translateX(-50%); } }
@media (min-width: 1440px) {
  .hero-layout { padding-bottom: 58px; }
  .hero-copy { padding-top: 95px; padding-bottom: 32px; }
}
@media (max-width: 1279px) { .hero-bottom { margin-inline: 48px; } }
@media (max-width: 1023px) {
  .hero-layout { padding: 0 30px 40px; gap: 12px; }
  .hero-copy { padding-top: 65px; padding-bottom: 18px; }
  .hero-name { font-size: clamp(44px, 6.3vw, 70px); }
  .hero-bottom { margin-inline: 30px; }
}
@media (max-width: 767px) {
  .hero-layout { grid-template-columns: 1fr; padding: 28px 18px 20px; gap: 18px; min-height: 0; }
  .hero-copy { text-align: center; padding-top: 0; padding-bottom: 0; }
  .hero-eyebrow { justify-content: center; margin-bottom: 16px; font-size: 9px; }
  .eyebrow-line { display: none; }
  .hero-greeting { font-size: clamp(26px, 7.5vw, 34px); margin-bottom: 6px; }
  .hero-name { margin-inline: auto; font-size: clamp(42px, 11.5vw, 68px); }
  .hero-title { margin-bottom: 15px; }
  .hero-subtitle { font-size: 14px; }
  .hero-description { margin-inline: auto; max-width: 390px; font-size: 13px; line-height: 1.85; }
  .hero-actions { justify-content: center; margin-top: 22px; gap: 10px; }
  .hero-button { padding: 12px 16px; font-size: 12px; gap: 12px; }
  .hero-contact { font-size: 10px; margin-top: 20px; }
  .hero-visual { padding: 0 4px; }
  .hero-bottom { margin-inline: 18px; padding-bottom: 24px; }
  .hero-note { display: none; }
  .creative-item { gap: 28px; padding: 18px 18px; }
  .creative-item > span { font-size: 10px; letter-spacing: .12em; }
  .strip-star { width: 16px; height: 16px; flex-basis: 16px; }
}
@media (max-width: 359px) {
  .hero-layout { padding-inline: 18px; }
  .hero-subtitle { font-size: 12px; }
}
</style>
