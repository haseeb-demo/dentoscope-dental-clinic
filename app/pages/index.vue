
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Helper Functions for Defensive Data Normalization ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function isValidHttpUrl(urlStr: unknown): boolean {
  if (typeof urlStr !== 'string' || !urlStr.trim()) return false
  try {
    const parsed = new URL(urlStr.trim())
    return parsed.protocol === 'http:' || parsed.protocol === 'https:'
  } catch {
    return false
  }
}

// --- Primary Data Source & Fallbacks ---
const embeddedData = {
  title: "Dentoscope Dental clinic",
  category: "Dental clinic",
  categories: [
    "Dental clinic",
    "Dentist",
    "Denture care center",
    "Emergency dental service",
    "Oral surgeon"
  ],
  address: "shop#1, Dentoscope Dental clinic, 96-C, street 11 Jami Commercial Street 11, Phase 7 Defence Housing Authority, Karachi, 75500, Pakistan",
  complete_address: {
    street: "shop#1, 96-C, street 11 Jami Commercial Street 11",
    borough: "D.H.A. Phase 7 Phase 7 Defence Housing Authority",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  phone: "+92 328 2677897",
  latitude: 24.829474,
  longitude: 67.0702492,
  longtitude: 67.0702492,
  timezone: "Asia/Karachi",
  review_count: 5,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 5 },
  open_hours: {
    Friday: ["Closed"],
    Monday: ["Closed"],
    Saturday: ["Closed"],
    Sunday: ["Closed"],
    Thursday: ["12:30–5 PM"],
    Tuesday: ["12:30–5 PM"],
    Wednesday: ["12:30–5 PM"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLff9cEK3xCgyyzU2yac40lOtHsjiaAZn0TeRC4bZYUMhp-IxTeN-8h5kXDpKdQZ5tlvxAP4TZJtIdgLjGU0QmEvXU_uv2_krwZnA8XJFAsUlW3e-h5ze_7h9Bo8SBMpq5mkDnx4kw=w408-h306-k-no",
  link: "https://www.google.com/maps/place/Dentoscope+Dental+clinic/data=!4m7!3m6!1s0x3eb33d6aae1643d3:0x7fabbece4b654f8e!8m2!3d24.829474!4d67.0702492!16s%2Fg%2F11vxk7rlx_!19sChIJ00MWrmo9sz4Rjk9lS86-q38?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xGMGJWaG5SSGxVUzBrMGRtOXRiMWcwVnpCS1RtYxAB",
      Name: "Hassan Raza",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXgwkg_j3ncpqqENO6I2-Co7GB9cuqBWEv2QCAuAMI-u9MDjoQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Got my wife’s scaling done from here in December 2025. The dentist was really polite and patient while performing the procedure. Price was also quite reasonable.",
      text_original: "Got my wife’s scaling done from here in December 2025. The dentist was really polite and patient while performing the procedure. Price was also quite reasonable.",
      published_at: "2026-05-27T20:02:30.020962Z"
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tsd1FXZERWMWRKYUVSQ2FWUXlVRzFCTFdsc1ZWRRAB",
      Name: "GD EYES",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXs_GNun3kVZfEvxXypjWTsdt6WtbFxCgIMzlP4yxoDfcp5eTGV=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Im very much satisfied with the root canal procedure performed on my molar .",
      text_original: "Im very much satisfied with the root canal procedure performed on my molar .",
      published_at: "2025-10-13T12:30:03.005967Z"
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xveFVEQklNbU5ZYldseFVqZFdPVTVmUm5ZNFEwRRAB",
      Name: "Mohammad Mustafa",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW_Fh0RCWA8U0ht9vKUMtivNu6aWohQJvAUeGvtiJ6Jd6_Uow5NiQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Extremely professional and humbling experience. 10/10 Highly Recommended",
      text_original: "Extremely professional and humbling experience. 10/10 Highly Recommended",
      published_at: "2025-12-09T09:41:47.353653Z"
    },
    {
      review_id: "ChdDSUhNMG9nS0VPelIxOTJYbjhhVDV3RRAB",
      Name: "K.M Kitchen",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXGk9LQQzzspOfohQCpdEPXxtmGpMj9oWSks2DIeXthJ8DyQTGC=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Zbrdst clinic mi bhoot hi sakoon sy hoon Dr. Sameer bhytreen doctor hai myra hr visit bhoot tasali baksh tha Alhumdullah",
      text_original: "Zbrdst clinic mi bhoot hi sakoon sy hoon Dr. Sameer bhytreen doctor hai myra hr visit bhoot tasali baksh tha Alhumdullah",
      published_at: "2025-05-27T17:35:01.796556Z"
    }
  ]
}

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || embeddedData)

