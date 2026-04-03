<script setup>
import { onBeforeUnmount, onMounted } from 'vue'

import chartIcon from '../stara strona/eTrustMedical_files/chart.5b4a310.svg'
import chartHandIcon from '../stara strona/eTrustMedical_files/chartonhand.fa4c28e.svg'
import gearIcon from '../stara strona/eTrustMedical_files/gear.e6ba039.svg'
import personIcon from '../stara strona/eTrustMedical_files/personcircle.11ee235.svg'
import heroVideo from '../stara strona/eTrustMedical_files/korban_medium.bed5d27.mp4'
import panelVideo from '../stara strona/eTrustMedical_files/hospanelsmall.8c80015.mp4'

const marquee = [
  'SOR',
  'TRIAGE',
  'EWS',
  'HIS',
  'WYNIKI BADAŃ',
  'EKURIER',
  'TABLICA PIELĘGNIARSKA',
  'APLIKACJA PACJENTA',
]

const heroMetrics = [
  { value: '24/7', label: 'podgląd pracy oddziału' },
  { value: '1 system', label: 'dla lekarza, pielęgniarki i koordynatora' },
  { value: 'mniej opóźnień', label: 'w dostępie do danych i decyzji' },
]

const bannerPoints = [
  'Grafiki pracy lekarzy, pielęgniarek i zespołów dyżurowych',
  'Planowanie zmian i zastępstw bez chaosu komunikacyjnego',
  'Lepsza koordynacja pracy oddziału w jednym systemie',
]

const highlights = [
  {
    icon: chartIcon,
    title: 'Wszystkie dane w jednym miejscu',
    text: 'Lekarz i pielęgniarka szybciej widzą dokumentację, status pacjenta i najważniejsze informacje potrzebne do działania.',
  },
  {
    icon: chartHandIcon,
    title: 'Szybsze decyzje medyczne',
    text: 'Wyniki badań, parametry życiowe i EWS są dostępne od ręki, więc personel nie traci czasu na szukanie danych.',
  },
  {
    icon: gearIcon,
    title: 'Integracja z HIS',
    text: 'SorBan współpracuje z obecnymi systemami szpitala i porządkuje przepływ informacji zamiast dokładać kolejny chaos.',
  },
  {
    icon: personIcon,
    title: 'Lepsza organizacja zespołu',
    text: 'Jasny obraz sytuacji na oddziale, mniej ręcznego przekazywania informacji i łatwiejsza współpraca między rolami.',
  },
]

const benefits = [
  {
    title: 'Czas do przyjęcia pacjenta',
    text: 'Pacjent szybciej trafia do procesu, a oddział lepiej kontroluje kolejkę, priorytety i obciążenie pracy.',
  },
  {
    title: 'Wyniki badań',
    text: 'Personel szybciej widzi wyniki badań i nie musi przełączać się między wieloma ekranami i systemami.',
  },
  {
    title: 'Komunikacja zespołu',
    text: 'Mniej telefonów, mniej pytań i mniej nieporozumień. Więcej konkretu dla całego personelu.',
  },
  {
    title: 'Pulpit użytkownika',
    text: 'Każda rola widzi to, czego potrzebuje do pracy, bez zbędnego przeklikiwania się przez system.',
  },
]

const workflow = [
  {
    no: '01',
    title: 'Pacjent trafia do właściwej ścieżki',
    text: 'Od razu widać priorytet, miejsce pobytu, status oraz kolejny krok w procesie obsługi.',
  },
  {
    no: '02',
    title: 'Lekarz szybciej podejmuje decyzje',
    text: 'Wyniki badań, parametry życiowe, EWS i dokumentacja są dostępne tam, gdzie faktycznie są potrzebne.',
  },
  {
    no: '03',
    title: 'Zespół działa na wspólnym obrazie',
    text: 'Zlecenia, zadania, obciążenie oddziału i komunikacja są widoczne w jednym, spójnym widoku.',
  },
]

const storyNotes = [
  'Czytelny obraz sytuacji na oddziale',
  'Szybszy dostęp do danych medycznych',
  'Mniej chaosu w codziennej pracy',
]

