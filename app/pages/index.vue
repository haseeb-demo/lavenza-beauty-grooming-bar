<script setup lang="ts">
const business = {
  name: "Lavenza Beauty & Grooming Bar",
  category: "Beauty salon",
  address: "3rd Floor, Union Gold Mall, F-7 Markaz, Islamabad, 44220, Pakistan",
  phone: "+92 330 3111199",
  rating: 4.8,
  review_count: 442,
  hours: {
    "Monday - Sunday": "11:00 AM – 8:00 PM"
  },
  reviews: [
    { name: "Maleeha Ali", rating: 5, text: "Visited Lavenza Beauty Salon again this year, and once again, I had such a lovely experience! Clara did my HydraFacial, and she was amazing as always.", date: "a month ago" },
    { name: "Samar Abdullah", rating: 5, text: "I had a wonderful experience at Lavenza after getting my Nanoplastia treatment done. The staff was extremely cooperative, welcoming, and professional.", date: "3 weeks ago" },
    { name: "Aleeha Amir", rating: 5, text: "Had a wonderful experience at Lavenza Beauty & Grooming Bar! Katherine and Sadaf did an amazing job with my pedicure and facial.", date: "2 weeks ago" }
  ]
}

useSeoMeta({
  title: `${business.name} | ${business.category} in Islamabad`,
  description: `Experience professional beauty and grooming services at ${business.name} in F-7 Markaz, Islamabad. Rated ${business.rating} stars by our clients.`,
  ogTitle: business.name,
  ogDescription: `Visit ${business.name} for top-tier beauty and grooming treatments.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.name }}</span>
        <div class="hidden md:flex items-center gap-6">
          <a href="#about" class="text-sm font-medium hover:text-pink-600 transition">About</a>
          <a href="#services" class="text-sm font-medium hover:text-pink-600 transition">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-pink-600 transition">Reviews</a>
          <a :href="`tel:${business.phone}`" class="px-4 py-2 bg-pink-600 text-white text-sm font-semibold rounded-full hover:bg-pink-700 transition">Call Now</a>
        </div>
      </nav>
    </header>

    <!-- Hero -->
    <section class="max-w-7xl mx-auto px-6 py-20 md:py-32 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <div class="inline-flex items-center gap-2 px-3 py-1 bg-pink-50 text-pink-700 rounded-full text-xs font-semibold mb-6">
          <span>★ {{ business.rating }} Rating</span>
          <span>• {{ business.review_count }}+ Reviews</span>
        </div>
        <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight mb-6 leading-tight">Elevate Your Style at <span class="text-pink-600">Lavenza</span></h1>
        <p class="text-lg text-gray-600 mb-8 max-w-lg">Discover premium beauty and grooming treatments tailored just for you in the heart of Islamabad. Experience professional care in a relaxing environment.</p>
        <div class="flex gap-4">
          <a :href="`tel:${business.phone}`" class="px-8 py-3 bg-gray-900 text-white font-semibold rounded-full hover:bg-gray-800 transition">Book Appointment</a>
        </div>
      </div>
      <div class="relative rounded-3xl overflow-hidden shadow-2xl h-[400px] bg-gray-100">
        <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLcy56o-IYd4jqvlECZK__Q6uTaB7EUiYUreZlaKt7bZ5WTfU9vLzTnK64fDOFtkJ4qmgYoeUGvRgDcxOKSYLIyIyafDsFJgc8Qn8EJy3DSQ4JGNDnZbs-tlYYlNrGgd8X4vwRW7-wHtKUI=w408-h409-k-no" alt="Lavenza Salon Interior" class="w-full h-full object-cover">
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="bg-gray-50 py-24">
      <div class="max-w-7xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-12">Our Premium Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="service in ['Facials', 'Hair Grooming', 'Manicure & Pedicure']" :key="service" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm">
            <div class="w-12 h-12 bg-pink-100 text-pink-600 rounded-xl flex items-center justify-center mb-6 text-xl">✨</div>
            <h3 class="text-xl font-semibold mb-3">{{ service }}</h3>
            <p class="text-gray-600 text-sm">Professional {{ service.toLowerCase() }} provided by our expert staff to keep you looking your best.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-24 max-w-7xl mx-auto px-6">
      <h2 class="text-3xl font-bold mb-12">Client Testimonials</h2>
      <div class="grid md:grid-cols-3 gap-8">
        <div v-for="review in business.reviews" :key="review.name" class="p-6 border border-gray-100 rounded-2xl hover:border-pink-200 transition">
          <div class="flex text-yellow-400 mb-4">★★★★★</div>
          <p class="text-gray-700 text-sm italic mb-6">"{{ review.text }}"</p>
          <div class="font-semibold text-sm">{{ review.name }}</div>
          <div class="text-xs text-gray-400">{{ review.date }}</div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-16">
      <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-3 gap-12">
        <div>
          <h4 class="text-white font-bold mb-4">{{ business.name }}</h4>
          <p class="text-sm">Providing top-tier beauty and grooming services in Islamabad.</p>
        </div>
        <div>
          <h4 class="text-white font-bold mb-4">Location</h4>
          <p class="text-sm">{{ business.address }}</p>
        </div>
        <div>
          <h4 class="text-white font-bold mb-4">Hours</h4>
          <p class="text-sm" v-for="(val, key) in business.hours" :key="key">{{ key }}: {{ val }}</p>
        </div>
      </div>
      <div class="max-w-7xl mx-auto px-6 mt-12 pt-8 border-t border-gray-800 text-xs text-center">
        &copy; {{ new Date().getFullYear() }} {{ business.name }}. All rights reserved.
      </div>
    </footer>
  </div>
</template>
