<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source
const b = computed(() => live.value)

// Metadata
useSeoMeta({
  title: `${b.value?.title || 'Business'} | Roofing and Construction in Clovis`,
  description: `Professional roofing and construction services in Clovis, CA. Specializing in roof repairs, bathroom and kitchen remodeling, and insulation. Contact us today.`,
  ogTitle: `${b.value?.title || 'Business'} | Roofing and Construction in Clovis`,
  ogDescription: `Professional roofing and construction services in Clovis, CA. Specializing in roof repairs, bathroom and kitchen remodeling, and insulation.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Business'}`,
  twitterDescription: `Professional roofing and construction services in Clovis, CA.`
})

// OG Images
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Helpers
const cleanString = (value: unknown): string => typeof value === 'string' ? value.trim() : ''
const isMobileMenuOpen = ref(false)

// Form state
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const submitForm = () => {
  if (form.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(`Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone}\n\nMessage:\n${form.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #B91C1C; --brand-dark: #991B1B; --brand-soft: #FEF2F2; --brand-ink: #7F1D1D;">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="font-bold text-xl tracking-tight">{{ b?.title }}</a>
        <div class="hidden md:flex items-center gap-6">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand)">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <UButton label="Call Now" :to="`tel:${b?.phone}`" size="sm" color="black" />
        </div>
        <UButton class="md:hidden" icon="i-lucide-menu" variant="ghost" @click="isMobileMenuOpen = !isMobileMenuOpen" />
      </nav>
      <!-- Mobile Menu -->
      <div v-if="isMobileMenuOpen" class="md:hidden p-4 bg-white border-b border-gray-100 flex flex-col gap-4">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#services" @click="isMobileMenuOpen = false">Services</a>
        <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="top">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32 grid lg:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge v-if="b?.review_rating" variant="subtle" color="orange" class="mb-4">
            {{ b.review_rating }} ⭐ ({{ b.review_count }} reviews)
          </UBadge>
          <h1 class="text-5xl lg:text-6xl font-extrabold tracking-tight mb-6">Expert Roofing & Construction in {{ b?.complete_address?.city || 'Clovis' }}</h1>
          <p class="text-xl text-gray-600 mb-8 max-w-lg">Serving our community with quality craftsmanship for years. From roof repairs to full home renovations, we're here to help.</p>
          <div class="flex flex-wrap gap-4">
            <UButton label="Get in touch" to="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)" />
            <UButton label="Call (559) 298-9910" to="tel:(559) 298-9910" size="lg" variant="outline" color="black" />
          </div>
        </div>
        <img v-if="b?.thumbnail" :src="b.thumbnail" alt="Roofing and construction work" class="rounded-2xl shadow-xl w-full h-auto" loading="eager" fetchpriority="high" />
      </section>

      <!-- Services -->
      <section id="services" class="bg-(--brand-soft) py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12">Our Core Services</h2>
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="cat in b?.categories?.slice(0, 6)" :key="cat" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-hammer" class="size-8 text-(--brand) mb-4" />
              <h3 class="font-bold text-lg mb-2">{{ cat }}</h3>
              <p class="text-gray-600">Professional {{ cat.toLowerCase() }} services tailored to your needs.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold mb-12">What Our Customers Say</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="rev in b?.user_reviews" :key="rev.review_id" class="p-6 border border-gray-100 rounded-xl">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <p class="font-bold">{{ rev.Name }}</p>
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rev.Rating ? 'opacity-100' : 'opacity-20'" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 line-clamp-4">{{ rev.Description }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8">We're ready to assist with your next project. Reach out via phone or email, or use this form.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm">
            <div class="hidden">
              <input v-model="form.website" tabindex="-1" autocomplete="off" aria-hidden="true" />
            </div>
            <div class="grid gap-4">
              <label class="block text-sm font-medium">Name <input v-model="form.name" required class="w-full mt-1 p-2 border rounded-md" /></label>
              <label class="block text-sm font-medium">Email <input v-model="form.email" type="email" required class="w-full mt-1 p-2 border rounded-md" /></label>
              <label class="block text-sm font-medium">Message <textarea v-model="form.message" required class="w-full mt-1 p-2 border rounded-md h-32" /></label>
              <UButton type="submit" label="Open Email to Send" :loading="status === 'sending'" class="bg-(--brand)" />
              <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-12 border-t border-gray-100 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-gray-100 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton label="Call" :to="`tel:${b?.phone}`" icon="i-lucide-phone" class="flex-1 bg-(--brand)" />
      <UButton label="Directions" :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" icon="i-lucide-map-pin" variant="outline" color="black" class="flex-1" />
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
