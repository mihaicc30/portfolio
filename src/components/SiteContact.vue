<template>
  <section
    v-if="status === 'sent'"
    id="contact"
    class="max-w-content mx-auto px-6 py-24 border-t border-line">
    <p class="mono text-sm text-accent">// contact</p>
    <p class="text-lg mt-6">Message sent. I'll get back to you soon.</p>
  </section>

  <section
    v-else
    id="contact"
    class="max-w-content mx-auto px-6 py-24 border-t border-line">
    <p class="mono text-sm text-accent">// contact</p>
    <h2 class="font-display font-semibold text-3xl mt-4">Get in touch</h2>
    <p class="text-inksoft mt-3 max-w-[50ch]">
      Have a project, a role, or a question? Send a message below, or connect on
      <a
        href="https://www.linkedin.com/in/mihai-culea-614747227/"
        target="_blank"
        rel="noreferrer"
        class="text-accent underline">
        LinkedIn</a
      >.
    </p>

    <form
      class="flex flex-col gap-4 max-w-[480px] mt-8"
      novalidate
      @submit.prevent="submit">
      <div>
        <label
          for="name"
          class="mono text-xs text-inksoft uppercase tracking-wider">
          Name
        </label>
        <input
          id="name"
          v-model="form.name"
          type="text"
          class="w-full mt-1.5 px-3 py-2.5 bg-surface border border-line rounded-sm focus:border-accent outline-none" />
        <p
          v-if="errors.name"
          class="text-sm text-accent mt-1">
          {{ errors.name }}
        </p>
      </div>

      <div>
        <label
          for="email"
          class="mono text-xs text-inksoft uppercase tracking-wider">
          Email
        </label>
        <input
          id="email"
          v-model="form.email"
          type="email"
          class="w-full mt-1.5 px-3 py-2.5 bg-surface border border-line rounded-sm focus:border-accent outline-none" />
        <p
          v-if="errors.email"
          class="text-sm text-accent mt-1">
          {{ errors.email }}
        </p>
      </div>

      <div>
        <label
          for="message"
          class="mono text-xs text-inksoft uppercase tracking-wider">
          Message
        </label>
        <textarea
          id="message"
          v-model="form.message"
          rows="5"
          class="w-full mt-1.5 px-3 py-2.5 bg-surface border border-line rounded-sm focus:border-accent outline-none resize-none" />
        <p
          v-if="errors.message"
          class="text-sm text-accent mt-1">
          {{ errors.message }}
        </p>
      </div>

      <button
        type="submit"
        :disabled="status === 'sending'"
        class="self-start px-5 py-3 bg-ink text-paper rounded-sm text-sm font-medium hover:bg-accent transition-colors disabled:opacity-50">
        {{ status === 'sending' ? 'Sending…' : 'Send message' }}
      </button>

      <p
        v-if="status === 'error'"
        class="text-sm text-accent">
        Something went wrong. Try emailing me directly.
      </p>
    </form>
  </section>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import { collection, addDoc } from 'firebase/firestore'
import { db } from '@/firebase'

const emailRegex =
  /^(([^<>()[\]\.,;:\s@"]+(\.[^<>()[\]\.,;:\s@"]+)*)|(".+"))@(([^<>()[\]\.,;:\s@"]+\.)+[^<>()[\]\.,;:\s@"]{2,})$/i

export default defineComponent({
  data() {
    return {
      form: { name: '', email: '', message: '' },
      errors: {} as { name?: string; email?: string; message?: string },
      status: 'idle' as 'idle' | 'sending' | 'sent' | 'error',
    }
  },
  methods: {
    validate() {
      const next: { name?: string; email?: string; message?: string } = {}
      if (this.form.name.trim().length < 2) next.name = 'Name is too short.'
      if (!this.form.email) next.email = 'Email is required.'
      else if (!emailRegex.test(this.form.email)) next.email = 'Email looks invalid.'
      if (this.form.message.trim().length < 3) next.message = 'Message is too short.'
      this.errors = next
      return Object.keys(next).length === 0
    },
    async submit() {
      if (!this.validate()) return

      this.status = 'sending'
      try {
        await addDoc(collection(db, 'messages'), {
          name: this.form.name,
          email: this.form.email,
          message: this.form.message,
          date: new Date(),
        })
        this.status = 'sent'
      } catch {
        this.status = 'error'
      }
    },
  },
})
</script>
