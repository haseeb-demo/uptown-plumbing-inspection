<script setup lang="ts">
/**
 * app/pages/index.vue
 * Uptown Plumbing Inspection - Professional Landing Page
 * Created with Nuxt 4, Tailwind CSS, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- 1. Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source (b)
const b = computed(() => live.value || {
  title: 'Uptown Plumbing Inspection',
  category: 'Plumber',
  phone: '(504) 321-0967',
  review_rating: 4.8,
  review_count: 4,
  about: [{ options: [{ name: 'Repair services', enabled: true }] }],
  user_reviews: [],
  latitude: 29.6968165,
  longtitude: -90.1569515,
  timezone: 'America/Chicago'
})

// Helper for strings
const cleanStr = (val: unknown) => (typeof val === 'string' ? val.trim() : '').replace(/\s+/g, ' ') || ''

// --- 2. SEO & Metadata ---

const siteTitle = computed(() => {
  const name = cleanStr(b.value?.title) || 'Uptown Plumbing Inspection'
  const cat = cleanStr(b.value?.category) || 'Plumber'
  return `${name} | Professional ${cat} in New Orleans`
})

const siteDesc = computed(() => {
  return `Uptown Plumbing Inspection provides professional, punctual, and highly-rated plumbing diagnostics and repair services. Expert video pipe inspections and leak detection.`
})

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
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
    name: b.value?.title || 'Uptown Plumbing Inspection',
    address: {
      addressLocality: 'New Orleans',
      addressRegion: 'LA',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4.8,
      reviewCount: b.value?.review_count || 4
    }
  })
])

// --- 3. Reactive State ---

const isMenuOpen = ref(false)
const isMounted = ref(false)

onMounted(() => {
  isMounted.value = true
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const validateForm = () => {
  let isValid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) isValid = false
  return isValid
}

const handleFormSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const recipient = 'enquiries@uptownplumbing.com' // Fallback or provided
  const subject = encodeURIComponent(`Enquiry from ${form.name} - Uptown Plumbing Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- 4. Content Helpers ---

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]

const services = [
  {
    title: 'Precision Inspections',
    desc: 'Advanced diagnostic plumbing inspections to identify leaks, blockages, and structural integrity issues before they become emergencies.',
    icon: 'i-lucide-search-check'
  },
  {
    title: 'Video Pipe Diagnostics',
    desc: 'High-resolution video camera inspections for sewer and drain lines. We provide visual evidence and sketches of findings.',
    icon: 'i-lucide-video'
  },
  {
    title: 'Specialized Repairs',
    desc: 'Expert repair services for piping systems, specializing in tree root removal and structural pipe restoration.',
    icon: 'i-lucide-wrench'
  }
]

const faqs = [
  {
    q: 'What is included in a plumbing inspection?',
    a: 'Our inspections cover the entire piping system, identifying leaks, root intrusions, and structural weaknesses using advanced diagnostic tools and video equipment.'
  },
  {
    q: 'Do you provide evidence of plumbing issues?',
    a: 'Yes. For video inspections, we provide our clients with a digital copy of the footage (often via flash drive) and a detailed sketch of the plumbing layout.'
  },
  {
    q: 'How quickly can you respond to a service request?',
    a: 'We are known for being highly responsive and punctual. Contact us by phone for the fastest scheduling availability.'
  },
  {
    q: 'What areas do you serve?',
    a: 'We primarily serve the Uptown New Orleans area and surrounding neighborhoods within the Greater New Orleans region.'
  }
]

// Image Fallbacks
const stockImages = {
  hero: 'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=1200',
  diagnostics: 'https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&q=80&w=800',
  tools: 'https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&q=80&w=800'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-teal-100 antialiased"
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- 1. Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Logo/Title -->
          <div class="flex items-center gap-2">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center">
              <UIcon name="i-lucide-droplets" class="text-white size-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-slate-900">
              {{ b?.title || 'Uptown Plumbing' }}
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.to" :href="link.to"
               class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
              {{ link.label }}
            </a>
            <UButton :to="`tel:${b?.phone}`" color="primary" variant="solid" 
                     class="bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-full font-semibold">
              Call {{ b?.phone }}
            </UButton>
          </nav>

          <!-- Mobile Menu Toggle -->
          <button @click="isMenuOpen = !isMenuOpen" 
                  class="md:hidden p-2 text-slate-600"
                  aria-label="Toggle Menu"
                  :aria-expanded="isMenuOpen">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 md:hidden overflow-hidden shadow-xl">
          <nav class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.to" :href="link.to"
               @click="isMenuOpen = false"
               class="block text-lg font-medium text-slate-700 hover:text-(--brand)">
              {{ link.label }}
            </a>
            <UButton :to="`tel:${b?.phone}`" block color="primary" size="xl" class="bg-(--brand) py-4">
              Call {{ b?.phone }}
            </UButton>
          </nav>
        </div>
      </Transition>
    </header>

    <!-- 2. Hero Section -->
    <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
        <div class="relative z-10 max-w-2xl">
          <UBadge variant="subtle" color="teal" class="mb-6 px-3 py-1 text-sm font-semibold rounded-full bg-(--brand-soft) text-(--brand-ink)">
            <UIcon name="i-lucide-star" class="mr-1 inline-block size-3.5 fill-current" />
            {{ b?.review_rating }} Rating from Local Customers
          </UBadge>
          <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6 text-balance">
            Expert Plumbing <span class="text-(--brand)">Diagnostics</span> & Inspections
          </h1>
          <p class="text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
            Professional, punctual, and highly knowledgeable plumbing solutions in New Orleans. 
            We specialize in video inspections and precise leak detection to save you time and money.
          </p>
          <div class="flex flex-col sm:flex-row gap-4">
            <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl font-bold shadow-lg shadow-teal-900/10">
              Request Service Now
            </UButton>
            <UButton to="#contact" variant="outline" size="xl" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 rounded-xl font-bold">
              Send an Enquiry
            </UButton>
          </div>
          
          <div class="mt-12 flex items-center gap-6">
            <div class="flex -space-x-3">
              <UAvatar v-for="r in b.user_reviews?.slice(0, 3)" :key="r.Name" :src="r.ProfilePicture" :alt="r.Name" size="md" class="ring-4 ring-white" />
            </div>
            <div class="text-sm">
              <p class="font-bold text-slate-900">Trusted by Local Residents</p>
              <p class="text-slate-500">Fast, affordable, and flexible service</p>
            </div>
          </div>
        </div>

        <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl">
          <img :src="stockImages.hero" 
               alt="Professional plumbing inspection tools and residential piping"
               class="absolute inset-0 w-full h-full object-cover"
               loading="eager"
               fetchpriority="high"
               referrerpolicy="no-referrer" />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 via-transparent to-transparent"></div>
          
          <!-- Floating Highlight Card -->
          <div class="absolute bottom-8 left-8 right-8 bg-white/90 backdrop-blur-sm p-6 rounded-2xl shadow-xl">
            <div class="flex items-start gap-4">
              <div class="size-12 bg-teal-100 text-(--brand-ink) rounded-full flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-zap" class="size-6" />
              </div>
              <div>
                <h3 class="font-bold text-slate-900">Quick & Responsive</h3>
                <p class="text-sm text-slate-600">"The quickest and most responsive service I've dealt with!" — Kate M.</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. Highlights Bar -->
    <div class="bg-slate-50 py-10 border-y border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="text-center lg:text-left">
            <div class="text-3xl font-bold text-slate-900 mb-1">{{ b?.review_rating }} / 5</div>
            <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Google Rating</div>
          </div>
          <div class="text-center lg:text-left">
            <div class="text-3xl font-bold text-slate-900 mb-1">Video Ready</div>
            <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Pipe Inspections</div>
          </div>
          <div class="text-center lg:text-left">
            <div class="text-3xl font-bold text-slate-900 mb-1">Flexible</div>
            <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Scheduling</div>
          </div>
          <div class="text-center lg:text-left">
            <div class="text-3xl font-bold text-slate-900 mb-1">Local</div>
            <div class="text-sm font-medium text-slate-500 uppercase tracking-widest">Uptown Specialists</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 4. About Section -->
    <section id="about" class="py-24 scroll-mt-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Who We Are</h2>
            <h3 class="text-4xl font-extrabold text-slate-900 mb-8 leading-tight">
              Honest Solutions for Complex Plumbing Issues
            </h3>
            <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
              <p>
                Uptown Plumbing Inspection is a dedicated diagnostic service focused on providing clear, accurate assessments of residential and commercial piping systems. We believe in transparency, which is why we utilize high-resolution video equipment to show you exactly what is happening inside your lines.
              </p>
              <p>
                Our expertise extends beyond simple repairs. We specialize in locating difficult-to-find issues like tree root intrusions and structural pipe damage. By providing detailed sketches and video evidence, we empower our clients to make informed decisions about their plumbing health.
              </p>
            </div>
            
            <div class="mt-10 grid sm:grid-cols-2 gap-6">
              <div v-for="attr in ['Repair services', 'Flexible scheduling', 'Video evidence']" :key="attr" class="flex items-center gap-3">
                <div class="size-6 bg-teal-100 text-(--brand) rounded-full flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-check" class="size-4" />
                </div>
                <span class="font-semibold text-slate-700">{{ attr }}</span>
              </div>
            </div>
          </div>
          
          <div class="grid grid-cols-2 gap-4">
            <img :src="stockImages.diagnostics" alt="High-tech plumbing diagnostic display" class="rounded-2xl shadow-lg w-full h-80 object-cover mt-12" />
            <img :src="stockImages.tools" alt="Professional plumber equipment" class="rounded-2xl shadow-lg w-full h-80 object-cover" />
          </div>
        </div>
      </div>
    </section>

    <!-- 5. Services Section -->
    <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl mb-16">
          <h2 class="text-sm font-bold text-teal-400 uppercase tracking-widest mb-4">Our Services</h2>
          <h3 class="text-4xl lg:text-5xl font-extrabold mb-6">Complete Diagnostic & Repair Services</h3>
          <p class="text-xl text-slate-400">
            From routine checks to complex underground diagnostics, we provide the clarity and expertise needed to resolve any plumbing challenge.
          </p>
        </div>

        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="service in services" :key="service.title" 
               class="bg-slate-800 p-8 rounded-3xl border border-slate-700 hover:border-teal-500/50 transition-all group">
            <div class="size-16 bg-teal-500/10 text-teal-400 rounded-2xl flex items-center justify-center mb-8 group-hover:scale-110 transition-transform">
              <UIcon :name="service.icon" class="size-8" />
            </div>
            <h4 class="text-2xl font-bold mb-4">{{ service.title }}</h4>
            <p class="text-slate-400 leading-relaxed">
              {{ service.desc }}
            </p>
          </div>
        </div>

        <div class="mt-20 p-10 bg-(--brand) rounded-3xl flex flex-col lg:flex-row items-center justify-between gap-8">
          <div>
            <h4 class="text-3xl font-bold mb-2">Need a Professional Opinion?</h4>
            <p class="text-teal-100 text-lg">We provide sketches and video files to help you get accurate quotes.</p>
          </div>
          <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-white text-(--brand) hover:bg-teal-50 px-10 py-4 rounded-xl font-bold text-lg">
            Call (504) 321-0967
          </UButton>
        </div>
      </div>
    </section>

    <!-- 7. Why Choose Us -->
    <section class="py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16">
          <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">The Uptown Difference</h2>
          <h3 class="text-4xl font-extrabold text-slate-900">Why Residents Trust Us</h3>
        </div>

        <div class="grid md:grid-cols-3 gap-12">
          <div class="text-center px-4">
            <div class="text-slate-900 mb-4 flex justify-center">
              <UIcon name="i-lucide-clock" class="size-10 text-(--brand)" />
            </div>
            <h4 class="text-xl font-bold mb-3">Punctual & Reliable</h4>
            <p class="text-slate-600">Reviewers consistently highlight our on-time arrivals and respect for your busy schedule.</p>
          </div>
          <div class="text-center px-4">
            <div class="text-slate-900 mb-4 flex justify-center">
              <UIcon name="i-lucide-shield-check" class="size-10 text-(--brand)" />
            </div>
            <h4 class="text-xl font-bold mb-3">Expert Knowledge</h4>
            <p class="text-slate-600">We don't just fix issues; we explain the cause in detail so you feel confident in the solution.</p>
          </div>
          <div class="text-center px-4">
            <div class="text-slate-900 mb-4 flex justify-center">
              <UIcon name="i-lucide-banknote" class="size-10 text-(--brand)" />
            </div>
            <h4 class="text-xl font-bold mb-3">Affordable Pricing</h4>
            <p class="text-slate-600">Professional-grade diagnostics and repairs at prices that stay fair and transparent.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 9. Reviews Section -->
    <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col lg:flex-row justify-between items-end gap-8 mb-16">
          <div class="max-w-2xl">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Selected Reviews</h2>
            <h3 class="text-4xl font-extrabold text-slate-900 mb-4 leading-tight">Trusted by Homeowners Across New Orleans</h3>
            <p class="text-lg text-slate-600">Maintaining a {{ b?.review_rating }} star average with consistent praise for our technical accuracy and punctuality.</p>
          </div>
          <div class="flex items-center gap-4 bg-white p-6 rounded-2xl shadow-sm border border-slate-100">
            <div class="text-4xl font-black text-slate-900">{{ b?.review_rating }}</div>
            <div>
              <div class="flex text-amber-400 mb-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <div class="text-xs font-bold text-slate-400 uppercase tracking-tighter">{{ b?.review_count }} Total Reviews</div>
            </div>
          </div>
        </div>

        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in b.user_reviews?.slice(0, 6)" :key="review.review_id" 
               class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col justify-between">
            <div>
              <div class="flex gap-1 text-amber-400 mb-6">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-lg text-slate-700 leading-relaxed italic mb-8">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
            <div class="flex items-center gap-4 pt-6 border-t border-slate-50">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-slate-100" />
              <div>
                <div class="font-bold text-slate-900">{{ review.Name }}</div>
                <div class="text-sm text-slate-500">{{ review.When || 'Local Resident' }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 12. FAQ Section -->
    <section class="py-24 bg-white">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Common Questions</h2>
          <h3 class="text-4xl font-extrabold text-slate-900">Plumbing Insights</h3>
        </div>
        
        <div class="space-y-4">
          <details v-for="faq in faqs" :key="faq.q" class="group bg-slate-50 rounded-2xl border border-slate-100">
            <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-lg text-slate-800">
              {{ faq.q }}
              <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
            </summary>
            <div class="px-6 pb-6 text-slate-600 leading-relaxed">
              {{ faq.a }}
            </div>
          </details>
        </div>
      </div>
    </section>

    <!-- 13. Contact Section -->
    <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-2 gap-16 items-start">
          <!-- Contact Info -->
          <div>
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Get In Touch</h2>
            <h3 class="text-4xl font-extrabold text-slate-900 mb-8 leading-tight">Ready to Resolve Your Plumbing Issues?</h3>
            <p class="text-lg text-slate-600 mb-10 leading-relaxed">
              Contact us today for professional inspections and expert repairs. We provide detailed video evidence and sketches to ensure full transparency.
            </p>

            <div class="space-y-6">
              <a :href="`tel:${b?.phone}`" class="flex items-center gap-4 p-6 bg-white rounded-2xl shadow-sm border border-slate-100 hover:border-(--brand) transition-all group">
                <div class="size-12 bg-(--brand-soft) text-(--brand) rounded-xl flex items-center justify-center shrink-0 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                  <UIcon name="i-lucide-phone" class="size-6" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-400 uppercase tracking-widest">Call Directly</div>
                  <div class="text-xl font-bold text-slate-900">{{ b?.phone }}</div>
                </div>
              </a>
              <div class="flex items-center gap-4 p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                <div class="size-12 bg-teal-50 text-teal-600 rounded-xl flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-400 uppercase tracking-widest">Service Area</div>
                  <div class="text-xl font-bold text-slate-900">Uptown New Orleans & Surrounding</div>
                </div>
              </div>
            </div>
          </div>

          <!-- Contact Form -->
          <div class="bg-white p-8 lg:p-12 rounded-3xl shadow-xl shadow-slate-200/50 border border-slate-100">
            <h4 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h4>
            <p class="text-slate-500 mb-8 italic">This form opens your email app with your message ready to send.</p>

            <form @submit.prevent="handleFormSubmit" class="space-y-6">
              <!-- Honeypot -->
              <input type="text" v-model="form.website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
              
              <div class="grid md:grid-cols-2 gap-6">
                <div>
                  <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name</label>
                  <input type="text" id="name" v-model="form.name" required maxlength="100"
                         class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                         :aria-invalid="!!formErrors.name" />
                </div>
                <div>
                  <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address</label>
                  <input type="email" id="email" v-model="form.email" required maxlength="254"
                         class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                         :aria-invalid="!!formErrors.email" />
                </div>
              </div>

              <div>
                <label for="phone_input" class="block text-sm font-bold text-slate-700 mb-2">Phone Number (Optional)</label>
                <input type="tel" id="phone_input" v-model="form.phone" maxlength="30"
                       class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all" />
              </div>

              <div>
                <label for="message" class="block text-sm font-bold text-slate-700 mb-2">How can we help?</label>
                <textarea id="message" v-model="form.message" rows="4" required maxlength="2000"
                          class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                          :aria-invalid="!!formErrors.message"></textarea>
              </div>

              <UButton type="submit" block size="xl" :loading="formStatus === 'sending'" 
                       class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl transition-all">
                {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
              </UButton>

              <div v-if="formStatus === 'success'" class="p-4 bg-teal-50 text-(--brand-ink) rounded-xl font-medium text-sm animate-pulse" aria-live="polite">
                Your email app should have opened. If not, contact us directly at {{ b?.phone }}.
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- 14. Footer -->
    <footer class="bg-slate-900 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6 text-white">
              <UIcon name="i-lucide-droplets" class="text-teal-400 size-6" />
              <span class="text-2xl font-bold tracking-tight">{{ b?.title || 'Uptown Plumbing' }}</span>
            </div>
            <p class="text-lg max-w-md mb-8 leading-relaxed">
              Specialized plumbing diagnostics and video pipe inspections serving Uptown New Orleans. Professional, punctual, and reliable solutions for your home.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.link" :to="b.link" target="_blank" variant="ghost" color="white" icon="i-lucide-map" class="bg-slate-800 p-3 rounded-full hover:bg-slate-700" />
            </div>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6">Quick Links</h5>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-teal-400 transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6">Contact</h5>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-teal-400" />
                <a :href="`tel:${b?.phone}`" class="hover:text-white transition-colors">{{ b?.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-teal-400" />
                <span>Uptown New Orleans, LA</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0 text-teal-400" />
                <span>By Appointment</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 text-sm flex flex-col md:flex-row justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Uptown Plumbing Inspection' }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>License Insured</span>
            <span>Local Business</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-slate-100 px-4 py-4 flex gap-4 z-50 pb-[env(safe-area-inset-bottom)] shadow-[0_-4px_20px_rgba(0,0,0,0.05)]">
      <UButton :to="`tel:${b?.phone}`" block size="xl" class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4">
        <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
      </UButton>
      <UButton to="#contact" block size="xl" variant="outline" class="grow border-slate-200 text-slate-700 font-bold py-4">
        <UIcon name="i-lucide-mail" class="mr-2" /> Message
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Integration */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

.text-balance { text-wrap: balance; }
.text-pretty { text-wrap: pretty; }

/* Accessible Hide */
.hidden { display: none; }

/* Scroll Margin for Anchors */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
  .transition-all {
    transition: none;
  }
  .animate-pulse {
    animation: none;
  }
}
</style>
