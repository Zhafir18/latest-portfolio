<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { gsap } from 'gsap'
import { PROFILE, EXPERIENCE, EDUCATION, STACK } from '../data/index'
import FooterBar from '../components/FooterBar.vue'

const pageRef = ref<HTMLElement | null>(null)
let ctx: gsap.Context

const title = 'RESUME.'

const categories = computed(() => {
  const map = new Map<string, typeof STACK>()
  STACK.forEach((s) => {
    if (!map.has(s.category)) map.set(s.category, [])
    map.get(s.category)!.push(s)
  })
  return map
})

const printResume = () => window.print()

onMounted(() => {
  ctx = gsap.context(() => {
    gsap.from('.page-title .char', {
      yPercent: 110, duration: 1.1, ease: 'expo.out', stagger: 0.04,
    })
    gsap.from('.resume-block', {
      opacity: 0, y: 30, duration: 0.8, ease: 'expo.out', stagger: 0.12,
    })
    gsap.from('.resume-row', {
      opacity: 0, x: -16, duration: 0.7, ease: 'expo.out', stagger: 0.05,
    })
  }, pageRef.value!)
})

onUnmounted(() => { ctx?.revert() })
</script>

<template>
  <main ref="pageRef" class="resume-page">
    <header class="page-header">
      <div class="header-inner">
        <div class="page-eyebrow">
          <span class="eyebrow-line" aria-hidden="true"></span>
          <span class="eyebrow-text">Curriculum Vitae</span>
        </div>
        <h1 class="page-title" :aria-label="title">
          <span class="char-wrap" v-for="(ch, i) in title" :key="i">
            <span class="char">{{ ch }}</span>
          </span>
        </h1>
        <p class="header-sub">
          {{ PROFILE.headline }} — {{ PROFILE.location }}
        </p>

        <div class="print-actions">
          <button class="print-btn" type="button" @click="printResume">
            Cetak / Simpan PDF
          </button>
        </div>
      </div>
    </header>

    <section class="page-section">
      <div class="section-inner">
        <!-- Profile -->
        <div class="resume-block">
          <h2 class="block-title">Profile</h2>
          <div class="profile-grid">
            <div class="profile-main">
              <p class="profile-name">{{ PROFILE.fullName }}</p>
              <p class="profile-role">{{ PROFILE.role }}</p>
              <p class="profile-bio">{{ PROFILE.bio }}</p>
              <p class="profile-bio">{{ PROFILE.bioDetail }}</p>
            </div>
            <ul class="profile-meta" role="list">
              <li class="resume-row meta-row">
                <span class="meta-label">Location</span>
                <span class="meta-value">{{ PROFILE.location }}</span>
              </li>
              <li class="resume-row meta-row">
                <span class="meta-label">Email</span>
                <a class="meta-value meta-link" :href="`mailto:${PROFILE.email}`">{{ PROFILE.email }}</a>
              </li>
              <li class="resume-row meta-row">
                <span class="meta-label">LinkedIn</span>
                <a class="meta-value meta-link" :href="PROFILE.linkedin" target="_blank" rel="noopener">LinkedIn</a>
              </li>
              <li class="resume-row meta-row">
                <span class="meta-label">GitHub</span>
                <a class="meta-value meta-link" :href="PROFILE.github" target="_blank" rel="noopener">GitHub</a>
              </li>
            </ul>
          </div>
        </div>

        <!-- Experience -->
        <div class="resume-block">
          <h2 class="block-title">Experience</h2>
          <ul class="entry-list" role="list">
            <li class="resume-row entry" v-for="job in EXPERIENCE" :key="job.company">
              <div class="entry-head">
                <span class="entry-company">{{ job.company }}</span>
                <span class="entry-period">{{ job.period }}</span>
              </div>
              <p class="entry-role">{{ job.role }}</p>
              <ul class="entry-points" role="list">
                <li class="entry-point" v-for="(point, i) in job.items" :key="i">{{ point }}</li>
              </ul>
            </li>
          </ul>
        </div>

        <!-- Education -->
        <div class="resume-block">
          <h2 class="block-title">Education</h2>
          <ul class="entry-list" role="list">
            <li class="resume-row entry" v-for="edu in EDUCATION" :key="edu.institution">
              <div class="entry-head">
                <span class="entry-company">{{ edu.institution }}</span>
                <span class="entry-period">{{ edu.period }}</span>
              </div>
              <p class="entry-role">{{ edu.degree }}</p>
              <p class="entry-detail">{{ edu.detail }}</p>
            </li>
          </ul>
        </div>

        <!-- Stack -->
        <div class="resume-block">
          <h2 class="block-title">Stack</h2>
          <div class="stack-categories">
            <div class="stack-group" v-for="[category, items] in categories" :key="category">
              <h3 class="category-name">{{ category }}</h3>
              <ul class="stack-list" role="list">
                <li class="resume-row stack-row" v-for="item in items" :key="item.name">
                  <span class="row-name">{{ item.name }}</span>
                  <span class="row-role">{{ item.role }}</span>
                  <span class="row-proficiency" :data-level="item.proficiency">{{ item.proficiency }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <FooterBar />
  </main>
</template>

<style scoped>
.resume-page { min-height: 100svh; }

.page-header {
  padding: 8rem 3rem 3.5rem;
  border-bottom: 1px solid var(--border);
}

.header-inner {
  max-width: 1340px;
  margin: 0 auto;
  width: 100%;
}

.page-eyebrow {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.eyebrow-line { width: 36px; height: 1px; background: var(--accent); flex-shrink: 0; }

.eyebrow-text {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--accent);
}

.page-title {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(52px, 8vw, 120px);
  line-height: 0.9;
  letter-spacing: -0.03em;
  color: var(--text);
  display: flex;
  flex-wrap: wrap;
  margin-bottom: 1.5rem;
}

.char-wrap { overflow: hidden; display: inline-block; line-height: 0.95; }
.char { display: inline-block; }

.header-sub {
  font-size: 1rem;
  line-height: 1.7;
  color: var(--text);
  opacity: 0.45;
  max-width: 55ch;
}

/* ── Print action ─────────────────────────────────────────────────── */
.print-actions { margin-top: 2rem; }

.print-btn {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--accent);
  background: none;
  border: 1px solid var(--accent);
  border-radius: 2px;
  padding: 0.7rem 1.5rem;
  cursor: pointer;
  transition: background 0.25s, color 0.25s;
}

