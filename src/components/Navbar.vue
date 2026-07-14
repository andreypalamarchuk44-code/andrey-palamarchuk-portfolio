<template>
  <header
    class="navbar"
    :class="{ 'is-open': isOpen }"
  >
    <a
      href="#hero"
      class="logo"
      @click="closeMenu"
    >
      ANDREY PALAMARCHUK
    </a>

    <nav
      class="nav-links"
      :aria-label="t.aria.nav"
    >
      <a
        v-for="item in t.links"
        :key="item.href"
        :href="item.href"
        @click="closeMenu"
      >
        {{ item.label }}
      </a>
    </nav>

    <div class="nav-actions">
      <button
        class="language-btn"
        type="button"
        :aria-label="t.aria.language"
        @click="$emit('toggle-language')"
      >
        {{ lang === 'uk' ? 'EN' : 'UA' }}
      </button>

      <button
        class="menu-btn"
        type="button"
        :class="{ active: isOpen }"
        :aria-label="t.aria.menu"
        :aria-expanded="isOpen"
        @click="toggleMenu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>
  </header>

  <Teleport to="body">
    <Transition name="burger">
      <aside
        v-if="isOpen"
        class="burger-overlay"
        role="dialog"
        aria-modal="true"
        :aria-label="t.aria.menu"
      >
        <div class="burger-overlay__content">
          <nav
            class="burger-links"
            :aria-label="t.aria.nav"
          >
            <a
              v-for="item in t.links"
              :key="item.href"
              :href="item.href"
              @click="closeMenu"
            >
              {{ item.label }}
            </a>
          </nav>

          <DeveloperCore :lang="lang" />
        </div>
      </aside>
    </Transition>
  </Teleport>
</template>
<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import DeveloperCore from './DeveloperCore.vue'

const props = defineProps({
  lang: {
    type: String,
    default: 'uk',
  },
})

defineEmits(['toggle-language'])

const isOpen = ref(false)

const content = {
  uk: {
    links: [
      { label: 'Про мене', href: '#about' },
      { label: 'Навички', href: '#skills' },
      { label: 'Проєкти', href: '#projects' },
      { label: 'Контакти', href: '#contact' },
    ],
    aria: {
      nav: 'Головна навігація',
      language: 'Змінити мову на англійську',
      menu: 'Відкрити або закрити меню',
    },
  },
  en: {
    links: [
      { label: 'About', href: '#about' },
      { label: 'Skills', href: '#skills' },
      { label: 'Projects', href: '#projects' },
      { label: 'Contact', href: '#contact' },
    ],
    aria: {
      nav: 'Main navigation',
      language: 'Switch language to Ukrainian',
      menu: 'Open or close menu',
    },
  },
}

const t = computed(() => content[props.lang] || content.uk)

const closeMenu = () => {
  isOpen.value = false
}

const toggleMenu = () => {
  isOpen.value = !isOpen.value
}

const handleKeydown = event => {
  if (event.key === 'Escape') {
    closeMenu()
  }
}

const handleResize = () => {
  if (window.innerWidth > 920) {
    closeMenu()
  }
}

watch(isOpen, value => {
  document.body.classList.toggle('menu-open', value)
})

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  window.addEventListener('resize', handleResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleKeydown)
  window.removeEventListener('resize', handleResize)
  document.body.classList.remove('menu-open')
})
</script>

<style scoped>
.navbar {
  position: fixed;
  inset: 0 0 auto;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 28px;
  min-height: 82px;
  padding: clamp(14px, 2.2vw, 22px) max(18px, 8%);
  background: rgba(5,7,13,.65);
  border-bottom: 1px solid rgba(255, 255, 255, .08);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  box-shadow: 0 12px 40px rgba(0,0,0,.22);
}
.burger-overlay {
  position: fixed;

  /* Висота твоєї шапки */
  top: 72px;
  right: 0;
  bottom: 0;
  left: 0;

  z-index: 1000;

  overflow-y: auto;

  padding:
    28px
    16px
    30px;

  background:
    radial-gradient(
      circle at 50% 55%,
      rgb(91 33 182 / 14%),
      transparent 55%
    ),
    #050713;

  overscroll-behavior: contain;
}

.burger-overlay__content {
  width: 100%;
  max-width: 430px;

  margin: 0 auto;
}

.burger-links {
  display: flex;
  flex-direction: column;

  gap: 22px;

  margin-bottom: 30px;
}

.burger-links a {
  color: #f5f3ff;

  font-size: 29px;
  font-weight: 650;
  line-height: 1;

  text-decoration: none;
}

.burger-links a:hover {
  color: #a78bfa;
}

/* Анімація відкриття бургер-меню */
.burger-enter-active,
.burger-leave-active {
  transition:
    opacity 240ms ease,
    transform 240ms ease;
}

.burger-enter-from,
.burger-leave-to {
  opacity: 0;
  transform: translateY(-12px);
}

@media (min-width: 921px) {
  .burger-overlay {
    display: none;
  }
}