const ctaTags = ['Grafiki', 'Koordynacja', 'Dane pacjenta', 'Decyzje szybciej']

const heroTags = ['Grafiki pracy', 'Obsługa pacjenta', 'Wyniki i EWS']

const hospitalPhoto =
  'https://images.unsplash.com/photo-1584515933487-779824d29309?auto=format&fit=crop&w=1800&q=90'

let observer

onMounted(() => {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    document.querySelectorAll('.reveal').forEach((element) => element.classList.add('is-visible'))
    return
  }

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.14 },
  )

  document.querySelectorAll('.reveal').forEach((element) => observer.observe(element))
})

onBeforeUnmount(() => {
  observer?.disconnect()
})
</script>

<template>
  <div class="shell">
    <div class="ambient ambient-left"></div>
    <div class="ambient ambient-right"></div>
    <div class="grid-noise"></div>

    <header class="header">
      <a class="brand" href="#start">
        <span class="brand-dot"></span>
        <div>
          <strong>SORBAN</strong>
          <span>Program do zarządzania grafikiem w szpitalu</span>
        </div>
      </a>

      <nav class="nav">
        <a href="#o-systemie">O systemie</a>
        <a href="#korzysci">Korzyści</a>
        <a href="#kontakt">Kontakt</a>
      </nav>

      <a class="header-link" href="#kontakt">Umów demo</a>
    </header>

    <main>
      <section class="top-banner reveal">
        <div class="top-banner-copy">
          <span class="top-banner-kicker">Planowanie Grafików</span>
          <strong>SORBAN wspiera tworzenie grafików pracy i porządkuje organizację zespołu na oddziale.</strong>
          <div class="top-banner-line"></div>
        </div>

        <div class="top-banner-points">
          <span v-for="point in bannerPoints" :key="point">{{ point }}</span>
        </div>
      </section>

      <section id="start" class="hero">
        <div class="hero-copy reveal">
          <p class="eyebrow">System wspierający codzienną pracę SOR</p>
          <h1>
            Wszystko, co najważniejsze,
            <span>w jednym widoku oddziału.</span>
          </h1>
          <p class="lead">
            SorBan zbiera kluczowe dane o pacjencie, zleceniach, wynikach badań i pracy
            oddziału, aby personel szybciej podejmował decyzje i sprawniej prowadził opiekę.
          </p>

          <div class="hero-actions">
            <a class="button button-primary" href="#o-systemie">Zobacz system</a>
            <a class="button button-secondary" href="#korzysci">Poznaj korzyści</a>
          </div>

          <div class="hero-tags">
            <span v-for="tag in heroTags" :key="tag">{{ tag }}</span>
          </div>

          <div class="metrics">
            <article v-for="metric in heroMetrics" :key="metric.label">
              <strong>{{ metric.value }}</strong>
              <span>{{ metric.label }}</span>
            </article>
          </div>
        </div>

        <div class="hero-stage reveal">
          <video
            class="hero-video"
            :src="heroVideo"
            autoplay
            muted
            loop
            playsinline
            preload="metadata"
          ></video>

        </div>
      </section>

      <section class="marquee">
        <div class="marquee-track">
          <span v-for="item in marquee" :key="`a-${item}`">{{ item }}</span>
          <span v-for="item in marquee" :key="`b-${item}`">{{ item }}</span>
        </div>
      </section>

      <section id="o-systemie" class="story-section">
        <div class="story-copy reveal">
          <p class="eyebrow">O systemie</p>
          <h2>
            Jeden system,
            <span>mniej problemów na oddziale.</span>
          </h2>
          <p>
            SorBan został przygotowany po to, aby personel medyczny szybciej widział to,
            co najważniejsze: status pacjenta, wyniki badań, parametry życiowe, zlecenia
            oraz bieżące obciążenie oddziału.
          </p>

          <div class="story-notes">
            <span v-for="note in storyNotes" :key="note">{{ note }}</span>
          </div>
        </div>

        <div class="story-photo reveal">
          <img
            :src="hospitalPhoto"
            alt="Zespół medyczny podczas pracy w szpitalu"
            loading="lazy"
            decoding="async"
          />
        </div>
      </section>

      <section class="feature-grid">
        <article v-for="item in highlights" :key="item.title" class="feature-card reveal">
          <img :src="item.icon" alt="" />
          <h3>{{ item.title }}</h3>
          <p>{{ item.text }}</p>
        </article>
      </section>

      <section id="korzysci" class="benefits">
        <div class="section-head reveal">
          <p class="eyebrow">Korzyści systemu</p>
          <h2>Co konkretnie daje SorBan szpitalowi i personelowi.</h2>
          <div class="section-line"></div>
        </div>

        <div class="benefit-stack">
          <article
            v-for="(benefit, index) in benefits"
            :key="benefit.title"
            class="benefit-row reveal"
          >
            <span class="benefit-no">0{{ index + 1 }}</span>
            <div>
              <h3>{{ benefit.title }}</h3>
              <p>{{ benefit.text }}</p>
            </div>
          </article>
        </div>
      </section>

      <section class="cinema reveal">
        <div class="cinema-copy">
          <p class="eyebrow">Jak to wygląda w praktyce</p>
          <h2>Personel widzi najważniejsze informacje bez błądzenia po systemie.</h2>
          <p>
            SorBan zbiera kluczowe informacje w jednym miejscu. Dzięki temu lekarz,
            pielęgniarka i koordynator szybciej wiedzą, co dzieje się na oddziale i gdzie
            trzeba reagować.
          </p>
        </div>

        <video
          class="cinema-video"
          :src="panelVideo"
          autoplay
          muted
          loop
          playsinline
          preload="metadata"
        ></video>
      </section>

      <section class="workflow">
        <div class="section-head reveal">
          <p class="eyebrow">Przepływ pracy</p>
          <h2>Jak SorBan pomaga krok po kroku w codziennej pracy oddziału.</h2>
          <div class="section-line"></div>
        </div>

        <div class="workflow-grid">
          <article v-for="item in workflow" :key="item.no" class="workflow-card reveal">
            <span>{{ item.no }}</span>
            <h3>{{ item.title }}</h3>
            <p>{{ item.text }}</p>
          </article>
        </div>
      </section>

      <section id="kontakt" class="cta reveal">
        <p class="eyebrow">Kontakt</p>
        <h2>SorBan pomaga szybciej, łatwiej i bezpieczniej prowadzić SOR.</h2>
        <p>
          Program porządkuje pracę oddziału, poprawia dostęp do danych, ułatwia decyzje
          medyczne i wspiera organizację grafików pracy całego zespołu.
        </p>
        <div class="cta-actions">
          <a class="button button-primary" href="mailto:info@etrustmedical.com">
            info@etrustmedical.com
          </a>
          <a class="button button-dark" href="#start">Wróć na początek</a>
        </div>
        <div class="cta-strip">
          <span v-for="tag in ctaTags" :key="tag">{{ tag }}</span>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&family=Sora:wght@600;700;800&display=swap');