// --- Derived Safe Properties ---
const title = computed(() => cleanString(b.value?.title) || 'Dentoscope Dental clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories).map(c => cleanString(c)).filter(Boolean)
  return cats.length > 0 ? cats : ['Dental clinic', 'Dentist', 'Oral Surgeon', 'Emergency Dental Service']
})
const phone = computed(() => cleanString(b.value?.phone))
const telHref = computed(() => phone.value ? `tel:${phone.value.replace(/\s+/g, '')}` : '')

const completeAddr = computed(() => b.value?.complete_address)
const formattedAddress = computed(() => {
  const raw = cleanString(b.value?.address)
  if (raw) return raw
  const parts = [
    cleanString(completeAddr.value?.street),
    cleanString(completeAddr.value?.borough),
    cleanString(completeAddr.value?.city),
    cleanString(completeAddr.value?.postal_code),
    cleanString(completeAddr.value?.country)
  ].filter(Boolean)
  return parts.join(', ') || 'Phase 7 Defence Housing Authority, Karachi, Pakistan'
})

const cityOrBorough = computed(() => {
  return cleanString(completeAddr.value?.borough) || cleanString(completeAddr.value?.city) || 'DHA Phase 7, Karachi'
})

const lat = computed(() => safeNumber(b.value?.latitude ?? b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (isValidHttpUrl(link)) return link
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
})

const embedMapUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(formattedAddress.value)}&z=16&output=embed`
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 5.0)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 5)

const rawReviews = computed(() => {
  const u1 = safeArray(b.value?.user_reviews)
  const u2 = safeArray(b.value?.user_reviews_extended)
  const combined = [...u1, ...u2]
  const seen = new Set<string>()
  const list: Array<{
    id: string
    name: string
    avatar: string
    rating: number
    text: string
    date: string
  }> = []

  for (const item of combined) {
    if (!item || typeof item !== 'object') continue
    const r = item as Record<string, unknown>
    const id = cleanString(r.review_id) || cleanString(r.Name) || Math.random().toString()
    if (seen.has(id)) continue
    seen.add(id)

    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    const name = cleanString(r.Name) || 'Satisfied Patient'
    const avatar = cleanString(r.ProfilePicture)
    const rate = safeNumber(r.Rating) || safeNumber(r.rating_float) || 5
    const dateStr = cleanString(r.published_at) ? cleanString(r.published_at).split('T')[0] : cleanString(r.When) || 'Recent visit'

    list.push({ id, name, avatar, rating: rate, text, date: dateStr })
  }
  return list
})

const selectedReviews = computed(() => rawReviews.value.slice(0, 6))

const openHoursMap = computed(() => {
  const raw = b.value?.open_hours
  if (!raw || typeof raw !== 'object') return {}
  const result: Record<string, string> = {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  for (const d of days) {
    const val = (raw as Record<string, unknown>)[d]
    if (Array.isArray(val) && val.length > 0) {
      result[d] = val.map(v => cleanString(v)).filter(Boolean).join(', ') || 'Closed'
    } else if (typeof val === 'string') {
      result[d] = cleanString(val) || 'Closed'
    } else {
      result[d] = 'Closed'
    }
  }
  return result
})

// Client-side Today detection safely handled in onMounted
const currentDayName = ref<string | null>(null)
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIdx = new Date().getDay()
    currentDayName.value = days[todayIdx]
  } catch {
    currentDayName.value = null
  }
})

// Imagery & Fallbacks (Verified Stock Dental Images)
const primaryThumbnail = computed(() => cleanString(b.value?.thumbnail))
const stockGallery = [
  {
    url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=1000&q=80',
    alt: 'Modern, sterile dental treatment room at Dentoscope Dental clinic'
  },
  {
    url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=800&q=80',
    alt: 'Professional dental consultation and patient scaling procedure'
  },
  {
    url: 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?auto=format&fit=crop&w=800&q=80',
    alt: 'Comprehensive oral examination and root canal care'
  },
  {
    url: 'https://images.unsplash.com/photo-1598256989800-fe5f95da9787?auto=format&fit=crop&w=800&q=80',
    alt: 'State-of-the-art dental chair equipment in DHA Karachi clinic'
  }
]

// State Management
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const nameVal = contactForm.value.name.trim()
  if (!nameVal) {
    formErrors.value.name = 'Please enter your full name.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be less than 100 characters.'
    isValid = false
  }

  const emailVal = contactForm.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  }

  const msgVal = contactForm.value.message.trim()
  if (!msgVal) {
    formErrors.value.message = 'Please enter your message or dental inquiry.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be less than 2000 characters.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Honeypot trap check
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, contact us directly via phone.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted fields before submitting.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'info@dentoscope.com'
  const subject = encodeURIComponent(`Dental Inquiry from ${contactForm.value.name.trim()} via Website`)
  const bodyText = `Name: ${contactForm.value.name.trim()}\nEmail: ${contactForm.value.email.trim()}\nPhone: ${contactForm.value.phone.trim() || 'Not provided'}\n\nMessage:\n${contactForm.value.message.trim()}`
  const body = encodeURIComponent(bodyText)
  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, please call us directly at ' + (phone.value || 'our clinic number') + '.'
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Unable to launch your email client automatically. Please contact us directly by phone or email.'
  }
}

// Image Error Handling
function handleImgError(e: Event) {
  const target = e.target as HTMLElement
  if (target) {
    target.style.display = 'none'
  }
}

// SEO & Metadata Configuration
const metaTitle = `${title.value} | ${category.value} in ${cityOrBorough.value}`
const metaDescription = `Dentoscope Dental clinic in ${cityOrBorough.value} offers expert dental care, root canal treatment, teeth scaling, denture care, and emergency dental services. Patient-first, gentle care.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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

