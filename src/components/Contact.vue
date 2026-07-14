<template>
  <section class="contact" id="contact">

    <div class="container">

      <div class="section-kicker">
        {{ t.kicker }}
      </div>

      <div class="contact-head">

        <h2 class="section-title">
          {{ t.title }}
        </h2>

        <p>
          {{ t.subtitle }}
        </p>

      </div>

      <div class="contact-box">

        <!-- LEFT -->

        <div class="info">

          <h3>
            {{ t.infoTitle }}
          </h3>

          <p>
            {{ t.infoText }}
          </p>

          <div class="links">

            <a
              href="https://t.me/HappyDrop_Store"
              target="_blank"
              rel="noopener"
            >
              <i class="fa-brands fa-telegram"></i>
              Telegram
            </a>

            <a
              href="https://www.instagram.com/anjeyanjeyanjey/"
              target="_blank"
              rel="noopener"
            >
             <i class="fa-brands fa-instagram" style="color: rgb(168, 38, 103);"></i>
            Instagram
            </a>

          <a
  href="https://mail.google.com/mail/?view=cm&fs=1&to=andreypalamarchuk44@gmail.com"
  target="_blank"
>
<i class="fa-solid fa-envelope" style="color: rgb(42, 145, 145);"></i>  
Email
</a>

          </div>

        </div>

        <!-- RIGHT -->

        <form
          class="form"
          @submit.prevent="sendMessage"
        >

          <label>

            <span>
              {{ t.form.nameLabel }}
            </span>

            <input
              v-model.trim="form.name"
              type="text"
              :placeholder="t.form.name"
              autocomplete="name"
              required
            >

          </label>

          <label>

            <span>
              {{ t.form.emailLabel }}
            </span>

            <input
              v-model.trim="form.email"
              type="email"
              :placeholder="t.form.email"
              autocomplete="email"
              required
            >

          </label>

          <label>

            <span>
              {{ t.form.messageLabel }}
            </span>

            <textarea
              v-model.trim="form.message"
              :placeholder="t.form.message"
              required
            ></textarea>

          </label>

          <button
            type="submit"
            :disabled="loading"
          >

            <i
              v-if="loading"
              class="fa-solid fa-spinner fa-spin"
            ></i>

            <span v-if="!loading">
              {{ t.form.button }}
            </span>

            <span v-else>

              {{
                lang === 'uk'
                  ? 'Відправка...'
                  : 'Sending...'
              }}

            </span>

          </button>

        </form>

      </div>

    </div>

    <!-- Toast -->

    <transition name="toast">

      <div
        v-if="toast.show"
        class="toast"
        :class="toast.type"
      >

        <i
          v-if="toast.type === 'success'"
          class="fa-solid fa-circle-check"
        ></i>

        <i
          v-else
          class="fa-solid fa-circle-xmark"
        ></i>

        {{ toast.message }}

      </div>

    </transition>

  </section>
</template>

<script setup>
import { computed, reactive, ref } from 'vue'
import emailjs from '@emailjs/browser'

const props = defineProps({
  lang: {
    type: String,
    default: 'uk',
  },
})

const SERVICE_ID = 'portfolio_service'
const TEMPLATE_ID = 'template_1didf5a'
const PUBLIC_KEY = '71VyveC3ql594_vjg'

const form = reactive({
  name: '',
  email: '',
  message: '',
})

const loading = ref(false)

const toast = reactive({
  show: false,
  message: '',
  type: 'success',
})

const content = {
  uk: {
    kicker: 'Контакти',
    title: 'Працюємо разом?',
    subtitle:
      'Напишіть мені, якщо потрібен сайт, лендінг, редизайн або сучасний інтерфейс.',

    infoTitle: "Зв'язок",

    infoText:
      'Відкритий до фриланс-проєктів, довгострокової співпраці та нових можливостей.',

    form: {
      nameLabel: "Ім'я",
      emailLabel: 'Email',
      messageLabel: 'Повідомлення',

      name: "Ваше ім'я",
      email: 'Ваш email',
      message: 'Коротко опишіть ваш проєкт...',

      button: 'Надіслати повідомлення',
    },

    errors: {
      empty: 'Заповніть усі поля.',
      email: 'Введіть коректний Email.',
      success: 'Повідомлення успішно відправлено!',
      failed: 'Не вдалося відправити повідомлення.',
    },
  },

  en: {
    kicker: 'Contact',

    title: "Let's work together",

    subtitle:
      'Send me a message if you need a website, landing page or modern interface.',

    infoTitle: 'Get in touch',

    infoText:
      'Available for freelance projects and long-term collaboration.',

    form: {
      nameLabel: 'Name',
      emailLabel: 'Email',
      messageLabel: 'Message',

      name: 'Your name',
      email: 'Your email',
      message: 'Describe your project...',

      button: 'Send Message',
    },

    errors: {
      empty: 'Please fill in all fields.',
      email: 'Enter a valid email.',
      success: 'Message sent successfully!',
      failed: 'Message sending failed.',
    },
  },
}

const t = computed(() => content[props.lang])

function showToast(message, type = 'success') {
  toast.message = message
  toast.type = type
  toast.show = true

  setTimeout(() => {
    toast.show = false
  }, 3000)
}

function validateEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