:global(body) {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(55, 112, 255, 0.18), transparent 24%),
    radial-gradient(circle at bottom right, rgba(15, 59, 160, 0.18), transparent 28%),
    #f3f7fd;
  color: #102348;
  font-family: 'Poppins', 'Segoe UI', sans-serif;
}

:global(#app) {
  width: 100%;
  min-height: 100vh;
  max-width: none;
  margin: 0;
  padding: 0;
}

.shell {
  --navy: #0b1b47;
  --navy-soft: #5f6f93;
  --blue: #2962ff;
  --blue-deep: #163ea8;
  --surface: rgba(255, 255, 255, 0.88);
  --surface-strong: rgba(255, 255, 255, 0.94);
  --line: rgba(11, 27, 71, 0.1);
  --shadow: 0 28px 70px rgba(10, 28, 81, 0.12);
  --shadow-soft: 0 18px 40px rgba(10, 28, 81, 0.08);
  position: relative;
  overflow: hidden;
  padding: 24px;
}

.ambient,
.grid-noise {
  position: fixed;
  pointer-events: none;
}

.ambient {
  border-radius: 999px;
  filter: blur(90px);
  opacity: 0.42;
  z-index: 0;
}

.ambient-left {
  top: 60px;
  left: -120px;
  width: 320px;
  height: 320px;
  background: rgba(71, 124, 255, 0.24);
}

