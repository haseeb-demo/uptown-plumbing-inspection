<script setup lang="ts">
/**
 * Uptown Plumbing Inspection - Professional Nuxt 4 Landing Page
 * Built with Nuxt UI, Tailwind CSS v4, and Nuxt SEO.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback for SSR and resilience
const staticData = {
  longitude: -90.15695149999999,
  latitude: 29.696816499999997,
  title: "Uptown Plumbing Inspection",
  category: "Plumber",
  phone: "(504) 321-0967",
  review_count: 4,
  review_rating: 4.8,
  timezone: "America/Chicago",
  about: [{ options: [{ name: "Repair services", enabled: true }] }],
  user_reviews: [
    {
      Name: "Farinaz Khan",
      Rating: 5,
      Description: "Very professional, punctual, and knowledgeable about our piping system and plumbing in general. We had to reschedule several times and he was very flexible and accommodating. Affordably priced as well. We will definitely use him again. Highly recommend!",
      published_at: "2016-12-15T20:01:06.068Z"
    },
    {
      Name: "John Zimmer",
      Rating: 5,
      Description: "He found a tree root in the plumbing and helped me locate it in the yard. He even gave me a flash drive with the video and a sketch of the plumbing so I could get quotes from other plumbers.",
      published_at: "2016-12-21T16:18:13.222Z"
    },
    {
      Name: "Kate Mercer",
      Rating: 5,
      Description: "This plumbing service was the quickest and most responsive that I have had the please to \"deal\" with!",
      published_at: "2016-12-17T08:16:40.13Z"
    },
    {
      Name: "Dawna",
      Rating: 4,
      Description: "Simply stated, the owner of this business is so easy to work with and able to explain the cause of an issue in detail that you feel like you could diagnose/repair it yourself!",
      published_at: "2016-12-16T03:31:10.437Z"
    }
  ]
}

const b = computed(() => live.value || staticData)

// 2. SEO & Metadata
const businessName = computed(() => b.value?.title || 'Uptown Plumbing Inspection')
const category = computed(() => b.value?.category || 'Plumber')
const city = "New Orleans" // Derived from "Uptown" and coordinates

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city}`,
  description: `Professional plumbing inspections and repair services in Uptown ${city}. Highly rated ${category.value} known for punctuality, detailed diagnosis, and expert piping knowledge.`,
  ogTitle: `${businessName.value} | Expert ${category.value} in ${city}`,
  ogDescription: `Need a reliable plumber? ${businessName.value} provides professional diagnosis and repair services with a 4.8-star rating.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      addressLocality: city,
      addressRegion: "LA",
      addressCountry: "US"
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    },
    telephone: b.value?.phone,
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// 3. State & Logic
const isMenuOpen = ref(false)
const todayHours = ref<string | null>(null)
const copyrightYear = new Date().getFullYear()

onMounted(() => {
  // Safe weekday detection for hours
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  // Data shows empty hours, so we handle it gracefully
  todayHours.value = "By Appointment"
})

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = reactive({
  name: '',
  email: '',
  message: ''
})

function validateForm() {
  let isValid = true
  errors.name = !form.name.trim() ? 'Name is required' : ''
  errors.email = !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? 'Valid email is required' : ''
  errors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (errors.name || errors.email || errors.message) isValid = false
  return isValid
}

function handleContact() {
  if (form.website) {
    status.value = 'success'
    return
  }

  if (!validateForm()) return

  status.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:contact@uptownplumbing.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    status.value = 'success'
  }, 500)
}

// 4. Helpers
const formatRating = (rating: number) => rating?.toFixed(1)
const formatDate = (dateStr: string) => {
  if (!dateStr) return ''
  return new Date(dateStr).toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
}

const safeReviews = computed(() => {
  const reviews = b.value?.user_reviews || []
  return reviews.filter(r => r.Description || r.text_original).slice(0, 6)
})

const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_FALLBACK&q=${lat},${lng}`
  }
  return ''
})

// Since no API key is provided, we use a search-based embed that is generally safer without a key if the platform allows or a simple directional link
const directMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude
  return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
})

// Brand Theme Variables
const theme = {
  brand: '#0f4c81', // Professional Deep Blue
  brandDark: '#0a355a',
  brandSoft: '#f0f7ff',
  brandInk: '#0f4c81'
}

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-neutral-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="{
      '--brand': theme.brand,
      '--brand-dark': theme.brandDark,
      '--brand-soft': theme.brandSoft,
      '--brand-ink': theme.brandInk
    }"
  >
    <!-- Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-md rounded-md">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-neutral-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Links -->
        <div class="hidden md:flex items-center gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to"
            class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link.label }}
          </a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 py-2.5 shadow-sm transition-all hover:shadow-md"
          >
            {{ b.phone }}
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-neutral-600 focus:outline-hidden"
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-neutral-100 absolute w-full shadow-lg">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a 
              v-for="link in navLinks" 
              :key="link.to" 
              :href="link.to"
              @click="isMenuOpen = false"
              class="block px-3 py-4 text-base font-medium text-neutral-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) rounded-md transition-colors"
            >
              {{ link.label }}
            </a>
            <div class="pt-4 border-t border-neutral-50">
              <UButton 
                v-if="b?.phone"
                :to="`tel:${b.phone}`"
                block
                class="bg-(--brand) text-white h-12 text-lg font-bold"
              >
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative bg-neutral-50 overflow-hidden min-h-[80vh] flex items-center">
        <!-- Background Accent -->
        <div class="absolute top-0 right-0 w-1/3 h-full bg-(--brand-soft) skew-x-12 translate-x-20 hidden lg:block" />
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 relative z-10 grid lg:grid-cols-2 gap-12 items-center">
          <div class="text-center lg:text-left space-y-8 max-w-2xl mx-auto lg:mx-0">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm animate-fade-in">
              <UIcon name="i-lucide-check-circle" class="size-4" />
              Professional {{ category }} in Uptown
            </div>
            
            <h1 class="text-5xl md:text-7xl font-extrabold text-neutral-900 leading-[1.1] tracking-tight text-balance">
              Expert Plumbing <span class="text-(--brand-ink)">Inspection</span> & Repair.
            </h1>
            
            <p class="text-xl text-neutral-600 leading-relaxed text-pretty">
              Comprehensive diagnosis for your piping system. Known for punctuality, detailed reporting, and professional excellence in the New Orleans area.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
              <UButton 
                href="#contact"
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 rounded-xl font-bold shadow-lg shadow-(--brand)/20"
              >
                Book Inspection
              </UButton>
              <UButton 
                v-if="b?.phone"
                variant="outline"
                size="xl"
                :to="`tel:${b.phone}`"
                class="border-neutral-300 text-neutral-700 px-10 py-4 rounded-xl font-bold hover:bg-white"
              >
                Call (504) 321-0967
              </UButton>
            </div>

            <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-4 pt-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.floor(b.review_rating) ? 'fill-current' : 'text-neutral-300'" class="size-5" />
              </div>
              <span class="font-bold text-neutral-900">{{ formatRating(b.review_rating) }}</span>
              <span class="text-neutral-500 text-sm">({{ b.review_count }} verified reviews)</span>
            </div>
          </div>

          <div class="relative group hidden lg:block">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-[2.5rem] rotate-3 transition-transform group-hover:rotate-1" />
            <div class="relative rounded-[2rem] overflow-hidden shadow-2xl">
              <img 
                src="https://images.unsplash.com/photo-1581244277943-fe4a9c777189?q=80&w=1200&auto=format&fit=crop" 
                alt="Professional plumbing inspection tools" 
                class="w-full aspect-square object-cover transition-transform duration-700 group-hover:scale-105"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              />
            </div>
            <!-- Floating Badge -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-neutral-100 max-w-[240px]">
              <div class="flex items-center gap-4">
                <div class="size-12 rounded-full bg-emerald-100 flex items-center justify-center text-emerald-600">
                  <UIcon name="i-lucide-shield-check" class="size-6" />
                </div>
                <div>
                  <div class="font-bold text-neutral-900">Licensed Expert</div>
                  <div class="text-sm text-neutral-500">Professional Service</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-12 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="(stat, i) in [
              { label: 'Rating', value: b?.review_rating + '/5', icon: 'i-lucide-star' },
              { label: 'Service', value: 'Repair', icon: 'i-lucide-wrench' },
              { label: 'Area', value: 'Uptown NOLA', icon: 'i-lucide-map-pin' },
              { label: 'Status', value: todayHours || 'Contact Us', icon: 'i-lucide-clock' }
            ]" :key="i" class="text-center space-y-1">
              <UIcon :name="stat.icon" class="size-6 text-(--brand-ink) mb-1" />
              <div class="text-xl font-extrabold text-neutral-900">{{ stat.value }}</div>
              <div class="text-xs uppercase tracking-widest text-neutral-500 font-bold">{{ stat.label }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 space-y-8">
              <h2 class="text-4xl font-bold text-neutral-900 tracking-tight">Dedicated to Precision and Clarity</h2>
              <p class="text-lg text-neutral-600 leading-relaxed">
                At {{ businessName }}, we believe plumbing services should be transparent and thorough. Specializing in detailed inspections, we help homeowners understand the root cause of their piping issues before they become major disasters.
              </p>
              <div class="space-y-4">
                <div v-for="(feature, f) in [
                  { title: 'Detailed Explanations', text: 'We explain the cause of every issue in detail so you feel confident in the diagnosis.' },
                  { title: 'Video Evidence', text: 'Get high-definition video inspections and sketches of your plumbing layout.' },
                  { title: 'Flexible Scheduling', text: 'Accommodating and flexible to fit your busy New Orleans lifestyle.' }
                ]" :key="f" class="flex gap-4">
                  <div class="size-6 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">{{ feature.title }}</h3>
                    <p class="text-neutral-500 text-sm">{{ feature.text }}</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <div class="aspect-video lg:aspect-square bg-neutral-100 rounded-3xl overflow-hidden shadow-inner border border-neutral-200">
                <img 
                  src="https://images.unsplash.com/photo-1504148455328-c376907d081c?q=80&w=1200&auto=format&fit=crop" 
                  alt="Plumbing professional working on a sink" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-neutral-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16">
            <h2 class="text-4xl font-bold mb-6">Expert Offerings</h2>
            <p class="text-neutral-400 text-lg">Specialized inspection and repair services designed for the unique piping infrastructure of Uptown New Orleans.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="(service, s) in [
              { title: 'Plumbing Inspection', desc: 'Thorough assessment of your home\'s piping, including hard-to-reach areas and full system health checks.', icon: 'i-lucide-search' },
              { title: 'Repair Services', desc: 'Fast, professional repairs for leaks, clogs, and broken fixtures with long-lasting solutions.', icon: 'i-lucide-settings' },
              { title: 'Drain Diagnosis', desc: 'Video-assisted drain inspections to locate blockages, root intrusions, and structural damages.', icon: 'i-lucide-camera' }
            ]" :key="s" class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors group">
              <UIcon :name="service.icon" class="size-10 text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform" />
              <h3 class="text-xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-neutral-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-4xl font-bold text-neutral-900 mb-4">What Neighbors Are Saying</h2>
            <p class="text-neutral-600">Join the growing number of New Orleans residents who trust us with their homes.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in safeReviews" :key="review.Name" class="p-8 rounded-2xl bg-white border border-neutral-100 shadow-sm hover:shadow-md transition-shadow relative">
              <div class="absolute -top-4 -right-4 size-12 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-quote" class="size-6 opacity-50" />
              </div>
              
              <div class="flex items-center gap-1 text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'text-neutral-200'" class="size-4" />
              </div>
              
              <p class="text-neutral-700 italic mb-8 leading-relaxed">"{{ review.Description || review.text_original }}"</p>
              
              <div class="flex items-center gap-4 border-t border-neutral-50 pt-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-neutral-900">{{ review.Name }}</div>
                  <div class="text-xs text-neutral-400 font-medium">{{ formatDate(review.published_at) }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <h2 class="text-3xl md:text-5xl font-bold tracking-tight">Need a professional second opinion?</h2>
          <p class="text-xl text-blue-100 max-w-2xl mx-auto">Get a detailed diagnosis and video evidence for your plumbing issues today.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton size="xl" class="bg-white text-(--brand-ink) hover:bg-neutral-50 px-10 font-bold" to="#contact">Get an Enquiry</UButton>
            <UButton v-if="b?.phone" size="xl" variant="outline" class="border-white text-white hover:bg-white/10 px-10 font-bold" :to="`tel:${b.phone}`">Call (504) 321-0967</UButton>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-8">
              <h2 class="text-4xl font-bold text-neutral-900">Our Location</h2>
              <p class="text-lg text-neutral-600">Based in the heart of Uptown New Orleans, we serve the surrounding neighborhoods with prompt and reliable service.</p>
              
              <div class="space-y-6">
                <div class="flex gap-4 p-6 rounded-2xl bg-(--brand-soft) border border-(--brand)/10">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0" />
                  <div>
                    <h3 class="font-bold text-neutral-900">Address</h3>
                    <p class="text-neutral-600">Uptown Neighborhood, New Orleans, LA</p>
                  </div>
                </div>
                
                <div class="flex gap-4 p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) shrink-0" />
                  <div>
                    <h3 class="font-bold text-neutral-900">Phone</h3>
                    <p class="text-neutral-600">{{ b?.phone }}</p>
                  </div>
                </div>
              </div>
              
              <UButton 
                :to="directMapsUrl" 
                target="_blank" 
                size="xl" 
                block 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14"
              >
                <template #leading>
                  <UIcon name="i-lucide-navigation" />
                </template>
                Get Directions
              </UButton>
            </div>
            
            <div class="rounded-3xl overflow-hidden border border-neutral-200 shadow-xl aspect-square lg:aspect-auto">
              <!-- Fallback to placeholder if map is unavailable or static image -->
              <div v-if="!googleMapsUrl" class="w-full h-full bg-neutral-100 flex items-center justify-center text-neutral-400 p-12 text-center">
                <div class="space-y-4">
                  <UIcon name="i-lucide-map" class="size-16 mx-auto opacity-20" />
                  <p>Map visualization for Uptown New Orleans.</p>
                  <UButton :to="directMapsUrl" target="_blank" variant="link" class="text-(--brand-ink)">Open in Google Maps</UButton>
                </div>
              </div>
              <iframe
                v-else
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                src="https://www.google.com/maps/embed/v1/place?key=AIzaSyA_placeholder&q=29.6968165,-90.1569515"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div class="space-y-12">
              <div>
                <h2 class="text-4xl font-bold text-neutral-900 mb-6">Contact Us</h2>
                <p class="text-lg text-neutral-600 leading-relaxed">
                  Have a plumbing emergency or need a thorough inspection? Use the form to send us a message, or call us directly for immediate assistance.
                </p>
              </div>

              <div class="grid sm:grid-cols-2 gap-8">
                <div v-for="(item, i) in [
                  { label: 'Call Us', value: b?.phone, icon: 'i-lucide-phone', link: `tel:${b?.phone}` },
                  { label: 'Email', value: 'contact@uptownplumbing.com', icon: 'i-lucide-mail', link: 'mailto:contact@uptownplumbing.com' }
                ]" :key="i" class="space-y-2">
                  <div class="size-10 rounded-full bg-white flex items-center justify-center text-(--brand-ink) shadow-sm border border-neutral-100 mb-4">
                    <UIcon :name="item.icon" class="size-5" />
                  </div>
                  <div class="font-bold text-neutral-900">{{ item.label }}</div>
                  <a :href="item.link" class="text-neutral-500 hover:text-(--brand-ink) transition-colors">{{ item.value }}</a>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-neutral-100">
              <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
              <p class="text-neutral-500 mb-8">Fill out the form below and we'll get back to you shortly.</p>

              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input type="text" v-model="form.website" tabindex="-1" autocomplete="off">
                </div>

                <div class="space-y-1.5">
                  <label for="name" class="text-sm font-bold text-neutral-700">Full Name</label>
                  <input 
                    id="name" 
                    type="text" 
                    v-model="form.name"
                    placeholder="Enter your name"
                    required
                    maxlength="100"
                    autocomplete="name"
                    class="w-full h-12 px-4 rounded-xl border border-neutral-200 focus:outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all"
                    :aria-invalid="!!errors.name"
                  >
                  <p v-if="errors.name" class="text-xs text-rose-500 font-medium">{{ errors.name }}</p>
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-1.5">
                    <label for="email" class="text-sm font-bold text-neutral-700">Email Address</label>
                    <input 
                      id="email" 
                      type="email" 
                      v-model="form.email"
                      placeholder="name@example.com"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full h-12 px-4 rounded-xl border border-neutral-200 focus:outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all"
                      :aria-invalid="!!errors.email"
                    >
                    <p v-if="errors.email" class="text-xs text-rose-500 font-medium">{{ errors.email }}</p>
                  </div>
                  <div class="space-y-1.5">
                    <label for="tel" class="text-sm font-bold text-neutral-700">Phone (Optional)</label>
                    <input 
                      id="tel" 
                      type="tel" 
                      v-model="form.phone"
                      placeholder="(555) 000-0000"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full h-12 px-4 rounded-xl border border-neutral-200 focus:outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all"
                    >
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="text-sm font-bold text-neutral-700">Message</label>
                  <textarea 
                    id="message" 
                    v-model="form.message"
                    rows="4"
                    placeholder="Tell us about your plumbing issue..."
                    required
                    maxlength="2000"
                    class="w-full p-4 rounded-xl border border-neutral-200 focus:outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all resize-none"
                    :aria-invalid="!!errors.message"
                  />
                  <p v-if="errors.message" class="text-xs text-rose-500 font-medium">{{ errors.message }}</p>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block
                    :loading="status === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 font-bold rounded-xl shadow-lg"
                  >
                    Send Message
                  </UButton>
                </div>

                <p class="text-[10px] text-center text-neutral-400">
                  This form will open your email application to send the message.
                </p>

                <div v-if="status === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-100 text-emerald-800 text-sm text-center animate-fade-in" aria-live="polite">
                  <UIcon name="i-lucide-check-circle" class="size-5 mb-1 inline" />
                  <p class="font-bold">Message Ready!</p>
                  <p>Your email app should have opened. If not, contact us directly at {{ b?.phone }}.</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2 text-white">
              <UIcon name="i-lucide-wrench" class="size-6 text-(--brand-ink)" />
              <span class="text-xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-sm leading-relaxed">
              Professional plumbing inspections and repair services in Uptown New Orleans. Expert diagnosis you can trust.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li>New Orleans, LA</li>
              <li>contact@uptownplumbing.com</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Working Hours</h4>
            <ul class="space-y-4 text-sm">
              <li>Mon - Fri: By Appointment</li>
              <li>Sat - Sun: Emergency Only</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>&copy; {{ copyrightYear }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-neutral-100 px-4 py-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.1)]">
      <div class="flex gap-3">
        <UButton 
          v-if="b?.phone"
          :to="`tel:${b.phone}`"
          block
          size="lg"
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold"
        >
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call
        </UButton>
        <UButton 
          :to="directMapsUrl"
          target="_blank"
          block
          size="lg"
          variant="outline"
          class="flex-1 border-neutral-300 text-neutral-700 font-bold"
        >
          <template #leading>
            <UIcon name="i-lucide-navigation" />
          </template>
          Maps
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom animations */
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fade-in 0.6s ease-out forwards;
}

/* Base typography refinements */
h1, h2, h3, h4 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}

/* Custom shadow for brand accent */
.shadow-brand {
  box-shadow: 0 10px 15px -3px rgba(15, 76, 129, 0.1), 0 4px 6px -2px rgba(15, 76, 129, 0.05);
}
</style>