.print-btn:hover {
  background: var(--accent);
  color: var(--ground);
}

.page-section { padding: 4rem 3rem 5rem; }

.section-inner {
  max-width: 1340px;
  margin: 0 auto;
  width: 100%;
}

.resume-block { margin-bottom: 4rem; }
.resume-block:last-child { margin-bottom: 0; }

.block-title {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--accent);
  margin-bottom: 1.5rem;
}

/* ── Profile ──────────────────────────────────────────────────────── */
.profile-grid {
  display: grid;
  grid-template-columns: 1.6fr 1fr;
  gap: 3rem;
  align-items: start;
}

.profile-name {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.6rem;
  color: var(--text);
  line-height: 1.2;
}

.profile-role {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--accent-2);
  margin: 0.5rem 0 1.25rem;
}

.profile-bio {
  font-size: 0.95rem;
  line-height: 1.75;
  color: var(--text);
  opacity: 0.6;
  margin-bottom: 0.75rem;
}

.profile-meta { list-style: none; }

.meta-row {
  display: flex;
  justify-content: space-between;
  gap: 1.5rem;
  padding: 0.7rem 0;
  border-bottom: 1px solid var(--border);
}

.meta-row:first-child { border-top: 1px solid var(--border); }

.meta-label {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--text);
  opacity: 0.4;
  flex-shrink: 0;
}

.meta-value {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--text);
  opacity: 0.8;
  text-align: right;
  word-break: break-word;
}

.meta-link { transition: color 0.2s; }
.meta-link:hover { color: var(--accent); opacity: 1; }

/* ── Experience & Education ───────────────────────────────────────── */
.entry-list { list-style: none; }

.entry {
  padding: 1.25rem 0;
  border-bottom: 1px solid var(--border);
}

.entry:first-child { border-top: 1px solid var(--border); }

.entry-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 1.5rem;
}

.entry-company {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.15rem;
  color: var(--text);
}

.entry-period {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--text);
  opacity: 0.4;
  flex-shrink: 0;
}

.entry-role {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 0.12em;
  color: var(--accent-2);
  margin-top: 0.35rem;
}

