<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

// SEO & Head
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const businessName = computed(() => b.value?.title || 'Lakhani Dental Laboratory')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const category = computed(() => b.value?.category || 'Dental Laboratory')

useSeoMeta({
  title: `${businessName.value} | ${category} in ${city.value}`,
  description: `Professional dental laboratory in ${city.value} specializing in high-quality dental prosthetics and digital dental technology. Trusted by dental professionals for precision and reliability.`,
  ogTitle: `${businessName.value} | ${category} in ${city.value}`,
  ogDescription: `Professional dental laboratory in ${city.value} specializing in high-quality dental prosthetics and digital dental technology. Trusted by dental professionals for precision and reliability.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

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

// Mobile Menu
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim() : ''
}

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  const mailto = `mailto:${cleanString(b.value?.emails?.[0] || 'info@lakhanidentallab.com')}?subject=${encodeURIComponent('Enquiry via website')}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans" style="--brand: #0f172a; --brand-dark: #1e293b; --brand-soft: #f1f5f9; --brand-ink: #0f172a;">
    
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight">{{ businessName }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton href="tel:+923322296229" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <main>
      <section id="hero" class="py-20 md:py-32 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold text-balance mb-6">{{ businessName }}</h1>
        <p class="text-lg md:text-xl text-stone-600 mb-8 max-w-2xl mx-auto">
          Providing high-quality, precision-engineered dental prosthetic solutions in {{ city }}.
        </p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Request Services</UButton>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6">Precision Dental Laboratory</h2>
          <p class="text-lg leading-relaxed text-stone-700">
            Lakhani Dental Laboratory is a professional dental facility in {{ city }}, dedicated to delivering
            exceptional prosthetic work with remarkable precision. Our team utilizes modern digital
            technology to ensure accuracy, reliability, and consistent turnaround times for dental professionals.
          </p>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-10">Selected reviews</h2>
        <div class="grid md:grid-cols-2 gap-6">
          <div v-for="rev in (b?.user_reviews || []).slice(0, 4)" :key="rev.review_id" class="p-6 border border-stone-200 rounded-xl">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <p class="font-semibold">{{ rev.Name }}</p>
                <p class="text-sm text-stone-500">{{ rev.When }}</p>
              </div>
            </div>
            <p class="text-stone-700 line-clamp-4">{{ rev.Description }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
            <p class="mb-8">This form opens your email app with your message ready to send.</p>
            <div class="space-y-4">
              <p><strong>Phone:</strong> {{ b?.phone || '+92 332 2296229' }}</p>
              <p><strong>Address:</strong> {{ b?.address || 'Defence Housing Authority, Karachi' }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" aria-hidden="true" autocomplete="off">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-3 border rounded-lg" placeholder="Your Name">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-3 border rounded-lg" placeholder="your@email.com">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full p-3 border rounded-lg" placeholder="How can we help?"></textarea>
            </div>
            <UButton type="submit" size="lg" class="w-full bg-(--brand)">Open Email App</UButton>
            <p v-if="status === 'success'" class="text-sm text-emerald-700">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-stone-900 text-stone-300 py-12 px-4 text-center">
      <p class="mb-2">{{ businessName }}</p>
      <p class="text-xs">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton href="tel:+923322296229" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton href="https://www.google.com/maps/search/?api=1&query=Lakhani+Dental+Laboratory" class="flex-1 bg-stone-800">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
