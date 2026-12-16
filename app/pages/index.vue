<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Types & Data ---
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Head
useSeoMeta({
  title: `${b.value?.title || 'Babar Law Associates'} | Criminal Justice Attorney in Lahore`,
  description: 'Babar Law Associates provides professional criminal justice legal services in Lahore. Experienced defense representation for your legal matters.',
  ogTitle: `${b.value?.title || 'Babar Law Associates'} | Criminal Justice Attorney in Lahore`,
  ogDescription: 'Babar Law Associates provides professional criminal justice legal services in Lahore. Experienced defense representation for your legal matters.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Babar Law Associates'} | Criminal Justice Attorney in Lahore`,
  twitterDescription: 'Babar Law Associates provides professional criminal justice legal services in Lahore. Experienced defense representation for your legal matters.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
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

definePageMeta({ colorMode: 'light' })

// --- Helpers ---
const cleanString = (val: unknown) => typeof val === 'string' ? val.trim() : ''
const bName = computed(() => b.value?.title || 'Babar Law Associates')

// --- Form State ---
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@babarlawassociates.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}

const isMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 p-4 bg-white border rounded shadow-md">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-gray-900">{{ bName }}</a>
        
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>

        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2" aria-expanded="false" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="py-20 md:py-32 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h1 class="text-4xl md:text-6xl font-bold text-gray-900 mb-6 text-balance">Professional Criminal Justice Defense in Lahore</h1>
          <p class="text-xl text-gray-600 mb-10 text-balance">Providing expert legal guidance and representation. Dedicated to protecting your rights and ensuring a fair legal process.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a href="tel:+923004163535" class="px-8 py-3 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark) transition">Call Now</a>
            <a href="#contact" class="px-8 py-3 bg-white text-(--brand-ink) border border-(--brand) rounded-lg font-semibold hover:bg-gray-50 transition">Send Enquiry</a>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 px-4">
        <div class="max-w-7xl mx-auto grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">About Our Practice</h2>
            <p class="text-gray-600 mb-6">Babar Law Associates specializes in criminal justice law, providing comprehensive legal defense and strategic advocacy in Lahore. We understand the complexities of the legal system and work tirelessly to ensure our clients receive robust representation.</p>
            <p class="text-gray-600">Our commitment is to integrity, professionalism, and diligent legal counsel. Whether navigating complex litigation or seeking advisory services, we are here to support your legal defense throughout the judicial process.</p>
          </div>
          <div class="bg-gray-100 h-64 rounded-xl flex items-center justify-center text-gray-400">
            <UIcon name="i-lucide-scale" class="size-20" />
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 px-4 bg-gray-50">
        <div class="max-w-7xl mx-auto">
          <h2 class="text-3xl font-bold text-center mb-16">Legal Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-gavel" class="size-10 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Criminal Defense</h3>
              <p class="text-gray-600">Comprehensive legal representation for individuals facing various criminal charges. We focus on rigorous case preparation and defense strategy.</p>
            </div>
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-users" class="size-10 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Legal Consultation</h3>
              <p class="text-gray-600">Professional guidance and advice on legal rights, procedures, and potential case outcomes based on Pakistani law.</p>
            </div>
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-file-text" class="size-10 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Litigation Support</h3>
              <p class="text-gray-600">Assisting clients through the complexities of the judicial process in Lahore with dedicated professional support.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold text-center mb-16">Selected Reviews</h2>
          <div v-for="review in b?.user_reviews?.slice(0, 1)" :key="review.review_id" class="bg-white p-8 border border-gray-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold">{{ review.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-gray-700 italic">"{{ review.text_original || review.Description }}"</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 px-4 bg-gray-50">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold text-center mb-16">Get in Touch</h2>
          <div class="grid md:grid-cols-2 gap-12">
            <div class="space-y-6">
              <div class="flex items-center gap-4">
                <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                <a :href="'tel:' + b?.phone" class="text-gray-700">{{ b?.phone }}</a>
              </div>
              <div class="flex items-start gap-4">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) mt-1" />
                <p class="text-gray-700">{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
              </div>
            </div>
            
            <form @submit.prevent="submitForm" class="space-y-4">
              <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" v-model="form.website">
              <label class="block">
                <span class="text-sm font-medium">Name</span>
                <input v-model="form.name" required class="w-full p-2 mt-1 border rounded-md" />
              </label>
              <label class="block">
                <span class="text-sm font-medium">Email</span>
                <input v-model="form.email" type="email" required class="w-full p-2 mt-1 border rounded-md" />
              </label>
              <label class="block">
                <span class="text-sm font-medium">Message</span>
                <textarea v-model="form.message" required class="w-full p-2 mt-1 border rounded-md h-24" />
              </label>
              <button type="submit" :disabled="status === 'sending'" class="w-full p-3 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark)">
                {{ status === 'sending' ? 'Opening email...' : 'Send Message' }}
              </button>
              <p v-if="status === 'success'" class="text-sm text-green-600 mt-4">This form opens your email app with your message ready to send. If it did not, contact us directly at {{ b?.emails?.[0] || 'info@babarlawassociates.com' }}.</p>
            </form>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 px-4 text-center">
      <p class="font-bold text-white mb-2">{{ bName }}</p>
      <p class="text-sm mb-4">Professional Criminal Justice Defense Services in Lahore, Pakistan.</p>
      <p class="text-xs">&copy; {{ new Date().getFullYear() }} {{ bName }}. All rights reserved.</p>
    </footer>

    <!-- Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-gray-200 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="'tel:' + b?.phone" class="flex-1 text-center py-3 bg-(--brand) text-white rounded-lg font-bold">Call</a>
      <a href="#contact" class="flex-1 text-center py-3 bg-gray-100 rounded-lg font-bold">Enquire</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
