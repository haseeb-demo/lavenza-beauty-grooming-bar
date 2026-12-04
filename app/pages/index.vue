<script setup lang="ts">
definePageMeta({
  colorMode: 'light',
})

const business = {
  title: 'Lavenza Beauty & Grooming Bar',
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: '3rd Floor, Lavenza Beauty & Grooming Bar, Union Gold Mall, F-7 Markaz F 7 Markaz F-7, Islamabad, 44220, Pakistan',
  complete_address: {
    borough: 'F-7 Markaz',
    street: '3rd Floor, Union Gold Mall',
    city: 'Islamabad',
    postal_code: '44220',
    state: '',
    country: 'PK',
  },
  latitude: 33.7230357,
  longitude: 73.0596779,
  phone: '+92 330 3111199',
  review_count: 442,
  review_rating: 4.8,
  reviews_per_rating: {
    '1': 15,
    '2': 1,
    '3': 1,
    '4': 18,
    '5': 407,
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcy56o-IYd4jqvlECZK__Q6uTaB7EUiYUreZlaKt7bZ5WTfU9vLzTnK64fDOFtkJ4qmgYoeUGvRgDcxOKSYLIyIyafDsFJgc8Qn8EJy3DSQ4JGNDnZbs-tlYYlNrGgd8X4vwRW7-wHtKUI=w1200-k-no',
  link: 'https://www.google.com/maps/place/Lavenza+Beauty+%26+Grooming+Bar/data=!4m7!3m6!1s0x38dfbfee6c8e8635:0x4d27db7c79dce61f!8m2!3d33.7230357!4d73.0596779!16s%2Fg%2F11x2ky039s!19sChIJNYaObO6_3zgRH-bceXzbJ00?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  place_id: 'ChIJNYaObO6_3zgRH-bceXzbJ00',
  timezone: 'Asia/Karachi',
  open_hours: {
    Monday: ['11 AM–8 PM'],
    Tuesday: ['11 AM–8 PM'],
    Wednesday: ['11 AM–8 PM'],
    Thursday: ['11 AM–8 PM'],
    Friday: ['11 AM–8 PM'],
    Saturday: ['11 AM–8 PM'],
    Sunday: ['11 AM–8 PM'],
  },
  user_reviews: [
    {
      Name: 'Maleeha Ali',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJrgHkRAl9HIvbWnafPDjciCRex9gZFcI9MDCOaFcZzBOYPLQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Visited Lavenza Beauty Salon again this year, and once again, I had such a lovely experience!\n\nClara did my HydraFacial, and she was amazing as always. My skin felt so fresh and glowing afterward.\n\nI also got my manicure, pedicure, and hair wash done by Eman and Sadaf, and they both did a wonderful job.\n\nEveryone was so sweet, welcoming, and attentive throughout my visit. It’s always nice to come back to a place where you know you’ll be taken care of.\n\nThank you, ladies, for another great experience! ❤️',
      published_at: '2026-10-25T07:07:27.539576Z',
      language: 'en',
    },
    {
      Name: 'Samar Abdullah',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjU3DFHOR0Gj5UBtHZbNrJ2_TMEUKoIZv3hprqX03iuzTtJyWQYmCw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I had a wonderful experience at Lavenza after getting my Nanoplastia treatment done. The staff was extremely cooperative, welcoming, and professional.\n\nA special thanks to Clara, who did an amazing job! She was very attentive, carefully checked every step, and made sure everything was done perfectly. Her dedication and attention to detail really made a difference.\n\nThank you, Clara and Sara, for such an amazing experience and excellent service. Highly recommended! ❤️',
      published_at: '2026-11-12T17:00:32.389325Z',
      language: 'en',
    },
    {
      Name: 'Maxni khan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjU0FeH6StSJ2mwfIV4YTcseTY9yi8-zXKRi_-MWdqxpDV9xowM=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I had a wonderful experience at this salon! The service was amazing and I am so happy with my hair dye. Kiran did an amazing job with my hair. she was professional friendly and took the time to make sure everything turned out exactly the way I wanted. I absolutely love the color and the overall result. Thank you Kiran, and the whole team for the great service! Highly recommend this salon',
      published_at: '2026-08-29T15:03:41.142725Z',
      language: 'en',
    },
    {
      Name: 'Aleeha Amir',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKz2XRmqVnTg7UCOPXkMi-pjjfqgExjlZG7Kis__49hVlMuuCuX=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Had a wonderful experience at Lavenza Beauty & Grooming Bar! Katherine and Sadaf did an amazing job with my pedicure and facial. Both were very professional, gentle, and attentive. I’m really happy with the services and would definitely recommend them',
      published_at: '2026-11-16T12:30:39.373064Z',
      language: 'en',
    },
    {
      Name: 'Hira Khan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJA4Rssjbjxl8Bv3grjKlRQZg2EWT_aCoSQuxO08GYiR495eA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I truly appreciate Zain’s work! He is highly professional, talented, and pays great attention to detail. Highly recommended for anyone looking for excellent hair services.',
      published_at: '2026-10-20T11:10:47.313164Z',
      language: 'en',
    },
  ],
}

// Normalized values
const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan',
  ].filter(Boolean)
  return parts.join(', ').replace(/F-7 Markaz F 7 Markaz F-7/, 'F-7 Markaz')
})

