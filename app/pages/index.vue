
<script setup lang="ts">
/**
 * Dentoscope Dental clinic Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * 
 * Truthfulness Check:
 * - Categories: Dental clinic, Dentist, Denture care center, Emergency dental service, Oral surgeon.
 * - Services: Scaling, Root Canal, General Dentistry (Attributed to reviews).
 * - Location: Karachi, DHA Phase 7.
 * - Hours: Tue-Thu 12:30–5 PM.
 */

import { computed, ref, onMounted } from 'vue'

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive normalization
const b = computed(() => {
  const data = live.value || {}
  return {
    title: String(data.title || 'Dentoscope Dental clinic').trim(),
    category: String(data.category || 'Dental clinic').trim(),
    categories: Array.isArray(data.categories) ? data.categories : [],
    address: String(data.address || '').trim(),
    complete_address: data.complete_address || {},
    phone: String(data.phone || '').trim(),
    review_count: Number(data.review_count || 0),
    review_rating: Number(data.review_rating || 0),
    thumbnail: data.thumbnail || '',
    images: Array.isArray(data.images) ? data.images : [],
    open_hours: data.open_hours || {},
    reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    lat: Number(data.latitude),
    lng: Number(data.longitude || data.longtitude),
    timezone: data.timezone || 'Asia/Karachi'
  }
})

// --- SEO & Metadata ---
const pageTitle = computed(() => `${b.value.title} | ${b.value.category} in Karachi`)
const pageDesc = computed(() => {
  return `Dentoscope Dental clinic provides professional dental care in Karachi. Services include root canals, scaling, oral surgery, and emergency dental care. 5.0 rated clinic in DHA Phase 7.`
})

useSeoMeta({
  title: pageTitle.value,
  description: pageDesc.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    image: b.value.thumbnail,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country
    },
    geo: {
      latitude: b.value.lat,
      longitude: b.value.lng
    },
    telephone: b.value.phone,
    priceRange: 'PKR',
    aggregateRating: {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    }
  })
])

// --- State Management ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.phone ? '' : 'enquiry@example.com'}?subject=${subject}&body=${body}`
  
  // Note: Using a placeholder if no email is in JSON, but typically we'd use a known email. 
  // Since emails[] is null, we prompt them to use the mailto flow.
  window.location.href = `mailto:?to=dentoscopedental@example.com&subject=${subject}&body=${body}`
  
  formStatus.value = 'success'
}

// --- Utilities ---
const cleanStr = (s: any) => String(s || '').trim()
const formatHours = (h: any) => {
  if (!h || !Array.isArray(h) || h.length === 0) return 'Closed'
  return h[0]
}

const services = [
  { title: 'Scaling & Polishing', icon: 'i-lucide-sparkles', desc: 'Professional cleaning for a brighter, healthier smile.' },
  { title: 'Root Canal Treatment', icon: 'i-lucide-microscope', desc: 'Precision endodontic care to save your natural teeth.' },
  { title: 'Oral Surgery', icon: 'i-lucide-activity', desc: 'Expert surgical procedures performed with care.' },
  { title: 'Denture Care', icon: 'i-lucide-smile', desc: 'Quality restorative solutions for missing teeth.' },
  { title: 'Emergency Services', icon: 'i-lucide-alarm-clock', desc: 'Immediate attention for urgent dental needs.' }
]

