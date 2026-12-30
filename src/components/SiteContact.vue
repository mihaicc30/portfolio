<template>
  <section
    id="contact"
    class="max-w-content mx-auto px-6 py-24 border-t border-line">
    <p class="mono text-sm text-accent">// contact</p>

    <Transition
      name="swap"
      mode="out-in">
      <div
        v-if="status === 'sent'"
        key="sent"
        class="sent mt-8 flex items-start gap-5"
        role="status">
        <svg
          class="check shrink-0"
          width="56"
          height="56"
          viewBox="0 0 56 56"
          aria-hidden="true">
          <circle
            class="check-ring"
            cx="28"
            cy="28"
            r="25" />
          <path
            class="check-tick"
            d="M17 29l7 7 15-16" />
        </svg>
        <div>
          <h2 class="sent-line font-display font-semibold text-3xl">Message sent.</h2>
          <p class="sent-line text-lg text-inksoft mt-2">I'll get back to you soon.</p>
          <p class="sent-line mono text-xs text-accent mt-4">&gt; delivered {{ sentAt }}</p>
        </div>
      </div>

      <div
        v-else
        key="form">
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
          :class="{ 'opacity-60 pointer-events-none': status === 'sending' }"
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
            class="self-start flex items-center gap-2.5 px-5 py-3 bg-ink text-paper rounded-sm text-sm font-medium hover:bg-accent transition-colors disabled:bg-accent cursor-pointer disabled:cursor-wait">
            <span
              v-if="status === 'sending'"
              class="spinner"
              aria-hidden="true" />
            {{ status === 'sending' ? 'Sending…' : 'Send message' }}
          </button>

          <p
            v-if="status === 'error'"
            class="text-sm text-accent">
            Something went wrong. Try emailing me directly.
          </p>
        </form>
      </div>
    </Transition>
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
      sentAt: '',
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
        // Keep the spinner up briefly, so a fast write doesn't flash past.
        await Promise.all([
          addDoc(collection(db, 'messages'), {
            name: this.form.name,
            email: this.form.email,
            message: this.form.message,
            date: new Date(),
          }),
          new Promise(resolve => setTimeout(resolve, 700)),
        ])
        this.sentAt = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
        this.status = 'sent'
      } catch {
        this.status = 'error'
      }
    },
  },
})
</script>

<style scoped>
.spinner {
  width: 14px;
  height: 14px;
  border: 2px solid currentColor;
  border-right-color: transparent;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.swap-enter-active,
.swap-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}
.swap-enter-from {
  opacity: 0;
  transform: translateY(12px);
}
.swap-leave-to {
  opacity: 0;
  transform: translateY(-12px);
}

.check-ring,
.check-tick {
  fill: none;
  stroke: var(--accent);
  stroke-width: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
}
.check-ring {
  stroke-dasharray: 158;
  stroke-dashoffset: 158;
  transform: rotate(-90deg);
  transform-origin: center;
  animation: draw 0.6s cubic-bezier(0.65, 0, 0.35, 1) 0.15s forwards;
}
.check-tick {
  stroke-dasharray: 34;
  stroke-dashoffset: 34;
  animation: draw 0.35s cubic-bezier(0.65, 0, 0.35, 1) 0.7s forwards;
}
.check {
  animation: pop 0.4s cubic-bezier(0.34, 1.56, 0.64, 1) 0.95s;
}

@keyframes draw {
  to {
    stroke-dashoffset: 0;
  }
}
@keyframes pop {
  50% {
    transform: scale(1.1);
  }
}

.sent-line {
  animation: rise 0.6s cubic-bezier(0.16, 1, 0.3, 1) both;
}
.sent-line:nth-child(1) {
  animation-delay: 0.5s;
}
.sent-line:nth-child(2) {
  animation-delay: 0.62s;
}
.sent-line:nth-child(3) {
  animation-delay: 0.74s;
}

@media (prefers-reduced-motion: reduce) {
  .spinner,
  .check,
  .sent-line {
    animation: none;
  }
  .check-ring,
  .check-tick {
    animation: none;
    stroke-dashoffset: 0;
  }
  .swap-enter-active,
  .swap-leave-active {
    transition: opacity 0.2s ease;
  }
  .swap-enter-from,
  .swap-leave-to {
    transform: none;
  }
}
</style>
