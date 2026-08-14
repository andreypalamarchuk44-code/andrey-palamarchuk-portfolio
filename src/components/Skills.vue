<template>
  <section class="skills" id="skills">
    <div class="container">
      <div class="section-kicker">
        {{ t.kicker }}
      </div>

      <div class="skills-head">
        <h2 class="section-title">
          Tech <span class="gradient-text">Stack</span>
        </h2>

        <p>
          {{ t.description }}
        </p>
      </div>

      <div class="skills-grid">
        <div
          v-for="skill in skills"
          :key="skill.name"
          class="skill-card"
          :class="{ big: skill.big }"
        >
          <div class="skill-logo" :class="skill.color">
            <i v-if="skill.icon" :class="skill.icon"></i>
            <span v-else>{{ skill.short }}</span>
          </div>

          <div>
            <h3>{{ skill.name }}</h3>
            <p>{{ t.cardText }}</p>
          </div>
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
    kicker: 'Мої навички',
    description:
      'Основний набір технологій, який використовую для розробки сучасних, адаптивних та стабільних вебінтерфейсів.',
    cardText: 'Використовую в роботі',
  },
  en: {
    kicker: 'My skills',
    description:
      'The main technology stack I use to build modern, responsive and stable web interfaces.',
    cardText: 'Used in my workflow',
  },
}

const skills = [
  { name: 'Vue', short: 'V', color: 'vue', big: true },
  { name: 'JavaScript', short: 'JS', color: 'js', big: true },
  { name: 'TypeScript', short: 'TS', color: 'ts', big: true },
  { name: 'SCSS', short: 'Sass', color: 'scss', big: true },
  { name: 'HTML', icon: 'fa-brands fa-html5', color: 'html' },
  { name: 'CSS', icon: 'fa-brands fa-css3-alt', color: 'css' },
  { name: 'Vite', icon: 'fa-solid fa-bolt', color: 'vite' },
  { name: 'Pinia', short: '🍍', color: 'pinia' },
  { name: 'GSAP', short: 'G', color: 'gsap' },
  { name: 'Git', icon: 'fa-brands fa-git-alt', color: 'git' },
  { name: 'React', icon: 'fa-brands fa-react', color: 'rgb(42, 145, 145)' },
  { name: 'Vercel', icon: 'fa-solid fa-square-caret-up', color: 'rgb(8, 8, 9)' },

]

const t = computed(() => content[props.lang] || content.uk)
</script>

<style scoped>
.skills{
    position:relative;
    overflow:hidden;
    padding:clamp(110px,12vw,170px) 0;
}
.skills::before{

content:"";

position:absolute;

left:-180px;

top:20%;

width:420px;

height:420px;

background:rgba(139,92,246,.14);

filter:blur(130px);

pointer-events:none;

}

.skills::after{

content:"";

position:absolute;

right:-180px;

bottom:5%;

width:360px;

height:360px;

background:rgba(59,130,246,.10);

filter:blur(120px);

pointer-events:none;

}

.skills-head {
  display: flex;
  justify-content: space-between;
  align-items:center;
  gap: 60px;
  margin-bottom: 36px;
}

.skills-head p {
  max-width: 600px;
  color: var(--muted);
  line-height: 1.9;
  font-size: 18px;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 24px;
}

.skill-card {
  grid-column: span 2;
  min-height: 150px;
  padding: clamp(22px, 2.2vw, 28px) clamp(20px, 2vw, 24px);
  border-radius: 26px;
  background: var(--card);
  border: 1px solid var(--line);
  display: flex;
  align-items: center;
  gap: 18px;
  transition: .35s ease;
  backdrop-filter: blur(14px);
  min-width: 0;
}

.skill-card.big {
  grid-column: span 3;
}

.skill-card:hover{

transform:

translateY(-8px)

scale(1.015);

border-color:

rgba(139,92,246,.45);

box-shadow:

0 24px 55px rgba(0,0,0,.28);

}

.skill-logo {
  width: 60px;
  height: 58px;
  flex: 0 0 58px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
  font-weight: 900;
}

.skill-card h3 {
  margin-bottom: 6px;
  font-size: clamp(19px, 2vw, 24px);
  font-weight: 650;
  overflow-wrap: anywhere;
}

.skill-card p {
  color: var(--muted-strong);
  font-size: 14px;
}

.vue {
  color: #22c55e;
  background: rgba(34, 197, 94, .14);
}

.js {
  color: #111827;
  background: #facc15;
}

.ts {
  color: #fff;
  background: #2563eb;
}

.scss {
  color: #ec4899;
  background: rgba(236, 72, 153, .14);
  font-family: cursive;
}

.html {
  color: #f97316;
  background: rgba(249, 115, 22, .14);
}

.css {
  color: #3b82f6;
  background: rgba(59, 130, 246, .14);
}

.vite,
.eslint {
  color: #a78bfa;
  background: rgba(139, 92, 246, .14);
}

.pinia {
  background: rgba(250, 204, 21, .14);
}

.gsap {
  color: #84cc16;
  background: rgba(132, 204, 22, .14);
}

.git {
  color: #f97316;
  background: rgba(249, 115, 22, .14);
}

.figma {
  color: #22c55e;
  background: rgba(34, 197, 94, .14);
}

@media (max-width: 1100px) {
  .skills-grid {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }

  .skill-card,
  .skill-card.big {
    grid-column: span 2;
  }
}

@media (max-width: 760px) {
  .skills {
    padding: 100px 0;
  }

  .skills-head {
    display: block;
    text-align: center;
  }

  .skills-head p {
    margin: 18px auto 0;
    font-size: 16px;
  }

  .skills-grid {
    grid-template-columns: 1fr;
  }

  .skill-card,
  .skill-card.big {
    grid-column: span 1;
    min-height: auto;
  }
}

@media (max-width: 420px) {
  .skill-card {
    align-items: flex-start;
    padding: 20px;
    gap: 14px;
  }

  .skill-logo {
    width: 50px;
    height: 50px;
    flex-basis: 50px;
    font-size: 20px;
  }
}

@media (max-width: 340px) {
  .skill-card {
    flex-direction: column;
  }
}
</style>