.entry-detail {
  font-size: 0.9rem;
  line-height: 1.7;
  color: var(--text);
  opacity: 0.55;
  margin-top: 0.5rem;
}

.entry-points {
  list-style: none;
  margin-top: 0.75rem;
}

.entry-point {
  position: relative;
  padding-left: 1.1rem;
  font-size: 0.9rem;
  line-height: 1.7;
  color: var(--text);
  opacity: 0.6;
  margin-bottom: 0.35rem;
}

.entry-point::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0.75em;
  width: 5px;
  height: 1px;
  background: var(--accent);
}

/* ── Stack ────────────────────────────────────────────────────────── */
.stack-categories {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2.5rem 5rem;
}

.category-name {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--accent);
  margin-bottom: 0.75rem;
}

.stack-list { list-style: none; }

.stack-row {
  display: flex;
  align-items: baseline;
  gap: 1rem;
  padding: 0.5rem 0;
  border-bottom: 1px solid var(--border);
}

.stack-row:first-child { border-top: 1px solid var(--border); }

.row-name {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 0.98rem;
  color: var(--text);
  min-width: 100px;
}

.row-role {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  letter-spacing: 0.08em;
  color: var(--text);
  opacity: 0.4;
  flex: 1;
}

.row-proficiency {
  font-family: var(--font-mono);
  font-size: 0.55rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  padding: 0.15rem 0.5rem;
  border: 1px solid currentColor;
  border-radius: 2px;
  flex-shrink: 0;
}

.row-proficiency[data-level='Expert']     { color: var(--accent);   opacity: 0.85; }
.row-proficiency[data-level='Proficient'] { color: var(--accent-2); opacity: 0.75; }
.row-proficiency[data-level='Familiar']   { color: var(--text);     opacity: 0.3;  }

/* ── Responsive ───────────────────────────────────────────────────── */
@media (max-width: 860px) {
  .page-header { padding: 7rem 1.75rem 3rem; }
  .page-section { padding: 3rem 1.75rem 4rem; }
  .profile-grid { grid-template-columns: 1fr; gap: 2rem; }
  .stack-categories { grid-template-columns: 1fr; gap: 2rem; }
}

@media (max-width: 640px) {
  .meta-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }
  .meta-value { text-align: left; }
  .entry-head {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }
  .stack-row {
    flex-wrap: wrap;
    gap: 0.4rem 0.9rem;
  }
  .row-name { min-width: 0; }
  .row-role {
    width: 100%;
    order: 3;
    flex-basis: 100%;
  }
  .row-proficiency { margin-left: auto; }
}

@media (max-width: 480px) {
  .page-header { padding: 6rem 1.25rem 2.5rem; }
  .page-section { padding: 2.5rem 1.25rem 3rem; }
  .entry-head { flex-direction: column; gap: 0.25rem; }
  .stack-row { flex-wrap: wrap; gap: 0.5rem 1rem; }
  .row-role { width: 100%; order: 3; }
}

/* ── Print ────────────────────────────────────────────────────────── */
@media print {
  :global(nav),
  :global(.page-footer),
  :global(.cursor-dot),
  :global(.grain-overlay),
  .print-actions {
    display: none !important;
  }

  :global(html),
  :global(body),
  :global(#app) {
    background: #ffffff !important;
    color: #000000 !important;
  }

  .resume-page {
    background: #ffffff;
    color: #000000;
    min-height: auto;
  }

  .page-header,
  .page-section {
    padding: 0 0 1.5rem;
    border-color: #000000;
  }

  .page-title,
  .entry-company,
  .profile-name,
  .row-name {
    color: #000000 !important;
  }

  .page-eyebrow,
  .block-title,
  .category-name,
  .entry-role,
  .meta-value,
  .row-proficiency {
    color: #000000 !important;
    opacity: 1 !important;
  }

  .header-sub,
  .profile-bio,
  .entry-detail,
  .entry-point,
  .meta-label,
  .row-role {
    color: #000000 !important;
    opacity: 0.75 !important;
  }

  .profile-grid,
  .stack-categories {
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem 2.5rem;
  }

  .resume-block {
    margin-bottom: 1.5rem;
    break-inside: avoid;
  }

  .entry,
  .meta-row,
  .stack-row {
    break-inside: avoid;
    border-color: #999999;
  }

  * {
    animation: none !important;
    transition: none !important;
  }
}
</style>
