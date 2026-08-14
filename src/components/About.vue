<template>
  <section class="about" id="about">
    <div class="container">
      <div class="section-kicker">
        {{ t.kicker }}
      </div>

      <div class="about-main">
        <div class="about-text">
          <h2 class="section-title">
            {{ t.title }}
            <span class="gradient-text">{{ t.titleAccent }}</span>
          </h2>

          <p>
            {{ t.description }}
          </p>

          <div class="feature-grid">
            <div
              v-for="feature in t.features"
              :key="feature.title"
              class="feature-card"
            >
              <div class="feature-icon" :class="feature.color">
                <i :class="feature.icon"></i>
              </div>
              <h3>{{ feature.title }}</h3>
              <span>{{ feature.text }}</span>
            </div>
          </div>
        </div>

        <div class="about-visual">
          <div class="browser">
            <div class="browser-top">
              <span></span>
              <span></span>
              <span></span>
            </div>

            <div class="browser-content">
              <div class="code-line purple">const developer = {</div>

              <div class="code-line">
                &nbsp;&nbsp;name:
                <span>"Andrey"</span>,
              </div>

              <div class="code-line">
                &nbsp;&nbsp;role:
                <span>"Web Developer"</span>,
              </div>

              <div class="code-line">
                &nbsp;&nbsp;stack:
                <span>["JavaScript", "Vue", "Vite", "Css", "React"]
                </span>
              </div>

              <div class="code-line">
                &nbsp;&nbsp;focus:
                <span>"Clean UI"</span>
              </div>

              <div class="code-line purple">}</div>

              <div class="social-links">
                <a
                  href="https://www.instagram.com/anjeyanjeyanjey/"
                  class="social-btn instagram"
                  target="_blank"
                  rel="noopener"
                  aria-label="Instagram"
                >
                  <i class="fa-brands fa-instagram"></i>
                </a>

                <a
                  href="https://t.me/HappyDrop_Store"
                  class="social-btn telegram"
                  target="_blank"
                  rel="noopener"
                  aria-label="Telegram"
                >
                  <i class="fa-brands fa-telegram"></i>
                </a>
              </div>
            </div>
          </div>

          <div class="floating-tags" aria-label="Technology stack">
            <span>Vue</span>
            <span>Vite</span>
            <span>SCSS</span>
            <span>GSAP</span>
            <span>JS</span>
            <span>Html</span>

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
    kicker: 'Про мене',
    title: 'Створюю сучасні',
    titleAccent: 'вебінтерфейси',
    description:
      'Я веброзробник, який спеціалізується на створенні адаптивних сайтів та вебзастосунків. Моя мета, створювати швидкі, зрозумілі та зручні продукти для користувачів.',
    features: [
      {
        title: 'Frontend',
        text: 'Розробка інтерфейсів',
        icon: 'fa-solid fa-code',
        color: 'violet',
      },
      {
        title: 'Проєкти',
        text: 'Сайти та вебзастосунки',
        icon: 'fa-solid fa-folder',
        color: 'green',
      },
      {
        title: 'Клієнти',
        text: 'Зручність і результат',
        icon: 'fa-solid fa-user',
        color: 'blue',
      },
      {
        title: 'Якість',
        text: 'Швидкість і стабільність',
        icon: 'fa-solid fa-bolt',
        color: 'orange',
      },
    ],
  },
  en: {
    kicker: 'About me',
    title: 'I create modern',
    titleAccent: 'web interfaces',
    description:
      'I am a Web Developer focused on responsive websites and web applications. My goal is to make products fast, clear and comfortable for users.',
    features: [
      {
        title: 'Frontend',
        text: 'Interface development',
        icon: 'fa-solid fa-code',
        color: 'violet',
      },
      {
        title: 'Projects',
        text: 'Websites and apps',
        icon: 'fa-solid fa-folder',
        color: 'green',
      },
      {
        title: 'Clients',
        text: 'Usability and results',
        icon: 'fa-solid fa-user',
        color: 'blue',
      },
      {
        title: 'Quality',
        text: 'Speed and stability',
        icon: 'fa-solid fa-bolt',
        color: 'orange',
      },
    ],
  },
}

const t = computed(() => content[props.lang] || content.uk)
</script>

<style scoped>
.about{
    position:relative;
    overflow:hidden;
    padding:clamp(110px,12vw,170px) 0;
}
.about::before{

content:"";

position:absolute;

top:5%;

right:-120px;

width:420px;

height:420px;

background:rgba(139,92,246,.18);

filter:blur(130px);

pointer-events:none;

}

.about::after{

content:"";

position:absolute;

left:-160px;

bottom:0;

width:320px;

height:320px;

background:rgba(59,130,246,.10);

filter:blur(120px);

pointer-events:none;

}


.about-main {
  display: grid;
grid-template-columns:

minmax(320px,.9fr)

minmax(420px,1.1fr);
  gap: clamp(42px, 5vw, 70px);
  align-items: center;
}

.about-text,
.about-visual {
  min-width: 0;
}

.about-text p {
  max-width: 620px;
  margin-top: 24px;
  color: var(--muted);
  line-height: 1.85;
  font-size: 18px;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 24px;
  margin-top: 42px;
}

