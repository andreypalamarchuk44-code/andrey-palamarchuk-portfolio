<template>
  <section class="final-mission" id="final">

    <!-- Background -->
    <div class="bg-grid"></div>
    <div class="bg-glow"></div>
    <div class="bg-noise"></div>
    <div class="bg-scan"></div>

    <div class="container">

      <div class="mission">

        <!-- SYSTEM -->
        <div class="system-status">
          <span class="status-dot"></span>

          <span>
            {{ t.system }}
          </span>
        </div>

        <!-- BIG TITLE -->
        <h2
    class="mission-title"
  v-html="t.title.replace(/\n/g, '<br>')"
            ></h2>

        <!-- DESCRIPTION -->
    <div class="mission-description">
  <p>{{ displayedText1 }}</p>
  <p>{{ displayedText2 }}</p>
</div>

        <!-- BUTTON -->
        <a
          href="#contact"
          class="start-button"
        >
          <span>
            ▶ {{ t.button }}
          </span>

          <div class="button-glow"></div>
        </a>

        <!-- CONTACTS -->
        <div class="quick-links">

          <a
            href="mailto:andreypalamarchuk44@gmail.com"
          >
            Email
          </a>

          <span></span>

          <a
            href="https://t.me/HappyDrop_Store"
            target="_blank"
            rel="noopener"
          >
            Telegram
          </a>

        </div>

      </div>

    </div>

  </section>
</template>
<script setup>
import { computed, ref, onMounted, watch } from 'vue'

const props = defineProps({
  lang: {
    type: String,
    default: 'uk',
  },
})

const content = {
  uk: {
    system: 'СИСТЕМА ГОТОВА',

    title: 'ГОТОВІ ДО\nНОВОЇ МІСІЇ?',

    text1:
      'Ви вже побачили, як я створюю сучасні інтерфейси та вебсайти.',

    text2:
      'Тепер давайте створимо проєкт, який запам’ятається вашим клієнтам.',

    button: 'РОЗПОЧАТИ ПРОЄКТ',
  },

  en: {
    system: 'SYSTEM ONLINE',

    title: 'READY FOR THE\nNEXT MISSION?',

    text1:
      "You've seen how I build modern interfaces and websites.",

    text2:
      "Now let's build a project your clients will remember.",

    button: 'INITIALIZE PROJECT',
  },
}

const t = computed(() => content[props.lang] || content.uk)

/* =====================================
   TYPEWRITER
===================================== */

const displayedText1 = ref('')
const displayedText2 = ref('')

let timer1 = null
let timer2 = null

function typeWriter(text, target, speed = 35) {
  target.value = ''

  let index = 0

  return setInterval(() => {
    if (index < text.length) {
      target.value += text[index]
      index++
    } else {
      clearInterval(timer1)
      clearInterval(timer2)
    }
  }, speed)
}

function startTyping() {
  clearInterval(timer1)
  clearInterval(timer2)

  displayedText1.value = ''
  displayedText2.value = ''

  let index1 = 0

  timer1 = setInterval(() => {
    if (index1 < t.value.text1.length) {
      displayedText1.value += t.value.text1[index1]
      index1++
    } else {
      clearInterval(timer1)

      let index2 = 0

      timer2 = setInterval(() => {
        if (index2 < t.value.text2.length) {
          displayedText2.value += t.value.text2[index2]
          index2++
        } else {
          clearInterval(timer2)
        }
      }, 35)
    }
  }, 35)
}

onMounted(() => {
  startTyping()
})

watch(
  () => props.lang,
  () => {
    startTyping()
  },
)
</script>


<style scoped>

/* =====================================================
   FINAL MISSION
===================================================== */

