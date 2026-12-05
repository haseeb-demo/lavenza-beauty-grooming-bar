<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

useSeoMeta({
  title: 'Lavenza Beauty & Grooming Bar | Beauty salon in Islamabad',
  description: 'Experience premium beauty care, HydraFacials, Nanoplastia, hair styling, manicures, and pedicures at Lavenza Beauty & Grooming Bar in F-7 Markaz, Islamabad.',
  ogTitle: 'Lavenza Beauty & Grooming Bar | Beauty salon in Islamabad',
  ogDescription: 'Experience premium beauty care, HydraFacials, Nanoplastia, hair styling, manicures, and pedicures at Lavenza Beauty & Grooming Bar in F-7 Markaz, Islamabad.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Lavenza Beauty & Grooming Bar | Beauty salon in Islamabad',
  twitterDescription: 'Experience premium beauty care, HydraFacials, Nanoplastia, hair styling, manicures, and pedicures at Lavenza Beauty & Grooming Bar in F-7 Markaz, Islamabad.'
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
  defineLocalBusiness({
    name: 'Lavenza Beauty & Grooming Bar',
    image: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcy56o-IYd4jqvlECZK__Q6uTaB7EUiYUreZlaKt7bZ5WTfU9vLzTnK64fDOFtkJ4qmgYoeUGvRgDcxOKSYLIyIyafDsFJgc8Qn8EJy3DSQ4JGNDnZbs-tlYYlNrGgd8X4vwRW7-wHtKUI=w408-h409-k-no',
    telephone: '+92 330 3111199',
    address: {
      streetAddress: '3rd Floor, Union Gold Mall, F-7 Markaz',
      addressLocality: 'Islamabad',
      postalCode: '44220',
      addressCountry: 'PK'
    },
    geo: {
      latitude: 33.7230357,
      longitude: 73.0596779
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '11:00',
        closes: '20:00'
      }
    ],
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: 4.8,
      reviewCount: 442
    }
  }),
  defineWebPage({
    name: 'Lavenza Beauty & Grooming Bar - Home'
  }),
  defineWebSite({
    name: 'Lavenza Beauty & Grooming Bar'
  })
])

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback static raw data mirroring input data when fetch fails
const staticData = {
  "longitude": 73.0596779,
  "title": "Lavenza Beauty & Grooming Bar",
  "categories": ["Beauty salon"],
  "category": "Beauty salon",
  "address": "3rd Floor, Lavenza Beauty & Grooming Bar, Union Gold Mall, F-7 Markaz F 7 Markaz F-7, Islamabad, 44220, Pakistan",
  "open_hours": {
    "Friday": ["11 AM–8 PM"],
    "Monday": ["11 AM–8 PM"],
    "Saturday": ["11 AM–8 PM"],
    "Sunday": ["11 AM–8 PM"],
    "Thursday": ["11 AM–8 PM"],
    "Tuesday": ["11 AM–8 PM"],
    "Wednesday": ["11 AM–8 PM"]
  },
  "web_site": "",
  "phone": "+92 330 3111199",
  "plus_code": "P3F5+6V Islamabad, Pakistan",
  "review_count": 442,
  "review_rating": 4.8,
  "reviews_per_rating": { "1": 15, "2": 1, "3": 1, "4": 18, "5": 407 },
  "latitude": 33.7230357,
  "longtitude": 73.0596779,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLcy56o-IYd4jqvlECZK__Q6uTaB7EUiYUreZlaKt7bZ5WTfU9vLzTnK64fDOFtkJ4qmgYoeUGvRgDcxOKSYLIyIyafDsFJgc8Qn8EJy3DSQ4JGNDnZbs-tlYYlNrGgd8X4vwRW7-wHtKUI=w408-h409-k-no",
  "timezone": "Asia/Karachi",
  "place_id": "ChIJNYaObO6_3zgRH-bceXzbJ00",
  "images": [],
  "complete_address": {
    "borough": "F-7 Markaz F 7 Markaz F-7",
    "street": "3rd Floor, Union Gold Mall",
    "city": "Islamabad",
    "postal_code": "44220",
    "state": "",
    "country": "PK"
  },
  "user_reviews": [
    {
      "Name": "Maleeha Ali",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJrgHkRAl9HIvbWnafPDjciCRex9gZFcI9MDCOaFcZzBOYPLQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Visited Lavenza Beauty Salon again this year, and once again, I had such a lovely experience!\n\nClara did my HydraFacial, and she was amazing as always. My skin felt so fresh and glowing afterward.\n\nI also got my manicure, pedicure, and hair wash done by Eman and Sadaf, and they both did a wonderful job.\n\nEveryone was so sweet, welcoming, and attentive throughout my visit. It’s always nice to come back to a place where you know you’ll be taken care of.\n\nThank you, ladies, for another great experience! ❤️",
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xWRWRuUkpNSFIzVUVKYVpXNUliMnhYYkd4M2RYYxAB",
      "published_at": "2026-10-25T07:07:27.539576Z"
    },
    {
      "Name": "Samar Abdullah",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjU3DFHOR0Gj5UBtHZbNrJ2_TMEUKoIZv3hprqX03iuzTtJyWQYmCw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had a wonderful experience at Lavenza after getting my Nanoplastia treatment done. The staff was extremely cooperative, welcoming, and professional.\n\nA special thanks to Clara, who did an amazing job! She was very attentive, carefully checked every step, and made sure everything was done perfectly. Her dedication and attention to detail really made a difference.\n\nThank you, Clara and Sara, for such an amazing experience and excellent service. Highly recommended! ❤️",
      "When": "3 weeks ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tOdGVVaHRhekU0TFVSR1pVcEZjMlYxYzBWNVFWRRAB",
      "published_at": "2026-11-12T17:00:32.389325Z"
    },
    {
      "Name": "Maxni khan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjU0FeH6StSJ2mwfIV4YTcseTY9yi8-zXKRi_-MWdqxpDV9xowM=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had a wonderful experience at this salon! The service was amazing and I am so happy with my hair dye. Kiran did an amazing job with my hair. she was professional friendly and took the time to make sure everything turned out exactly the way I wanted. I absolutely love the color and the overall result. Thank you Kiran, and the whole team for the great service! Highly recommend this salon",
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tkeWMxWlRjRUpUUmpKVWJuQkhSMWxRTlZkbmNtYxAB",
      "published_at": "2026-08-29T15:03:41.142725Z"
    },
    {
      "Name": "Aleeha Amir",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKz2XRmqVnTg7UCOPXkMi-pjjfqgExjlZG7Kis__49hVlMuuCuX=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had a wonderful experience at Lavenza Beauty & Grooming Bar! Katherine and Sadaf did an amazing job with my pedicure and facial. Both were very professional, gentle, and attentive. I’m really happy with the services and would definitely recommend them",
      "When": "2 weeks ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xSR05WVnRORkpYZEhwT2FYQkVWamRFWlZaalEyYxAB",
      "published_at": "2026-11-16T12:30:39.373064Z"
    },
    {
      "Name": "Hira Khan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJA4Rssjbjxl8Bv3grjKlRQZg2EWT_aCoSQuxO08GYiR495eA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I truly appreciate Zain’s work! He is highly professional, talented, and pays great attention to detail. Highly recommended for anyone looking for excellent hair services.",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc0qIe-Wdzg8A2oSkq0ZMBkPBD5y_Wm0IF8ZeB6Oiga08AhjZ9OYG7-OelDeIAyrIJHKfugy-KmyYPgcVzyGmXn7RdHuTWHAqIQQupIiXz_K_rWR8hZz7-wGGfO318ymDLVqPWjMgOwJLB1=k-no"
      ],
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2taUFRpMTNhRXhHZUVSc1gyWmFSMWx1U0Y4NFdHYxAB",
      "published_at": "2026-10-20T11:10:47.313164Z"
    }
  ]
}