.feature-card {
  min-height: 126px;
}

.feature-icon {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 14px;
  font-size: 20px;
  border: 1px solid rgba(255, 255, 255, .1);
}

.feature-icon.violet {
  color: #8b5cf6;
  background: rgba(139, 92, 246, .12);
}

.feature-icon.green {
  color: #22c55e;
  background: rgba(34, 197, 94, .12);
}

.feature-icon.blue {
  color: #3b82f6;
  background: rgba(59, 130, 246, .12);
}

.feature-icon.orange {
  color: #f59e0b;
  background: rgba(245, 158, 11, .12);
}

.feature-card h3 {
  margin-bottom: 6px;
  font-size: 23px;
  line-height: 1.2;
}

.feature-card span {
  color: var(--muted-strong);
  font-size: 14px;
  line-height: 1.5;
}

.about-visual {
  position: relative;
}

.browser {
  background: rgba(255, 255, 255, .04);
  border: 1px solid rgba(255, 255, 255, .1);
  border-radius: 28px;
  overflow: hidden;
  backdrop-filter: blur(20px);
box-shadow:

0 30px 80px rgba(0,0,0,.35),

0 0 70px rgba(139,92,246,.14);
}

.browser-top {
  height: 62px;
  border-bottom: 1px solid rgba(255, 255, 255, .08);
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 24px;
}

.browser-top span {
  width: 14px;
  height: 14px;
  border-radius: 50%;
}

.browser-top span:nth-child(1) {
  background: #ef4444;
}

.browser-top span:nth-child(2) {
  background: #eab308;
}

.browser-top span:nth-child(3) {
  background: #22c55e;
}

.browser-content {
  position: relative;
  min-height: 320px;
  padding: 42px 150px 42px 42px;
  overflow: hidden;
}

.code-line {
  font-family: "Fira Code", "Courier New", monospace;
  color: #d1d5db;
  font-size: 18px;
  overflow-wrap: anywhere;
  white-space: nowrap;
  line-height:2;
  
}

.code-line span {
  color: #7ddc45;
}

.code-line.purple {
  color: #a78bfa;
}

.social-links {
  position: absolute;
  right: 34px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.social-btn {
  width: 78px;
  height: 78px;
  border-radius: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  font-size: 34px;
  background: rgba(139, 92, 246, .08);
  border: 1px solid rgba(139, 92, 246, .35);
  transition: .35s ease;
}
.social-btn:hover{

transform:

translateX(-6px)

translateY(-3px)

scale(1.05);

}

.social-btn.instagram {
  color: #ec4899;
}

.social-btn.telegram {
  color: #3b82f6;
}

.social-btn:hover {
  transform: translateX(-6px) scale(1.06);
  box-shadow: 0 14px 36px rgba(139, 92, 246, .32);
}

.floating-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 24px;
}

.floating-tags span {
  padding: 10px 18px;
  border-radius: 999px;
  background: rgba(139, 92, 246, .14);
  border: 1px solid rgba(139, 92, 246, .26);
  color: #ddd7ff;
  font-size: 14px;
  transition: .3s ease;
}

.floating-tags span:hover {
  transform: translateY(-4px);
  background: rgba(139, 92, 246, .24);
}

@media(max-width:1100px){

.about-main{

grid-template-columns:1fr;

gap:70px;

}

.about-text{

text-align:center;

max-width:760px;

margin:auto;

}

.about-text p{

margin-inline:auto;

}

}

@media (max-width: 820px) {
  .about {
    padding: 100px 0;
  }

  .about-text {
    text-align: center;
    margin: 0 auto;
  }

  .about-text p {
    margin-left: auto;
    margin-right: auto;
    font-size: 16px;
  }

  .feature-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .feature-icon {
    margin-left: auto;
    margin-right: auto;
  }
}

@media (max-width: 640px) {
  .browser-content {
    min-height: 360px;
    padding: 32px 24px 118px;
  }

  .code-line {
    font-size: 15px;
    white-space: normal;
  }

  .social-links {
    left: 24px;
    right: auto;
    top: auto;
    bottom: 24px;
    transform: none;
    flex-direction: row;
  }

  .social-btn {
    width: 58px;
    height: 58px;
    border-radius: 15px;
    font-size: 26px;
  }

  .floating-tags {
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .feature-grid {
    grid-template-columns: 1fr;
    gap: 14px;
  }

  .feature-card {
    min-height: auto;
    padding: 22px;
    border-radius: 18px;
    background: rgba(255, 255, 255, .035);
    border: 1px solid rgba(255, 255, 255, .08);
  }

  .browser {
    border-radius: 22px;
  }

  .browser-top {
    height: 54px;
    padding: 0 18px;
  }

  .browser-content {
    min-height: 330px;
    padding: 26px 18px 108px;
  }

  .code-line {
    font-size: 14px;
    line-height: 1.75;
  }

.social-links{

position:static;

margin-top:28px;

justify-content:center;

flex-direction:row;

transform:none;

}
}

@media(max-width:360px){

.browser{

border-radius:24px;

}

.browser-content{

padding:24px 18px 100px;

}

.social-btn{

width:52px;

height:52px;

font-size:22px;

}

}
</style>
