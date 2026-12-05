<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg, defineWebSite, defineWebPage } from '#imports'

/**
 * Lavenza Beauty & Grooming Bar - Landing Page
 * Created with Nuxt 4, Vue 3, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => liveData.value || null)

// --- Helper Functions ---
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const formatRating = (val: unknown): string => {
  const num = Number(val)
  return Number.isFinite(num) ? num.toFixed(1) : '0.0'
}

// --- Navigation & State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const imageErrors = ref(new Set<string>())

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const navLinks = computed(() => {
  const links = [
    { name: 'About', href: '#about' },
    { name: 'Services', href: '#services' }
  ]
  if (allReviews.value.length > 0) links.push({ name: 'Reviews', href: '#reviews' })
  links.push({ name: 'Contact', href: '#contact' })
  return links
})

const handleImageError = (url: string) => {
  imageErrors.value.add(url)
}

// --- Business Specific Logic ---
const allReviews = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...raw, ...extended]
  const unique = new Map()
  combined.forEach(r => {
    const id = r?.review_id || r?.Name + r?.published_at
    if (id && !unique.has(id) && (r?.Description || r?.text_original)) {
      unique.set(id, r)
    }
  })
  return Array.from(unique.values()).slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  
  safeArray(b.value?.images).forEach(img => {
    if (typeof img === 'string') imgs.push(img)
  })

  allReviews.value.forEach(rev => {
    safeArray(rev?.Images).forEach(img => {
      if (typeof img === 'string') imgs.push(img)
    })
  })

  return [...new Set(imgs)].filter(url => !imageErrors.value.has(url)).slice(0, 9)
})

const businessEmail = computed(() => b.value?.emails?.[0] || '')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))

const mapsUrl = computed(() => {
  if (b.value?.latitude && (b.value?.longitude || b.value?.longtitude)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude || b.value.longtitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`
})

// --- Contact Form ---
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!form.value.name.trim()) errors.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.message = 'Message cannot be empty'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const submitForm = () => {
  if (!validateForm()) return
  if (form.value.website) { // Honeypot trigger
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailto = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`
  window.location.href = mailto
  
  formStatus.value = 'success'
}

// --- SEO & Metadata ---
const pageTitle = computed(() => {
  const name = b.value?.title || 'Lavenza Beauty & Grooming Bar'
  const city = b.value?.complete_address?.city || 'Islamabad'
  return `${name} | Premium Beauty Salon in ${city}`
})

const pageDesc = computed(() => {
  const rating = formatRating(b.value?.review_rating)
  return `Experience premium beauty and grooming at Lavenza in Union Gold Mall, Islamabad. Rated ${rating}/5 by ${b.value?.review_count || 'many'} happy clients. Specialized in HydraFacials, Nanoplastia, and Hair Design.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useSchemaOrg([
  defineWebSite({ name: b.value?.title || 'Lavenza Beauty' }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: b.value?.title,
    description: pageDesc.value,
    url: b.value?.web_site || undefined,
    telephone: b.value?.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: safeArray(hours)[0]?.split('–')[0]?.trim(),
      closes: safeArray(hours)[0]?.split('–')[1]?.trim()
    })),
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-[--brand-soft] selection:text-[--brand-ink]"
    style="--brand: #9365B8; --brand-dark: #6B468F; --brand-soft: #F4F0F9; --brand-ink: #2D1B41;"
  >
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-(--brand) text-white px-4 py-2 rounded-md z-50">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/80 backdrop-blur-md border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between" aria-label="Global Navigation">
        <div class="flex items-center gap-2">
          <span class="text-xl font-serif font-bold tracking-tight text-(--brand-ink)">
            {{ b?.title || 'Lavenza' }}
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.name" 
            :href="link.href"
            class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors"
          >
            {{ link.name }}
          </a>
          <UButton 
            v-if="phoneNumber"
            :to="`tel:${phoneNumber}`"
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white shadow-sm"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-neutral-600 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-xl md:hidden"
        >
          <div class="p-4 flex flex-col gap-4">
            <a 
              v-for="link in navLinks" 
              :key="link.name" 
              :href="link.href"
              class="px-4 py-2 text-lg font-medium text-neutral-700 active:bg-(--brand-soft) rounded-lg"
              @click="isMenuOpen = false"
            >
              {{ link.name }}
            </a>
            <div class="pt-4 border-t border-neutral-100 grid grid-cols-2 gap-3">
              <UButton 
                v-if="phoneNumber"
                :to="`tel:${phoneNumber}`"
                block
                class="bg-(--brand) text-white"
              >
                Call
              </UButton>
              <UButton 
                :to="mapsUrl"
                target="_blank"
                variant="outline"
                block
                class="border-(--brand) text-(--brand-ink)"
              >
                Directions
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-6 animate-fade-in">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold">
              <UIcon name="i-lucide-star" class="size-4" />
              {{ formatRating(b?.review_rating) }} / 5.0 ({{ b?.review_count }} Reviews)
            </div>
            
            <h1 class="text-4xl md:text-6xl font-serif font-bold text-neutral-900 leading-tight">
              {{ b?.title || 'Lavenza Beauty & Grooming Bar' }}
            </h1>
            
            <p class="text-lg md:text-xl text-neutral-600 max-w-lg text-pretty">
              Islamabad's premier destination for professional beauty and grooming services. 
              Located in the heart of F-7 Markaz at Union Gold Mall.
            </p>

            <div class="flex flex-wrap gap-4 pt-4">
              <UButton 
                v-if="phoneNumber"
                :to="`tel:${phoneNumber}`"
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg transition-transform hover:scale-105 active:scale-95"
              >
                Book Your Session
              </UButton>
              <UButton 
                href="#services"
                size="xl"
                variant="ghost"
                class="text-(--brand-ink) hover:bg-(--brand-soft) px-8 rounded-full"
              >
                Our Services
              </UButton>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
            <div class="relative aspect-square rounded-2xl overflow-hidden shadow-2xl bg-neutral-100">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail"
                :alt="b?.title"
                fetchpriority="high"
                loading="eager"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover"
                @error="handleImageError(b.thumbnail)"
              />
              <div v-else class="w-full h-full flex items-center justify-center text-(--brand-ink)/20">
                <UIcon name="i-lucide-sparkles" class="size-24" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-neutral-50 py-12">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">{{ formatRating(b?.review_rating) }}</div>
              <div class="text-sm text-neutral-500 uppercase tracking-widest font-semibold">Client Rating</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">{{ b?.review_count || '440+' }}</div>
              <div class="text-sm text-neutral-500 uppercase tracking-widest font-semibold">Happy Reviews</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">F-7 Markaz</div>
              <div class="text-sm text-neutral-500 uppercase tracking-widest font-semibold">Prime Location</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">
                {{ todayDay && b?.open_hours?.[todayDay] ? safeArray(b.open_hours[todayDay])[0] : '11AM - 8PM' }}
              </div>
              <div class="text-sm text-neutral-500 uppercase tracking-widest font-semibold">Open Today</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="mb-16 text-center max-w-2xl mx-auto space-y-4">
            <h2 class="text-3xl md:text-5xl font-serif font-bold">Expert Care & Services</h2>
            <p class="text-neutral-600 text-lg">
              Our professional team is dedicated to providing high-quality treatments using advanced techniques 
              for skin, hair, and grooming.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-white border border-neutral-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkle" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Skin Treatments</h3>
              <p class="text-neutral-600 mb-4">HydraFacials and specialized skin rejuvenation for a fresh, glowing complexion.</p>
              <ul class="space-y-2 text-sm text-neutral-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> HydraFacial</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Medical Grade Facials</li>
              </ul>
            </div>

            <div class="p-8 rounded-2xl bg-(--brand-ink) text-white shadow-xl scale-105 relative z-10">
              <div class="size-12 rounded-xl bg-white/10 text-white flex items-center justify-center mb-6">
                <UIcon name="i-lucide-scissors" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Hair Artistry</h3>
              <p class="text-neutral-100/80 mb-4">Advanced hair repair and styling including Nanoplastia and professional dye services.</p>
              <ul class="space-y-2 text-sm text-white/60">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Nanoplastia Treatment</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Creative Hair Dye</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Professional Grooming</li>
              </ul>
            </div>

            <div class="p-8 rounded-2xl bg-white border border-neutral-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hand" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Grooming & Care</h3>
              <p class="text-neutral-600 mb-4">Complete manicure, pedicure, and grooming services for both ladies and gentlemen.</p>
              <ul class="space-y-2 text-sm text-neutral-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Manicure & Pedicure</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-(--brand)" /> Hair Spa & Wash</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-serif font-bold mb-12 text-center">Inside Our Studio</h2>
          <div class="columns-2 md:columns-3 gap-4 space-y-4">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="break-inside-avoid rounded-xl overflow-hidden group relative"
            >
              <img 
                :src="img" 
                alt="Salon gallery image"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full object-cover group-hover:scale-105 transition-transform duration-500"
                @error="handleImageError(img)"
              />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row items-end justify-between gap-6 mb-12">
            <div class="space-y-4">
              <h2 class="text-3xl md:text-5xl font-serif font-bold">Client Experiences</h2>
              <p class="text-neutral-600">What our valued guests have to say about Lavenza.</p>
            </div>
            <div class="flex items-center gap-4 p-4 bg-white border border-neutral-100 rounded-2xl">
              <div class="text-4xl font-bold text-(--brand-ink)">{{ formatRating(b?.review_rating) }}</div>
              <div class="space-y-1">
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-neutral-500 font-medium uppercase tracking-tighter">Verified Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in allReviews" 
              :key="rev.review_id"
              class="bg-white p-6 rounded-2xl border border-neutral-100 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in Math.floor(rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-neutral-700 italic leading-relaxed line-clamp-5">"{{ rev.text_original || rev.Description }}"</p>
              </div>
              <div class="flex items-center gap-3 mt-6">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-xs overflow-hidden shrink-0">
                  <img 
                    v-if="rev.ProfilePicture" 
                    :src="rev.ProfilePicture" 
                    :alt="rev.Name"
                    class="size-full object-cover"
                    referrerpolicy="no-referrer"
                  />
                  <span v-else>{{ rev.Name?.[0] || 'U' }}</span>
                </div>
                <div class="min-w-0">
                  <div class="font-bold text-neutral-900 truncate">{{ rev.Name }}</div>
                  <div class="text-xs text-neutral-400">{{ rev.When }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 bg-white border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          <div class="space-y-10">
            <div>
              <h2 class="text-3xl font-serif font-bold mb-6">Visit Our Studio</h2>
              <div class="space-y-4">
                <div v-if="address" class="flex gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0" />
                  <div>
                    <div class="font-bold">Address</div>
                    <p class="text-neutral-600">{{ address }}</p>
                  </div>
                </div>
                <div v-if="phoneNumber" class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0" />
                  <div>
                    <div class="font-bold">Phone</div>
                    <p class="text-neutral-600">{{ phoneNumber }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div>
              <h3 class="text-xl font-bold mb-6">Business Hours</h3>
              <div class="space-y-2">
                <div 
                  v-for="(hours, day) in b?.open_hours" 
                  :key="day"
                  class="flex justify-between py-2 border-b border-neutral-50 last:border-0"
                  :class="{ 'text-(--brand) font-bold': day === todayDay }"
                >
                  <span class="w-24">{{ day }}</span>
                  <span class="text-neutral-600">{{ safeArray(hours)[0] || 'Closed' }}</span>
                </div>
              </div>
            </div>
          </div>

          <div class="h-[500px] rounded-3xl overflow-hidden shadow-inner bg-neutral-100 relative group">
            <iframe 
              v-if="b?.latitude && (b?.longitude || b?.longtitude)"
              width="100%" 
              height="100%" 
              style="border:0" 
              loading="lazy" 
              allowfullscreen 
              referrerpolicy="no-referrer-when-downgrade"
              :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude || b.longtitude}`"
            ></iframe>
            <div v-else class="size-full flex flex-col items-center justify-center text-center p-12 bg-(--brand-soft)/30">
              <UIcon name="i-lucide-map" class="size-16 text-(--brand)/20 mb-4" />
              <p class="text-neutral-500">View our location in Union Gold Mall, F-7 Markaz</p>
              <UButton :to="mapsUrl" target="_blank" variant="link">Open in Google Maps</UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 bg-white p-8 md:p-12 rounded-3xl shadow-xl">
          <div class="text-center mb-10 space-y-4">
            <h2 class="text-3xl font-serif font-bold">Send an Enquiry</h2>
            <p class="text-neutral-600">Reach out for bookings or specific service questions.</p>
          </div>

          <div v-if="formStatus === 'success'" class="text-center py-12 animate-fade-in space-y-4" aria-live="polite">
            <div class="size-16 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-4">
              <UIcon name="i-lucide-check" class="size-8" />
            </div>
            <h3 class="text-2xl font-bold">Message Prepared!</h3>
            <p class="text-neutral-600">Your email app should have opened with your message. If it did not, please contact us directly at <span class="font-bold">{{ businessEmail || phoneNumber }}</span>.</p>
            <UButton @click="formStatus = 'idle'" variant="soft">Send another enquiry</UButton>
          </div>

          <form v-else @submit.prevent="submitForm" class="space-y-6">
            <!-- Honeypot -->
            <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
            
            <div class="grid md:grid-cols-2 gap-6">
              <div class="space-y-2">
                <label for="form-name" class="text-sm font-semibold text-neutral-700">Full Name</label>
                <input 
                  id="form-name" 
                  v-model="form.name" 
                  type="text" 
                  required 
                  maxlength="100"
                  class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                  :class="{ 'border-red-400': formErrors.name }"
                  autocomplete="name"
                />
                <p v-if="formErrors.name" class="text-xs text-red-500">{{ formErrors.name }}</p>
              </div>

              <div class="space-y-2">
                <label for="form-email" class="text-sm font-semibold text-neutral-700">Email Address</label>
                <input 
                  id="form-email" 
                  v-model="form.email" 
                  type="email" 
                  required 
                  maxlength="254"
                  class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                  :class="{ 'border-red-400': formErrors.email }"
                  autocomplete="email"
                />
                <p v-if="formErrors.email" class="text-xs text-red-500">{{ formErrors.email }}</p>
              </div>
            </div>

            <div class="space-y-2">
              <label for="form-phone" class="text-sm font-semibold text-neutral-700">Phone Number (Optional)</label>
              <input 
                id="form-phone" 
                v-model="form.phone" 
                type="tel" 
                maxlength="30"
                class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                autocomplete="tel"
              />
            </div>

            <div class="space-y-2">
              <label for="form-message" class="text-sm font-semibold text-neutral-700">Message</label>
              <textarea 
                id="form-message" 
                v-model="form.message" 
                rows="4" 
                required 
                maxlength="2000"
                class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                :class="{ 'border-red-400': formErrors.message }"
              ></textarea>
              <p v-if="formErrors.message" class="text-xs text-red-500">{{ formErrors.message }}</p>
            </div>

            <div class="pt-4 space-y-4">
              <UButton 
                type="submit" 
                size="xl" 
                block 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 shadow-lg"
                :loading="formStatus === 'sending'"
              >
                {{ businessEmail ? 'Prepare Email' : 'Send Enquiry' }}
              </UButton>
              <p class="text-xs text-center text-neutral-400 italic">
                * This form will open your email application with your message ready to send.
              </p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-4 gap-12">
        <div class="md:col-span-2 space-y-6">
          <div class="text-2xl font-serif font-bold text-white">{{ b?.title || 'Lavenza' }}</div>
          <p class="text-neutral-400 max-w-sm">
            Professional beauty salon and grooming bar located in Islamabad. Specialized in expert skin care, 
            hair design, and luxury grooming services.
          </p>
          <div class="flex gap-4">
            <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" icon="i-lucide-phone" variant="ghost" class="text-white hover:bg-white/10" />
            <UButton :to="mapsUrl" target="_blank" icon="i-lucide-map-pin" variant="ghost" class="text-white hover:bg-white/10" />
          </div>
        </div>

        <div>
          <div class="font-bold mb-6 text-(--brand)">Quick Links</div>
          <ul class="space-y-4">
            <li v-for="link in navLinks" :key="link.name">
              <a :href="link.href" class="text-neutral-400 hover:text-white transition-colors text-sm">{{ link.name }}</a>
            </li>
          </ul>
        </div>

        <div>
          <div class="font-bold mb-6 text-(--brand)">Connect</div>
          <p class="text-neutral-400 text-sm mb-4">{{ address }}</p>
          <a :href="`tel:${phoneNumber}`" class="text-white font-bold text-lg block mb-4">{{ phoneNumber }}</a>
          <p class="text-xs text-neutral-500">&copy; {{ new Date().getFullYear() }} Lavenza Beauty & Grooming Bar. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 w-full z-50 md:hidden pb-[env(safe-area-inset-bottom)] px-4 pb-4">
      <div class="bg-white rounded-2xl shadow-2xl border border-neutral-100 flex p-2 gap-2">
        <UButton 
          v-if="phoneNumber"
          :to="`tel:${phoneNumber}`"
          icon="i-lucide-phone"
          block
          size="lg"
          class="bg-(--brand) text-white"
        >
          Call
        </UButton>
        <UButton 
          :to="mapsUrl"
          target="_blank"
          icon="i-lucide-map"
          block
          size="lg"
          variant="outline"
          class="border-(--brand) text-(--brand-ink)"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fade-in 0.8s ease-out forwards;
}

/* Base custom font stack if available or fallback */
:root {
  font-family: 'Inter', system-ui, sans-serif;
}

h1, h2, h3, .font-serif {
  font-family: 'Playfair Display', Georgia, serif;
}
</style>
