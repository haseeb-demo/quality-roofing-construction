<script setup lang="ts">
/**
 * Quality Roofing & Construction - Clovis, CA
 * Professional Landing Page Built for Nuxt 4
 */

// 1. Data Fetching & Normalization
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const isNotEmpty = (val: unknown) => !!cleanString(val) && cleanString(val).toLowerCase() !== 'n/a'
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? val : [])

const b = computed(() => {
  const data = liveData.value || {}
  return {
    title: cleanString(data.title) || 'Quality Roofing & Construction',
    category: cleanString(data.category) || 'Roofing contractor',
    categories: safeArray<string>(data.categories).filter(c => isNotEmpty(c)),
    address: cleanString(data.address),
    phone: cleanString(data.phone),
    rating: data.review_rating || 0,
    reviewCount: data.review_count || 0,
    thumbnail: data.thumbnail,
    images: safeArray<string>(data.images),
    reviews: [...safeArray<any>(data.user_reviews), ...safeArray<any>(data.user_reviews_extended)]
      .filter((v, i, a) => v.review_id && a.findIndex(t => t.review_id === v.review_id) === i),
    hours: data.open_hours || {},
    completeAddress: data.complete_address || {},
    lat: Number.isFinite(data.latitude) ? data.latitude : null,
    lng: Number.isFinite(data.longtitude || data.longitude) ? (data.longtitude || data.longitude) : null,
    about: safeArray<any>(data.about),
    website: cleanString(data.web_site),
    timezone: cleanString(data.timezone) || 'America/Los_Angeles'
  }
})

