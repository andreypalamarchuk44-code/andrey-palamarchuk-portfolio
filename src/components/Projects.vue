<template>
  <section class="projects" id="projects">
    <div class="container">

      <div class="projects-head">

        <div>
          <div class="section-kicker">
            {{ t.kicker }}
          </div>

          <h2 class="section-title">
            {{ t.title }}
          </h2>
        </div>

        <p class="projects-description">
          {{ t.description }}
        </p>

      </div>

      <div class="projects-grid">

        <article
          v-for="project in localizedProjects"
          :key="project.slug"
          class="project-card"
        >

          <div class="project-image">

            <img
              :src="project.image"
              :alt="project.title"
              loading="lazy"
            >

            <div class="project-overlay"></div>

          </div>

          <div class="project-body">

            <div class="project-top">

              <span class="project-tag">
                {{ t.projectLabel }}
              </span>

              <span class="project-number">
                {{ project.number }}
              </span>

            </div>

            <h3>
              {{ project.title }}
            </h3>

            <p>
              {{ project.description }}
            </p>

            <div
              class="tech-stack"
              :aria-label="t.techAria"
            >

              <span
                v-for="tech in project.tech"
                :key="tech"
              >
                {{ tech }}
              </span>

            </div>

            <a
              class="project-btn"
              :href="project.link"
              target="_blank"
              rel="noopener"
            >

              {{ t.button }}

              <i class="fa-solid fa-arrow-up-right-from-square"></i>

            </a>

          </div>

        </article>

      </div>

    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'

import p1 from '../assets/projects/p1.jpg'
import p2 from '../assets/projects/p2.jpg'
import p3 from '../assets/projects/p3.jpg'
import p4 from '../assets/projects/p4.jpg'
import p6 from '../assets/projects/p6.jpg'
import p5 from '../assets/projects/p5.jpg'

const props = defineProps({
  lang: {
    type: String,
    default: 'uk',
  },
})

const content = {
  uk: {
    kicker: 'Проєкти',
    title: 'Обрані роботи',
    description:
      'Добірка сучасних вебпроєктів, створених з акцентом на адаптивність, продуктивність, чистий дизайн та комфорт користувача.',
    projectLabel: 'Проєкт',
    techAria: 'Технології проєкту',
    button: 'Переглянути',
  },

  en: {
    kicker: 'Projects',
    title: 'Selected Projects',
    description:
      'A collection of modern websites focused on responsive layouts, performance, clean design and user experience.',
    projectLabel: 'Project',
    techAria: 'Project technologies',
    button: 'View Project',
  },
}

const projects = [
  {
    slug: 'apple-garden',
    number: '01',
    image: p1,

    tech: ['Vue', 'Vite', 'SCSS', 'GSAP'],

    link: 'https://app1e-garden.vercel.app/',

    uk: {
      title: 'Apple Garden',
      description:
        'Сучасний сайт для сімейного яблуневого господарства з мінімалістичним дизайном, плавними анімаціями та адаптивним інтерфейсом.',
    },

    en: {
      title: 'Apple Garden',
      description:
        'Modern website for a family apple farm featuring responsive design, smooth animations and clean UI.',
    },
  },

  {
    slug: 'fish-market',
    number: '02',
    image: p2,

    tech: ['Vue', 'Vite', 'CSS'],

    link: 'https://fish-market-orcin.vercel.app/',

    uk: {
      title: 'Fish Market',
      description:
        'Інтернет-магазин рибної продукції з сучасним каталогом, кошиком та повністю адаптивним дизайном.',
    },

    en: {
      title: 'Fish Market',
      description:
        'Modern fish market with responsive product catalog, shopping cart and clean interface.',
    },
  },

  {
    slug: 'mhp-gym',
    number: '03',
    image: p3,

    tech: ['Vue', 'Vite', 'SCSS', 'GSAP'],

    link: 'https://mhp-gym-rho.vercel.app/',

    uk: {
      title: 'MHP Gym',
      description:
        'Landing Page спортивного клубу з преміальним дизайном, анімаціями та сучасною адаптивною версткою.',
    },

    en: {
      title: 'MHP Gym',
      description:
        'Premium gym landing page with modern animations and responsive layout.',
    },
  },

  {
    slug: 'pink-pelikan',
    number: '04',
    image: p4,

    tech: ['Vue', 'Vite', 'SCSS'],

    link: 'https://pink-pelikan.vercel.app/',

    uk: {
      title: 'Pink Pelikan',
      description:
        'Сайт комплексу відпочинку з сучасною презентацією номерів, басейну, ресторану та розваг.',
    },

    en: {
      title: 'Pink Pelikan',
      description:
        'Modern resort website showcasing rooms, swimming pool, restaurant and entertainment.',
    },
  },

  {
    slug: 'happy-drop',
    number: '05',
    image: p6,

    tech: ['Vue', 'Vite', 'SCSS', 'GSAP'],

    link: 'https://happy-drop.vercel.app/',

    uk: {
      title: 'Happy Drop',
      description:
        'Промо-сайт із сучасною айдентикою, плавними переходами та акцентом на перше враження користувача.',
    },

    en: {
      title: 'Happy Drop',
      description:
        'Promo website with modern branding, smooth animations and premium presentation.',
    },
  },
  {
  slug: 'lucky-kayaks',
  number: '06',
  image: p5,
  tech: ['React', 'Vite', 'SCSS', 'JavaScript'],
  link: 'https://lucky-kayaks.vercel.app/',
  github: '',
 uk: {
  title: 'Lucky Kayaks',
  description:
    'Преміальний лендинг для сервісу оренди каяків та SUP-дошок із кінематографічною Hero-секцією, сучасними анімаціями та повністю адаптивним дизайном.',
},
en: {
  title: 'Lucky Kayaks',
  description:
    'A premium landing page for a kayak and SUP rental service featuring a cinematic hero section, modern animations, and a fully responsive design.',
},
},
]