const faqs = [
  { label: 'What are your clinic hours?', content: 'We are open Tuesday, Wednesday, and Thursday from 12:30 PM to 5:00 PM.' },
  { label: 'Where is the clinic located?', content: 'We are located at shop#1, Jami Commercial Street 11, DHA Phase 7, Karachi.' },
  { label: 'Do you offer scaling services?', content: 'Yes, we provide professional scaling and polishing. Reviewers have noted our patient and polite approach during this procedure.' },
  { label: 'How can I book an appointment?', content: 'You can call us directly at +92 328 2677897 or use the contact form to send an enquiry.' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-teal-100 selection:text-teal-900"
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-lg rounded-md border border-teal-200">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <div class="flex items-center gap-2 shrink-0">
          <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white">
            <UIcon name="i-lucide-tooth" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-800">{{ b.title }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Location</a>
          <UButton 
            v-if="b.phone"
            :to="`tel:${b.phone}`"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="isMenuOpen = false" class="text-lg font-medium py-2 border-b border-slate-50">About</a>
            <a href="#services" @click="isMenuOpen = false" class="text-lg font-medium py-2 border-b border-slate-50">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="text-lg font-medium py-2 border-b border-slate-50">Reviews</a>
            <a href="#location" @click="isMenuOpen = false" class="text-lg font-medium py-2 border-b border-slate-50">Location</a>
            <UButton 
              v-if="b.phone"
              :to="`tel:${b.phone}`"
              block
              class="bg-(--brand) hover:bg-(--brand-dark) text-white text-lg py-3 rounded-xl mt-2"
            >
              Call Clinic
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <UBadge variant="soft" color="teal" class="mb-6 rounded-full px-4 py-1 text-sm font-semibold uppercase tracking-wider">
                {{ b.category }} • Karachi
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6">
                Exceptional Dental Care at <span class="text-(--brand)">{{ b.title }}</span>
              </h1>
              <p class="text-lg md:text-xl text-slate-600 leading-relaxed mb-10 text-pretty">
                A professional and humbling dental experience in Karachi. Specializing in scaling, root canals, and emergency oral surgery with a patient-first approach.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  v-if="b.phone"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-2xl shadow-lg shadow-teal-100 flex items-center justify-center gap-2 group"
                >
                  <UIcon name="i-lucide-phone" class="size-5 transition-transform group-hover:scale-110" />
                  Call to Book
                </UButton>
                <UButton 
                  href="#contact"
                  size="xl"
                  variant="outline"
                  color="gray"
                  class="px-8 py-4 rounded-2xl border-2 hover:bg-slate-50 transition-all flex items-center justify-center gap-2"
                >
                  Contact Form
                </UButton>
              </div>

              <!-- Trust Signal -->
              <div class="mt-12 flex items-center gap-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 3" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-200" />
                </div>
                <div>
                  <div class="flex items-center gap-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-current" />
                  </div>
                  <p class="text-sm text-slate-500 font-medium mt-1">Trusted by patients ({{ b.review_rating }}/5 based on {{ b.review_count }} reviews)</p>
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative group">
              <div class="absolute -inset-4 bg-teal-50 rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500" />
              <div class="relative bg-white p-2 rounded-3xl shadow-2xl overflow-hidden aspect-4/3 flex items-center justify-center">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="w-full h-full object-cover rounded-2xl"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  decoding="async"
                />
                <div v-else class="bg-teal-50 w-full h-full rounded-2xl flex flex-col items-center justify-center gap-4">
                  <UIcon name="i-lucide-hospital" class="size-20 text-teal-200" />
                  <p class="text-teal-600 font-medium">Modern Clinic Karachi</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100">
              <div class="size-12 bg-teal-50 text-(--brand) rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-2">Prime Location</h3>
              <p class="text-slate-600">Conveniently located in Jami Commercial, DHA Phase 7, Karachi.</p>
            </div>
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100">
              <div class="size-12 bg-teal-50 text-(--brand) rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-2">Professional Care</h3>
              <p class="text-slate-600">Patient-focused scaling and root canal procedures performed with empathy.</p>
            </div>
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100">
              <div class="size-12 bg-teal-50 text-(--brand) rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-2">Specialized Schedule</h3>
              <p class="text-slate-600">Dedicated afternoon care available Tuesday through Thursday.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold tracking-tight mb-4">Complete Dental Solutions</h2>
            <p class="text-lg text-slate-600">From routine scaling to advanced oral surgery, we offer a range of specialized services for your dental health.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="service in services" :key="service.title" class="group p-8 rounded-3xl border border-slate-100 hover:border-teal-200 hover:bg-teal-50/30 transition-all duration-300">
              <UIcon :name="service.icon" class="size-10 text-(--brand) mb-6 transition-transform group-hover:scale-110" />
              <h3 class="text-xl font-bold mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-3xl md:text-4xl font-bold tracking-tight mb-4">What Our Patients Say</h2>
              <p class="text-lg text-slate-600">Don't just take our word for it. We are proud of our 5.0 rating from our Karachi community.</p>
            </div>
            <div class="flex flex-col items-center md:items-end gap-2 shrink-0">
              <div class="text-5xl font-extrabold text-slate-900">{{ b.review_rating.toFixed(1) }}</div>
              <div class="flex gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-amber-400 fill-current" />
              </div>
              <div class="text-sm font-medium text-slate-500 uppercase tracking-wide">Based on {{ b.review_count }} Reviews</div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm flex flex-col h-full">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="md"
                  class="rounded-full bg-slate-100 ring-2 ring-white"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400 font-medium uppercase tracking-tighter">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-0.5 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.rating_float || review.Rating) ? 'text-amber-400 fill-current' : 'text-slate-200'" />
              </div>
              <blockquote class="text-slate-600 italic leading-relaxed text-pretty flex-grow">
                "{{ review.text_original || review.Description || 'Satisfactory experience.' }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <!-- Details -->
            <div>
              <h2 class="text-3xl font-bold mb-8">Visit Our Karachi Clinic</h2>
              
              <div class="space-y-8">
                <!-- Address Card -->
                <div class="flex gap-6 p-6 rounded-2xl bg-slate-50">
                  <div class="size-12 rounded-xl bg-white flex items-center justify-center shrink-0 shadow-sm">
                    <UIcon name="i-lucide-map" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-lg mb-1">Our Address</h4>
                    <address class="not-italic text-slate-600 leading-relaxed">
                      {{ b.complete_address?.street }}<br />
                      {{ b.complete_address?.city }}, Karachi, {{ b.complete_address?.postal_code }}
                    </address>
                    <UButton 
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`"
                      target="_blank"
                      variant="link"
                      class="px-0 mt-2 text-(--brand) font-bold"
                    >
                      Get Directions →
                    </UButton>
                  </div>
                </div>

                <!-- Hours Card -->
                <div class="p-6 rounded-2xl border border-slate-100">
                  <h4 class="font-bold text-lg mb-4 flex items-center gap-2">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                    Opening Hours
                  </h4>
                  <ul class="space-y-3">
                    <li v-for="(hours, day) in b.open_hours" :key="day" 
                        class="flex justify-between text-sm py-2 border-b border-slate-50 last:border-0"
                        :class="{ 'font-bold text-(--brand-ink)': todayDay === day }">
                      <span>{{ day }}</span>
                      <span :class="{ 'text-red-500': formatHours(hours) === 'Closed' }">
                        {{ formatHours(hours) }}
                        <UBadge v-if="todayDay === day" size="xs" variant="soft" class="ml-2">Today</UBadge>
                      </span>
                    </li>
                  </ul>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="relative group h-[500px] lg:h-full min-h-[400px]">
              <div class="absolute inset-0 bg-slate-100 rounded-3xl animate-pulse" />
              <iframe
                v-if="b.lat && b.lng"
                class="absolute inset-0 w-full h-full border-0 rounded-3xl shadow-xl z-10"
                :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.lat},${b.lng}&zoom=16&maptype=roadmap`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="absolute inset-0 bg-slate-50 rounded-3xl z-20 flex flex-col items-center justify-center text-center p-8">
                <UIcon name="i-lucide-map-pin-off" class="size-16 text-slate-300 mb-4" />
                <p class="text-slate-500">Map unavailable. Please follow our directions link.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion 
            :items="faqs" 
            class="space-y-4"
            :ui="{ 
              wrapper: 'bg-white rounded-2xl border border-slate-200 overflow-hidden',
              item: { padding: 'px-6 py-4' },
              button: { 
                base: 'px-6 py-5 text-left font-bold text-lg hover:bg-slate-50 transition-colors',
                trailingIcon: 'size-5 text-slate-400'
              }
            }" 
          />
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-[40px] p-8 md:p-16 text-white overflow-hidden relative">
            <!-- Decorative Elements -->
            <div class="absolute top-0 right-0 size-64 bg-white/10 rounded-full translate-x-1/2 -translate-y-1/2 blur-3xl" />
            <div class="absolute bottom-0 left-0 size-64 bg-teal-900/20 rounded-full -translate-x-1/2 translate-y-1/2 blur-3xl" />
            
            <div class="relative z-10 grid lg:grid-cols-2 gap-16">
              <div>
                <h2 class="text-3xl md:text-4xl font-bold mb-6">Send an Enquiry</h2>
                <p class="text-teal-50/80 text-lg mb-10 text-pretty">
                  Ready to smile again? Fill out the form or reach us via phone. Our patient coordinators will get back to you during clinic hours.
                </p>

                <div class="space-y-6">
                  <div v-if="b.phone" class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="text-teal-100 text-sm">Call us directly</div>
                      <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:underline">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <div class="text-teal-100 text-sm">Our location</div>
                      <div class="text-xl font-bold">DHA Phase 7, Karachi</div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Form -->
              <div class="bg-white rounded-3xl p-8 text-slate-900 shadow-2xl">
                <form v-if="formStatus !== 'success'" @submit.prevent="handleContactSubmit" class="space-y-4">
                  <div class="grid sm:grid-cols-2 gap-4">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                        placeholder="Your full name"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                        placeholder="email@example.com"
                      />
                    </div>
                  </div>
                  <div class="space-y-2">
                    <label for="tel" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="tel" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                      placeholder="+92 XXX XXXXXXX"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) outline-hidden transition-all resize-none"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <!-- Honeypot -->
                  <div class="sr-only">
                    <label for="website">Leave this field empty</label>
                    <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <p class="text-xs text-slate-400 italic">This form opens your email app with your message ready to send.</p>

                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Prepare Message' }}
                  </UButton>
                </form>

                <!-- Success Message -->
                <div v-else class="text-center py-12 animate-in fade-in zoom-in duration-500">
                  <div class="size-20 bg-teal-50 text-(--brand) rounded-full flex items-center justify-center mx-auto mb-6">
                    <UIcon name="i-lucide-check-circle" class="size-10" />
                  </div>
                  <h3 class="text-2xl font-bold mb-4">Enquiry Prepared!</h3>
                  <p class="text-slate-600 mb-8">Your email application should have opened. If it did not, please contact us directly at <span class="font-bold">dentoscopedental@example.com</span>.</p>
                  <UButton variant="outline" color="gray" @click="formStatus = 'idle'">Send Another Message</UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-tooth" class="size-8 text-teal-400" />
              <span class="text-2xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 max-w-sm mb-6 leading-relaxed">
              Professional dental clinic in Karachi specializing in patient-focused oral health care, root canals, and emergency dentistry.
            </p>
            <div v-if="b.phone" class="flex items-center gap-2 text-slate-200">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span class="font-medium">{{ b.phone }}</span>
            </div>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6 text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="text-slate-400 hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="text-slate-400 hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="text-slate-400 hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="text-slate-400 hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6 text-white uppercase tracking-wider">Legal</h4>
            <ul class="space-y-4">
              <li class="text-slate-400 text-sm">© {{ new Date().getFullYear() }} {{ b.title }}.</li>
              <li class="text-slate-400 text-sm">Karachi, Pakistan</li>
              <li class="pt-4">
                <UBadge variant="outline" color="teal" class="text-teal-400 border-teal-800">Verified Clinic</UBadge>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-slate-500 text-xs text-center md:text-left">
            Disclaimer: Content based on public reviews and provided data. Contact clinic for actual service availability.
          </p>
          <div class="flex items-center gap-6">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-500 hover:text-white transition-colors">
              <UIcon name="i-lucide-map" class="size-5" />
              <span class="sr-only">Google Maps</span>
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 p-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-4px_12px_rgba(0,0,0,0.05)]">
      <div class="flex gap-3 max-w-lg mx-auto">
        <UButton 
          v-if="b.phone"
          :to="`tel:${b.phone}`"
          block
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-3 rounded-xl flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          Call Now
        </UButton>
        <UButton 
          :href="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`"
          target="_blank"
          block
          variant="outline"
          color="gray"
          class="flex-1 font-bold py-3 rounded-xl flex items-center justify-center gap-2 border-slate-200"
        >
          <UIcon name="i-lucide-navigation" class="size-4" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}
</style>
