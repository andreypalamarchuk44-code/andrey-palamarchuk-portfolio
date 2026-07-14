<template>
  <section class="hero" id="hero">
    <div class="hero-video" aria-hidden="true">
      <video autoplay muted loop playsinline preload="metadata">
        <source src="/fire.mp4" type="video/mp4" />
      </video>
    </div>

    <div class="container">
      <div class="hero-content">
        <p class="small-title">
          {{ t.kicker }}
        </p>

        <h1>
          {{ t.titleStart }}
          <span>{{ t.titleAccent }}</span>
          {{ t.titleEnd }}
        </h1>

        <p class="description">
          {{ t.description }}
        </p>

        <div class="buttons">
          <a href="#projects" class="main-btn" @click.prevent="scrollTo('projects')">
            {{ t.primary }}
          </a>

          <a href="#contact" class="second-btn" @click.prevent="scrollTo('contact')">
            {{ t.secondary }}
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  lang: {
    type: String,
    default: 'uk',
  },
})

const content = {
  uk: {
    kicker: 'Веб Розробник',
    titleStart: 'Створюю',
    titleAccent: 'сучасні',
    titleEnd: 'сайти',
    description:
      'Розробляю адаптивні вебінтерфейси на Vue з чистою структурою, плавними анімаціями та зрозумілою логікою для користувача.',
    primary: 'Переглянути проєкти',
    secondary: 'Зв’язатися',
  },
  en: {
    kicker: 'Web Developer',
    titleStart: 'Creating',
    titleAccent: 'modern',
    titleEnd: 'websites',
    description:
      'I build responsive Vue interfaces with clean structure, smooth animations and clear user-focused logic.',
    primary: 'View projects',
    secondary: 'Contact me',
  },
}

const t = computed(() => content[props.lang] || content.uk)

const scrollTo = id => {
  document.getElementById(id)?.scrollIntoView({
    behavior: 'smooth',
  })
}
</script>

<style scoped>
.hero {
  position: relative;
  width: 100vw;
  max-width: 100vw;
  min-height: 100dvh;
  margin-left: calc(50% - 50vw);
  margin-right: calc(50% - 50vw);

  display: flex;
  align-items: center;
  justify-content: center;

  padding: clamp(110px, 12vh, 150px) 0 clamp(70px, 8vh, 100px);
  overflow: hidden;
  isolation: isolate;
}

.hero-video {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  overflow: hidden;
}

.hero-video video {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  filter: brightness(.38) saturate(1.1);
  pointer-events: none;
}
.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;

  background:
    radial-gradient(
      circle at 15% 40%,
      rgba(139, 92, 246, .28),
      transparent 38%
    ),
    radial-gradient(
      circle at 90% 10%,
      rgba(59, 130, 246, .12),
      transparent 32%
    ),
    linear-gradient(
      90deg,
      rgba(5, 7, 13, .96),
      rgba(5, 7, 13, .72),
      rgba(5, 7, 13, .88)
    );
}

.container {
  position: relative;
  z-index: 2;
  width: min(100% - 32px, var(--container));
  margin-inline: auto;
}

.hero-content {
  max-width: 820px;
}
.small-title {
  color: #a78bfa;
  letter-spacing: 4px;
  text-transform: uppercase;
  margin-bottom: 20px;
  font-size: 14px;
}

.hero h1 {
  font-size: clamp(46px, 9vw, 110px);
  line-height: .96;
  margin-bottom: 28px;
  font-weight: 900;
  letter-spacing: -4px;
  overflow-wrap: anywhere;
}

.hero h1 span {
  display: block;
  color: #8b5cf6;
}

.description {
  color: #c7c7d1;
  line-height: 1.8;
  max-width: 620px;
  margin-bottom: 40px;
  font-size: 18px;
}

.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.main-btn,
.second-btn {
  min-height: 54px;
  padding: 0 30px;
  border-radius: 999px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  font-size: 16px;
  transition: .3s ease;
}

.main-btn {
  background: #7c3aed;
  color: #fff;
  border: 1px solid #7c3aed;
}

.main-btn:hover {
  transform: translateY(-4px);
  box-shadow: 0 0 30px rgba(124, 58, 237, .65);
}

.second-btn {
  color: #fff;
  border: 1px solid rgba(255, 255, 255, .18);
  background: rgba(255, 255, 255, .04);
}

.second-btn:hover {
  transform: translateY(-4px);
  border-color: rgba(139, 92, 246, .4);
  background: rgba(139, 92, 246, .12);
}

@media (max-width: 700px) {
  .hero {
    width: 100vw;
    max-width: 100vw;
    min-height: 100svh;
    margin-left: calc(50% - 50vw);
    margin-right: calc(50% - 50vw);
    padding: 108px 0 64px;
  }

  .hero-video {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
  }

  .hero-video video {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .hero::before {
    background:
      radial-gradient(circle at left top, rgba(124, 58, 237, .22), transparent 26rem),
      linear-gradient(
        180deg,
        rgba(5, 7, 13, .82),
        rgba(5, 7, 13, .64),
        rgba(5, 7, 13, .9)
      );
  }

  .small-title {
    letter-spacing: 3px;
  }

  .hero h1 {
    font-size: clamp(42px, 13vw, 68px);
    letter-spacing: -2px;
  }

  .description {
    font-size: 16px;
    line-height: 1.7;
  }

  .buttons {
    flex-direction: column;
  }

  .main-btn,
  .second-btn {
    width: 100%;
  }
}

@media (max-width: 420px) {
  .hero {
    padding-top: 100px;
  }

  .small-title {
    font-size: 12px;
    letter-spacing: 2px;
    margin-bottom: 16px;
  }

  .hero h1 {
    font-size: clamp(39px, 12.5vw, 52px);
    margin-bottom: 22px;
  }

  .description {
    margin-bottom: 30px;
  }

  .main-btn,
  .second-btn {
    min-height: 50px;
    padding: 0 22px;
    font-size: 15px;
  }
}

@media (max-height: 650px) and (orientation: landscape) {
  .hero {
    min-height: auto;
    padding: 96px 0 54px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hero-video video {
    display: none;
  }
}
</style>