.ambient-right {
  right: -140px;
  bottom: 40px;
  width: 320px;
  height: 320px;
  background: rgba(28, 107, 209, 0.18);
}

.grid-noise {
  inset: 0;
  z-index: 0;
  opacity: 0.05;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.4) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.4) 1px, transparent 1px);
  background-size: 24px 24px;
}

.header,
.top-banner,
.hero,
.marquee,
.story-section,
.feature-grid,
.benefits,
.cinema,
.workflow,
.cta {
  position: relative;
  z-index: 1;
  max-width: 1240px;
  margin-left: auto;
  margin-right: auto;
}

.header {
  position: sticky;
  top: 16px;
  z-index: 4;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  padding: 16px 22px;
  border: 1px solid rgba(255, 255, 255, 0.92);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(20px);
  box-shadow: var(--shadow-soft);
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  color: inherit;
  text-decoration: none;
}

.brand-dot {
  position: relative;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: linear-gradient(135deg, #1140db, #8ab6ff);
  box-shadow: 0 0 0 10px rgba(41, 98, 255, 0.08);
}

.brand-dot::after {
  content: '';
  position: absolute;
  inset: -6px;
  border-radius: inherit;
  border: 1px solid rgba(17, 64, 219, 0.14);
}

.brand strong,
.nav a,
.header-link,
.button,
.eyebrow,
.benefit-no {
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.brand strong {
  display: block;
  font-size: 0.94rem;
}

.brand span {
  display: block;
  color: var(--navy-soft);
  font-size: 0.78rem;
}

.nav {
  display: inline-flex;
  gap: 26px;
}

.nav a,
.header-link {
  color: var(--navy);
  font-size: 0.8rem;
  font-weight: 700;
  text-decoration: none;
}

.header-link {
  padding: 14px 20px;
  border-radius: 999px;
  background: linear-gradient(135deg, var(--navy), var(--blue-deep));
  color: #ffffff;
  box-shadow: 0 16px 28px rgba(22, 62, 168, 0.24);
}

.top-banner {
  position: relative;
  display: grid;
  grid-template-columns: 0.92fr 1.08fr;
  gap: 24px;
  margin-top: 26px;
  padding: 24px 26px;
  border-radius: 30px;
  border: 1px solid rgba(11, 27, 71, 0.08);
  background:
    radial-gradient(circle at top right, rgba(112, 166, 255, 0.24), transparent 30%),
    linear-gradient(135deg, #09183f 0%, #11307b 56%, #1c63d7 100%);
  box-shadow: var(--shadow);
  overflow: hidden;
}

.top-banner::before {
  content: '';
  position: absolute;
  left: -100px;
  bottom: -120px;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.16), transparent 70%);
  pointer-events: none;
}

.top-banner-copy {
  display: grid;
  gap: 10px;
  align-content: center;
}

.top-banner-kicker {
  color: #9dc2ff;
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.top-banner strong {
  color: #ffffff;
  font-family: 'Sora', 'Poppins', sans-serif;
  font-size: clamp(1.2rem, 2vw, 1.82rem);
  line-height: 1.3;
}

.top-banner-line,
.section-line {
  width: 96px;
  height: 4px;
  border-radius: 999px;
  background: linear-gradient(90deg, #ffffff, rgba(255, 255, 255, 0.12));
}

.top-banner-points {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-content: center;
  justify-content: flex-end;
}

.top-banner-points span {
  padding: 14px 16px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #ffffff;
  font-size: 0.82rem;
  font-weight: 500;
  backdrop-filter: blur(10px);
}

.hero {
  position: relative;
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  gap: 28px;
  align-items: stretch;
  min-height: calc(100vh - 180px);
  margin-top: 26px;
}

.hero-copy,
.hero-stage,
.story-copy,
.feature-card,
.benefit-row,
.cinema,
.workflow-card,
.cta {
  box-shadow: var(--shadow);
}

.hero-copy {
  position: relative;
  overflow: hidden;
  padding: 42px 38px;
  border-radius: 38px;
  background:
    radial-gradient(circle at top left, rgba(162, 196, 255, 0.22), transparent 24%),
    radial-gradient(circle at bottom right, rgba(146, 255, 216, 0.12), transparent 28%),
    linear-gradient(160deg, #081433 0%, #0e2668 54%, #1f5ee1 100%);
  color: #ffffff;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.hero-copy::before {
  content: '';
  position: absolute;
  inset: 1px;
  border-radius: 37px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  pointer-events: none;
}

.hero-copy::after {
  content: '';
  position: absolute;
  top: -120px;
  right: -80px;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.16), transparent 68%);
  pointer-events: none;
}

.eyebrow {
  margin: 0 0 16px;
  color: #9fc0ff;
  font-size: 0.78rem;
  font-weight: 800;
}

h1,
h2,
h3,
strong {
  margin: 0;
}

h1,
h2,
h3 {
  font-family: 'Sora', 'Poppins', sans-serif;
}

h1 {
  color: #ffffff;
  max-width: 9.5ch;
  font-size: clamp(2.5rem, 5.1vw, 4.35rem);
  line-height: 0.98;
  letter-spacing: -0.04em;
}

h1 span,
h2 span {
  color: #8eb2ff;
}

h2 {
  max-width: 14ch;
  color: var(--navy);
  font-size: clamp(2.3rem, 4.5vw, 4.2rem);
  line-height: 1.08;
}

h3 {
  color: var(--navy);
  font-size: 1.3rem;
  line-height: 1.2;
}

.lead,
.story-copy p,
.feature-card p,
.benefit-row p,
.cinema-copy p,
.workflow-card p,
.cta p {
  line-height: 1.72;
}

.lead {
  max-width: 50ch;
  margin-top: 20px;
  color: rgba(255, 255, 255, 0.82);
  font-size: 1rem;
}

.hero-actions,
.cta-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 26px;
}

.hero-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 18px;
}