.final-mission{
    position:relative;
    overflow:hidden;

    display:flex;
    align-items:center;
    justify-content:center;

    min-height:100vh;

    padding:140px 0;

    background:
        radial-gradient(circle at top,#18122f 0%,#09090b 65%);
}

/* =====================================================
   GRID
===================================================== */

.bg-grid{

    position:absolute;
    inset:0;

    opacity:.08;

    background-image:

        linear-gradient(
            rgba(255,255,255,.12) 1px,
            transparent 1px
        ),

        linear-gradient(
            90deg,
            rgba(255,255,255,.12) 1px,
            transparent 1px
        );

    background-size:70px 70px;

    animation:gridMove 20s linear infinite;
}

/* =====================================================
   PURPLE GLOW
===================================================== */

.bg-glow{

    position:absolute;

    left:50%;
    top:45%;

    transform:translate(-50%,-50%);

    width:900px;
    height:900px;

    border-radius:50%;

    background:
        radial-gradient(
            circle,
            rgba(124,58,237,.35),
            transparent 70%
        );

    filter:blur(110px);

    animation:glow 8s ease-in-out infinite;
}

/* =====================================================
   NOISE
===================================================== */

.bg-noise{

    position:absolute;
    inset:0;

    opacity:.03;

    background-image:
        radial-gradient(#ffffff 1px,transparent 1px);

    background-size:6px 6px;
}

/* =====================================================
   SCAN LINE
===================================================== */

.bg-scan{

    position:absolute;
    left:0;

    width:100%;
    height:180px;

    background:
        linear-gradient(
            transparent,
            rgba(124,58,237,.18),
            transparent
        );

    filter:blur(18px);

    animation:scan 9s linear infinite;
}

/* =====================================================
   CONTENT
===================================================== */

.mission{

    position:relative;

    z-index:5;

    max-width:900px;

    margin:auto;

    text-align:center;
}

/* =====================================================
   SYSTEM STATUS
===================================================== */

.system-status{

    display:inline-flex;
    align-items:center;
    gap:12px;

    margin-bottom:45px;

    padding:12px 24px;

    border-radius:999px;

    background:rgba(255,255,255,.05);

    border:1px solid rgba(255,255,255,.08);

    backdrop-filter:blur(18px);

    color:#b794ff;

    font-size:13px;

    letter-spacing:4px;

    text-transform:uppercase;
}

.status-dot{

    width:10px;
    height:10px;

    border-radius:50%;

    background:#8b5cf6;

    box-shadow:
        0 0 20px #8b5cf6,
        0 0 35px #8b5cf6;

    animation:pulse 2s infinite;
}

/* =====================================================
   TITLE
===================================================== */

.mission-title{

    margin-bottom:34px;

    font-size:clamp(54px,8vw,110px);

    line-height:.95;

    letter-spacing:6px;

    text-transform:uppercase;

    font-weight:900;

    color:#fff;

    text-shadow:
        0 0 30px rgba(124,58,237,.35);
}

/* =====================================================
   DESCRIPTION
===================================================== */

.mission-description{

    max-width:720px;

    margin:0 auto 70px;
}

.mission-description p{

    color:rgba(255,255,255,.72);

    font-size:20px;

    line-height:1.9;

    margin-bottom:14px;
}

.mission-description p:last-child{

    color:#fff;
}
/* =====================================================
   START BUTTON
===================================================== */

.start-button{

    position:relative;

    display:inline-flex;
    align-items:center;
    justify-content:center;

    min-width:340px;
    height:78px;

    margin:0 auto;

    padding:0 42px;

    overflow:hidden;

    border-radius:18px;

    text-decoration:none;

    background:
        linear-gradient(
            135deg,
            #7c3aed,
            #4f46e5
        );

    border:1px solid rgba(255,255,255,.12);

    box-shadow:

        0 0 35px rgba(124,58,237,.45),

        inset 0 1px 0 rgba(255,255,255,.15);

    transition:
        .4s;
}

.start-button span{

    position:relative;

    z-index:5;

    color:white;

    font-size:17px;

    font-weight:700;

    letter-spacing:4px;

    text-transform:uppercase;
}

/* ============================================= */

.button-glow{

    position:absolute;

    inset:0;

    background:

        linear-gradient(

            120deg,

            transparent 20%,

            rgba(255,255,255,.35) 50%,

            transparent 80%

        );

    transform:translateX(-130%);

    transition:1.1s;
}

.start-button:hover .button-glow{

    transform:translateX(130%);
}

/* ============================================= */

.start-button:hover{

    transform:

        translateY(-8px)

        scale(1.03);

    box-shadow:

        0 0 45px rgba(124,58,237,.75),

        0 0 100px rgba(124,58,237,.4);

    border-color:#8b5cf6;
}

/* ============================================= */

.start-button:active{

    transform:scale(.98);
}

/* =====================================================
   QUICK LINKS
===================================================== */

.quick-links{

    margin-top:70px;

    display:flex;

    align-items:center;
    justify-content:center;

    gap:28px;
}

.quick-links span{

    width:6px;
    height:6px;

    border-radius:50%;

    background:#8b5cf6;

    box-shadow:

        0 0 15px #8b5cf6;
}

/* ============================================= */

.quick-links a{

    position:relative;

    color:rgba(255,255,255,.65);

    text-decoration:none;

    text-transform:uppercase;

    letter-spacing:3px;

    font-size:14px;

    transition:.35s;
}

.quick-links a::after{

    content:"";

    position:absolute;

    left:0;
    bottom:-8px;

    width:0;

    height:2px;

    background:#8b5cf6;

    transition:.35s;
}

.quick-links a:hover{

    color:white;

    text-shadow:

        0 0 18px rgba(124,58,237,.9);
}

.quick-links a:hover::after{

    width:100%;
}

/* =====================================================
   FADE EFFECT
===================================================== */

.final-mission::after{

    content:"";

    position:absolute;

    left:0;
    right:0;
    bottom:0;

    height:220px;

    background:

        linear-gradient(

            transparent,

            rgba(0,0,0,.85)

        );

    pointer-events:none;
}
/* =====================================================
   ANIMATIONS
===================================================== */

@keyframes pulse{

    0%{
        transform:scale(1);
        opacity:1;
    }

    50%{
        transform:scale(1.45);
        opacity:.65;
    }

    100%{
        transform:scale(1);
        opacity:1;
    }

}

@keyframes glow{

    0%{
        transform:translate(-50%,-50%) scale(1);
        opacity:.55;
    }

    50%{
        transform:translate(-50%,-50%) scale(1.15);
        opacity:.9;
    }

    100%{
        transform:translate(-50%,-50%) scale(1);
        opacity:.55;
    }

}

@keyframes gridMove{

    from{
        transform:translateY(0);
    }

    to{
        transform:translateY(70px);
    }

}

@keyframes scan{

    0%{
        top:-220px;
        opacity:0;
    }

    15%{
        opacity:1;
    }

    50%{
        opacity:.5;
    }

    100%{
        top:110%;
        opacity:0;
    }

}

@keyframes fadeUp{

    from{

        opacity:0;

        transform:
            translateY(40px);

    }

    to{

        opacity:1;

        transform:
            translateY(0);

    }

}

/* =====================================================
   ENTRANCE
===================================================== */

.system-status,
.mission-title,
.mission-description,
.start-button,
.quick-links{

    animation:
        fadeUp .8s ease forwards;

}

.system-status{

    animation-delay:.15s;

}

.mission-title{

    animation-delay:.3s;

}

.mission-description{

    animation-delay:.5s;

}

.start-button{

    animation-delay:.8s;

}

.quick-links{

    animation-delay:1.05s;

}

/* =====================================================
   RESPONSIVE
===================================================== */

@media (max-width:1024px){

.mission-title{

    font-size:72px;

}

.mission-description p{

    font-size:18px;

}

.start-button{

    min-width:300px;

}

}

@media (max-width:768px){

.final-mission{

    padding:120px 0;

}

.bg-grid{

    background-size:48px 48px;

}

.bg-glow{

    width:620px;
    height:620px;

}

.system-status{

    padding:10px 18px;

    font-size:11px;

    letter-spacing:3px;

}

.mission-title{

    font-size:48px;

    letter-spacing:3px;

}

.mission-description{

    margin-bottom:50px;

}

.mission-description p{

    font-size:16px;

    line-height:1.8;

}

.start-button{

    width:100%;

    max-width:330px;

    min-width:unset;

    height:64px;

}

.start-button span{

    font-size:15px;

    letter-spacing:2px;

}

.quick-links{

    flex-direction:column;

    gap:18px;

}

.quick-links span{

    display:none;

}

}

@media (max-width:480px){

.final-mission{

    min-height:90vh;

    padding:90px 0;

}

.bg-glow{

    width:420px;

    height:420px;

    filter:blur(80px);

}

.mission-title{

    font-size:34px;

    line-height:1.05;

}

.mission-description p{

    font-size:15px;

}

.start-button{

    height:58px;

    border-radius:14px;

}

.start-button span{

    font-size:13px;

    letter-spacing:1.5px;

}

.quick-links{

    margin-top:45px;

}

.quick-links a{

    font-size:13px;

}

}

@media (min-width:1700px){

.container{

    max-width:1350px;

}

.mission-title{

    font-size:120px;

}

.mission-description{

    max-width:900px;

}

.mission-description p{

    font-size:24px;

}

.start-button{

    min-width:400px;

    height:90px;

}

.start-button span{

    font-size:20px;

}

}
</style>