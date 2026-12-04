<script setup lang="ts">
/**
 * Fancy Catering And Party Decorators - Islamabad, Pakistan
 * Production-ready landing page built with Nuxt 4, Nuxt UI, and Tailwind v4.
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Fancy Catering And Party Decorators",
  category: "Catering food and drink supplier",
  categories: [
    "Catering food and drink supplier",
    "Caterer",
    "Party equipment rental service",
    "Party planner"
  ],
  address: "G-10 Markaz, Islamabad, 44000, Pakistan",
  phone: "+92 332 0973472",
  review_count: 24,
  review_rating: 4.1,
  reviews_per_rating: { "1": 2, "2": 0, "3": 5, "4": 3, "5": 14 },
  latitude: 33.6749069,
  longitude: 73.0148769,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcpZn1xOj5woFG4093Wa73NV18jS_EXT7AK7RsSyjO8L7y50ocyp-eVc43lIz0MEF1xMUdcpTUq7PAoXCKA1fD75CGqL_eVdK7L3tve6eWMG-uyhpdViFKCOCUB_yKYXFyXboaD=w1200-k-no",
  user_reviews: [
    {
      Name: "M. Hamail",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIyBsy45zS_og3yeXneAn36Vvb72pmVg9Sga2M9eVjRvq7iGg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "nice and delicious taste trusted , 🫅🥘",
      published_at: "2026-11-22T08:34:27.714561Z"
    },
    {
      Name: "Abdul Bbq",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLJ1CaC6R8wgMUhDoa_jvvpi0TPX3jUqzSpgqu8DuYuqfFx7Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great people 👍, have great discounts and management is well mannered and staff members are very much more helping",
      published_at: "2026-02-22T15:17:56.938712Z"
    },
    {
      Name: "Mohsin Iqbal",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXfVE1mc5nAVP225v-FLAabJdwxDeo4l2RWGRidtvnXWSC3Bm-O=s120-c-rp-mo-ba12-br100",
      Rating: 3,
      Description: "Needs to improve their services",
      published_at: "2017-07-06T05:37:48.282Z"
    }
  ],
  open_hours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  google_maps_link: "https://www.google.com/maps/place/Fancy+Catering+And+Party+Decorators/data=!4m7!3m6!1s0x38dfbe1fb8bbfbf9:0x1409cd8de79b884b!8m2!3d33.6749069!4d73.0148769!16s%2Fg%2F11bzzpg8ld!19sChIJ-fu7uB--3zgRS4ib543NCRQ?authuser=0&hl=en"
}

// State
const isMenuOpen = ref(false)
const todayName = ref<string | null>(null)
const imageErrors = ref(new Set())

// Colors (Orange/Amber for catering/festivities)
const brandStyles = {
  '--brand': '#ea580c',      // orange-600
  '--brand-dark': '#c2410c', // orange-700
  '--brand-soft': '#fff7ed', // orange-50
  '--brand-ink': '#9a3412'   // orange-900
}

// Computed
const telLink = computed(() => `tel:${business.phone.replace(/\s+/g, '')}`)
const directionsLink = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)
const mapIframeUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' }
]

const formattedDate = (isoDate: string) => {
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(isoDate))
}

const handleImageError = (url: string) => {
  imageErrors.value.add(url)
}

onMounted(() => {
  try {
    todayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch (e) {
    todayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional catering and party planning in G-10 Markaz, Islamabad. Available 24/7 for events with delicious taste and expert management.`,
  ogTitle: business.title,
  ogDescription: `Trusted catering and event decor services in Islamabad. Open 24 hours.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: 'G-10 Markaz',
      addressLocality: 'Islamabad',
      postalCode: '44000',
      addressCountry: 'PK'
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    openingHoursSpecification: Object.keys(business.open_hours).map(day => ({
      dayOfWeek: day,
      opens: '00:00',
      closes: '23:59'
    })),
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-sm">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between" aria-label="Global">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <a :href="telLink" class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-full transition-all shadow-xs active:scale-95">
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-gray-600 focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          <span class="sr-only">Menu</span>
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-gray-100 shadow-xl p-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="isMenuOpen = false" class="text-lg font-medium p-2 text-gray-900 border-b border-gray-50">
            {{ link.label }}
          </a>
          <a :href="telLink" class="w-full py-4 text-center font-bold text-white bg-(--brand) rounded-xl">
            Call {{ business.phone }}
          </a>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-sm font-bold mb-6">
                <UIcon name="i-lucide-clock" class="size-4" />
                <span>Open 24/7 in G-10 Markaz</span>
              </div>
              <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-gray-900 mb-6 text-pretty">
                Professional Events & <span class="text-(--brand)">Catering</span> in Islamabad
              </h1>
              <p class="text-lg md:text-xl text-gray-600 mb-10 leading-relaxed text-pretty">
                From intimate gatherings to grand celebrations, we provide delicious food and stunning party decorations with round-the-clock service you can trust.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <a :href="telLink" class="inline-flex items-center justify-center px-8 py-4 text-lg font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-all shadow-md active:scale-95">
                  Request a Quote
                </a>
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 text-lg font-bold text-gray-700 bg-gray-100 hover:bg-gray-200 rounded-xl transition-all active:scale-95">
                  Find Our Office
                </a>
              </div>

              <div class="mt-10 flex items-center gap-4 text-sm text-gray-500">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(business.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                </div>
                <span>{{ business.review_rating }} Rating · {{ business.review_count }} Google Reviews</span>
              </div>
            </div>

            <div class="relative group" v-if="!imageErrors.has(business.thumbnail)">
              <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
              <div class="relative aspect-4/3 rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="handleImageError(business.thumbnail)"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl font-bold mb-8">24/7 Event Management</h2>
              <p class="text-gray-600 mb-6 leading-relaxed">
                Located in the heart of G-10 Markaz, Islamabad, Fancy Catering And Party Decorators is dedicated to making every event memorable. We specialize in both traditional catering and modern party planning, ensuring every detail is managed with professionalism.
              </p>
              <p class="text-gray-600 mb-8 leading-relaxed">
                Reviewers trust us for our <span class="font-semibold text-gray-900">"nice and delicious taste"</span> and <span class="font-semibold text-gray-900">"well-mannered management,"</span> often highlighting our helpful staff and competitive discounts.
              </p>
              
              <ul class="space-y-4">
                <li v-for="feat in ['Delicious Traditional Taste', 'Expert Party Management', 'Event Decor & Rentals', 'Open 24 Hours']" :key="feat" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand)" />
                  <span class="font-medium">{{ feat }}</span>
                </li>
              </ul>
            </div>
            
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
              <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-award" class="size-6 text-(--brand)" />
                Why Clients Trust Us
              </h3>
              <div class="space-y-6">
                <blockquote class="border-l-4 border-(--brand-soft) pl-4 italic text-gray-600">
                  "Great people, have great discounts and management is well mannered and staff members are very much more helping."
                  <footer class="mt-2 text-sm font-bold text-gray-900">— Abdul Bbq</footer>
                </blockquote>
                <blockquote class="border-l-4 border-(--brand-soft) pl-4 italic text-gray-600">
                  "Nice and delicious taste, trusted catering service."
                  <footer class="mt-2 text-sm font-bold text-gray-900">— M. Hamail</footer>
                </blockquote>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold mb-4">Our Core Offerings</h2>
            <p class="text-gray-600">Complete solutions for weddings, parties, and corporate events in Islamabad.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="cat in business.categories" :key="cat" class="p-8 rounded-2xl border border-gray-100 hover:border-(--brand) hover:shadow-lg transition-all group">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-package" class="size-6 text-(--brand) group-hover:text-white" />
              </div>
              <h3 class="text-lg font-bold mb-2">{{ cat }}</h3>
              <p class="text-sm text-gray-500">Expert service tailored to your specific event needs and preferences.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-3xl font-bold mb-4">Client Feedback</h2>
              <p class="text-gray-600">Read what people in Islamabad say about our catering and taste.</p>
            </div>
            <div class="flex items-center gap-6 p-4 bg-white rounded-xl border border-gray-100">
              <div class="text-center">
                <div class="text-3xl font-bold text-gray-900">{{ business.review_rating }}</div>
                <div class="flex items-center text-amber-500 mt-1">
                  <UIcon v-for="i in 5" :key="i" :name="i <= 4 ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-gray-100"></div>
              <div class="text-sm text-gray-500">
                Based on<br><span class="font-bold text-gray-900">{{ business.review_count }} Reviews</span>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="review in business.user_reviews" :key="review.published_at" class="bg-white p-8 rounded-2xl shadow-xs border border-gray-100 flex flex-col h-full">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-gray-900">{{ review.Name }}</div>
                  <div class="text-xs text-gray-400">{{ formattedDate(review.published_at) }}</div>
                </div>
              </div>
              <div class="flex text-amber-500 mb-4">
                <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4 fill-current" />
              </div>
              <p class="text-gray-600 text-pretty leading-relaxed flex-grow">
                {{ review.Description }}
              </p>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <a :href="business.google_maps_link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-bold text-(--brand) hover:underline">
              Read more reviews on Google
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12">
            <div>
              <h2 class="text-3xl font-bold mb-8">Visit Us in G-10 Markaz</h2>
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold mb-1">Our Address</h3>
                    <p class="text-gray-600 leading-relaxed">{{ business.address }}</p>
                    <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-block mt-3 text-sm font-bold text-(--brand) hover:underline">
                      Get Directions
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold mb-1">Operating Hours</h3>
                    <div class="grid grid-cols-2 gap-x-12 gap-y-1 text-sm text-gray-600">
                      <template v-for="(hours, day) in business.open_hours" :key="day">
                        <span :class="{ 'font-bold text-(--brand)': todayName === day }">{{ day }}</span>
                        <span :class="{ 'font-bold text-gray-900': todayName === day }">{{ hours[0] }}</span>
                      </template>
                    </div>
                  </div>
                </div>

                <div class="p-8 rounded-2xl bg-(--brand) text-white shadow-lg">
                  <h3 class="text-xl font-bold mb-2">Ready to Book?</h3>
                  <p class="opacity-90 mb-6">Call us anytime 24/7 to discuss your event requirements.</p>
                  <a :href="telLink" class="inline-flex items-center gap-3 px-6 py-3 bg-white text-(--brand) font-bold rounded-xl active:scale-95 transition-transform">
                    <UIcon name="i-lucide-phone" class="size-5" />
                    {{ business.phone }}
                  </a>
                </div>
              </div>
            </div>

            <div class="h-full min-h-96 rounded-3xl overflow-hidden shadow-inner border border-gray-100 bg-gray-50">
              <iframe
                :src="mapIframeUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Map showing location in Islamabad"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="text-white text-2xl font-bold mb-6">{{ business.title }}</div>
            <p class="max-w-sm mb-8">
              Trusted catering and event decorators in Islamabad. Making your special moments delicious and memorable with 24/7 dedicated service.
            </p>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Contact Details</h4>
            <ul class="space-y-4">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4" />
                <a :href="telLink" class="hover:text-white">{{ business.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-1 shrink-0" />
                <span>{{ business.address }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a :href="business.google_maps_link" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Smooth typography fallbacks */
body {
  font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
}

/* Reduced motion support */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Section anchoring offset for sticky header */
section {
  scroll-margin-top: 5rem;
}
</style>
</template>
</template>