.hero-tags span {
  padding: 10px 14px;
  border-radius: 999px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.16), rgba(255, 255, 255, 0.08));
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #ffffff;
  font-size: 0.78rem;
  font-weight: 600;
}

.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 54px;
  padding: 0 22px;
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 700;
  text-decoration: none;
}

.button-primary {
  background: linear-gradient(135deg, #9cc0ff, #ffffff);
  color: #08173b;
  box-shadow: 0 18px 28px rgba(255, 255, 255, 0.18);
}

.button-secondary {
  border: 1px solid rgba(255, 255, 255, 0.24);
  background: rgba(255, 255, 255, 0.08);
  color: #ffffff;
}

.button-dark {
  background: #0b1b47;
  color: #ffffff;
}

.metrics {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
  margin-top: 28px;
}

.metrics article {
  position: relative;
  padding: 16px 16px 0 0;
  border-top: 1px solid rgba(255, 255, 255, 0.18);
}

.metrics article::after {
  content: '';
  position: absolute;
  top: -1px;
  left: 0;
  width: 44px;
  height: 1px;
  background: linear-gradient(90deg, #ffffff, transparent);
}

.metrics strong {
  display: block;
  margin-bottom: 8px;
  color: #ffffff;
  font-size: 1.55rem;
}

.metrics span {
  color: rgba(255, 255, 255, 0.72);
}

.hero-stage {
  position: relative;
  min-height: 640px;
  overflow: hidden;
  border-radius: 38px;
  background: linear-gradient(180deg, rgba(10, 26, 98, 0.12), rgba(10, 26, 98, 0.05));
}

.hero-stage::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(7, 18, 58, 0.04), rgba(7, 18, 58, 0.22));
  pointer-events: none;
}

.hero-video,
.cinema-video {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
}