const phoneDigits = computed(() => business.phone.replace(/[^\d+]/g, ''))
const telLink = computed(() => `tel:${phoneDigits.value}`)
const mapsDirLink = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})
const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

// Brand Theme Variables (Plum/Berry Beauty Salon Tone)
const brandStyle = {
  '--brand': '#831843',
  '--brand-dark': '#701a75',
  '--brand-soft': '#fdf2f8',
  '--brand-ink': '#831843',
}

// Navigation items
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Why Choose Us', href: '#why-us' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Location', href: '#location' },
]

// State & Client Mounted Hooks
const isMobileMenuOpen = ref(false)
const todayWeekday = ref<string | null>(null)
const expandedReviews = ref<Record<number, boolean>>({})
const imageErrors = ref<Record<string, boolean>>({})

function onImageError(key: string) {
  imageErrors.value[key] = true
}

function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

onMounted(() => {
  try {
    const day = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone,
    }).format(new Date())
    todayWeekday.value = day
  }
  catch {
    todayWeekday.value = null
  }
})

// SEO setup
useSeoMeta({
  title: `${business.title} | Beauty Salon in F-7 Markaz, Islamabad`,
  description: `${business.title} offers hair styling, Nanoplastia, HydraFacials, manicures, and pedicures at Union Gold Mall, F-7 Markaz, Islamabad. Rated 4.8 stars by 440+ clients.`,
  ogTitle: `${business.title} | Premier Beauty Salon in Islamabad`,
  ogDescription: `Book treatments at ${business.title} in Union Gold Mall, F-7 Markaz. Rated 4.8/5 on Google with over 440 client reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Beauty Salon Islamabad`,
  twitterDescription: `Experience HydraFacials, hair colouring, Nanoplastia, and nail care at ${business.title}, F-7 Markaz, Islamabad.`,
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'BeautySalon',
    'name': business.title,
    'address': {
      '@type': 'PostalAddress',
      'streetAddress': business.complete_address.street,
      'addressLocality': business.complete_address.city,
      'postalCode': business.complete_address.postal_code,
      'addressCountry': 'PK',
    },
    'geo': {
      '@type': 'GeoCoordinates',
      'latitude': business.latitude,
      'longitude': business.longitude,
    },
    'telephone': business.phone,
    'url': business.link,
    'aggregateRating': {
      '@type': 'AggregateRating',
      'ratingValue': business.review_rating,
      'reviewCount': business.review_count,
    },
  }),
])

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  },
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  },
)

// Offerings / Services list (Strictly Tier 1 & 2 verified facts)
const serviceOfferings = [
  {
    title: 'Facial & Skin Care Treatments',
    description: 'Clients highlight refreshing HydraFacial treatments and custom facial care designed for a clean, glowing complexion.',
    icon: 'i-lucide-sparkles',
    mention: 'Featured in customer feedback',
  },
  {
    title: 'Hair Styling & Colouring',
    description: 'Professional hair dye, precision colouring, washes, and styling tailored to your personal aesthetic.',
    icon: 'i-lucide-scissors',
    mention: 'Mentioned by multiple reviewers',
  },
  {
    title: 'Nanoplastia Hair Treatments',
    description: 'Specialized hair smoothing and restorative Nanoplastia services with careful attention to every step.',
    icon: 'i-lucide-wand-sparkles',
    mention: 'Praised for thorough application',
  },
  {
    title: 'Nail Care & Pedicures',
    description: 'Relaxing manicure and pedicure services delivered by attentive salon specialists in a clean environment.',
    icon: 'i-lucide-heart-handshake',
    mention: 'Frequented for routine pampering',
  },
]

// Ratings Breakdown Data
const totalRatingVotes = computed(() => {
  return Object.values(business.reviews_per_rating).reduce((acc, count) => acc + count, 0)
})