.logo {
  position: relative;
  z-index: 3;
  color: #fff;
  font-size: clamp(16px, 2vw, 22px);
  line-height: 1.2;
  font-weight: 800;
  letter-spacing: 2px;
  text-decoration: none;
  max-width: min(56vw, 430px);
  overflow-wrap: anywhere;
  white-space: normal;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: clamp(18px, 2.4vw, 34px);
  min-width: 0;
}

.nav-links a {
  position: relative;
  color: rgba(255, 255, 255, .84);
  font-size: 15px;
  text-decoration: none;
  transition: color .3s ease;
}

.nav-links a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -8px;
  width: 100%;
  height: 2px;
  background: #8b5cf6;
  transform: scaleX(0);
  transform-origin: right;
  transition: transform .3s ease;
}

.nav-links a:hover {
  color: #fff;
}

.nav-links a:hover::after {
  transform: scaleX(1);
  transform-origin: left;
}

.nav-actions {
  position: relative;
  z-index: 3;
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 0 0 auto;
}

.language-btn,
.menu-btn {
  border: 1px solid rgba(255, 255, 255, .12);
  background: rgba(255, 255, 255, .045);
  color: #fff;
  cursor: pointer;
}

.language-btn {
  min-width: 52px;
  height: 42px;
  padding: 0 14px;
  border-radius: 999px;
  font-size: 14px;
  font-weight: 800;
  letter-spacing: 1px;
  transition: .3s ease;
}

.language-btn:hover {
  border-color: rgba(139, 92, 246, .55);
  background: rgba(139, 92, 246, .18);
}

.menu-btn {
  display: none;
  width: 44px;
  height: 42px;
  border-radius: 14px;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 5px;
}

.menu-btn span {
  width: 20px;
  height: 2px;
  border-radius: 999px;
  background: #fff;
  transition: .3s ease;
}

.menu-btn.active span:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}

.menu-btn.active span:nth-child(2) {
  opacity: 0;
}

.menu-btn.active span:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}
.burger-menu {
  position: fixed;
  top: 70px;
  right: 0;
  bottom: 0;
  left: 0;

  z-index: 90;

  overflow-y: auto;

  padding: 24px 16px 30px;

  background: #050814;
}

/* .burger-menu__inner {
  width: 100%;
  max-width: 420px;

  margin: 0 auto;
} */

.burger-menu__links {
  display: flex;
  flex-direction: column;

  gap: 18px;

  margin-bottom: 28px;
}

.burger-menu__links a {
  color: #f5f5f7;

  font-size: 28px;
  font-weight: 650;

  text-decoration: none;
}

.burger-enter-active,
.burger-leave-active {
  transition:
    opacity 250ms ease,
    transform 250ms ease;
}

.burger-enter-from,
.burger-leave-to {
  opacity: 0;

  transform: translateY(-12px);
}

@media (min-width: 921px) {
  .burger-menu {
    display: none;
  }
}

@media (max-width: 1100px) {
  .navbar {
    gap: 18px;
    padding-left: 5%;
    padding-right: 5%;
  }
}
@media (max-width: 920px) {
  .navbar {
    min-height: 76px;
    padding: 16px max(16px, 5%);
    width: 100%;
    max-width: 100%;
    box-sizing: border-box;
  }

  .menu-btn {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;

    width: 100%;
    max-width: 100%;
    box-sizing: border-box;

    min-height: 100dvh;

    padding:
      calc(104px + env(safe-area-inset-top))
      24px
      calc(36px + env(safe-area-inset-bottom))
      24px;

    display: flex;
    flex-direction: column;
    align-items: flex-start;
    justify-content: flex-start;
    gap: 24px;

    background: rgba(5, 7, 13, .96);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);

    pointer-events: none;
    visibility: hidden;
    opacity: 0;

    transform: none;
    clip-path: inset(0 0 0 100%);

    transition:
      clip-path .35s ease,
      opacity .25s ease,
      visibility .35s ease;

    overflow-y: auto;
    overflow-x: hidden;
    z-index: 2;
  }

  .navbar.is-open .nav-links {
    pointer-events: auto;
    visibility: visible;
    opacity: 1;
    clip-path: inset(0 0 0 0);
  }

  .nav-links a {
    font-size: 28px;
    font-weight: 700;
  }
}

@media (max-width: 480px) {
  .navbar {
    gap: 10px;
    min-height: 72px;
    padding-left: 14px;
    padding-right: 14px;
  }

  .logo {
    max-width: 58vw;
    font-size: 14px;
    letter-spacing: 1px;
  }

  .nav-actions {
    gap: 8px;
  }

  .language-btn {
    min-width: 46px;
    height: 40px;
    padding: 0 10px;
    font-size: 13px;
  }

  .menu-btn {
    width: 42px;
    height: 40px;
  }

  .nav-links a {
    font-size: clamp(24px, 8vw, 30px);
  }
}

@media (max-width: 360px) {
  .logo {
    max-width: 170px;
    font-size: 13px;
  }
}
:global(html),
:global(body),
:global(#app) {
  width: 100%;
  max-width: 100%;
  overflow-x: clip;
}

:global(body.menu-open) {
  overflow: hidden;
}
</style>