.marquee {
  margin-top: 18px;
  overflow: hidden;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: linear-gradient(90deg, #0d1d55, #12327f);
  box-shadow: var(--shadow-soft);
}

.marquee-track {
  display: flex;
  gap: 34px;
  width: max-content;
  padding: 16px 0;
  animation: marquee 22s linear infinite;
}

.marquee-track span {
  color: #8eb2ff;
  font-size: 0.82rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  white-space: nowrap;
}

.story-section,
.benefits,
.workflow {
  padding-top: 88px;
}

.story-section {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: 24px;
  align-items: stretch;
}

.story-copy {
  padding: 34px;
  border-radius: 34px;
  border: 1px solid rgba(11, 27, 71, 0.07);
  background:
    radial-gradient(circle at top right, rgba(113, 151, 255, 0.14), transparent 30%),
    rgba(255, 255, 255, 0.86);
}

.story-copy p {
  color: var(--navy-soft);
}

.story-notes {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 24px;
}

.story-notes span {
  padding: 10px 14px;
  border-radius: 999px;
  background: linear-gradient(180deg, #f4f8ff, #e9f1ff);
  border: 1px solid rgba(41, 98, 255, 0.12);
  color: var(--navy);
  font-size: 0.82rem;
  font-weight: 600;
}

.story-photo {
  position: relative;
  overflow: hidden;
  border-radius: 34px;
  box-shadow: var(--shadow);
}

.story-photo img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 18px;
  padding-top: 24px;
}

.feature-card {
  padding: 24px;
  border-radius: 28px;
  border: 1px solid rgba(11, 27, 71, 0.08);
  background: var(--surface-strong);
  transition:
    transform 0.28s ease,
    box-shadow 0.28s ease,
    border-color 0.28s ease;
}

.feature-card:nth-child(1),
.feature-card:nth-child(4) {
  background:
    radial-gradient(circle at top right, rgba(142, 178, 255, 0.18), transparent 26%),
    rgba(255, 255, 255, 0.94);
}

.feature-card:nth-child(2),
.feature-card:nth-child(3) {
  background:
    radial-gradient(circle at bottom left, rgba(185, 255, 225, 0.16), transparent 24%),
    rgba(255, 255, 255, 0.94);
}

.feature-card:hover {
  transform: translateY(-6px);
  border-color: rgba(41, 98, 255, 0.18);
  box-shadow: 0 26px 48px rgba(10, 28, 81, 0.14);
}

.feature-card img {
  width: 58px;
  height: 58px;
  padding: 12px;
  border-radius: 18px;
  background: #deebff;
}

.feature-card h3 {
  margin: 16px 0 12px;
}

.feature-card p,
.workflow-card p {
  color: var(--navy-soft);
}

.section-head {
  display: grid;
  gap: 8px;
  margin-bottom: 26px;
}

.benefit-stack {
  display: grid;
  gap: 14px;
}

.benefit-row {
  position: relative;
  overflow: hidden;
  display: grid;
  grid-template-columns: 92px 1fr;
  align-items: center;
  gap: 18px;
  padding: 20px 24px;
  border-radius: 26px;
  border: 1px solid rgba(11, 27, 71, 0.08);
  background: rgba(255, 255, 255, 0.9);
  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease;
}

.benefit-row::before {
  content: '';
  position: absolute;
  top: 18px;
  left: 0;
  bottom: 18px;
  width: 4px;
  border-radius: 999px;
  background: linear-gradient(180deg, var(--blue), #84b4ff);
}

.benefit-row:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-soft);
}

.benefit-no {
  color: var(--blue);
  font-size: 0.8rem;
  font-weight: 800;
}

.benefit-row h3 {
  font-size: clamp(1.25rem, 2.2vw, 1.95rem);
}

.benefit-row p {
  margin-top: 8px;
  color: var(--navy-soft);
}

.cinema {
  position: relative;
  overflow: hidden;
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: 24px;
  align-items: center;
  margin-top: 88px;
  padding: 30px;
  border-radius: 36px;
  background:
    radial-gradient(circle at top right, rgba(139, 193, 255, 0.16), transparent 26%),
    linear-gradient(135deg, #09183f 0%, #11307b 100%);
}

.cinema::after {
  content: '';
  position: absolute;
  top: -120px;
  right: -140px;
  width: 360px;
  height: 360px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(154, 196, 255, 0.14), transparent 68%);
  pointer-events: none;
}

