<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value ? rawData.value : {}))

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]).filter(Boolean) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Dental Health Clinic 2')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const bizPhone = computed(() => cleanString(b.value?.phone))
const bizAddressStr = computed(() => cleanString(b.value?.address))
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Shah Faisal Town')
const bizPostal = computed(() => cleanString(b.value?.complete_address?.postal_code) || '75230')
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))

const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  return cats.length > 0 ? cats : [bizCategory.value]
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object' && !Array.isArray(oh)) {
    return oh as Record<string, string[]>
  }
  return {}
})

const hasOpenHours = computed(() => Object.keys(openHoursMap.value).length > 0)

const dayOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const todayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || undefined
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long' })
    todayName.value = formatter.format(new Date())
  }
})

const enabledAbout = computed(() => {
  const aboutArr = safeArray<any>(b.value?.about)
  const results: string[] = []
  for (const group of aboutArr) {
    if (group && Array.isArray(group.options)) {
      for (const opt of group.options) {
        if (opt && opt.enabled && typeof opt.name === 'string') {
          results.push(opt.name)
        }
      }
    }
  }
  return results
})

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))
const hasValidCoords = computed(() => lat.value !== null && lng.value !== null)

const mapsEmbedUrl = computed(() => {
  if (hasValidCoords.value) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
  }
  if (bizAddressStr.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(bizAddressStr.value)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (hasValidCoords.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat.value},${lng.value}`
  }
  if (bizAddressStr.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(bizAddressStr.value)}`
  }
  return cleanString(b.value?.link) || '#'
})

const metaTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`)
const metaDescription = computed(() => `Professional dental care services at ${bizTitle.value} located in ${bizCity.value}. View opening hours, contact details, and location information.`)

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit(e: Event) {
  e.preventDefault()
  formError.value = ''

  if (formState.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const phone = formState.value.phone.trim()
  const message = formState.value.message.trim()

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message.'
    return
  }

  const recipientEmail = 'info@dentalhealthclinic.local'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoLink = `mailto:${recipientEmail}?subject=${subject}&body=${body}`
  window.location.href = mailtoLink
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased [--brand:#0891b2] [--brand-dark:#0e7490] [--brand-soft:#ecfeff] [--brand-ink:#155e75]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-900">
      Skip to main content
    </a>

    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-lg group-hover:scale-105 transition-transform">
            DH
          </div>
          <div>
            <span class="block font-semibold text-lg text-zinc-900 leading-snug">{{ bizTitle }}</span>
            <span class="block text-xs text-zinc-500 font-medium">{{ bizCategory }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="bizPhone">
            <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold bg-(--brand-soft) text-(--brand-ink) hover:bg-cyan-100 transition-colors">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>{{ bizPhone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs">
            <span>Book Visit</span>
          </a>
        </div>

        <button 
          type="button" 
          @click="toggleMobileMenu" 
          class="md:hidden p-2.5 rounded-xl text-zinc-600 hover:text-zinc-900 hover:bg-zinc-50 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Services</a>
        <a href="#hours" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-sm font-semibold bg-(--brand-soft) text-(--brand-ink)">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ bizPhone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-sm font-semibold bg-(--brand) text-white">
            <span>Book Visit</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <section id="top" class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-linear-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>Professional {{ bizCategory }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ bizTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 font-normal leading-relaxed text-pretty">
                Dedicated dental healthcare services located in {{ bizCity }}. Focused on professional oral hygiene, care, and patient comfort.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <span>Schedule Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold bg-white text-zinc-700 border border-zinc-200 hover:bg-zinc-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call Us Now</span>
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200/60 grid grid-cols-2 sm:grid-cols-3 gap-6">
                <div>
                  <span class="block text-xs uppercase tracking-wider text-zinc-500 font-medium">Location</span>
                  <span class="block text-sm font-semibold text-zinc-900 mt-0.5 truncate">{{ bizCity }}</span>
                </div>
                <div>
                  <span class="block text-xs uppercase tracking-wider text-zinc-500 font-medium">Service Type</span>
                  <span class="block text-sm font-semibold text-zinc-900 mt-0.5 truncate">{{ bizCategory }}</span>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <span class="block text-xs uppercase tracking-wider text-zinc-500 font-medium">Accessibility</span>
                  <span class="block text-sm font-semibold text-zinc-900 mt-0.5 truncate">Wheelchair Accessible</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -z-10 transform rotate-1"></div>
                <div class="overflow-hidden rounded-2xl shadow-xl bg-white border border-zinc-100 aspect-4/3 flex items-center justify-center">
                  <template v-if="bizThumbnail">
                    <img 
                      :src="bizThumbnail" 
                      :alt="bizTitle" 
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </template>
                  <template v-else>
                    <div class="flex flex-col items-center justify-center p-8 text-zinc-400 text-center">
                      <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-3 opacity-80" />
                      <span class="text-sm font-medium text-zinc-600">{{ bizTitle }}</span>
                    </div>
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Professional Dental Care in {{ bizCity }}
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                {{ bizTitle }} provides dependable dental health solutions and hygienic care tailored to our patients. Located conveniently on {{ bizAddressStr || 'Qamar Masjid Rd, Shah Faisal Town' }}, our clinic is equipped to support patients with comfortable access and professional clinical standards.
              </p>
              
              <div v-if="enabledAbout.length > 0" class="pt-4">
                <h3 class="text-sm font-semibold text-zinc-900 uppercase tracking-wider mb-4">Clinic Features & Amenities</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <div v-for="attr in enabledAbout" :key="attr" class="flex items-center gap-3 p-3 rounded-xl bg-zinc-50 border border-zinc-100">
                    <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span class="text-sm font-medium text-zinc-800">{{ attr }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="p-8 sm:p-10 rounded-3xl bg-zinc-50 border border-zinc-200/60 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">At a Glance</h3>
                
                <div class="space-y-4 divide-y divide-zinc-200/60">
                  <div class="flex items-start gap-4 pt-4 first:pt-0">
                    <div class="size-10 rounded-xl bg-white shadow-xs border border-zinc-200/60 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs uppercase tracking-wider text-zinc-500 font-semibold">Address</span>
                      <span class="block text-sm font-medium text-zinc-800 mt-0.5">{{ bizAddressStr || 'Shah Faisal Town, Pakistan' }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4 pt-4">
                    <div class="size-10 rounded-xl bg-white shadow-xs border border-zinc-200/60 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs uppercase tracking-wider text-zinc-500 font-semibold">Phone</span>
                      <span class="block text-sm font-medium text-zinc-800 mt-0.5">{{ bizPhone || 'Available upon request' }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4 pt-4">
                    <div class="size-10 rounded-xl bg-white shadow-xs border border-zinc-200/60 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs uppercase tracking-wider text-zinc-500 font-semibold">Operating Hours</span>
                      <span class="block text-sm font-medium text-zinc-800 mt-0.5">Monday – Saturday: 6:00 PM – 10:00 PM</span>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a href="#contact" class="w-full inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors">
                    <span>Get in Touch</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="services" class="py-24 bg-zinc-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Our Practice Areas
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Specialized Clinical Services
            </h2>
            <p class="text-base text-zinc-600">
              Providing professional dental healthcare treatments with dedicated clinical focus.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="cat in categoriesList" :key="cat" class="bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs space-y-4 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">{{ cat }}</h3>
                <p class="text-zinc-600 mt-2 text-sm leading-relaxed">
                  Professional dental solutions tailored to maintain optimal oral health and hygiene standards for patients in {{ bizCity }}.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider">Professional Care</span>
                <a href="#contact" class="inline-flex items-center gap-1 text-sm font-semibold text-zinc-900 hover:text-(--brand) transition-colors">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="hours" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Opening Hours
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Visit our clinic during our regular evening operating hours. We recommend booking an appointment ahead of your visit.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors">
                  <span>Book Appointment</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-50 rounded-3xl p-6 sm:p-8 border border-zinc-200/60">
                <div v-if="hasOpenHours" class="space-y-3">
                  <div 
                    v-for="day in dayOrder" 
                    :key="day"
                    class="flex items-center justify-between p-3.5 rounded-2xl bg-white border border-zinc-100 transition-colors"
                    :class="{ 'ring-2 ring-(--brand) bg-(--brand-soft)/2ountain': todayName === day }"
                  >
                    <div class="flex items-center gap-3">
                      <span class="font-semibold text-sm text-zinc-900 w-28">{{ day }}</span>
                      <UBadge v-if="todayName === day" color="info" variant="subtle" size="xs">Today</UBadge>
                    </div>
                    <div class="text-sm font-medium text-zinc-600">
                      <template v-if="openHoursMap[day] && openHoursMap[day].length > 0">
                        <span v-for="(timeSlot, idx) in openHoursMap[day]" :key="idx" class="inline-block">
                          {{ timeSlot }}
                        </span>
                      </template>
                      <template v-else>
                        <span class="text-zinc-400">Closed</span>
                      </template>
                    </div>
                  </div>
                </div>
                <div v-else class="text-center py-8 text-zinc-500 text-sm">
                  Opening hours information currently unavailable.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="location" class="py-24 bg-zinc-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Clinic Location & Directions
            </h2>
            <p class="text-base text-zinc-600">
              Conveniently located in {{ bizCity }}, Pakistan.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 bg-white p-8 rounded-3xl border border-zinc-200/60 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Contact Details</h3>

                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs uppercase tracking-wider text-zinc-500 font-semibold">Address</span>
                      <span class="block text-sm font-medium text-zinc-800 mt-0.5">{{ bizAddressStr || 'Shah Faisal Town, Pakistan' }}</span>
                      <span v-if="bizPostal" class="block text-xs text-zinc-500 mt-0.5">Postal Code: {{ bizPostal }}</span>
                    </div>
                  </div>

                  <div v-if="bizPhone" class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs uppercase tracking-wider text-zinc-500 font-semibold">Phone</span>
                      <a :href="`tel:${bizPhone}`" class="block text-sm font-medium text-zinc-800 mt-0.5 hover:text-(--brand)">{{ bizPhone }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-zinc-100">
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-zinc-200/60 bg-white min-h-[380px] shadow-xs">
              <iframe 
                v-if="mapsEmbedUrl"
                :src="mapsEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0; min-height: 380px;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center p-8 text-zinc-400 text-center">
                <span>Map location unavailable</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="faq" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-zinc-600">
              Common questions about our practice, hours, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/60 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We are open Monday through Saturday from 6:00 PM to 10:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/60 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Our clinic is located at {{ bizAddressStr || 'Qamar Masjid Rd, Block 2 Shah Faisal Colony, Shah Faisal Town, 75230, Pakistan' }}.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/60 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can contact us directly by phone at {{ bizPhone || 'our listed number' }} or submit an enquiry using our contact form on this page.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/60 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base list-none">
                <span>Is wheelchair accessibility available?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Yes, wheelchair accessible seating and access amenities are available at our clinic.
              </p>
            </details>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 bg-zinc-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Contact Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Get in Touch with Our Team
            </h2>
            <p class="text-base text-zinc-600">
              Reach out for appointments, inquiries, or dental care information.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start max-w-6xl mx-auto">
            <div class="lg:col-span-5 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/60 space-y-8">
              <div>
                <h3 class="text-xl font-bold text-zinc-900 mb-2">Clinic Information</h3>
                <p class="text-sm text-zinc-600">Contact us directly or visit our location in {{ bizCity }}.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs uppercase tracking-wider text-zinc-500 font-semibold">Phone</span>
                    <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="block text-sm font-medium text-zinc-800 mt-0.5 hover:text-(--brand)">{{ bizPhone }}</a>
                    <span v-else class="block text-sm font-medium text-zinc-600 mt-0.5">Not available</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs uppercase tracking-wider text-zinc-500 font-semibold">Address</span>
                    <span class="block text-sm font-medium text-zinc-800 mt-0.5">{{ bizAddressStr || 'Shah Faisal Town, Pakistan' }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs uppercase tracking-wider text-zinc-500 font-semibold">Hours</span>
                    <span class="block text-sm font-medium text-zinc-800 mt-0.5">Mon–Sat: 6:00 PM – 10:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/60 shadow-xs">
              <form @submit="handleContactSubmit" class="space-y-6" novalidate>
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formState.website" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm font-medium space-y-1" aria-live="polite">
                  <p class="font-semibold">Your email application should have opened.</p>
                  <p class="text-xs text-emerald-700">If it did not open automatically, please contact us directly at <span v-if="bizPhone">{{ bizPhone }}</span>.</p>
                </div>

                <div class="space-y-2">
                  <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="formState.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your full name"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden text-sm text-zinc-900 bg-white"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formState.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your@email.com"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden text-sm text-zinc-900 bg-white"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formState.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..."
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden text-sm text-zinc-900 bg-white"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formState.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="How can we assist you with your dental health?"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden text-sm text-zinc-900 bg-white"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
                  >
                    <span>Send Message</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-zinc-500 mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-zinc-800">
          <div class="md:col-span-6 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) flex items-center justify-center text-white font-bold text-lg">
                DH
              </div>
              <span class="text-white font-bold text-lg">{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-md leading-relaxed">
              Professional dental health clinic located in {{ bizCity }}. Providing dedicated clinical care and oral health hygiene services.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2.5 text-sm">
              <li v-if="bizPhone">
                <a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>{{ bizPhone }}</span>
                </a>
              </li>
              <li>
                <span class="block text-zinc-400 leading-relaxed">{{ bizAddressStr || 'Shah Faisal Town, Pakistan' }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p>{{ bizCategory }} &bull; {{ bizCity }}</p>
        </div>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="bizPhone" 
        :href="`tel:${bizPhone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-sm font-semibold bg-(--brand-soft) text-(--brand-ink) border border-cyan-200/60"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-sm font-semibold bg-(--brand) text-white shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
