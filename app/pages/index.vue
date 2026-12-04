<script setup lang="ts">
const business = {
  name: "Lavenza Beauty & Grooming Bar",
  category: "Beauty salon",
  address: "3rd Floor, Union Gold Mall, F-7 Markaz, Islamabad, 44220, Pakistan",
  phone: "+92 330 3111199",
  rating: 4.8,
  reviewCount: 442,
  hours: {
    "Mon-Sun": "11 AM – 8 PM"
  },
  reviews: [
    {
      Name: "Maleeha Ali",
      Rating: 5,
      Description: "Visited Lavenza Beauty Salon again this year, and once again, I had such a lovely experience! Clara did my HydraFacial... Everyone was so sweet, welcoming, and attentive."
    },
    {
      Name: "Samar Abdullah",
      Rating: 5,
      Description: "I had a wonderful experience at Lavenza after getting my Nanoplastia treatment done. The staff was extremely cooperative, welcoming, and professional."
    },
    {
      Name: "Maxni khan",
      Rating: 5,
      Description: "I had a wonderful experience at this salon! The service was amazing and I am so happy with my hair dye. Kiran did an amazing job with my hair."
    }
  ],
  services: [
    "HydraFacial",
    "Nanoplastia Treatment",
    "Hair Dye & Color Services",
    "Manicure & Pedicure",
    "Professional Hair Wash & Grooming"
  ]
}

useSeoMeta({
  title: `${business.name} | ${business.category} in Islamabad`,
  description: `Visit ${business.name}, a premier ${business.category} in Islamabad. We offer HydraFacials, Nanoplastia, hair coloring, manicures, and expert grooming services.`,
  ogTitle: business.name,
  ogDescription: `Experience professional beauty and grooming services at ${business.name}.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const isMenuOpen = ref(false)
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900">
      <!-- Navigation -->
      <nav class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex justify-between h-20 items-center">
            <div class="text-xl font-bold tracking-tight text-gray-900">{{ business.name }}</div>
            <div class="hidden md:flex space-x-8 font-medium text-sm text-gray-600">
              <a href="#home" class="hover:text-pink-600 transition">Home</a>
              <a href="#services" class="hover:text-pink-600 transition">Services</a>
              <a href="#reviews" class="hover:text-pink-600 transition">Reviews</a>
              <a href="#contact" class="hover:text-pink-600 transition">Contact</a>
            </div>
            <UButton size="md" color="black" class="rounded-full bg-gray-900 text-white px-6">Book Now</UButton>
          </div>
        </div>
      </nav>

      <!-- Hero Section -->
      <section id="home" class="py-20 lg:py-32 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-5xl lg:text-6xl font-extrabold tracking-tight text-gray-900 mb-6">
              Your Sanctuary for <span class="text-pink-600">Beauty & Grooming</span>
            </h1>
            <p class="text-lg text-gray-600 mb-8 leading-relaxed">
              Discover premium beauty treatments and grooming services in the heart of Islamabad. Professional care tailored to your unique style.
            </p>
            <div class="flex gap-4">
              <UButton size="xl" color="black" class="rounded-full px-8">Book Appointment</UButton>
              <UButton size="xl" variant="outline" color="gray" class="rounded-full px-8">View Services</UButton>
            </div>
            <div class="mt-8 flex items-center gap-4 text-sm text-gray-500">
              <span class="font-semibold text-gray-900">Rated {{ business.rating }} stars</span>
              <span>•</span>
              <span>{{ business.reviewCount }}+ happy clients</span>
            </div>
          </div>
          <div class="relative">
            <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLcy56o-IYd4jqvlECZK__Q6uTaB7EUiYUreZlaKt7bZ5WTfU9vLzTnK64fDOFtkJ4qmgYoeUGvRgDcxOKSYLIyIyafDsFJgc8Qn8EJy3DSQ4JGNDnZbs-tlYYlNrGgd8X4vwRW7-wHtKUI=w408-h409-k-no" 
                 alt="Beauty Salon Interior" 
                 class="rounded-3xl shadow-2xl w-full object-cover aspect-[4/3]" loading="lazy">
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold text-center mb-16">Our Specialized Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="service in business.services" :key="service" class="p-8 rounded-2xl bg-gray-50 border border-gray-100 hover:border-pink-200 transition">
            <h3 class="text-xl font-semibold mb-2 text-gray-900">{{ service }}</h3>
            <p class="text-gray-600 text-sm">Professional treatment tailored to your specific needs by our expert stylists.</p>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-pink-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-16">Loved by Our Clients</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="(review, index) in business.reviews" :key="index" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
              <div class="flex text-amber-400 mb-4">★★★★★</div>
              <p class="text-gray-600 mb-6 text-sm italic leading-relaxed line-clamp-4">"{{ review.Description }}"</p>
              <div class="font-semibold text-gray-900">{{ review.Name }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Info -->
      <section id="contact" class="py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
            <div class="space-y-6 text-gray-600">
              <p><strong>Address:</strong> {{ business.address }}</p>
              <p><strong>Phone:</strong> <a :href="`tel:${business.phone}`" class="text-pink-600 hover:underline">{{ business.phone }}</a></p>
              <p><strong>Hours:</strong> {{ business.hours['Mon-Sun'] }}</p>
            </div>
          </div>
          <div class="bg-gray-900 p-10 rounded-3xl text-white">
            <h3 class="text-2xl font-bold mb-6">Ready for a transformation?</h3>
            <p class="mb-8 text-gray-400">Book your session today and experience premium care at Lavenza.</p>
            <a :href="`tel:${business.phone}`" class="block text-center py-4 bg-pink-600 hover:bg-pink-700 rounded-full font-bold transition">Call Now to Book</a>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="border-t border-gray-100 py-12 text-center text-gray-500 text-sm">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.name }}. All rights reserved.</p>
      </footer>
    </div>
  </UApp>
</template>
