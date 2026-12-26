<script setup lang="ts">
/**
 * Quality Roofing & Construction - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

import { computed, ref, onMounted } from 'vue'

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Business Data Normalization & Null Safety
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Quality Roofing & Construction',
    category: cleanString(data.category) || 'Roofing Contractor',
    categories: safeArray(data.categories),
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    completeAddress: data.complete_address || {},
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longitude ?? data.longtitude),
    reviewRating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    reviews: safeArray(data.user_reviews).concat(safeArray(data.user_reviews_extended)),
    openHours: data.open_hours || {},
    thumbnail: cleanString(data.thumbnail),
    images: safeArray(data.images),
    attributes: safeArray(data.about),
    timezone: cleanString(data.timezone) || 'America/Los_Angeles'
  }
})

// 3. SEO & Metadata
const city = b.value.completeAddress?.city || 'Clovis'
const state = b.value.completeAddress?.state || 'CA'
const seoTitle = `${b.value.title} | ${b.value.category} in ${city}, ${state}`
const seoDescription = `Professional roofing and construction services in ${city}. Established local contractor specializing in roofing, remodeling, and insulation with over 30 years of excellence.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.completeAddress?.street,
      addressLocality: b.value.completeAddress?.city,
      addressRegion: b.value.completeAddress?.state,
      postalCode: b.value.completeAddress?.postal_code,
      addressCountry: b.value.completeAddress?.country || 'US'
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    openingHoursSpecification: Object.entries(b.value.openHours).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] ? hours[0].split('–')[0] : undefined,
      closes: Array.isArray(hours) && hours[0] ? hours[0].split('–')[1] : undefined
    })).filter(h => h.opens),
    image: b.value.thumbnail,
    aggregateRating: b.value.reviewRating ? {
      ratingValue: b.value.reviewRating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// 4. State & Logic
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(new Date())
  } catch {
    todayDay.value = days[new Date().getDay()]
  }
})

// Contact Form
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const handleSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const recipient = 'qualityroofing@example.com' // Fallback or extracted email if available
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// 5. Helpers
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return cleaned.toLowerCase() === 'n/a' ? '' : cleaned
}

function safeArray<T>(val: any): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: any): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const reviews = computed(() => {
  const seen = new Set()
  return b.value.reviews
    .filter(r => {
      const id = r.review_id || r.Name + r.Description
      if (seen.has(id)) return false
      seen.add(id)
      return r.Description || r.text_original
    })
    .slice(0, 6)
})

const services = [
  { title: 'Roofing Solutions', icon: 'i-lucide-home', desc: 'Expert installation and repair of residential roofs with over 30 years of experience.' },
  { title: 'Remodeling', icon: 'i-lucide-hammer', desc: 'Professional bathroom and kitchen remodeling tailored to your home\'s unique style.' },
  { title: 'Insulation', icon: 'i-lucide-thermometer', desc: 'Energy-efficient attic insulation and dual panel window installations to lower your bills.' },
  { title: 'Gutters & Cleaning', icon: 'i-lucide-droplets', desc: 'Comprehensive gutter cleaning and sheet metal contracting for superior drainage.' }
]

const galleryImages = computed(() => {
  const imgs = b.value.images.length > 0 ? b.value.images : (b.value.thumbnail ? [b.value.thumbnail] : [])
  return imgs.slice(0, 9)
})

const directionsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const mapEmbedUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_STATIC&q=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_STATIC&q=${encodeURIComponent(b.value.address)}`
})
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="
      --brand: #1e40af; 
      --brand-dark: #1e3a8a; 
      --brand-soft: #eff6ff; 
      --brand-ink: #1e3a8a;
    "
  >
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <div class="flex items-center">
            <span class="text-xl md:text-2xl font-bold tracking-tight text-slate-900">
              Quality <span class="text-(--brand-ink)">Roofing</span>
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center space-x-8">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
            <UButton 
              label="Get an Estimate" 
              color="primary" 
              class="bg-(--brand) hover:bg-(--brand-dark) px-5"
              to="#contact"
            />
          </nav>

          <!-- Mobile Toggle -->
          <div class="md:hidden">
            <button 
              type="button" 
              @click="isMenuOpen = !isMenuOpen"
              class="p-2 rounded-md text-slate-600 hover:bg-slate-50 transition-colors"
              :aria-expanded="isMenuOpen"
              aria-controls="mobile-menu"
            >
              <span class="sr-only">Open menu</span>
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 pt-2 pb-6 space-y-1 shadow-lg">
          <a href="#about" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">About</a>
          <a href="#services" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">Reviews</a>
          <a href="#contact" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">Contact</a>
          <div class="pt-4 px-3">
            <UButton 
              label="Call (559) 298-9910" 
              block 
              class="bg-(--brand) hover:bg-(--brand-dark) py-3"
              :to="`tel:${b.phone}`"
            />
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid md:grid-cols-2 gap-12 items-center">
            <div class="text-center md:text-left">
              <div class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-6">
                Serving Clovis Since 1994
              </div>
              <h1 class="text-4xl md:text-6xl font-black text-slate-900 leading-[1.1] mb-6 text-balance">
                {{ b.title }}
              </h1>
              <p class="text-lg md:text-xl text-slate-600 mb-8 max-w-lg mx-auto md:mx-0 text-pretty">
                Quality work done indeed. From expert roofing to complete home remodeling, we provide Clovis homeowners with reliable craftsmanship and economic pricing.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
                <UButton 
                  label="Get a Free Quote" 
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 text-lg font-bold shadow-lg shadow-blue-500/20 transition-all hover:scale-[1.02]" 
                  to="#contact"
                />
                <UButton 
                  label="Our Services" 
                  variant="outline" 
                  size="xl" 
                  class="border-slate-200 text-slate-600 hover:bg-slate-50 px-8 py-4 text-lg font-bold"
                  to="#services"
                />
              </div>
              
              <div v-if="b.reviewRating" class="mt-10 flex items-center justify-center md:justify-start space-x-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-slate-600 font-medium">{{ b.reviewRating }}/5 Rating from local customers</span>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-linear-to-tr from-(--brand-soft) to-transparent rounded-3xl -z-10 blur-2xl opacity-50"></div>
              <div class="aspect-[4/3] overflow-hidden rounded-2xl shadow-2xl border border-slate-100">
                <img 
                  src="https://images.unsplash.com/photo-1635424710928-0544e8512cee?q=80&w=2071&auto=format&fit=crop" 
                  alt="Roofing construction work in progress" 
                  class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                  width="800"
                  height="600"
                  fetchpriority="high"
                  decoding="async"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-xl hidden lg:block border border-slate-50">
                <div class="flex items-center space-x-3">
                  <div class="size-12 bg-(--brand-soft) rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-award" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-bold uppercase tracking-wide">P G & E Rated</p>
                    <p class="text-sm font-black text-slate-900">Best Insulated Home Award</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Stats -->
      <section class="py-12 border-y border-slate-100 bg-slate-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900 mb-1">30+</p>
              <p class="text-sm text-slate-500 font-medium">Years in Business</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900 mb-1">5.0</p>
              <p class="text-sm text-slate-500 font-medium">Google Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900 mb-1">Local</p>
              <p class="text-sm text-slate-500 font-medium">Clovis Owned</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900 mb-1">Quality</p>
              <p class="text-sm text-slate-500 font-medium">Guaranteed Work</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">About Us</h2>
              <h3 class="text-3xl md:text-4xl font-black text-slate-900 mb-6">Established Excellence in Clovis Home Improvements</h3>
              <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
                <p>
                  Quality Roofing & Construction has been a staple of the Clovis and Fresno community since 1994. Founded on the principles of reliability, prompt follow-up, and superior craftsmanship, we have helped thousands of neighbors protect and improve their homes.
                </p>
                <p>
                  Our team specializes in more than just roofs. We are a full-service general contractor handling everything from energy-efficient attic insulation and dual-panel windows to complete kitchen and bathroom remodels. Our commitment to quality has even earned our projects top insulation ratings from P G & E.
                </p>
                <p>
                  Whether you have an emergency leak or are planning a major home transformation, you can count on Rob and the team to provide honest assessments and economically fair pricing.
                </p>
              </div>
              
              <ul class="mt-8 grid sm:grid-cols-2 gap-4">
                <li v-for="item in ['Free Detailed Inspections', 'Economically Fair Pricing', 'Prompt Follow-up', 'Licensed & Insured']" :key="item" class="flex items-center space-x-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-green-500 shrink-0" />
                  <span class="text-slate-700 font-medium">{{ item }}</span>
                </li>
              </ul>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=1000&auto=format&fit=crop" alt="Construction detail" class="rounded-2xl shadow-md w-full aspect-square object-cover" />
                <img src="https://images.unsplash.com/photo-1595844730298-b960ff98fee0?q=80&w=1000&auto=format&fit=crop" alt="Finished roof" class="rounded-2xl shadow-md w-full aspect-[3/4] object-cover" />
              </div>
              <div class="space-y-4 pt-12">
                <img src="https://images.unsplash.com/photo-1584622650111-993a426fbf0a?q=80&w=1000&auto=format&fit=crop" alt="Bathroom remodel" class="rounded-2xl shadow-md w-full aspect-[3/4] object-cover" />
                <img src="https://images.unsplash.com/photo-1517581177682-a085bb7ffb15?q=80&w=1000&auto=format&fit=crop" alt="Attic work" class="rounded-2xl shadow-md w-full aspect-square object-cover" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-blue-400 uppercase tracking-widest mb-4">Our Services</h2>
            <h3 class="text-3xl md:text-5xl font-black mb-6">Comprehensive Care for Your Home</h3>
            <p class="text-slate-400 text-lg">From the foundation to the peak of your roof, we provide professional services to keep your home safe, efficient, and beautiful.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="group bg-slate-800/50 p-8 rounded-2xl border border-slate-700 transition-all hover:bg-slate-800 hover:-translate-y-1"
            >
              <div class="size-14 bg-blue-500/10 rounded-xl flex items-center justify-center mb-6 transition-colors group-hover:bg-blue-500/20">
                <UIcon :name="service.icon" class="size-8 text-blue-400" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-16 p-8 bg-slate-800 rounded-2xl border border-slate-700 flex flex-col md:flex-row items-center justify-between gap-8">
            <div class="flex items-center space-x-6">
              <div class="shrink-0 size-16 bg-blue-500 flex items-center justify-center rounded-full">
                <UIcon name="i-lucide-phone-call" class="size-8 text-white" />
              </div>
              <div>
                <p class="text-sm font-bold text-blue-400 uppercase">Emergency Repair?</p>
                <p class="text-2xl font-black">Call (559) 298-9910</p>
              </div>
            </div>
            <UButton 
              label="Contact Us Today" 
              size="xl" 
              class="bg-blue-500 hover:bg-blue-600 px-8"
              to="#contact"
            />
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Project Gallery</h2>
              <h3 class="text-3xl font-black text-slate-900">Our Recent Work in Clovis</h3>
            </div>
            <p class="text-slate-500 max-w-sm">A small selection of the roofing and remodeling projects we've completed for our local community.</p>
          </div>
          
          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="relative aspect-square overflow-hidden rounded-xl bg-slate-100 group"
            >
              <img 
                :src="img" 
                alt="Project photo" 
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
              />
              <div class="absolute inset-0 bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <UIcon name="i-lucide-maximize-2" class="size-8 text-white" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Why Us</h2>
              <h3 class="text-3xl md:text-4xl font-black text-slate-900 mb-8 text-balance">Built on Trust, Followed Up with Care</h3>
              
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 rounded-lg bg-white shadow-sm flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Prompt Service</h4>
                    <p class="text-slate-600">We understand roofing issues can't wait. We arrive promptly and often complete repairs on the same day.</p>
                  </div>
                </div>
                
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 rounded-lg bg-white shadow-sm flex items-center justify-center">
                    <UIcon name="i-lucide-message-square" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Excellent Follow-Up</h4>
                    <p class="text-slate-600">Our office team, led by Melissa, ensures every call is returned and every client is kept in the loop throughout the project.</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="shrink-0 size-12 rounded-lg bg-white shadow-sm flex items-center justify-center">
                    <UIcon name="i-lucide-banknote" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Economic & Fair</h4>
                    <p class="text-slate-600">We pride ourselves on providing high-quality work at competitive, honest rates compared to the Fresno market.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
              <div class="flex items-center space-x-2 text-amber-400 mb-6">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <blockquote class="text-xl md:text-2xl font-medium text-slate-900 italic leading-snug mb-8">
                "Rob came out to inspect the roof promptly. He had the materials needed and repaired it right then. Economically and fair pricing... half a year after the repair, no leakage!"
              </blockquote>
              <div class="flex items-center space-x-4">
                <div class="size-12 rounded-full bg-slate-100 flex items-center justify-center font-bold text-slate-400 text-xl">H</div>
                <div>
                  <p class="font-bold text-slate-900">Hkg Ewy</p>
                  <p class="text-sm text-slate-500">Happy Customer in Clovis</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Testimonials</h2>
            <h3 class="text-3xl md:text-4xl font-black text-slate-900">What Our Neighbors Say</h3>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div 
              v-for="review in reviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm flex flex-col"
            >
              <div class="flex items-center justify-between mb-6">
                <div class="flex items-center space-x-3">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" class="size-10 rounded-full bg-slate-100" />
                  <div v-else class="size-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 font-bold">
                    {{ review.Name?.charAt(0) || 'C' }}
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 leading-tight">{{ review.Name }}</p>
                    <p class="text-xs text-slate-400">{{ review.When || 'Customer Review' }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <p class="text-slate-600 leading-relaxed mb-4 flex-grow text-pretty whitespace-pre-wrap">{{ review.Description || review.text_original }}</p>
              <div class="pt-4 border-t border-slate-50 flex items-center space-x-2 text-xs font-bold text-slate-400 uppercase tracking-widest">
                <UIcon name="i-lucide-check" class="size-4 text-green-500" />
                <span>Verified Google Review</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Find Us</h2>
              <h3 class="text-3xl font-black text-slate-900 mb-8">Location & Hours</h3>
              
              <div class="space-y-8">
                <div class="flex items-start space-x-4">
                  <div class="shrink-0 size-10 rounded-full bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 mb-1">Our Office</p>
                    <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-bold text-(--brand-ink) mt-2 hover:underline">
                      Get Directions <UIcon name="i-lucide-external-link" class="ml-1 size-3" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="shrink-0 size-10 rounded-full bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div class="w-full">
                    <p class="font-bold text-slate-900 mb-4">Business Hours</p>
                    <div class="space-y-3">
                      <div 
                        v-for="(hours, day) in b.openHours" 
                        :key="day"
                        class="flex justify-between items-center text-sm"
                        :class="todayDay === day ? 'font-bold text-slate-900' : 'text-slate-500'"
                      >
                        <span>{{ day }}</span>
                        <div class="flex items-center">
                          <span v-if="todayDay === day" class="size-1.5 rounded-full bg-green-500 mr-2"></span>
                          <span>{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-[400px] lg:h-auto min-h-[400px] rounded-3xl overflow-hidden shadow-lg border border-slate-200">
              <iframe
                v-if="b.latitude && b.longitude || b.address"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_ADDRESS_ONLY&q=${encodeURIComponent(b.address)}`"
                class="w-full h-full border-0"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form & FAQ -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-24 items-start">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Get in Touch</h2>
              <h3 class="text-3xl md:text-4xl font-black text-slate-900 mb-8">Ready to Start Your Project?</h3>
              
              <form @submit.prevent="handleSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <label for="website">Website</label>
                  <input v-model="form.website" id="website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-900 mb-2">Name *</label>
                    <input 
                      v-model="form.name"
                      id="name"
                      type="text"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      placeholder="John Doe"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-900 mb-2">Email Address *</label>
                    <input 
                      v-model="form.email"
                      id="email"
                      type="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone-form" class="block text-sm font-bold text-slate-900 mb-2">Phone Number (Optional)</label>
                  <input 
                    v-model="form.phone"
                    id="phone-form"
                    type="tel"
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    placeholder="(559) 000-0000"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-900 mb-2">How can we help? *</label>
                  <textarea 
                    v-model="form.message"
                    id="message"
                    rows="4"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-none"
                    placeholder="Tell us about your roofing or remodeling needs..."
                  ></textarea>
                </div>

                <div>
                  <UButton 
                    type="submit"
                    size="xl"
                    block
                    class="bg-(--brand) hover:bg-(--brand-dark) py-4 font-bold"
                    :loading="formStatus === 'sending'"
                    :disabled="formStatus === 'sending'"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                  </UButton>
                </div>

                <p class="text-xs text-slate-500 text-center">
                  This form opens your email app with your message ready to send. 
                  Alternatively, call us directly at <strong>(559) 298-9910</strong>.
                </p>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-800 text-sm font-medium animate-in fade-in slide-in-from-top-2">
                  <div class="flex items-center space-x-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    <span>Your email app should have opened. If it did not, please email us at qualityroofing@example.com</span>
                  </div>
                </div>
              </form>
            </div>

            <div class="lg:pt-12">
              <h3 class="text-2xl font-black text-slate-900 mb-8">Frequently Asked Questions</h3>
              <div class="space-y-4">
                <UAccordion 
                  :items="[
                    { label: 'How long have you been in business?', content: 'Quality Roofing & Construction has been serving the Clovis and Fresno area since 1994, with over 30 years of experience in roofing and home remodeling.' },
                    { label: 'What types of roofing do you handle?', content: 'We handle residential roofing installation, leak repairs, and maintenance. We also specialize in sheet metal contracting for gutters and drainage.' },
                    { label: 'Do you offer other home services?', content: 'Yes! We are a general contractor specializing in kitchen and bathroom remodels, as well as energy-efficient upgrades like dual panel windows and attic insulation.' },
                    { label: 'Are you licensed and insured?', content: 'Absolutely. We are a fully licensed and insured general contractor in the state of California.' },
                    { label: 'How quickly can you come out for a leak?', content: 'We pride ourselves on prompt follow-up. Melissa will return your call to put you in our queue, and Rob often inspects and completes minor repairs on the same day.' }
                  ]"
                  class="bg-white"
                  :ui="{
                    item: {
                      base: 'border border-slate-100 rounded-xl mb-4 overflow-hidden shadow-xs',
                      label: 'text-left font-bold text-slate-900 py-4 px-6 hover:bg-slate-50 transition-colors',
                      content: 'text-slate-600 px-6 pb-6 text-sm leading-relaxed'
                    }
                  }"
                />
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-24 pb-32 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-slate-800">
          <div class="col-span-1 lg:col-span-2">
            <span class="text-2xl font-black mb-6 block">Quality <span class="text-blue-400">Roofing</span></span>
            <p class="text-slate-400 max-w-md mb-8 leading-relaxed">
              Serving Clovis and Fresno since 1994. We are dedicated to high-quality craftsmanship, fair pricing, and superior customer service in every project we undertake.
            </p>
            <div class="flex space-x-4">
              <UButton v-for="icon in ['i-lucide-facebook', 'i-lucide-instagram']" :key="icon" variant="ghost" :icon="icon" class="text-slate-400 hover:text-white" />
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-300 uppercase tracking-widest text-xs">Navigation</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Testimonials</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-300 uppercase tracking-widest text-xs">Contact Info</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li class="flex items-start space-x-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-blue-400" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex items-center space-x-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-blue-400" />
                <span>{{ b.phone }}</span>
              </li>
              <li class="flex items-center space-x-3">
                <UIcon name="i-lucide-mail" class="size-4 shrink-0 text-blue-400" />
                <span>qualityroofing@example.com</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-12 flex flex-col md:flex-row justify-between items-center gap-6 text-slate-500 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex space-x-8">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 p-4 bg-white/95 backdrop-blur-md border-t border-slate-100 shadow-[0_-10px_25px_-5px_rgba(0,0,0,0.1)] pb-[env(safe-area-inset-bottom,16px)]">
      <div class="grid grid-cols-2 gap-4">
        <UButton 
          icon="i-lucide-phone"
          label="Call Now" 
          class="bg-slate-900 hover:bg-slate-800 text-white py-3 rounded-xl font-bold"
          :to="`tel:${b.phone}`"
        />
        <UButton 
          icon="i-lucide-map"
          label="Directions" 
          class="bg-(--brand) hover:bg-(--brand-dark) text-white py-3 rounded-xl font-bold"
          :to="directionsUrl"
          target="_blank"
        />
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll margins */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Reduced motion support */
@media (prefers-reduced-motion: reduce) {
  .animate-in, .transition-all, .group-hover\:scale-110, .group-hover\:scale-105 {
    animation: none !important;
    transition: none !important;
    transform: none !important;
  }
}

/* Typography refinements */
h1, h2, h3, h4 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}
</style>
