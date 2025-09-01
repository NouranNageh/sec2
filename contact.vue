<template>
  <div class="container my-5">
    <h2>Contact Us</h2>
    <p>If you have questions write to us using the form below.</p>

    <form @submit.prevent="submit">
      <div style="display:flex;flex-direction:column;gap:10px;max-width:600px">
        <input v-model="name" placeholder="Your name" />
        <input v-model="email" placeholder="Your email" />
        <textarea v-model="message" rows="6" placeholder="Your message"></textarea>
        <div>
          <button type="submit" class="btn-send">Send</button>
        </div>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const message = ref('')

function submit() {
  alert(`Thanks ${name.value || 'friend'} — message received (demo).`)
  name.value = ''
  email.value = ''
  message.value = ''
}
</script>

<style scoped>
input,
textarea {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 6px;
  width: 100%;
}

.btn-send {
  background: #8e24aa;
  color: white;
  padding: 8px 12px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
</style>