.cinema-copy h2,
.cinema-copy p {
  color: #ffffff;
}

.cinema-copy p {
  max-width: 48ch;
  color: rgba(255, 255, 255, 0.74);
}

.cinema-video {
  min-height: 380px;
  border-radius: 28px;
  box-shadow: 0 22px 44px rgba(3, 11, 39, 0.22);
}

.workflow-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  align-items: start;
}

.workflow-card {
  padding: 26px;
  border-radius: 30px;
  border: 1px solid rgba(11, 27, 71, 0.08);
  background: rgba(255, 255, 255, 0.9);
  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease;
}

.workflow-card:nth-child(2) {
  transform: translateY(22px);
}

.workflow-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-soft);
}

.workflow-card:nth-child(2):hover {
  transform: translateY(16px);
}

.workflow-card span {
  display: inline-block;
  margin-bottom: 14px;
  color: var(--blue);
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.cta {
  position: relative;
  overflow: hidden;
  margin-top: 88px;
  margin-bottom: 48px;
  padding: 36px;
  border-radius: 34px;
  border: 1px solid rgba(11, 27, 71, 0.08);
  background:
    radial-gradient(circle at top right, rgba(116, 150, 255, 0.22), transparent 26%),
    linear-gradient(180deg, #ffffff 0%, #eef4ff 100%);
}

.cta::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -80px;
  width: 220px;
  height: 220px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(41, 98, 255, 0.12), transparent 72%);
  pointer-events: none;
}

.cta p {
  max-width: 60ch;
  color: var(--navy-soft);
}

.cta-strip {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 26px;
  padding-top: 20px;
  border-top: 1px solid rgba(11, 27, 71, 0.08);
}

.cta-strip span {
  padding: 10px 14px;
  border-radius: 999px;
  background: rgba(11, 27, 71, 0.06);
  color: var(--navy);
  font-size: 0.8rem;
  font-weight: 600;
}

.reveal {
  opacity: 0;
  transform: translateY(28px);
  transition:
    opacity 0.8s ease,
    transform 0.8s ease;
}

.reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}

@keyframes marquee {
  from {
    transform: translateX(0);
  }

  to {
    transform: translateX(-50%);
  }
}

@media (max-width: 1180px) {
  .hero,
  .top-banner,
  .story-section,
  .feature-grid,
  .cinema,
  .workflow-grid {
    grid-template-columns: 1fr;
  }

  .feature-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .metrics {
    grid-template-columns: 1fr;
  }

  .workflow-card:nth-child(2),
  .workflow-card:nth-child(2):hover {
    transform: none;
  }
}

@media (max-width: 860px) {
  .shell {
    padding: 16px;
  }

  .header {
    flex-wrap: wrap;
    border-radius: 28px;
  }

  .nav {
    order: 3;
    width: 100%;
    justify-content: space-between;
    gap: 14px;
  }

  h1 {
    max-width: none;
    font-size: clamp(2.25rem, 10vw, 3.5rem);
  }

  .hero,
  .hero-copy,
  .hero-stage {
    border-radius: 28px;
  }

  .hero-stage {
    min-height: 520px;
  }
}

@media (max-width: 640px) {
  .nav {
    display: none;
  }

  .header-link,
  .button {
    width: 100%;
  }

  .hero,
  .hero-copy,
  .hero-stage,
  .top-banner,
  .story-copy,
  .story-photo,
  .feature-card,
  .benefit-row,
  .cinema,
  .workflow-card,
  .cta {
    border-radius: 22px;
  }

  .hero-copy,
  .top-banner,
  .story-copy,
  .feature-card,
  .benefit-row,
  .cinema,
  .workflow-card,
  .cta {
    padding: 20px;
  }

  .benefit-row,
  .feature-grid {
    grid-template-columns: 1fr;
  }

}

@media (prefers-reduced-motion: reduce) {
  .reveal,
  .marquee-track {
    opacity: 1;
    transform: none;
    transition: none;
    animation: none;
  }
}
</style>