async function sendMessage() {
  if (
    !form.name.trim() ||
    !form.email.trim() ||
    !form.message.trim()
  ) {
    showToast(t.value.errors.empty, 'error')
    return
  }

  if (!validateEmail(form.email)) {
    showToast(t.value.errors.email, 'error')
    return
  }

  loading.value = true

  try {
    await emailjs.send(
      SERVICE_ID,
      TEMPLATE_ID,
      {
        name: form.name,
        email: form.email,
        message: form.message,
      },
      PUBLIC_KEY,
    )

    showToast(t.value.errors.success, 'success')

    form.name = ''
    form.email = ''
    form.message = ''
  } catch (error) {
    console.error(error)

    showToast(t.value.errors.failed, 'error')
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.contact {
  position: relative;
  padding: 140px 0;
  overflow: hidden;
}

.contact::before {
  content: "";
  position: absolute;
  right: -220px;
  top: 80px;
  width: 460px;
  height: 460px;
  background: rgba(139, 92, 246, .12);
  filter: blur(140px);
  pointer-events: none;
}

.contact-head {
  text-align: center;
  max-width: 760px;
  margin: 0 auto 70px;
}

.contact-head p {
  margin-top: 18px;
  color: var(--muted);
  line-height: 1.8;
  font-size: 17px;
}

.contact-box {
  display: grid;
  grid-template-columns: 380px 1fr;
  gap: 36px;
  align-items: stretch;
}

.info,
.form {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 28px;
  backdrop-filter: blur(20px);
  box-shadow: 0 25px 60px rgba(0,0,0,.28);
}

.info {
  padding: 36px;
  display: flex;
  flex-direction: column;
}

.info h3 {
  font-size: 30px;
  margin-bottom: 16px;
}

.info p {
  color: var(--muted);
  line-height: 1.8;
  margin-bottom: 32px;
}

.links {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.links a {
  height: 58px;
  padding: 0 20px;
  display: flex;
  align-items: center;
  gap: 14px;
  text-decoration: none;
  color: #fff;
  border-radius: 18px;
  border: 1px solid rgba(255,255,255,.08);
  background: rgba(255,255,255,.03);
  transition: .35s ease;
}

.links a i {
  font-size: 20px;
  color: #8b5cf6;
}

.links a:hover {
  transform: translateY(-4px);
  border-color: rgba(139,92,246,.4);
  background: rgba(139,92,246,.12);
}

.form {
  padding: 36px;
  display: flex;
  flex-direction: column;
  gap: 22px;
}

label {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

label span {
  font-size: 14px;
  color: rgba(255,255,255,.75);
}

input,
textarea {
  width: 100%;
  padding: 17px 18px;
  border-radius: 16px;
  border: 1px solid rgba(255,255,255,.08);
  background: rgba(255,255,255,.04);
  color: white;
  outline: none;
  transition: .3s;
  font-size: 15px;
}

input::placeholder,
textarea::placeholder {
  color: rgba(255,255,255,.38);
}

input:focus,
textarea:focus {
  border-color: #8b5cf6;
  background: rgba(139,92,246,.08);
}

textarea {
  min-height: 170px;
  resize: vertical;
}

button {
  margin-top: 6px;
  height: 58px;
  border: none;
  border-radius: 999px;
  background: #7c3aed;
  color: white;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: .35s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

button:hover:not(:disabled) {
  transform: translateY(-4px);
  box-shadow: 0 0 35px rgba(124,58,237,.55);
}

button:disabled {
  opacity: .65;
  cursor: not-allowed;
}

.toast {
  position: fixed;
  right: 28px;
  bottom: 28px;
  min-width: 300px;
  max-width: 380px;
  padding: 18px 22px;
  border-radius: 18px;
  display: flex;
  align-items: center;
  gap: 14px;
  color: white;
  font-weight: 600;
  z-index: 9999;
  backdrop-filter: blur(18px);
}

.toast.success {
  background: rgba(34,197,94,.16);
  border: 1px solid rgba(34,197,94,.45);
}

.toast.error {
  background: rgba(239,68,68,.16);
  border: 1px solid rgba(239,68,68,.45);
}

.toast i {
  font-size: 22px;
}

.toast-enter-active,
.toast-leave-active {
  transition: .35s;
}

.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateY(30px);
}

/* ---------- Tablet ---------- */

@media (max-width: 980px){

.contact{
padding:110px 0;
}

.contact-box{
grid-template-columns:1fr;
}

.info{
order:2;
}

.form{
order:1;
}

.contact-head{
margin-bottom:50px;
}

}

/* ---------- Mobile ---------- */

@media (max-width:640px){

.contact{
padding:90px 0;
}

.info,
.form{
padding:24px;
border-radius:22px;
}

.contact-head p{
font-size:16px;
}

.info h3{
font-size:26px;
}

.links a{
height:54px;
border-radius:16px;
}

button{
height:54px;
font-size:15px;
}

.toast{
left:18px;
right:18px;
bottom:18px;
min-width:auto;
max-width:none;
}

}

/* ---------- Small phones ---------- */

@media (max-width:400px){

.contact{
padding:80px 0;
}

.form,
.info{
padding:20px;
}

textarea{
min-height:140px;
}

input,
textarea{
padding:15px;
}

button{
width:100%;
}

}
</style>