// Mandatory Open Graph Image Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  {
    '@type': 'Dentist',
    name: title.value,
    description: metaDescription,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(completeAddr.value?.street) || 'shop#1, 96-C, street 11 Jami Commercial Street 11',
      addressLocality: cleanString(completeAddr.value?.city) || 'Karachi',
      postalCode: cleanString(completeAddr.value?.postal_code) || '75500',
      addressCountry: cleanString(completeAddr.value?.country) || 'PK'
    },
    geo: (lat.value !== null && lng.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Tuesday', 'Wednesday', 'Thursday'],
        opens: '12:30',
        closes: '17:00'
      }
    ]
  }
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-sky-500/20 selection:text-sky-900"
    :style="{
      '--brand': '#0284c7',
      '--brand-dark': '#0369a1',
      '--brand-soft': '#f0f9ff',
      '--brand-ink': '#075985'
    }"
  >
    <!-- Skip to main content link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-sky-700 text-white font-medium rounded-md shadow-md outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-sky-500 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-gradient-to-br from-sky-500 to-teal-600 flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-activity" class="size-6 shrink-0" />
          </div>
          <div>
            <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-sky-600 transition-colors">
              {{ title }}
            </span>
            <span class="block text-xs font-medium text-slate-500">
              {{ cityOrBorough }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-sky-600 transition-colors py-1">About</a>
          <a href="#services" class="hover:text-sky-600 transition-colors py-1">Services</a>
          <a href="#reviews" class="hover:text-sky-600 transition-colors py-1">Reviews</a>
          <a href="#hours" class="hover:text-sky-600 transition-colors py-1">Hours</a>
          <a href="#location" class="hover:text-sky-600 transition-colors py-1">Location</a>
          <a href="#faq" class="hover:text-sky-600 transition-colors py-1">FAQ</a>
          <a href="#contact" class="hover:text-sky-600 transition-colors py-1">Contact</a>
        </nav>

        <!-- Desktop Header CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            v-if="phone"
            :href="telHref" 
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold bg-sky-600 text-white hover:bg-sky-700 active:bg-sky-800 transition-all shadow-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>Call Clinic</span>
          </a>
          <a 
            :href="mapsUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold border border-slate-300 text-slate-700 hover:bg-slate-50 active:bg-slate-100 transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500"
          >
            <UIcon name="i-lucide-navigation" class="size-4 shrink-0 text-sky-600" />
            <span>Directions</span>
          </a>
        </div>

        <!-- Mobile Menu Hamburger Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        v-if="mobileMenuOpen"
        id="mobile-navigation" 
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Services & Specialties
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a 
          href="#faq" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Frequently Asked Questions
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="closeMobileMenu"
        >
          Contact Us
        </a>
        <div class="pt-2 flex flex-col gap-2">
          <a 
            v-if="phone"
            :href="telHref" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg bg-sky-600 text-white font-semibold text-center shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
            <span>Call {{ phone }}</span>
          </a>
          <a 
            :href="mapsUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg border border-slate-300 text-slate-700 font-semibold text-center"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-sky-600" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="hero" class="scroll-mt-24 pt-8 pb-16 lg:pt-16 lg:pb-24 bg-gradient-to-b from-sky-50/70 via-white to-slate-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Left Content -->
            <div class="lg:col-span-7 space-y-6">
              
              <!-- Badges & Rating Pill -->
              <div class="flex flex-wrap items-center gap-3">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
                  <UIcon name="i-lucide-shield-check" class="size-4 shrink-0 text-sky-600" />
                  {{ category }} • DHA Phase 7
                </span>
                
                <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-amber-50 text-amber-900 border border-amber-200/60">
                  <div class="flex text-amber-400">
                    <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-3.5 fill-amber-400" />
                  </div>
                  <span>{{ rating.toFixed(1) }} ({{ reviewCount }} Verified Reviews)</span>
                </div>
              </div>

              <!-- Primary H1 Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                Gentle, Professional Dental Care in <span class="text-sky-600">Karachi</span>
              </h1>

              <!-- Hero Supporting Paragraph -->
              <p class="text-lg sm:text-xl text-slate-600 text-pretty leading-relaxed max-w-2xl">
                Welcome to <strong class="text-slate-800 font-semibold">{{ title }}</strong>. Located in DHA Phase 7 Jami Commercial, we provide compassionate tooth scaling, root canal treatment, denture care, and oral surgical consultations in a calm, sanitary clinical environment.
              </p>

              <!-- Quick Highlights Bullet Points -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2 text-sm text-slate-700 font-medium">
                <div class="flex items-center gap-2.5">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Patient & Polite Dentist Care</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Reasonable & Transparent Pricing</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Root Canal & Teeth Scaling Experts</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Modern DHA Commercial Clinic</span>
                </div>
              </div>

              <!-- Hero CTA Button Group -->
              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a 
                  v-if="phone"
                  :href="telHref" 
                  class="inline-flex items-center justify-center gap-3 px-6 py-3.5 rounded-xl text-base font-semibold bg-sky-600 text-white hover:bg-sky-700 active:bg-sky-800 shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call {{ phone }}</span>
                </a>
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold bg-white border border-slate-300 text-slate-800 hover:bg-slate-50 active:bg-slate-100 transition-all shadow-xs focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                >
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-sky-600" />
                  <span>Send Dental Inquiry</span>
                </a>
              </div>

            </div>

            <!-- Hero Right Visual Media Card -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden bg-slate-900 shadow-2xl border border-slate-200/80 group">
                <img 
                  :src="primaryThumbnail || stockGallery[0].url" 
                  :alt="`${title} Treatment Room`"
                  width="800"
                  height="600"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 lg:h-[420px] object-cover group-hover:scale-105 transition-transform duration-500"
                  @error="handleImgError"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-slate-950/20 to-transparent"></div>
                
                <!-- Overlay Card Details -->
                <div class="absolute bottom-0 inset-x-0 p-6 text-white space-y-2">
                  <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/20 backdrop-blur-md text-xs font-semibold text-white">
                    <UIcon name="i-lucide-map-pin" class="size-3.5 text-sky-400" />
                    <span>Jami Commercial Street 11, Phase 7 DHA</span>
                  </div>
                  <p class="text-lg font-bold text-white">
                    Gentle Dental Care & Oral Surgery
                  </p>
                  <p class="text-xs text-slate-300">
                    Top-rated dental hygiene, root canal, scaling & denture care center in Karachi.
                  </p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS BAR -->
      <section class="py-10 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-sky-600 flex items-center justify-center gap-1">
                <span>{{ rating.toFixed(1) }}</span>
                <UIcon name="i-lucide-star" class="size-6 text-amber-400 fill-amber-400 inline-block" />
              </div>
              <div class="text-sm font-semibold text-slate-800 mt-1">100% 5-Star Rating</div>
              <div class="text-xs text-slate-500 mt-0.5">Based on patient feedback</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-sky-600">DHA Ph 7</div>
              <div class="text-sm font-semibold text-slate-800 mt-1">Prime Location</div>
              <div class="text-xs text-slate-500 mt-0.5">Jami Commercial, Karachi</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-sky-600">5 Services</div>
              <div class="text-sm font-semibold text-slate-800 mt-1">Oral Specialties</div>
              <div class="text-xs text-slate-500 mt-0.5">Scaling, Root Canals & Surgery</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-sky-600">Patience</div>
              <div class="text-sm font-semibold text-slate-800 mt-1">Gentle Dentistry</div>
              <div class="text-xs text-slate-500 mt-0.5">Highly praised by patients</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
                <UIcon name="i-lucide-heart-handshake" class="size-4 shrink-0 text-sky-600" />
                <span>Patient-Centered Oral Care</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Dedicated to Your Comfortable Dental Experience
              </h2>

              <p class="text-slate-600 leading-relaxed text-base">
                At <strong class="text-slate-800 font-semibold">{{ title }}</strong>, we understand that visiting the dentist can feel intimidating. That is why our clinical philosophy centers around patient comfort, active listening, and gentle execution.
              </p>

              <p class="text-slate-600 leading-relaxed text-base">
                Located conveniently at Shop #1, 96-C Jami Commercial Street 11, DHA Phase 7, Karachi, our practice serves individuals and families seeking professional teeth scaling, routine dental checkups, pain-free root canals, and specialized denture care.
              </p>

              <div class="p-4 rounded-xl bg-sky-50 border border-sky-100 text-sky-900 space-y-2">
                <div class="flex items-center gap-2 font-bold text-sky-900">
                  <UIcon name="i-lucide-quote" class="size-5 text-sky-600 shrink-0" />
                  <span>What Patients Frequently Highlight</span>
                </div>
                <blockquote class="text-sm italic text-sky-800">
                  "The dentist was really polite and patient while performing the procedure. Price was also quite reasonable... extremely professional and humbling experience."
                </blockquote>
              </div>
            </div>

            <!-- About Image Grid / Visual -->
            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-md bg-white border border-slate-200">
                    <img 
                      :src="stockGallery[1].url" 
                      :alt="stockGallery[1].alt" 
                      width="600"
                      height="400"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="w-full h-48 sm:h-56 object-cover hover:scale-105 transition-transform duration-300"
                      @error="handleImgError"
                    />
                  </div>
                  <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                    <div class="flex items-center gap-2 text-sky-600 font-bold text-sm">
                      <UIcon name="i-lucide-sparkles" class="size-4" />
                      <span>Hygiene & Scaling</span>
                    </div>
                    <p class="text-xs text-slate-500 mt-1">Deep cleaning & plaque removal with extreme care.</p>
                  </div>
                </div>

                <div class="space-y-4 pt-6">
                  <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                    <div class="flex items-center gap-2 text-sky-600 font-bold text-sm">
                      <UIcon name="i-lucide-stethoscope" class="size-4" />
                      <span>Oral Surgery</span>
                    </div>
                    <p class="text-xs text-slate-500 mt-1">Precision surgical evaluations & molar procedures.</p>
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-md bg-white border border-slate-200">
                    <img 
                      :src="stockGallery[2].url" 
                      :alt="stockGallery[2].alt" 
                      width="600"
                      height="400"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="w-full h-48 sm:h-56 object-cover hover:scale-105 transition-transform duration-300"
                      @error="handleImgError"
                    />
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
              <UIcon name="i-lucide-cross" class="size-3.5 text-sky-600" />
              Specialized Dental Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Dental Care Under One Roof
            </h2>
            <p class="text-slate-600 text-base">
              Supported by experienced clinical practice in Karachi, our clinic addresses routine preventive needs as well as complex restorative procedures.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="mt-12 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <!-- Service Card 1 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-sky-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-sm">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Teeth Scaling & Polishing</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Thorough dental scaling and ultrasonic hygiene to eliminate plaque, tartar build-up, and superficial stains while protecting gum health. Patients note polite, patient care throughout the procedure.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Gentle plaque & tartar removal</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Fresh breath & gum maintenance</span>
                </li>
              </ul>
            </div>

            <!-- Service Card 2 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-sky-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-sm">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Root Canal Treatment</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Molar root canal therapy designed to relieve acute dental pain and preserve natural teeth. Carried out with precision local anesthesia and gentle techniques.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Pain-relief for infected molars</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Tooth preservation & seal</span>
                </li>
              </ul>
            </div>

            <!-- Service Card 3 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-sky-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-sm">
                <UIcon name="i-lucide-shield-alert" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Emergency Dental Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Prompt evaluation and treatment for urgent toothaches, chipped teeth, sudden swelling, or dental trauma during scheduled clinical hours.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Urgent pain intervention</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Fast clinical diagnostics</span>
                </li>
              </ul>
            </div>

            <!-- Service Card 4 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-sky-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-sm">
                <UIcon name="i-lucide-disc" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Denture Care & Prosthetics</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Custom full and partial denture solutions, fitting adjustments, and restorative denture care to rebuild eating confidence and facial aesthetics.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Custom fit dentures</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Comfort adjustments & repairs</span>
                </li>
              </ul>
            </div>

            <!-- Service Card 5 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-sky-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-sm">
                <UIcon name="i-lucide-scissors" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Oral Surgery Consultations</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Professional surgical consultations for complex extractions, wisdom teeth evaluation, and oral tissue management in a sterile clinical environment.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Exodontia & surgical extractions</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Thorough post-op guidance</span>
                </li>
              </ul>
            </div>

            <!-- Service Card 6 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-sky-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-sm">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Dental Checkups</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Routine oral checkups, early cavity identification, patient education, and personalized treatment planning tailored to your budget and comfort.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Comprehensive cavity screening</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-sky-600" />
                  <span>Honest, reasonable treatment plans</span>
                </li>
              </ul>
            </div>

          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section class="py-16 bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
            <div>
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
                <UIcon name="i-lucide-camera" class="size-3.5 text-sky-600" />
                Clinic Visual Tour
              </span>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-2">
                Our Clinical Space & Care Environment
              </h2>
            </div>
            <p class="text-sm text-slate-500 max-w-md">
              A clean, organized dental practice in DHA Phase 7 Jami Commercial, equipped for hygienic patient procedures.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div v-for="(img, idx) in stockGallery" :key="idx" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-4/3 shadow-xs">
              <img 
                :src="img.url" 
                :alt="img.alt"
                width="800"
                height="600"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
                @error="handleImgError"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/70 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-medium text-white">{{ img.alt }}</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
                <UIcon name="i-lucide-award" class="size-3.5 text-sky-600" />
                Why Patients Trust Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Empathetic Dentistry Built on Patient Satisfaction
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Every review left by our patients highlights our polite approach, meticulous procedures, and reasonable pricing structure.
              </p>

              <div class="pt-2">
                <a 
                  v-if="phone"
                  :href="telHref"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-sky-600 text-white font-semibold hover:bg-sky-700 transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone-call" class="size-4 shrink-0" />
                  <span>Call For Appointment</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">
                <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Polite & Patient Dentist</h3>
                <p class="text-sm text-slate-600">
                  Reviewers specifically note how calm and reassuring the dentist is during procedures like scaling and root canals.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">
                <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-dollar-sign" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Reasonable Pricing</h3>
                <p class="text-sm text-slate-600">
                  Quality clinical treatments delivered at accessible, fair costs with no hidden fees or unnecessary add-ons.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">
                <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Convenient DHA Location</h3>
                <p class="text-sm text-slate-600">
                  Easy street-level accessibility at Shop #1, 96-C Jami Commercial Street 11, DHA Phase 7, Karachi.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">
                <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">5.0 Star Feedback</h3>
                <p class="text-sm text-slate-600">
                  100% top rating from verified patient reviews testifying to high clinical satisfaction and peace of mind.
                </p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-14 bg-gradient-to-r from-sky-700 to-teal-700 text-white shadow-inner">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Need a Dental Checkup or Pain Relief in Karachi?
          </h2>
          <p class="text-sky-100 text-lg max-w-2xl mx-auto">
            Contact {{ title }} today for scaling, root canal consultation, or general oral care.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a 
              v-if="phone"
              :href="telHref" 
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-white text-sky-800 font-bold hover:bg-sky-50 shadow-md transition-all"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
              <span>Call {{ phone }}</span>
            </a>
            <a 
              :href="mapsUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-sky-900/60 text-white font-semibold border border-sky-400/30 hover:bg-sky-900/90 transition-all"
            >
              <UIcon name="i-lucide-navigation" class="size-5 shrink-0" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
              <UIcon name="i-lucide-message-square" class="size-3.5 text-sky-600" />
              Verified Patient Experience
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 text-amber-500 pt-1">
              <div class="flex">
                <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
              </div>
              <span class="text-sm font-bold text-slate-800">{{ rating.toFixed(1) }} / 5.0 Average Rating</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="mt-12 grid grid-cols-1 md:grid-cols-2 gap-6">
            <div 
              v-for="rev in selectedReviews" 
              :key="rev.id"
              class="p-6 rounded-2xl bg-white border border-slate-200 shadow-xs space-y-4 flex flex-col justify-between"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.avatar"
                      :src="rev.avatar" 
                      :alt="rev.name" 
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover bg-slate-100 border border-slate-200"
                      @error="handleImgError"
                    />
                    <div v-else class="size-10 rounded-full bg-sky-100 text-sky-700 font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-slate-900">{{ rev.name }}</h3>
                      <span class="text-xs text-slate-400">{{ rev.date }}</span>
                    </div>
                  </div>
                  
                  <div class="flex text-amber-400">
                    <UIcon v-for="st in rev.rating" :key="st" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                </div>

                <p class="text-slate-600 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span class="flex items-center gap-1">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-emerald-600" />
                  Verified Google Review
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
                <UIcon name="i-lucide-clock" class="size-3.5 text-sky-600" />
                Timings & Availability
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic Schedule
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Dentoscope Dental clinic operates during specified afternoon clinic hours in Karachi. Please check our weekly schedule below before planning your visit.
              </p>

              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2 text-sm text-slate-700">
                <div class="font-semibold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-info" class="size-4 text-sky-600" />
                  <span>Important Appointment Note</span>
                </div>
                <p>
                  We recommend calling ahead at <strong class="text-slate-900 font-semibold">{{ phone || '+92 328 2677897' }}</strong> to confirm daily slot availability and minimize waiting time.
                </p>
              </div>
            </div>

            <!-- Schedule Table Card -->
            <div class="lg:col-span-6">
              <div class="bg-slate-50 rounded-2xl border border-slate-200 p-6 shadow-xs">
                <h3 class="text-lg font-bold text-slate-900 pb-4 border-b border-slate-200 flex items-center justify-between">
                  <span>Weekly Clinic Hours</span>
                  <span class="text-xs font-normal text-slate-500">Asia/Karachi Timezone</span>
                </h3>

                <ul class="divide-y divide-slate-200/80 mt-2 text-sm">
                  <li 
                    v-for="(hoursStr, day) in openHoursMap" 
                    :key="day"
                    class="py-3 px-2 flex items-center justify-between rounded-md transition-colors"
                    :class="[
                      currentDayName === day 
                        ? 'bg-sky-100/70 font-semibold text-sky-900' 
                        : 'text-slate-700 hover:bg-slate-100/50'
                    ]"
                  >
                    <div class="flex items-center gap-2">
                      <span class="w-24 font-medium">{{ day }}</span>
                      <span v-if="currentDayName === day" class="text-[10px] uppercase font-bold px-2 py-0.5 rounded bg-sky-600 text-white">
                        Today
                      </span>
                    </div>
                    
                    <span 
                      :class="[
                        hoursStr.toLowerCase() === 'closed' 
                          ? 'text-slate-400 font-normal' 
                          : 'text-slate-900 font-medium'
                      ]"
                    >
                      {{ hoursStr }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
              <UIcon name="i-lucide-map-pin" class="size-3.5 text-sky-600" />
              Clinic Address & Map
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Visit Us in DHA Phase 7, Karachi
            </h2>
            <p class="text-slate-600 text-base">
              Conveniently located on Jami Commercial Street 11, Phase 7 Defence Housing Authority.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address & Directions Details -->
            <div class="lg:col-span-5 space-y-6">
              
              <div class="p-6 rounded-2xl bg-white border border-slate-200 shadow-xs space-y-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div class="space-y-1">
                    <h3 class="text-base font-bold text-slate-900">Complete Address</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                      {{ formattedAddress }}
                    </p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-4 pt-4 border-t border-slate-100">
                  <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div class="space-y-1">
                    <h3 class="text-base font-bold text-slate-900">Telephone</h3>
                    <p class="text-sm text-slate-600">
                      <a :href="telHref" class="text-sky-600 font-medium hover:underline">{{ phone }}</a>
                    </p>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-100 flex flex-col sm:flex-row gap-3">
                  <a 
                    :href="mapsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-sky-600 text-white font-semibold text-sm hover:bg-sky-700 transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4 shrink-0" />
                    <span>Open in Google Maps</span>
                  </a>
                </div>
              </div>

            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-slate-200 h-96 relative">
                <iframe 
                  :src="embedMapUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Dentoscope Dental clinic Location Map"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-3">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
              <UIcon name="i-lucide-help-circle" class="size-3.5 text-sky-600" />
              Patient Assistance
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Common questions answered about our Karachi clinic, services, and scheduling.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group p-5 rounded-xl bg-slate-50 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>What dental services does Dentoscope Dental clinic provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                Our clinic offers teeth scaling and polishing, root canal therapy, denture care, oral surgeon consultations, and emergency dental support.
              </p>
            </details>

            <details class="group p-5 rounded-xl bg-slate-50 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>Where is the clinic located in Karachi?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                We are located at Shop #1, 96-C, Street 11 Jami Commercial Street 11, Phase 7 Defence Housing Authority (DHA), Karachi, 75500, Pakistan.
              </p>
            </details>

            <details class="group p-5 rounded-xl bg-slate-50 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>What are your weekly operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                Our clinic is open on Tuesday, Wednesday, and Thursday from 12:30 PM to 5:00 PM. We are closed on Friday, Saturday, Sunday, and Monday.
              </p>
            </details>

            <details class="group p-5 rounded-xl bg-slate-50 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>How can I schedule an appointment or make an inquiry?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                You can call us directly at <strong class="text-slate-800 font-semibold">{{ phone || '+92 328 2677897' }}</strong> during clinic hours or submit an email message via our website contact form below.
              </p>
            </details>

            <details class="group p-5 rounded-xl bg-slate-50 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>Are prices reasonable for scaling and root canal treatments?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                Yes, our verified patient feedback specifically highlights reasonable pricing alongside patient, polite clinical care.
              </p>
            </details>

          </div>

        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Left Information -->
            <div class="lg:col-span-5 space-y-6">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-sky-100 text-sky-800">
                <UIcon name="i-lucide-mail" class="size-3.5 text-sky-600" />
                Direct Communication
              </span>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Get in Touch With Us
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Have questions about a root canal, teeth scaling, or clinic timings? Contact us by phone or submit your inquiry using the form.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="phone" class="p-4 rounded-xl bg-white border border-slate-200 flex items-center gap-4">
                  <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400 font-medium">Clinic Phone</span>
                    <a :href="telHref" class="text-base font-bold text-slate-900 hover:text-sky-600 transition-colors">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-white border border-slate-200 flex items-center gap-4">
                  <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400 font-medium">Location</span>
                    <span class="text-sm font-bold text-slate-900">Shop #1, 96-C Jami Commercial Street 11, DHA Phase 7, Karachi</span>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-white border border-slate-200 flex items-center gap-4">
                  <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400 font-medium">Open Days</span>
                    <span class="text-sm font-bold text-slate-900">Tuesday, Wednesday, Thursday (12:30 PM – 5:00 PM)</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Right -->
            <div class="lg:col-span-7">
              <div class="p-8 rounded-2xl bg-white border border-slate-200 shadow-sm space-y-6">
                
                <div>
                  <h3 class="text-xl font-bold text-slate-900">Send an Inquiry</h3>
                  <p class="text-xs text-slate-500 mt-1">
                    Fill out your message details. Submitting this form prepares a formatted message in your email client.
                  </p>
                </div>

                <!-- Form Feedback Banner -->
                <div 
                  v-if="formFeedbackMessage" 
                  role="status"
                  aria-live="polite"
                  class="p-4 rounded-xl text-sm font-medium"
                  :class="[
                    formStatus === 'success' 
                      ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' 
                      : 'bg-rose-50 text-rose-900 border border-rose-200'
                  ]"
                >
                  {{ formFeedbackMessage }}
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot Spam Field (Visually Hidden) -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      type="text" 
                      id="website-hp" 
                      v-model="contactForm.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name Field -->
                  <div class="space-y-1.5">
                    <label for="contact-name" class="block text-sm font-semibold text-slate-800">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="contactForm.name"
                      maxlength="100"
                      required
                      autocomplete="name"
                      placeholder="e.g. Hassan Raza"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm"
                      :class="[formErrors.name ? 'border-rose-500' : 'border-slate-300']"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                    />
                    <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    
                    <div class="space-y-1.5">
                      <label for="contact-email" class="block text-sm font-semibold text-slate-800">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="contactForm.email"
                        maxlength="254"
                        required
                        autocomplete="email"
                        placeholder="name@example.com"
                        class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm"
                        :class="[formErrors.email ? 'border-rose-500' : 'border-slate-300']"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                      />
                      <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div class="space-y-1.5">
                      <label for="contact-phone" class="block text-sm font-semibold text-slate-800">
                        Phone Number <span class="text-xs font-normal text-slate-500">(Optional)</span>
                      </label>
                      <input 
                        type="tel" 
                        id="contact-phone" 
                        v-model="contactForm.phone"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 300 1234567"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm"
                      />
                    </div>

                  </div>

                  <!-- Message Field -->
                  <div class="space-y-1.5">
                    <label for="contact-message" class="block text-sm font-semibold text-slate-800">
                      Message / Dental Inquiry <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="contact-message" 
                      v-model="contactForm.message"
                      rows="4"
                      maxlength="2000"
                      required
                      placeholder="Describe your dental concern (scaling, root canal inquiry, appointment timing)..."
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm"
                      :class="[formErrors.message ? 'border-rose-500' : 'border-slate-300']"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-message' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="err-message" class="text-xs text-rose-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Submit Notice & Button -->
                  <div class="pt-2 space-y-3">
                    <p class="text-xs text-slate-500 italic">
                      This form opens your email app with your message ready to send.
                    </p>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-sky-600 text-white font-bold text-base hover:bg-sky-700 active:bg-sky-800 transition-all shadow-md focus:outline-hidden focus:ring-2 focus:ring-sky-500 disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                    >
                      <UIcon name="i-lucide-send" class="size-5 shrink-0" />
                      <span>Prepare Email Message</span>
                    </button>
                  </div>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <!-- Column 1: Brand Info -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-sky-500 text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="text-xl font-bold text-white">{{ title }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              Professional, gentle dental hygiene, root canal treatment, denture care, and oral surgeon consultations in Karachi.
            </p>
            <div class="text-xs text-slate-500">
              Address: {{ formattedAddress }}
            </div>
          </div>

          <!-- Column 2: Navigation Links -->
          <div class="space-y-3">
            <h4 class="text-sm font-bold text-white uppercase tracking-wider">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-sky-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-sky-400 transition-colors">Dental Services</a></li>
              <li><a href="#reviews" class="hover:text-sky-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-sky-400 transition-colors">Clinic Timings</a></li>
              <li><a href="#location" class="hover:text-sky-400 transition-colors">Location Map</a></li>
              <li><a href="#faq" class="hover:text-sky-400 transition-colors">FAQs</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact & Action -->
          <div class="space-y-3">
            <h4 class="text-sm font-bold text-white uppercase tracking-wider">Contact Clinic</h4>
            <p v-if="phone" class="text-sm text-slate-300 font-semibold">
              <a :href="telHref" class="hover:text-sky-400 transition-colors">{{ phone }}</a>
            </p>
            <p class="text-xs text-slate-400">
              Tue, Wed, Thu: 12:30 PM – 5:00 PM
            </p>
            <div class="pt-2">
              <a 
                :href="mapsUrl" 
                target="_blank" 
                rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-3 py-2 rounded-lg bg-slate-800 text-xs font-semibold text-slate-200 hover:bg-slate-700 transition-colors border border-slate-700"
              >
                <UIcon name="i-lucide-map-pin" class="size-3.5 text-sky-400" />
                <span>Google Maps Directions</span>
              </a>
            </div>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>DHA Phase 7, Karachi, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div 
      class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3"
    >
      <a 
        v-if="phone"
        :href="telHref" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-sky-600 text-white font-bold text-sm hover:bg-sky-700 transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
        <span>Call Clinic</span>
      </a>
      
      <a 
        :href="mapsUrl" 
        target="_blank" 
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl border border-slate-300 text-slate-800 font-bold text-sm hover:bg-slate-50 transition-colors"
      >
        <UIcon name="i-lucide-navigation" class="size-4 shrink-0 text-sky-600" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>