const ratingBars = computed(() => {
  return [5, 4, 3, 2, 1].map((stars) => {
    const count = business.reviews_per_rating[stars.toString() as keyof typeof business.reviews_per_rating] || 0
    const pct = totalRatingVotes.value > 0 ? (count / totalRatingVotes.value) * 100 : 0
    return { stars, count, pct }
  })
})

function formatDate(isoStr: string) {
  try {
    const d = new Date(isoStr)
    return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  }
  catch {
    return 'Recent'
  }
}
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-stone-50 font-sans text-stone-800 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Visually hidden skip link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-sm focus:bg-white focus:px-4 focus:py-2 focus:text-stone-900 focus:shadow-md focus:ring-2 focus:ring-(--brand) focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 border-b border-stone-200/80 bg-white/95 backdrop-blur-md">
      <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3.5 sm:px-6">
        <a href="#" class="group flex items-center gap-2.5 focus-visible:rounded-sm focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
          <span class="flex size-9 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
            <UIcon name="i-lucide-sparkles" class="size-5" />
          </span>
          <div class="flex flex-col">
            <span class="font-serif text-lg font-bold tracking-tight text-stone-900 group-hover:text-(--brand-ink) transition-colors">
              {{ business.title }}
            </span>
            <span class="text-xs font-medium text-stone-500">F-7 Markaz · Islamabad</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden items-center gap-6 md:flex" aria-label="Main Navigation">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            class="text-sm font-medium text-stone-600 hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden transition-colors"
          >
            {{ link.label }}
          </a>
        </nav>

        <!-- Primary Header CTA -->
        <div class="hidden items-center gap-3 md:flex">
          <a
            :href="telLink"
            class="inline-flex items-center gap-2 rounded-full bg-(--brand) px-4 py-2 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden transition-all motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="flex size-10 items-center justify-center rounded-lg text-stone-700 hover:bg-stone-100 focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        v-if="isMobileMenuOpen"
        id="mobile-menu"
        class="border-t border-stone-200 bg-white px-4 py-5 shadow-lg md:hidden"
      >
        <nav class="flex flex-col gap-3" aria-label="Mobile Navigation">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="isMobileMenuOpen = false"
          >
            {{ link.label }}
          </a>
        </nav>
        <div class="mt-5 border-t border-stone-100 pt-4">
          <a
            :href="telLink"
            class="flex w-full items-center justify-center gap-2 rounded-lg bg-(--brand) px-4 py-3 text-center font-semibold text-white shadow-xs hover:bg-(--brand-dark)"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call Salon: {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-900 py-16 text-white md:py-24">
        <div class="absolute inset-0 opacity-20">
          <div class="h-full w-full bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px]" />
        </div>

        <div class="relative mx-auto max-w-6xl px-4 sm:px-6">
          <div class="grid items-center gap-10 lg:grid-cols-12 lg:gap-12">
            <!-- Left Hero Content -->
            <div class="flex flex-col gap-6 lg:col-span-7">
              <div class="inline-flex w-fit items-center gap-2 rounded-full border border-white/20 bg-white/10 px-3.5 py-1.5 text-xs font-medium text-stone-200 backdrop-blur-sm">
                <span class="size-2 rounded-full bg-emerald-400" />
                <span>{{ business.category }} · Union Gold Mall, F-7 Markaz</span>
              </div>

              <h1 class="font-serif text-4xl font-extrabold tracking-tight text-white sm:text-5xl lg:text-6xl text-pretty">
                {{ business.title }}
              </h1>

              <p class="text-lg text-stone-300 sm:text-xl text-pretty leading-relaxed">
                Dedicated beauty and grooming bar in the heart of Islamabad. Trusted by hundreds of clients for refreshing HydraFacials, Nanoplastia smoothing, hair dye, pedicures, and pampering care.
              </p>

              <!-- Social Proof Badge -->
              <div class="flex flex-wrap items-center gap-4 border-y border-white/10 py-4">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <div class="text-sm text-stone-200">
                  <span class="font-bold text-white text-base">{{ business.review_rating }}</span> out of 5 rating from
                  <span class="font-semibold text-white">{{ business.review_count }} Google reviews</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col gap-3.5 sm:flex-row sm:items-center">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2.5 rounded-full bg-(--brand) px-7 py-3.5 text-base font-semibold text-white shadow-md hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-white focus-visible:ring-offset-2 focus-visible:ring-offset-stone-900 focus-visible:outline-hidden transition-all motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call to Book: {{ business.phone }}</span>
                </a>
                <a
                  :href="mapsDirLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 rounded-full border border-stone-600 bg-stone-800/80 px-6 py-3.5 text-base font-medium text-stone-200 hover:bg-stone-800 hover:text-white focus-visible:ring-2 focus-visible:ring-white focus-visible:outline-hidden transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-stone-400" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Right Hero Image Showcase -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md overflow-hidden rounded-2xl border border-white/10 bg-stone-800 p-2 shadow-2xl">
                <img
                  v-if="!imageErrors['hero']"
                  :src="business.thumbnail"
                  :alt="`${business.title} – Salon Interior and Services`"
                  width="408"
                  height="409"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  class="h-72 w-full rounded-xl object-cover sm:h-80 md:h-96"
                  @error="onImageError('hero')"
                >
                <div v-else class="flex h-72 w-full flex-col items-center justify-center rounded-xl bg-stone-800 text-stone-400 sm:h-80">
                  <UIcon name="i-lucide-sparkles" class="size-12 text-(--brand-ink)" />
                  <span class="mt-2 text-sm font-medium">{{ business.title }}</span>
                </div>
                <div class="mt-3 flex items-center justify-between px-3 py-1.5 text-xs text-stone-400">
                  <span class="flex items-center gap-1.5">
                    <UIcon name="i-lucide-building-2" class="size-4 text-stone-300" />
                    3rd Floor, Union Gold Mall
                  </span>
                  <span class="font-medium text-emerald-400">F-7 Markaz</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-stone-200 bg-white py-4 shadow-xs">
        <div class="mx-auto max-w-6xl px-4 sm:px-6">
          <div class="grid grid-cols-2 gap-4 text-center md:grid-cols-4 md:divide-x md:divide-stone-200">
            <div class="flex flex-col items-center justify-center p-2">
              <div class="flex items-center gap-1 font-bold text-stone-900 text-lg">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                <span>{{ business.review_rating }} / 5.0</span>
              </div>
              <span class="text-xs text-stone-500">Google Rating ({{ business.review_count }} Reviews)</span>
            </div>

            <div class="flex flex-col items-center justify-center p-2">
              <span class="font-bold text-stone-900 text-lg">F-7 Markaz</span>
              <span class="text-xs text-stone-500">Union Gold Mall, 3rd Floor</span>
            </div>

            <div class="flex flex-col items-center justify-center p-2">
              <span class="font-bold text-stone-900 text-lg">Daily 11 AM – 8 PM</span>
              <span class="text-xs text-stone-500">
                <template v-if="todayWeekday">Open Today ({{ todayWeekday }})</template>
                <template v-else">7 Days a Week</template>
              </span>
            </div>

            <div class="flex flex-col items-center justify-center p-2 col-span-2 md:col-span-1">
              <span class="font-bold text-stone-900 text-lg">Beauty & Grooming</span>
              <span class="text-xs text-stone-500">Facials, Hair & Nails</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 bg-stone-50 py-16 md:py-20">
        <div class="mx-auto max-w-6xl px-4 sm:px-6">
          <div class="grid items-center gap-12 lg:grid-cols-12">
            <!-- Left Info -->
            <div class="flex flex-col gap-6 lg:col-span-7">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">About Lavenza</span>
                <h2 class="mt-1 font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
                  Dedicated Beauty & Grooming Services in Islamabad
                </h2>
              </div>

              <div class="space-y-4 text-stone-600 leading-relaxed text-base">
                <p>
                  Located on the 3rd Floor of Union Gold Mall in F-7 Markaz, <strong class="font-semibold text-stone-900">Lavenza Beauty & Grooming Bar</strong> offers specialized beauty treatments tailored for every client.
                </p>
                <p>
                  From rejuvenating HydraFacials and professional Nanoplastia hair smoothing treatments to custom hair dye, manicures, and pedicures, our client feedback highlights a welcoming atmosphere and meticulous care.
                </p>
                <p>
                  Visitors regularly appreciate the friendly salon team including specialists like Clara, Sadaf, Eman, Katherine, Kiran, and Zain, who take time to ensure each service delivers glowing results.
                </p>
              </div>

              <!-- Quick Feature Badges -->
              <div class="grid grid-cols-1 gap-3 sm:grid-cols-2 pt-2">
                <div class="flex items-start gap-3 rounded-xl border border-stone-200/80 bg-white p-3.5 shadow-xs">
                  <div class="flex size-9 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Skilled Salon Specialists</h3>
                    <p class="text-xs text-stone-500">Attentive staff praised by clients for detail-oriented service.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 rounded-xl border border-stone-200/80 bg-white p-3.5 shadow-xs">
                  <div class="flex size-9 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Prime F-7 Markaz Location</h3>
                    <p class="text-xs text-stone-500">Conveniently situated in Union Gold Mall, Islamabad.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Info Card -->
            <div class="lg:col-span-5">
              <div class="rounded-2xl border border-stone-200 bg-white p-6 shadow-sm">
                <h3 class="font-serif text-xl font-bold text-stone-900">At a Glance</h3>
                <p class="mt-1 text-xs text-stone-500">Verified details from Google Business Profile</p>

                <dl class="mt-6 space-y-4 border-t border-stone-100 pt-4 text-sm">
                  <div class="flex justify-between py-1">
                    <dt class="font-medium text-stone-500">Business Category</dt>
                    <dd class="font-semibold text-stone-900">{{ business.category }}</dd>
                  </div>
                  <div class="flex justify-between py-1 border-t border-stone-100">
                    <dt class="font-medium text-stone-500">City & District</dt>
                    <dd class="font-semibold text-stone-900">F-7 Markaz, Islamabad</dd>
                  </div>
                  <div class="flex justify-between py-1 border-t border-stone-100">
                    <dt class="font-medium text-stone-500">Google Rating</dt>
                    <dd class="flex items-center gap-1 font-semibold text-stone-900">
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                      {{ business.review_rating }} ({{ business.review_count }} reviews)
                    </dd>
                  </div>
                  <div class="flex justify-between py-1 border-t border-stone-100">
                    <dt class="font-medium text-stone-500">Operating Hours</dt>
                    <dd class="font-semibold text-stone-900">11:00 AM – 8:00 PM Daily</dd>
                  </div>
                  <div class="flex justify-between py-1 border-t border-stone-100">
                    <dt class="font-medium text-stone-500">Direct Phone</dt>
                    <dd class="font-semibold text-(--brand-ink)">
                      <a :href="telLink" class="hover:underline">{{ business.phone }}</a>
                    </dd>
                  </div>
                </dl>

                <div class="mt-6 pt-2">
                  <a
                    :href="telLink"
                    class="flex w-full items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 text-center text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) transition-colors"
                  >
                    <UIcon name="i-lucide-phone" class="size-4" />
                    <span>Call to Inquire or Book</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 border-t border-stone-200 bg-white py-16 md:py-20">
        <div class="mx-auto max-w-6xl px-4 sm:px-6">
          <div class="text-center max-w-2xl mx-auto">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Salon Offerings</span>
            <h2 class="mt-1 font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
              Beauty & Grooming Treatments
            </h2>
            <p class="mt-3 text-stone-600 text-base">
              Services highlighted and commended by visitors in client reviews.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-4">
            <div
              v-for="service in serviceOfferings"
              :key="service.title"
              class="flex flex-col justify-between rounded-2xl border border-stone-200 bg-stone-50/50 p-6 transition-all hover:border-(--brand-ink)/30 hover:bg-white hover:shadow-md"
            >
              <div>
                <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="mt-5 font-serif text-lg font-bold text-stone-900">{{ service.title }}</h3>
                <p class="mt-2 text-sm text-stone-600 leading-relaxed">{{ service.description }}</p>
              </div>

              <div class="mt-6 pt-4 border-t border-stone-200/60 flex items-center gap-1.5 text-xs text-stone-500">
                <UIcon name="i-lucide-message-square-heart" class="size-4 text-(--brand-ink)" />
                <span>{{ service.mention }}</span>
              </div>
            </div>
          </div>

          <div class="mt-10 rounded-xl bg-(--brand-soft) p-6 text-center text-stone-800">
            <h3 class="font-serif text-lg font-bold text-(--brand-ink)">Looking for Specific Services or Appointments?</h3>
            <p class="mt-1 text-sm text-stone-600">Contact the front desk directly for available consultation times and pricing details.</p>
            <div class="mt-4 flex justify-center">
              <a
                :href="telLink"
                class="inline-flex items-center gap-2 rounded-full bg-(--brand) px-6 py-2.5 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) transition-colors"
              >
                <UIcon name="i-lucide-phone" class="size-4" />
                <span>Call {{ business.phone }}</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-us" class="scroll-mt-24 border-t border-stone-200 bg-stone-50 py-16 md:py-20">
        <div class="mx-auto max-w-6xl px-4 sm:px-6">
          <div class="text-center max-w-2xl mx-auto">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Why Visit Lavenza</span>
            <h2 class="mt-1 font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
              Client Feedback & Highlights
            </h2>
            <p class="mt-3 text-stone-600 text-base">
              Key reasons clients return to Lavenza Beauty & Grooming Bar in F-7 Markaz.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-8 md:grid-cols-3">
            <div class="rounded-2xl border border-stone-200 bg-white p-6 shadow-xs">
              <div class="flex size-10 items-center justify-center rounded-lg bg-amber-100 text-amber-700">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
              </div>
              <h3 class="mt-4 font-serif text-lg font-bold text-stone-900">4.8-Star Client Satisfaction</h3>
              <p class="mt-2 text-sm text-stone-600 leading-relaxed">
                With over 400 5-star Google reviews, clients consistently commend the salon's welcoming environment and professional standards.
              </p>
              <blockquote class="mt-4 rounded-lg bg-stone-50 p-3 text-xs italic text-stone-600 border-l-2 border-(--brand)">
                "Everyone was so sweet, welcoming, and attentive throughout my visit."
                <footer class="mt-1 font-semibold not-italic text-stone-800">— Maleeha A.</footer>
              </blockquote>
            </div>

            <div class="rounded-2xl border border-stone-200 bg-white p-6 shadow-xs">
              <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-sparkle" class="size-5" />
              </div>
              <h3 class="mt-4 font-serif text-lg font-bold text-stone-900">HydraFacials & Nanoplastia</h3>
              <p class="mt-2 text-sm text-stone-600 leading-relaxed">
                Specialized treatments like HydraFacials and Nanoplastia hair treatments are performed with detailed attention to every step.
              </p>
              <blockquote class="mt-4 rounded-lg bg-stone-50 p-3 text-xs italic text-stone-600 border-l-2 border-(--brand)">
                "She was very attentive, carefully checked every step, and made sure everything was done perfectly."
                <footer class="mt-1 font-semibold not-italic text-stone-800">— Samar A.</footer>
              </blockquote>
            </div>

            <div class="rounded-2xl border border-stone-200 bg-white p-6 shadow-xs">
              <div class="flex size-10 items-center justify-center rounded-lg bg-emerald-100 text-emerald-800">
                <UIcon name="i-lucide-building" class="size-5" />
              </div>
              <h3 class="mt-4 font-serif text-lg font-bold text-stone-900">Central Islamabad Mall Location</h3>
              <p class="mt-2 text-sm text-stone-600 leading-relaxed">
                Situated on the 3rd Floor of Union Gold Mall in F-7 Markaz, accessible for local residents and visitors across Islamabad.
              </p>
              <blockquote class="mt-4 rounded-lg bg-stone-50 p-3 text-xs italic text-stone-600 border-l-2 border-(--brand)">
                "I absolutely love the color and the overall result... Highly recommend this salon."
                <footer class="mt-1 font-semibold not-italic text-stone-800">— Maxni K.</footer>
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 border-t border-stone-200 bg-white py-16 md:py-20">
        <div class="mx-auto max-w-6xl px-4 sm:px-6">
          <div class="grid items-start gap-12 lg:grid-cols-12">
            <!-- Left Summary & Ratings Bar Chart -->
            <div class="lg:col-span-4 lg:sticky lg:top-28">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Verified Feedback</span>
              <h2 class="mt-1 font-serif text-3xl font-bold tracking-tight text-stone-900">
                Client Reviews
              </h2>
              <p class="mt-2 text-sm text-stone-600">Overall Google rating & feedback summary</p>

              <div class="mt-6 rounded-2xl border border-stone-200 bg-stone-50 p-6">
                <div class="flex items-baseline gap-3">
                  <span class="font-serif text-5xl font-extrabold text-stone-900">{{ business.review_rating }}</span>
                  <div>
                    <div class="flex text-amber-400">
                      <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-5 fill-amber-400" />
                    </div>
                    <span class="text-xs text-stone-500">Based on {{ business.review_count }} reviews</span>
                  </div>
                </div>

                <!-- Rating breakdown distribution bars -->
                <div class="mt-6 space-y-2 border-t border-stone-200/80 pt-4">
                  <div v-for="bar in ratingBars" :key="bar.stars" class="flex items-center gap-2 text-xs">
                    <span class="w-3 font-semibold text-stone-700">{{ bar.stars }}</span>
                    <UIcon name="i-lucide-star" class="size-3 text-stone-400" />
                    <div class="h-2 grow overflow-hidden rounded-full bg-stone-200">
                      <div
                        class="h-full rounded-full bg-amber-400"
                        :style="{ width: `${bar.pct}%` }"
                      />
                    </div>
                    <span class="w-8 text-right font-mono text-stone-500">{{ bar.count }}</span>
                  </div>
                </div>

                <div class="mt-6 pt-4 border-t border-stone-200">
                  <a
                    :href="business.link"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex w-full items-center justify-center gap-2 rounded-lg border border-stone-300 bg-white py-2.5 text-xs font-semibold text-stone-800 hover:bg-stone-50 hover:text-stone-900 transition-colors"
                  >
                    <UIcon name="i-lucide-external-link" class="size-4 text-stone-500" />
                    <span>View all reviews on Google</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Right Reviews Cards -->
            <div class="lg:col-span-8 space-y-6">
              <div class="flex items-center justify-between border-b border-stone-200 pb-3">
                <h3 class="font-serif text-xl font-bold text-stone-900">Selected Customer Experiences</h3>
                <span class="text-xs text-stone-500">Real Google Reviews</span>
              </div>

              <div class="grid grid-cols-1 gap-6">
                <article
                  v-for="(review, index) in business.user_reviews"
                  :key="index"
                  class="rounded-2xl border border-stone-200 bg-white p-6 shadow-xs transition-shadow hover:shadow-sm"
                >
                  <div class="flex items-start justify-between gap-4">
                    <div class="flex items-center gap-3">
                      <img
                        v-if="review.ProfilePicture && !imageErrors[`avatar-${index}`]"
                        :src="review.ProfilePicture"
                        :alt="review.Name"
                        width="40"
                        height="40"
                        loading="lazy"
                        decoding="async"
                        class="size-10 rounded-full object-cover border border-stone-200"
                        @error="onImageError(`avatar-${index}`)"
                      >
                      <div v-else class="flex size-10 items-center justify-center rounded-full bg-(--brand-soft) font-semibold text-(--brand-ink)">
                        {{ review.Name.charAt(0) }}
                      </div>

                      <div>
                        <h4 class="font-bold text-stone-900 text-sm sm:text-base">{{ review.Name }}</h4>
                        <span class="text-xs text-stone-500">{{ formatDate(review.published_at) }}</span>
                      </div>
                    </div>

                    <div class="flex text-amber-400">
                      <UIcon
                        v-for="star in review.Rating"
                        :key="star"
                        name="i-lucide-star"
                        class="size-4 fill-amber-400"
                      />
                    </div>
                  </div>

                  <div class="mt-4 text-stone-700 text-sm leading-relaxed">
                    <p :class="{ 'line-clamp-4': !expandedReviews[index] }" class="whitespace-pre-line">
                      {{ review.Description }}
                    </p>

                    <button
                      v-if="review.Description.length > 200"
                      type="button"
                      class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                      @click="toggleReview(index)"
                    >
                      {{ expandedReviews[index] ? 'Show less' : 'Read full review' }}
                    </button>
                  </div>
                </article>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 border-t border-stone-200 bg-stone-50 py-16 md:py-20">
        <div class="mx-auto max-w-4xl px-4 sm:px-6">
          <div class="text-center max-w-xl mx-auto">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Salon Schedule</span>
            <h2 class="mt-1 font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
              Opening Hours
            </h2>
            <p class="mt-2 text-stone-600 text-sm">
              Lavenza Beauty & Grooming Bar is open seven days a week.
            </p>
          </div>

          <div class="mt-8 rounded-2xl border border-stone-200 bg-white p-6 shadow-sm sm:p-8">
            <div class="divide-y divide-stone-100">
              <div
                v-for="(ranges, day) in business.open_hours"
                :key="day"
                class="flex items-center justify-between py-3.5 px-3 rounded-lg transition-colors"
                :class="{
                  'bg-(--brand-soft) text-(--brand-ink) font-semibold': todayWeekday === day,
                }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-sm sm:text-base">{{ day }}</span>
                  <span v-if="todayWeekday === day" class="rounded-full bg-(--brand) px-2 py-0.5 text-[10px] font-bold uppercase text-white">
                    Today
                  </span>
                </div>

                <div class="text-sm sm:text-base font-mono">
                  <span v-for="range in ranges" :key="range">{{ range }}</span>
                </div>
              </div>
            </div>

            <div class="mt-6 border-t border-stone-100 pt-4 text-center text-xs text-stone-500">
              Note: Hours may vary on public holidays. Call <a :href="telLink" class="font-semibold text-(--brand-ink) hover:underline">{{ business.phone }}</a> to confirm special timings.
            </div>
          </div>
        </div>
      </section>

      <!-- Location / Visit Us Section -->
      <section id="location" class="scroll-mt-24 border-t border-stone-200 bg-white py-16 md:py-20">
        <div class="mx-auto max-w-6xl px-4 sm:px-6">
          <div class="grid items-start gap-12 lg:grid-cols-12">
            <!-- Left Address Info -->
            <div class="lg:col-span-5 flex flex-col gap-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Visit Us</span>
                <h2 class="mt-1 font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
                  Salon Location
                </h2>
                <p class="mt-2 text-stone-600 text-sm">
                  Situated in Union Gold Mall in F-7 Markaz, Islamabad.
                </p>
              </div>

              <div class="rounded-2xl border border-stone-200 bg-stone-50 p-6 space-y-4 text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-stone-900">Address</h3>
                    <p class="text-stone-600 mt-0.5 leading-relaxed">{{ formattedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 border-t border-stone-200/80 pt-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-stone-900">Phone</h3>
                    <p class="text-stone-600 mt-0.5">
                      <a :href="telLink" class="hover:underline text-(--brand-ink) font-semibold">{{ business.phone }}</a>
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3 border-t border-stone-200/80 pt-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-stone-900">Daily Hours</h3>
                    <p class="text-stone-600 mt-0.5">Monday – Sunday: 11:00 AM – 8:00 PM</p>
                  </div>
                </div>
              </div>

              <div class="flex flex-col gap-3 sm:flex-row">
                <a
                  :href="mapsDirLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex-1 inline-flex items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 px-4 text-center text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </a>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex-1 inline-flex items-center justify-center gap-2 rounded-xl border border-stone-300 bg-white py-3 px-4 text-center text-sm font-semibold text-stone-800 hover:bg-stone-50 transition-colors"
                >
                  <UIcon name="i-lucide-map" class="size-4 text-stone-500" />
                  <span>View on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="relative overflow-hidden rounded-2xl border border-stone-200 bg-stone-100 shadow-md h-96 lg:h-[450px]">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border: 0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing location of ${business.title}`"
                  class="w-full h-full"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Banner -->
      <section class="border-t border-stone-200 bg-stone-900 py-16 text-white">
        <div class="mx-auto max-w-4xl px-4 text-center sm:px-6">
          <span class="flex size-12 items-center justify-center rounded-full bg-white/10 mx-auto text-(--brand-soft)">
            <UIcon name="i-lucide-sparkles" class="size-6" />
          </span>
          <h2 class="mt-4 font-serif text-3xl font-bold tracking-tight text-white sm:text-4xl">
            Book Your Appointment at Lavenza
          </h2>
          <p class="mt-3 text-stone-300 text-base max-w-xl mx-auto">
            Get in touch with our team at Union Gold Mall, F-7 Markaz for hair, facial, or nail services.
          </p>

          <div class="mt-8 flex flex-wrap items-center justify-center gap-4">
            <a
              :href="telLink"
              class="inline-flex items-center gap-2.5 rounded-full bg-(--brand) px-8 py-3.5 text-base font-semibold text-white shadow-md hover:bg-(--brand-dark) transition-all"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="mapsDirLink"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 rounded-full border border-white/20 bg-white/10 px-6 py-3.5 text-base font-medium text-white hover:bg-white/20 transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5" />
              <span>Directions to Salon</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-stone-200 bg-white py-12 text-stone-600">
      <div class="mx-auto max-w-6xl px-4 sm:px-6">
        <div class="grid grid-cols-1 gap-8 md:grid-cols-12">
          <!-- Column 1: Brand -->
          <div class="md:col-span-5 space-y-3">
            <div class="flex items-center gap-2">
              <span class="flex size-7 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-sparkles" class="size-4" />
              </span>
              <span class="font-serif text-lg font-bold text-stone-900">{{ business.title }}</span>
            </div>
            <p class="text-xs text-stone-500 leading-relaxed max-w-sm">
              Beauty salon and grooming bar providing HydraFacials, Nanoplastia, hair colouring, manicures, and pedicures at Union Gold Mall, F-7 Markaz, Islamabad.
            </p>
            <p class="text-xs text-stone-400">
              Rated {{ business.review_rating }} / 5.0 on Google ({{ business.review_count }} Reviews)
            </p>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="md:col-span-3 space-y-2">
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-900">Navigation</h4>
            <ul class="space-y-1.5 text-xs">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <!-- Column 3: Contact Info -->
          <div class="md:col-span-4 space-y-2">
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-900">Contact & Address</h4>
            <p class="text-xs leading-relaxed text-stone-500">
              {{ formattedAddress }}
            </p>
            <p class="text-xs font-semibold text-stone-800 pt-1">
              Phone: <a :href="telLink" class="text-(--brand-ink) hover:underline">{{ business.phone }}</a>
            </p>
            <p class="text-xs text-stone-500">
              Open Daily: 11:00 AM – 8:00 PM
            </p>
          </div>
        </div>

        <div class="mt-10 border-t border-stone-100 pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-400 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-4">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:underline">Google Business Listing</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