const t = computed(() => content[props.lang] || content.uk)

const localizedProjects = computed(() =>
  projects.map(project => ({
    ...project,
    ...(project[props.lang] || project.uk),
  })),
)
</script>
<style scoped>
.projects {
  position: relative;
  padding: 140px 0;
}

.projects::before {
  content: "";
  position: absolute;
  left: -180px;
  top: 20%;
  width: 420px;
  height: 420px;
  background: rgba(139, 92, 246, .13);
  filter: blur(120px);
  pointer-events: none;
}

.projects-head {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 40px;
  margin-bottom: 46px;
}

.projects-head p {
  max-width: 590px;
  color: var(--muted);
  font-size: 17px;
  line-height: 1.75;
}

.projects-grid {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 28px;
}

.project-card {
  overflow: hidden;
  display: flex;
  flex-direction: column;
  border-radius: 28px;
  background: var(--card);
  border: 1px solid var(--line);
  backdrop-filter: blur(18px);
  transition: transform .35s ease, border-color .35s ease, background .35s ease;
  min-width: 0;
}

.project-card:hover {
  transform: translateY(-8px);
  border-color: rgba(139, 92, 246, .38);
  background: var(--card-strong);
}

.project-image {
  position: relative;
  overflow: hidden;
  aspect-ratio: 16 / 10;
  background: rgba(255, 255, 255, .04);
}

.project-image::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, transparent 45%, rgba(5, 7, 13, .38));
  pointer-events: none;
}

.project-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform .8s ease;
}

.project-card:hover .project-image img {
  transform: scale(1.06);
}

.project-body {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-width: 0;
  padding: clamp(22px, 2.5vw, 30px);
}

.project-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 14px;
}

.project-tag {
  color: #a78bfa;
  font-size: 13px;
  letter-spacing: 3px;
  text-transform: uppercase;
}

.project-number {
  color: rgba(255, 255, 255, .12);
  font-size: 58px;
  line-height: 1;
  font-weight: 900;
}

.project-body h3 {
  margin-bottom: 14px;
  font-size: clamp(26px, 4vw, 44px);
  line-height: 1.1;
  overflow-wrap: anywhere;
}

.project-body p {
  color: var(--muted);
  line-height: 1.75;
  margin-bottom: 24px;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 28px;
}

.tech-stack span {
  padding: 9px 14px;
  border-radius: 999px;
  background: rgba(139, 92, 246, .14);
  border: 1px solid rgba(139, 92, 246, .26);
  color: #ddd7ff;
  font-size: 13px;
}

.project-links {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: auto;
}

.project-links a,
.disabled-link {
  min-height: 46px;
  padding: 0 18px;
  border-radius: 14px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  font-size: 14px;
}

.project-links a {
  color: #fff;
  background: rgba(139, 92, 246, .18);
  border: 1px solid rgba(139, 92, 246, .38);
  transition: .3s ease;
}

.project-links a:hover {
  background: #8b5cf6;
  transform: translateY(-3px);
}

.disabled-link {
  color: rgba(255, 255, 255, .46);
  background: rgba(255, 255, 255, .04);
  border: 1px solid rgba(255, 255, 255, .08);
  cursor: not-allowed;
}

@media (max-width: 980px) {
  .projects-head {
    display: block;
    text-align: center;
  }

  .projects-head p {
    margin: 18px auto 0;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .projects {
    padding: 100px 0;
  }

  .project-image {
    aspect-ratio: 4 / 3;
  }

  .project-body {
    padding: 22px;
  }

  .project-number {
    font-size: 44px;
  }

  .project-links {
    display: grid;
    grid-template-columns: 1fr;
  }

  .project-links a,
  .disabled-link {
    width: 100%;
  }
}

@media (max-width: 420px) {
  .projects-grid {
    gap: 20px;
  }

  .project-card {
    border-radius: 22px;
  }

  .project-body {
    padding: 20px;
  }

  .project-top {
    align-items: flex-start;
  }

  .project-tag {
    letter-spacing: 2px;
  }

  .project-number {
    font-size: 38px;
  }

  .tech-stack span {
    padding: 8px 12px;
  }
}
</style>