const b = computed(() => live.value || staticData)

// Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Lavenza Beauty & Grooming Bar')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const bizPhone = computed(() => cleanString(b.value?.phone) || '')
const bizAddress = computed(() => cleanString(b.value?.address) || '')
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail) || '')
const bizRating = computed(() => safeNumber(b.value?.review_rating) || 4.8)
const bizReviewCount = computed(() => safeNumber(b.value?.review_count) || 442)

const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'F-7 Markaz')
const street = computed(() => cleanString(b.value?.complete_address?.street) || 'Union Gold Mall')

const latitude = computed(() => safeNumber(b.value?.latitude) || 33.7230357)
const longitude = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 73.0596779)

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return {}
  return oh as Record<string, string[]>
})

const reviews = computed(() => {
  const arr = safeArray(b.value?.user_reviews)
  return arr.filter((r: any) => cleanString(r?.Description || r?.text_original))
})

const reviewPhotos = computed(() => {
  const photos: string[] = []
  reviews.value.forEach((r: any) => {
    const imgs = safeArray(r?.Images)
    imgs.forEach((img: unknown) => {
      if (typeof img === 'string' && img.trim()) {
        photos.push(img.trim())
      }
    })
  })
  if (bizThumbnail.value && !photos.includes(bizThumbnail.value)) {
    photos.unshift(bizThumbnail.value)
  }
  return photos.slice(0, 9)
})

const currentDayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const today = new Date().getDay()
    currentDayName.value = days[today]
  } catch {
    currentDayName.value = ''
  }
})

// Mobile menu state
const mobileMenuOpen = ref(false)
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const phone = cleanString(formPhone.value)
  const message = cleanString(formMessage.value)

  // Honeypot check
  if (cleanString(formWebsite.value)) {
    formStatus.value = 'success'
    return
  }

  if (!name) {
    formErrorMsg.value = 'Please enter your name.'
    formStatus.value = 'error'
    return
  }
  if (name.length > 100) {
    formErrorMsg.value = 'Name is too long (maximum 100 characters).'
    formStatus.value = 'error'
    return
  }

  if (!email || !email.includes('@') || email.length > 254) {
    formErrorMsg.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (phone && phone.length > 30) {
    formErrorMsg.value = 'Phone number is too long.'
    formStatus.value = 'error'
    return
  }

  if (!message) {
    formErrorMsg.value = 'Please enter a message.'
    formStatus.value = 'error'
    return
  }
  if (message.length > 2000) {
    formErrorMsg.value = 'Message is too long (maximum 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@lavenza.pk' // fallback or standard representative email if none provided
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  try {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open email application automatically. Please use the contact details below.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 antialiased selection:bg-rose-200 selection:text-rose-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-700 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-serif font-bold text-xl border border-rose-200 shadow-xs group-hover:scale-105 transition-transform">
            L
          </div>
          <div>
            <span class="font-serif font-semibold text-lg sm:text-xl tracking-tight text-stone-900 block leading-tight">
              {{ bizTitle }}
            </span>
            <span class="text-xs uppercase tracking-wider text-stone-500 font-medium">
              {{ bizCategory }} • {{ borough }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 px-4 py-2.5 rounded-full hover:bg-stone-200 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-full shadow-xs transition-colors">
            <span>Book Appointment</span>
          </a>
        </div>

        <!-- Mobile menu toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-rose-500"
          aria-label="Toggle navigation menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile navigation drawer -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-navigation"
        class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-stone-200 shadow-xl px-6 py-6 space-y-4 animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-stone-700">
          <a href="#about" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">About</a>
          <a href="#services" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Services</a>
          <a href="#gallery" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Hours</a>
          <a href="#location" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Location</a>
          <a href="#faq" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Contact</a>
        </nav>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 px-4 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center gap-2 text-sm font-semibold text-white bg-(--brand) px-4 py-3 rounded-xl shadow-xs" @click="closeMobileMenu">
            <span>Book Appointment</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 sm:py-24 lg:py-32 bg-stone-900 text-white">
        <div class="absolute inset-0 z-0 opacity-45 mix-blend-overlay">
          <img
            v-if="bizThumbnail"
            :src="bizThumbnail"
            alt="Lavenza Beauty & Grooming Bar salon interior"
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div v-else class="w-full h-full bg-stone-800"></div>
        </div>
        <div class="absolute inset-0 bg-linear-to-r from-stone-950 via-stone-900/90 to-stone-950/40 z-10"></div>

        <div class="relative z-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl space-y-8">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 backdrop-blur-md border border-white/20 text-xs sm:text-sm font-medium tracking-wide">
              <UIcon name="i-lucide-sparkles" class="size-4 text-rose-400" />
              <span>Premier Beauty & Grooming in {{ city }}</span>
            </div>

            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight text-white text-balance leading-[1.1]">
              {{ bizTitle }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 font-light text-pretty leading-relaxed">
              Step into an atmosphere of elegance and attentive care in {{ borough }}, {{ city }}. Dedicated professionals delivering exceptional HydraFacials, Nanoplastia treatments, hair styling, manicures, and pedicures tailored just for you.
            </p>

            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
              <a href="#contact" class="inline-flex items-center justify-center gap-2.5 px-8 py-4 rounded-full bg-(--brand) hover:bg-rose-600 text-white font-medium text-base shadow-lg shadow-rose-950/50 transition-all hover:scale-[1.02]">
                <span>Book Your Appointment</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
              <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center gap-2.5 px-8 py-4 rounded-full bg-white/10 hover:bg-white/20 text-white font-medium text-base backdrop-blur-md border border-white/20 transition-all">
                <UIcon name="i-lucide-phone" class="size-4 text-rose-400" />
                <span>Call {{ bizPhone }}</span>
              </a>
            </div>

            <div class="pt-6 border-t border-white/10 flex items-center gap-6 text-sm text-stone-300">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span class="font-semibold text-white">{{ bizRating }} Rating</span>
              </div>
              <span class="text-stone-500">•</span>
              <div>
                <span class="font-semibold text-white">{{ bizReviewCount }} Client Reviews</span>
              </div>
              <span class="text-stone-500 hidden sm:inline">•</span>
              <div class="hidden sm:block text-stone-300">
                <span>{{ borough }}, {{ city }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-stone-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="space-y-1 p-2">
            <div class="inline-flex p-2 rounded-full bg-rose-50 text-(--brand) mb-1">
              <UIcon name="i-lucide-award" class="size-5" />
            </div>
            <div class="font-serif font-bold text-lg text-stone-900">{{ bizRating }} / 5.0</div>
            <div class="text-xs text-stone-500 font-medium uppercase tracking-wider">Over {{ bizReviewCount }} Verified Reviews</div>
          </div>
          <div class="space-y-1 p-2">
            <div class="inline-flex p-2 rounded-full bg-rose-50 text-(--brand) mb-1">
              <UIcon name="i-lucide-map-pin" class="size-5" />
            </div>
            <div class="font-serif font-bold text-lg text-stone-900">{{ borough }}</div>
            <div class="text-xs text-stone-500 font-medium uppercase tracking-wider">Prime Location in {{ city }}</div>
          </div>
          <div class="space-y-1 p-2">
            <div class="inline-flex p-2 rounded-full bg-rose-50 text-(--brand) mb-1">
              <UIcon name="i-lucide-clock" class="size-5" />
            </div>
            <div class="font-serif font-bold text-lg text-stone-900">Open Daily</div>
            <div class="text-xs text-stone-500 font-medium uppercase tracking-wider">11:00 AM – 8:00 PM</div>
          </div>
          <div class="space-y-1 p-2">
            <div class="inline-flex p-2 rounded-full bg-rose-50 text-(--brand) mb-1">
              <UIcon name="i-lucide-heart-handshake" class="size-5" />
            </div>
            <div class="font-serif font-bold text-lg text-stone-900">Expert Staff</div>
            <div class="text-xs text-stone-500 font-medium uppercase tracking-wider">Professional & Attentive Care</div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand)">
                <span>About Lavenza</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-stone-900 leading-tight">
                Where luxury meets meticulous personal care.
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed text-pretty">
                Conveniently located on the 3rd Floor of Union Gold Mall in F-7 Markaz, Islamabad, {{ bizTitle }} is dedicated to providing an elevated salon and grooming experience. From rejuvenating HydraFacials and advanced hair treatments like Nanoplastia to expert manicures and pedicures, our skilled professionals ensure you receive personalized attention in a welcoming, serene environment.
              </p>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed text-pretty">
                Clients frequently highlight our warm staff, meticulous attention to detail, and consistently refreshing results. Whether you are preparing for a special event or enjoying regular maintenance, Lavenza is your trusted destination in Islamabad.
              </p>

              <div class="pt-4 grid grid-cols-2 gap-6">
                <div class="border-l-2 border-(--brand) pl-4">
                  <div class="font-serif font-bold text-2xl text-stone-900">440+</div>
                  <div class="text-sm text-stone-500 mt-1">Satisfied clients sharing 5-star reviews</div>
                </div>
                <div class="border-l-2 border-(--brand) pl-4">
                  <div class="font-serif font-bold text-2xl text-stone-900">7 Days</div>
                  <div class="text-sm text-stone-500 mt-1">Weekly availability for your convenience</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 relative">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl border border-stone-200 bg-stone-200 aspect-4/3">
                <img
                  v-if="bizThumbnail"
                  :src="bizThumbnail"
                  alt="Lavenza Beauty & Grooming Bar interior atmosphere"
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-stone-100 hidden sm:block max-w-xs">
                <div class="flex items-center gap-3 mb-2">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="font-bold text-stone-900">4.8 / 5.0</span>
                </div>
                <p class="text-xs text-stone-600 italic">
                  "Everyone was so sweet, welcoming, and attentive throughout my visit." — Maleeha Ali
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings Section -->
      <section id="services" class="py-20 sm:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand)">
              <span>Our Expertise</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-stone-900">
              Signature Treatments & Services
            </h2>
            <p class="text-stone-600 text-base sm:text-lg text-pretty">
              Discover our core beauty and grooming services, frequently praised by our valued clients for their exceptional quality and precision.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-stone-50 rounded-3xl p-8 border border-stone-200/80 hover:border-rose-300 transition-all hover:shadow-lg flex flex-col justify-between group">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-rose-100 text-(--brand) flex items-center justify-center group-hover:bg-(--brand) group-hover:text-white transition-colors">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900">Advanced HydraFacial</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Deeply cleanse, extract, and hydrate your skin with our professional HydraFacial treatments. Leaves your complexion feeling fresh, radiant, and glowing as noted by our clients.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-stone-500">Skin Care</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-stone-50 rounded-3xl p-8 border border-stone-200/80 hover:border-rose-300 transition-all hover:shadow-lg flex flex-col justify-between group">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-rose-100 text-(--brand) flex items-center justify-center group-hover:bg-(--brand) group-hover:text-white transition-colors">
                  <UIcon name="i-lucide-scissors" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900">Hair Care & Nanoplastia</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Transform your hair with advanced treatments including Nanoplastia, professional hair coloring, precise cuts, and revitalizing hair washes delivered by expert stylists.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-stone-500">Hair Styling</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-stone-50 rounded-3xl p-8 border border-stone-200/80 hover:border-rose-300 transition-all hover:shadow-lg flex flex-col justify-between group">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-rose-100 text-(--brand) flex items-center justify-center group-hover:bg-(--brand) group-hover:text-white transition-colors">
                  <UIcon name="i-lucide-hand-metal" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900">Manicure & Pedicure</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Pamper your hands and feet with meticulous grooming, nail care, and relaxing sessions administered with utmost gentleness and professional attention to detail.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-stone-500">Grooming</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="reviewPhotos.length > 0" id="gallery" class="py-20 sm:py-28 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-rose-400">
              <span>Visual Showcase</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-white">
              Moments at Lavenza
            </h2>
            <p class="text-stone-300 text-base sm:text-lg text-pretty">
              Glimpses of our salon environment and results shared by our clients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(photo, idx) in reviewPhotos"
              :key="idx"
              class="relative rounded-3xl overflow-hidden aspect-4/3 bg-stone-800 border border-stone-800 group shadow-md"
            >
              <img
                :src="photo"
                :alt="`Lavenza Beauty & Grooming Bar photo ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-stone-950/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <span class="text-xs font-medium text-stone-200 uppercase tracking-wider">Client & Salon Photo</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights Section -->
      <section class="py-20 sm:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand)">
              <span>The Lavenza Difference</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-stone-900">
              Why Our Clients Return
            </h2>
            <p class="text-stone-600 text-base sm:text-lg text-pretty">
              Built on consistent excellence, professional expertise, and an uncompromising commitment to client comfort.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-rose-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900">Welcoming & Attentive Staff</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Reviewers frequently mention how sweet, welcoming, and attentive our team is throughout every visit, ensuring you feel completely cared for.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-rose-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900">Meticulous Detail</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                From specialized Nanoplastia treatments to precise hair coloring and facials, our specialists carefully verify every step for flawless results.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-rose-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900">Prime Accessible Mall Location</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Situated on the 3rd Floor of Union Gold Mall in the heart of F-7 Markaz, Islamabad, providing a convenient and upscale salon setting.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA Banner -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-white max-w-2xl mx-auto text-balance">
            Ready to experience refreshing beauty care at Lavenza?
          </h2>
          <p class="text-rose-100 text-base sm:text-lg max-w-xl mx-auto text-pretty">
            Book your appointment today or call our salon directly in F-7 Markaz, Islamabad.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="inline-flex items-center gap-2 px-8 py-4 rounded-full bg-white text-stone-900 hover:bg-stone-100 font-medium shadow-md transition-colors">
              <span>Book Appointment Now</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
            <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-8 py-4 rounded-full bg-rose-700 hover:bg-rose-800 text-white font-medium border border-rose-600 transition-colors">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>{{ bizPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand)">
              <span>Testimonials</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-stone-900">
              Selected Reviews
            </h2>
            <p class="text-stone-600 text-base sm:text-lg text-pretty">
              Read authentic experiences shared by our clients on Google with an overall rating of {{ bizRating }} stars across {{ bizReviewCount }} reviews.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(rev, idx) in reviews"
              :key="rev.review_id || idx"
              class="bg-stone-50 rounded-3xl p-8 border border-stone-200/80 flex flex-col justify-between space-y-6 shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-stone-500 font-medium">{{ cleanString(rev.When) }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic text-pretty">
                  "{{ cleanString(rev.Description || rev.text_original) }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200/60">
                <img
                  v-if="rev.ProfilePicture"
                  :src="cleanString(rev.ProfilePicture)"
                  :alt="cleanString(rev.Name) || 'Client'"
                  class="size-10 rounded-full object-cover bg-stone-200"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="size-10 rounded-full bg-rose-100 text-(--brand) flex items-center justify-center font-serif font-bold text-sm">
                  {{ (cleanString(rev.Name) || 'C').charAt(0) }}
                </div>
                <div>
                  <div class="font-semibold text-stone-900 text-sm">{{ cleanString(rev.Name) || 'Verified Client' }}</div>
                  <div class="text-xs text-stone-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 sm:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand)">
                <span>Schedule</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-stone-900">
                Opening Hours
              </h2>
              <p class="text-stone-600 text-base sm:text-lg text-pretty">
                We are open 7 days a week to accommodate your beauty and grooming needs in Islamabad. Visit us at Union Gold Mall, F-7 Markaz.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-colors">
                  <span>Book an Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-6 sm:p-8 border border-stone-200 shadow-sm space-y-4">
                <div
                  v-for="(hoursList, dayName) in openHoursMap"
                  :key="dayName"
                  class="flex items-center justify-between py-3.5 border-b border-stone-100 last:border-0"
                  :class="{ 'bg-rose-50/60 px-4 rounded-xl -mx-4': dayName === currentDayName }"
                >
                  <div class="flex items-center gap-3">
                    <span class="font-serif font-bold text-stone-900 text-base">{{ dayName }}</span>
                    <span v-if="dayName === currentDayName" class="text-[10px] uppercase font-bold tracking-wider px-2 py-0.5 rounded-full bg-rose-200 text-rose-900">Today</span>
                  </div>
                  <div class="text-stone-600 font-medium text-sm sm:text-base">
                    <span v-for="(h, i) in hoursList" :key="i">{{ h }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand)">
              <span>Find Us</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-stone-900">
              Our Location & Contact
            </h2>
            <p class="text-stone-600 text-base sm:text-lg text-pretty">
              Located in the vibrant commercial hub of Islamabad. Easy access with ample parking at Union Gold Mall.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 bg-stone-50 rounded-3xl p-8 border border-stone-200 flex flex-col justify-between space-y-8">
              <div class="space-y-6">
                <h3 class="font-serif text-2xl font-bold text-stone-900">Lavenza Beauty & Grooming Bar</h3>

                <div class="space-y-4 text-stone-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-1" />
                    <div>
                      <span class="font-semibold text-stone-900 block">Address</span>
                      <span>{{ street }}, {{ borough }}, {{ city }}, {{ b?.complete_address?.postal_code || '44220' }}, Pakistan</span>
                    </div>
                  </div>

                  <div v-if="bizPhone" class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-1" />
                    <div>
                      <span class="font-semibold text-stone-900 block">Phone</span>
                      <a :href="`tel:${bizPhone}`" class="text-(--brand) hover:underline font-medium">{{ bizPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0 mt-1" />
                    <div>
                      <span class="font-semibold text-stone-900 block">Hours</span>
                      <span>Monday – Sunday: 11:00 AM – 8:00 PM</span>
                    </div>
                  </div>
                </div>
              </div>

              <div class="space-y-3 pt-6 border-t border-stone-200">
                <a
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(bizAddress || 'Union Gold Mall F-7 Markaz Islamabad')}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-stone-200 bg-stone-100 min-h-[400px]">
              <iframe
                title="Lavenza Beauty & Grooming Bar Location Map"
                class="w-full h-full min-h-[400px] border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${latitude},${longitude}&z=16&output=embed`"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand)">
              <span>Common Questions</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-base sm:text-lg text-pretty">
              Everything you need to know about visiting Lavenza Beauty & Grooming Bar in Islamabad.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl p-6 border border-stone-200 shadow-xs open:border-rose-300 transition-all">
              <summary class="font-serif font-bold text-lg text-stone-900 cursor-pointer flex items-center justify-between">
                <span>Where is Lavenza Beauty & Grooming Bar located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are conveniently located on the 3rd Floor of Union Gold Mall in F-7 Markaz, Islamabad (Postal Code: 44220).
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-stone-200 shadow-xs open:border-rose-300 transition-all">
              <summary class="font-serif font-bold text-lg text-stone-900 cursor-pointer flex items-center justify-between">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are open 7 days a week, from Monday through Sunday, between 11:00 AM and 8:00 PM.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-stone-200 shadow-xs open:border-rose-300 transition-all">
              <summary class="font-serif font-bold text-lg text-stone-900 cursor-pointer flex items-center justify-between">
                <span>What popular treatments do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                Our clients frequently praise our HydraFacials, Nanoplastia hair treatments, hair coloring, manicures, pedicures, and professional facials.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-stone-200 shadow-xs open:border-rose-300 transition-all">
              <summary class="font-serif font-bold text-lg text-stone-900 cursor-pointer flex items-center justify-between">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can easily contact us by calling {{ bizPhone }} or by filling out the appointment enquiry form on this page.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand)">
                <span>Get In Touch</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-stone-900 leading-tight">
                Book Your Visit
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed text-pretty">
                Have questions or want to schedule your next beauty treatment? Reach out to us via phone or use the enquiry form. We look forward to welcoming you to Lavenza.
              </p>

              <div class="space-y-4 pt-4 text-stone-700">
                <div v-if="bizPhone" class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-rose-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-500 block uppercase font-medium">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="font-semibold text-stone-900 hover:text-(--brand)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-rose-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-500 block uppercase font-medium">Location</span>
                    <span class="font-semibold text-stone-900">{{ borough }}, {{ city }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-rose-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-500 block uppercase font-medium">Hours</span>
                    <span class="font-semibold text-stone-900">Daily: 11:00 AM – 8:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-stone-50 rounded-3xl p-8 sm:p-10 border border-stone-200 shadow-sm">
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input id="website-field" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <h3 class="font-serif text-2xl font-bold text-stone-900">Send an Enquiry</h3>
                  <p class="text-stone-600 text-sm">Fill in your details below to prepare an appointment request message.</p>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-800 text-sm font-medium border border-red-200" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium border border-emerald-200" aria-live="polite">
                  Your email application should have opened with your message ready to send. If it did not, please contact us directly at <a :href="`tel:${bizPhone}`" class="underline font-semibold">{{ bizPhone }}</a>.
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-xs font-semibold uppercase tracking-wider text-stone-700">Your Name <span class="text-rose-600">*</span></label>
                    <input
                      id="name"
                      v-model="formName"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Ayesha Khan"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-xs font-semibold uppercase tracking-wider text-stone-700">Email Address <span class="text-rose-600">*</span></label>
                    <input
                      id="email"
                      v-model="formEmail"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. ayesha@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-transparent text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-xs font-semibold uppercase tracking-wider text-stone-700">Phone Number (Optional)</label>
                  <input
                    id="phone"
                    v-model="formPhone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="e.g. +92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-transparent text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-xs font-semibold uppercase tracking-wider text-stone-700">Your Message / Treatment Request <span class="text-rose-600">*</span></label>
                  <textarea
                    id="message"
                    v-model="formMessage"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Please let us know which service you are interested in and your preferred date/time..."
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-transparent text-sm resize-none"
                  ></textarea>
                </div>

                <div class="space-y-4 pt-2">
                  <button
                    type="submit"
                    class="w-full h-12 inline-flex items-center justify-center gap-2 px-8 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-md transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:ring-offset-2"
                  >
                    <span>Open Email App to Send Enquiry</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-stone-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-serif font-bold text-lg border border-rose-200">
                L
              </div>
              <span class="font-serif font-bold text-lg text-white">{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 text-pretty">
              Premier beauty salon and grooming bar providing HydraFacials, Nanoplastia treatments, and expert care in {{ borough }}, {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-serif font-bold text-white text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-serif font-bold text-white text-sm uppercase tracking-wider">Location & Hours</h4>
            <div class="text-sm space-y-2">
              <p>{{ street }}, {{ borough }}</p>
              <p>{{ city }}, Pakistan</p>
              <p class="text-stone-300 font-medium pt-1">Daily: 11:00 AM – 8:00 PM</p>
            </div>
          </div>

          <div class="space-y-4">
            <h4 class="font-serif font-bold text-white text-sm uppercase tracking-wider">Contact</h4>
            <div class="text-sm space-y-2">
              <p v-if="bizPhone">Phone: <a :href="`tel:${bizPhone}`" class="text-white hover:underline">{{ bizPhone }}</a></p>
              <p>Rating: <span class="text-amber-400 font-bold">4.8 / 5.0</span> (442 reviews)</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
          <p>© {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-stone-400">Privacy Policy</a>
            <a href="#contact" class="hover:text-stone-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center justify-between gap-3 shadow-lg">
      <a
        v-if="bizPhone"
        :href="`tel:${bizPhone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-full bg-stone-100 hover:bg-stone-200 text-stone-900 font-semibold text-sm transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-xs transition-colors"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
