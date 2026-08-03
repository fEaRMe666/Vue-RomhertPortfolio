<script setup>
import { onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import {
  RECAPTCHA_SITE_KEY,
  WEB3FORMS_ACCESS_KEY,
  WEB3FORMS_ENDPOINT,
} from '../config/contact.js'

const form = reactive({
  name: '',
  email: '',
  phone: '',
  concern: 'Quotation',
  message: '',
})

const isSubmitting = ref(false)
const submitError = ref('')
const successModalTrigger = ref(null)

const recaptchaContainer = ref(null)
const recaptchaWidgetId = ref(null)
const recaptchaToken = ref('')
const recaptchaError = ref('')

let recaptchaLoadInterval = null
let recaptchaLoadStartedAt = 0

function resetForm() {
  form.name = ''
  form.email = ''
  form.phone = ''
  form.concern = 'Quotation'
  form.message = ''
}

function getResponseMessage(result) {
  return result?.message || result?.body?.message || 'The message could not be sent.'
}

function onRecaptchaSuccess(token) {
  recaptchaToken.value = token
  recaptchaError.value = ''
}

function onRecaptchaExpired() {
  recaptchaToken.value = ''
  recaptchaError.value = 'The reCAPTCHA expired. Please complete it again.'
}

function onRecaptchaError() {
  recaptchaToken.value = ''
  recaptchaError.value = 'The reCAPTCHA could not load. Check your connection and try again.'
}

function renderRecaptcha() {
  if (
    recaptchaWidgetId.value !== null ||
    !recaptchaContainer.value ||
    !window.grecaptcha?.render
  ) {
    return false
  }

  try {
    recaptchaWidgetId.value = window.grecaptcha.render(recaptchaContainer.value, {
      sitekey: RECAPTCHA_SITE_KEY,
      size: window.innerWidth <= 390 ? 'compact' : 'normal',
      callback: onRecaptchaSuccess,
      'expired-callback': onRecaptchaExpired,
      'error-callback': onRecaptchaError,
    })

    return true
  } catch (error) {
    console.error('Unable to render reCAPTCHA:', error)
    onRecaptchaError()
    return false
  }
}

function stopRecaptchaLoader() {
  if (recaptchaLoadInterval !== null) {
    window.clearInterval(recaptchaLoadInterval)
    recaptchaLoadInterval = null
  }
}

function resetRecaptcha() {
  if (recaptchaWidgetId.value !== null && window.grecaptcha?.reset) {
    window.grecaptcha.reset(recaptchaWidgetId.value)
  }

  recaptchaToken.value = ''
}

onMounted(() => {
  recaptchaLoadStartedAt = Date.now()

  if (renderRecaptcha()) return

  recaptchaLoadInterval = window.setInterval(() => {
    if (renderRecaptcha()) {
      stopRecaptchaLoader()
      return
    }

    if (Date.now() - recaptchaLoadStartedAt >= 15000) {
      stopRecaptchaLoader()
      recaptchaError.value =
        'The reCAPTCHA service did not load. Refresh the page or check your connection.'
    }
  }, 100)
})

onBeforeUnmount(() => {
  stopRecaptchaLoader()
})

async function submitForm(event) {
  if (isSubmitting.value) return

  submitError.value = ''

  if (!recaptchaToken.value) {
    recaptchaError.value = 'Please complete the reCAPTCHA before sending your message.'
    return
  }

  recaptchaError.value = ''
  isSubmitting.value = true

  try {
    const formData = new FormData(event.currentTarget)

    // Include both common field names so the captcha token travels with the
    // Web3Forms request. The secret key is never exposed in this frontend.
    formData.set('g-recaptcha-response', recaptchaToken.value)
    formData.set('recaptcha_response', recaptchaToken.value)

    const response = await fetch(WEB3FORMS_ENDPOINT, {
      method: 'POST',
      body: formData,
    })

    const result = await response.json()

    if (!response.ok || !result.success) {
      throw new Error(getResponseMessage(result))
    }

    resetForm()
    resetRecaptcha()
    successModalTrigger.value?.click()
  } catch (error) {
    submitError.value =
      error instanceof Error
        ? error.message
        : 'The message could not be sent. Please try again.'

    // reCAPTCHA response tokens are short-lived and single-use, so request a
    // fresh challenge before the visitor retries the form.
    resetRecaptcha()
    recaptchaError.value = 'Please complete the reCAPTCHA again before retrying.'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<template>
  <section id="contact" class="portfolio-section contact-section" aria-labelledby="contact-title">
    <div class="contact-main-container container">
      <h1 id="contact-title" class="text-paleyellow text-center">Contact Me</h1>

      <div class="hire-forms-container">
        <div class="mail-container">
          <form class="contact-form p-3 rounded" @submit.prevent="submitForm">
            <input type="hidden" name="access_key" :value="WEB3FORMS_ACCESS_KEY" />
            <input type="hidden" name="subject" :value="`Portfolio Inquiry: ${form.concern}`" />
            <input type="hidden" name="from_name" value="Romhert Alteza Portfolio" />
            <input type="hidden" name="recaptcha_response" :value="recaptchaToken" />

            <input
              type="checkbox"
              name="botcheck"
              class="honeypot-field"
              tabindex="-1"
              autocomplete="off"
              aria-hidden="true"
            />

            <div class="form-group mb-3">
              <label class="text-light" for="name">Name</label>
              <input
                id="name"
                v-model.trim="form.name"
                name="name"
                type="text"
                class="form-control"
                placeholder="Your Name"
                autocomplete="name"
                required
              />
            </div>

            <div class="form-group mb-3">
              <label class="text-light" for="email">Email address</label>
              <input
                id="email"
                v-model.trim="form.email"
                name="email"
                type="email"
                class="form-control"
                placeholder="name@example.com"
                autocomplete="email"
                required
              />
            </div>

            <div class="form-group mb-3">
              <label class="text-light" for="contact-number">Contact Number</label>
              <input
                id="contact-number"
                v-model.trim="form.phone"
                name="phone"
                type="tel"
                class="form-control"
                placeholder="+63 900 000 0000"
                autocomplete="tel"
              />
            </div>

            <div class="form-group mb-3">
              <label class="text-light" for="concern">Concern</label>
              <select id="concern" v-model="form.concern" name="concern" class="form-control" required>
                <option>Quotation</option>
                <option>Appointment</option>
                <option>Follow-Up</option>
              </select>
            </div>

            <div class="form-group mb-3">
              <label class="text-light" for="message">Message</label>
              <textarea
                id="message"
                v-model.trim="form.message"
                name="message"
                class="form-control"
                rows="7"
                required
              ></textarea>
            </div>

            <div class="recaptcha-field mb-3">
              <label class="text-light d-block mb-2">Spam Protection</label>
              <div ref="recaptchaContainer" class="recaptcha-container"></div>
              <p
                v-if="recaptchaError"
                class="recaptcha-error mt-2 mb-0"
                role="alert"
                aria-live="polite"
              >
                {{ recaptchaError }}
              </p>
            </div>

            <p v-if="submitError" class="alert alert-danger py-2" role="alert" aria-live="polite">
              {{ submitError }}
            </p>

            <button type="submit" class="btn btn-light" :disabled="isSubmitting">
              <span
                v-if="isSubmitting"
                class="spinner-border spinner-border-sm me-2"
                aria-hidden="true"
              ></span>
              {{ isSubmitting ? 'Sending...' : 'Send Email' }}
            </button>

            <button
              ref="successModalTrigger"
              type="button"
              class="d-none"
              data-bs-toggle="modal"
              data-bs-target="#messageSentModal"
              tabindex="-1"
              aria-hidden="true"
            ></button>
          </form>
        </div>

        <div class="map-container">
          <iframe
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3860.6934081857003!2d120.98013001200333!3d14.616533285812837!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3397b53dfc11e373%3A0xa5014b2889f140c0!2sTayuman%20LRT%20Station!5e0!3m2!1sen!2sph!4v1779097105748!5m2!1sen!2sph"
            class="map-size"
            title="Map near Tayuman LRT Station"
            allowfullscreen
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>
      </div>
    </div>

    <div
      id="messageSentModal"
      class="modal fade submission-success-modal"
      tabindex="-1"
      aria-labelledby="message-sent-title"
      aria-hidden="true"
    >
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content success-feedback-panel">
          <div class="modal-body text-center">
            <div class="success-check" aria-hidden="true">
              <i class="bi bi-check-lg"></i>
            </div>

            <h2 id="message-sent-title" class="success-feedback-title">
              Form submitted successfully!
            </h2>

            <p class="success-feedback-message">
              Thank you for reaching out to me.<br />
              I’ll review your submission and get back to you soon.
            </p>

            <button type="button" class="btn success-go-back-button" data-bs-dismiss="modal">
              <i class="bi bi-arrow-left me-2" aria-hidden="true"></i>
              Go Back
            </button>
          </div>

          <div class="success-feedback-footer">
            This form is powered by <strong>Web3Forms</strong>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