// 2. SEO & Meta
const city = b.value.completeAddress?.city || 'Clovis'
const state = b.value.completeAddress?.state || 'CA'
const seoTitle = `${b.value.title} | Expert ${b.value.category} in ${city}, ${state}`
const seoDesc = `Professional ${b.value.category} serving ${city} and surrounding areas. Highly rated local expertise in roofing, gutters, and construction services.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Structured Data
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
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// 3. UI State
const isMenuOpen = ref(false)
const todayDay = ref('')
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(new Date())
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// 4. Form Logic
const handleContact = () => {
  if (contactForm.website) {
    contactStatus.value = 'success'
    return
  }
  
  contactStatus.value = 'sending'
  
  const recipient = 'QualityRoofingClovis@example.com' // Placeholder email based on common patterns
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )
  
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Open email client
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

// 5. Computed Display Groups
const features = computed(() => {
  const list = []
  if (b.value.rating >= 4.5) list.push({ icon: 'i-lucide-star', text: 'Top-Rated Service' })
  list.push({ icon: 'i-lucide-shield-check', text: 'Trusted Local Experts' })
  list.push({ icon: 'i-lucide-calendar', text: 'Decades of Experience' })
  return list
})

const services = computed(() => {
  return b.value.categories.map(cat => ({
    title: cat,
    desc: `Professional ${cat.toLowerCase()} services tailored for residential and commercial properties in the ${city} area.`
  })).slice(0, 8)
})

// Image error handler
const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans antialiased" :style="{
    '--brand': '#1e40af',
    '--brand-dark': '#1e3a8a',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e40af'
  }">
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-white px-4 py-2 shadow-lg z-50 rounded-md ring-2 ring-(--brand)">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center h-16 sm:h-20" aria-label="Global">
        <div class="flex items-center gap-2">
          <span class="text-xl sm:text-2xl font-bold tracking-tight text-(--brand)">
            Quality <span class="text-slate-800">Roofing</span>
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-(--brand) text-white font-bold hover:bg-(--brand-dark) transition-all shadow-sm">
            Get a Quote
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg outline-hidden"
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 space-y-3">
          <a href="#about" @click="isMenuOpen = false" class="block px-4 py-3 text-lg font-medium text-slate-700 rounded-lg hover:bg-slate-50">About</a>
          <a href="#services" @click="isMenuOpen = false" class="block px-4 py-3 text-lg font-medium text-slate-700 rounded-lg hover:bg-slate-50">Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="block px-4 py-3 text-lg font-medium text-slate-700 rounded-lg hover:bg-slate-50">Reviews</a>
          <a href="#contact" @click="isMenuOpen = false" class="block px-4 py-3 text-lg font-bold text-white bg-(--brand) rounded-lg text-center shadow-md">Get a Quote</a>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-16 sm:pt-20 sm:pb-24 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-center lg:text-left">
            <UBadge variant="soft" color="blue" class="mb-6 px-3 py-1 text-sm font-bold uppercase tracking-wider">
              Serving Clovis & Fresno for Over 30 Years
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
              {{ b.title }}
            </h1>
            <p class="mt-6 text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
              Comprehensive roofing solutions and expert construction services. We deliver high-quality craftsmanship that stands the test of time, weather, and expectations.
            </p>
            
            <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
              <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 text-lg font-bold text-white bg-(--brand) rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl hover:-translate-y-0.5">
                Request an Estimate
                <UIcon name="i-lucide-arrow-right" class="ml-2 size-5" />
              </a>
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-8 py-4 text-lg font-bold text-(--brand) bg-(--brand-soft) rounded-xl hover:bg-blue-100 transition-all">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                {{ b.phone }}
              </a>
            </div>

            <!-- Trust Badges -->
            <div v-if="b.rating" class="mt-10 flex items-center justify-center lg:justify-start gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-sm font-semibold text-slate-500 uppercase tracking-wide">
                {{ b.rating }} Rating Based on {{ b.reviewCount }} Verified Reviews
              </span>
            </div>
          </div>

          <!-- Hero Image -->
          <div class="relative lg:h-[600px] rounded-2xl overflow-hidden shadow-2xl group">
            <img 
              :src="b.thumbnail || 'https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=1200'" 
              alt="Roofing construction service illustration"
              class="w-full h-full object-cover"
              fetchpriority="high"
              loading="eager"
              decoding="async"
              referrerpolicy="no-referrer"
              @error="handleImageError"
            />
            <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 via-transparent to-transparent"></div>
          </div>
        </div>
      </section>

      <!-- Highlights Banner -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="item in features" :key="item.text" class="flex items-center gap-4">
              <div class="flex-shrink-0 size-12 flex items-center justify-center rounded-xl bg-white text-(--brand) shadow-sm">
                <UIcon :name="item.icon" class="size-6" />
              </div>
              <span class="text-sm font-bold text-slate-700 leading-tight">{{ item.text }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-base font-bold text-(--brand) uppercase tracking-widest mb-4">Our Legacy</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6 leading-tight">
                Quality You Can See, Reliability You Can Trust.
              </h3>
              <div class="space-y-6 text-lg text-slate-600">
                <p>
                  Since at least the mid-90s, Quality Roofing & Construction has been a cornerstone of home improvement in the Clovis and Fresno area. Our reputation is built on follow-through, economic pricing, and superior quality that lasts decades.
                </p>
                <p v-if="b.reviews.length">
                  Reviewers have highlighted our attention to detail, noting that roofs installed nearly 30 years ago still showcase the "Quality" in our name today. Whether it's a critical leak repair or a full kitchen remodel, we treat every project with expert precision.
                </p>
              </div>

              <!-- List of categories -->
              <div class="mt-10 grid grid-cols-2 gap-y-4">
                <div v-for="cat in b.categories.slice(0, 6)" :key="cat" class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                  <span class="text-sm font-semibold text-slate-700">{{ cat }}</span>
                </div>
              </div>
            </div>
            
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <img src="https://images.unsplash.com/photo-1503387762-592dee58c160?auto=format&fit=crop&q=80&w=800" alt="Construction detail" class="rounded-2xl shadow-md w-full aspect-square object-cover" />
              <img src="https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&q=80&w=800" alt="Roofing work" class="rounded-2xl shadow-md w-full aspect-square object-cover mt-8" />
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_top_right,rgba(30,64,175,0.1),transparent)]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center mb-16">
            <h2 class="text-base font-bold text-blue-400 uppercase tracking-widest mb-4">What We Do</h2>
            <h3 class="text-3xl sm:text-5xl font-extrabold mb-6">Expertise Across Every Trade</h3>
            <p class="text-slate-400 max-w-2xl mx-auto text-lg">From structural roofing to internal remodels, we provide a full spectrum of construction services with a focus on durability.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="group bg-slate-800/50 p-8 rounded-2xl border border-slate-700 hover:border-blue-500/50 transition-all hover:bg-slate-800">
              <div class="size-12 rounded-xl bg-blue-500/10 text-blue-400 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-hammer" class="size-6" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 sm:py-32 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-base font-bold text-(--brand) uppercase tracking-widest mb-4">Customer Experience</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 leading-tight">Voices of Satisfaction Since 1994</h3>
            </div>
            <div v-if="b.rating" class="flex flex-col items-end">
              <div class="flex items-center gap-2 mb-2">
                <span class="text-4xl font-black text-slate-900">{{ b.rating.toFixed(1) }}</span>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
              </div>
              <p class="text-slate-500 font-medium">Based on {{ b.reviewCount }} verified reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in b.reviews" :key="review.review_id" class="bg-slate-50 p-8 rounded-3xl relative">
              <UIcon name="i-lucide-quote" class="absolute top-8 right-8 size-12 text-slate-200 opacity-50" />
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-white border-2 border-white shadow-sm"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400 uppercase font-bold tracking-wider">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-slate-600 leading-relaxed italic text-pretty">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Form Section -->
      <section id="contact" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl shadow-xl overflow-hidden grid lg:grid-cols-5">
            <!-- Info Column -->
            <div class="lg:col-span-2 bg-slate-900 p-8 sm:p-12 text-white">
              <h2 class="text-3xl font-extrabold mb-8">Get In Touch</h2>
              <p class="text-slate-400 mb-12 text-lg">Contact Melissa or Rob for expert advice and competitive pricing on your next project.</p>
              
              <div class="space-y-8">
                <div v-if="b.phone" class="flex items-start gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-blue-400 mt-1" />
                  <div>
                    <div class="text-sm font-bold text-blue-400 uppercase tracking-widest mb-1">Call Us</div>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-blue-400 transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b.address" class="flex items-start gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-blue-400 mt-1" />
                  <div>
                    <div class="text-sm font-bold text-blue-400 uppercase tracking-widest mb-1">Our Location</div>
                    <address class="not-italic text-lg text-slate-300">{{ b.address }}</address>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <UIcon name="i-lucide-clock" class="size-6 text-blue-400 mt-1" />
                  <div>
                    <div class="text-sm font-bold text-blue-400 uppercase tracking-widest mb-1">Business Hours</div>
                    <p class="text-slate-300">Mon - Fri: 8:00 AM – 5:00 PM</p>
                    <p class="text-slate-500 text-sm mt-1">Closed Weekends</p>
                  </div>
                </div>
              </div>

              <!-- Map Fallback -->
              <div v-if="b.lat && b.lng" class="mt-12 rounded-xl overflow-hidden h-48 sm:h-64 border border-slate-800">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACEME&q=${encodeURIComponent(b.address)}`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="grayscale opacity-60 contrast-125"
                ></iframe>
                <!-- Actual map fallback via link -->
                <a 
                  :href="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`" 
                  target="_blank"
                  rel="noopener noreferrer"
                  class="absolute bottom-4 right-4 bg-white text-slate-900 px-3 py-1 text-xs font-bold rounded shadow-lg hover:bg-blue-50"
                >
                  Get Directions
                </a>
              </div>
            </div>

            <!-- Form Column -->
            <div class="lg:col-span-3 p-8 sm:p-12 bg-white">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Request a Quote</h3>
              <p class="text-slate-500 mb-8">Send us your details and we'll contact you to discuss your project.</p>

              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name"
                      v-model="contactForm.name"
                      required
                      type="text"
                      maxlength="100"
                      placeholder="Jane Doe"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all outline-hidden bg-slate-50"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email"
                      v-model="contactForm.email"
                      required
                      type="email"
                      maxlength="254"
                      placeholder="jane@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all outline-hidden bg-slate-50"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    placeholder="(555) 000-0000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all outline-hidden bg-slate-50"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Project Details</label>
                  <textarea 
                    id="message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us about your roofing or construction needs..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all outline-hidden bg-slate-50 resize-none"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit"
                    :disabled="contactStatus === 'sending' || contactStatus === 'success'"
                    class="w-full sm:w-auto px-10 py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-blue-200 disabled:opacity-70 disabled:cursor-not-allowed"
                  >
                    <span v-if="contactStatus === 'sending'">Preparing Email...</span>
                    <span v-else-if="contactStatus === 'success'">Form Ready</span>
                    <span v-else>Send Enquiry</span>
                  </button>
                  <p class="mt-4 text-xs text-slate-400 italic">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="contactStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl border border-green-100 flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 mt-0.5 shrink-0" />
                  <p class="text-sm">
                    Your email app should have opened. If it did not, please contact us directly at <span class="font-bold">QualityRoofingClovis@example.com</span>.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-extrabold text-slate-900 mb-12">Common Questions</h2>
          <div class="text-left space-y-4">
            <UAccordion
              :items="[
                { label: 'What services do you provide?', content: `We specialize in ${b.category}, but also offer ${b.categories.join(', ')}.` },
                { label: 'Where are you located?', content: `Our office is at ${b.address}. We primarily serve Clovis, Fresno, and surrounding Central Valley communities.` },
                { label: 'What are your hours of operation?', content: 'We are open Monday through Friday from 8:00 AM to 5:00 PM. We are closed on Saturdays and Sundays.' },
                { label: 'How can I get a project estimate?', content: 'The best way is to call us at ' + b.phone + ' during business hours or use our contact form above to send an enquiry.' }
              ]"
              color="blue"
              variant="soft"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12 border-b border-slate-800 pb-12">
          <div class="col-span-2">
            <div class="text-2xl font-bold text-white mb-6">
              Quality <span class="text-blue-500">Roofing</span>
            </div>
            <p class="max-w-md text-pretty leading-relaxed">
              Serving our community with integrity since the 90s. We specialize in long-lasting roofing systems and comprehensive home construction.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold uppercase tracking-widest text-sm mb-6">Navigation</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold uppercase tracking-widest text-sm mb-6">Direct Info</h4>
            <ul class="space-y-4">
              <li v-if="b.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li v-if="b.address">{{ b.address }}</li>
              <li>Clovis, CA {{ b.completeAddress?.postal_code }}</li>
            </ul>
          </div>
        </div>
        <div class="flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm">&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span class="flex items-center gap-2 text-xs font-bold uppercase tracking-widest">
              <span class="size-2 rounded-full" :class="todayDay === 'Saturday' || todayDay === 'Sunday' ? 'bg-red-500' : 'bg-green-500'"></span>
              {{ todayDay === 'Saturday' || todayDay === 'Sunday' ? 'Closed Today' : 'Open Today until 5PM' }}
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-4 inset-x-4 z-50 pointer-events-none">
      <div class="bg-white/90 backdrop-blur-md rounded-2xl shadow-2xl p-2 flex gap-2 border border-slate-200 pointer-events-auto">
        <a v-if="b.phone" :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 bg-(--brand) text-white font-bold rounded-xl active:scale-95 transition-transform">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </a>
        <a v-if="b.lat && b.lng" :href="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`" target="_blank" class="flex-1 flex items-center justify-center gap-2 py-3 bg-slate-900 text-white font-bold rounded-xl active:scale-95 transition-transform">
          <UIcon name="i-lucide-map" class="size-5" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Integration */
:root {
  --brand-primary: var(--brand);
}

.bg-(--brand) { background-color: var(--brand); }
.hover\:bg-(--brand-dark):hover { background-color: var(--brand-dark); }
.bg-(--brand-soft) { background-color: var(--brand-soft); }
.text-(--brand-ink) { color: var(--brand-ink); }
.text-(--brand) { color: var(--brand); }
.focus\:ring-(--brand-soft):focus { --tw-ring-color: var(--brand-soft); }
.focus\:border-(--brand):focus { border-color: var(--brand); }

/* Smooth Section Transitions */
section {
  position: relative;
}

/* Scroll padding for anchors */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
