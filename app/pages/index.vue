<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'Dental Clinic'} | Dental clinic in Karachi`
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental clinic in Karachi`,
  description: `Professional dental and aesthetic care in Korangi, Karachi. Visit ${b.value?.title || 'our clinic'} for quality oral health services.`,
  ogTitle: b.value?.title || 'Dental Clinic',
  ogDescription: `Professional dental and aesthetic care in Karachi.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const closeMenu = () => (isMenuOpen.value = false)

const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const phone = computed(() => cleanString(b.value?.phone))

const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via website')}&body=${encodeURIComponent('Name: ' + form.value.name + '\nEmail: ' + form.value.email + '\nPhone: ' + form.value.phone + '\n\nMessage:\n' + form.value.message)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <span class="font-bold text-xl tracking-tight text-(--brand)">{{ b?.title }}</span>
        
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#hours" class="hover:text-(--brand)">Hours</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton :to="`tel:${phone}`" size="sm" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMenuOpen" class="md:hidden border-b p-4 grid gap-4 bg-white">
        <a href="#about" @click="closeMenu">About</a>
        <a href="#hours" @click="closeMenu">Hours</a>
        <a href="#contact" @click="closeMenu">Contact</a>
      </div>
    </header>

    <main id="main">
      <section class="py-20 md:py-32 bg-(--brand-soft)">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl md:text-6xl font-bold tracking-tight text-pretty mb-6">{{ b?.title }}</h1>
            <p class="text-lg text-gray-600 mb-8 max-w-lg">Dedicated dental and aesthetic care in Karachi. Providing professional treatments for your health and smile.</p>
            <div class="flex gap-4">
              <UButton :to="`tel:${phone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
              <UButton to="#contact" variant="outline" size="lg">Send Enquiry</UButton>
            </div>
          </div>
          <div v-if="b?.thumbnail" class="aspect-video bg-gray-100 rounded-2xl overflow-hidden shadow-xl">
            <img :src="b.thumbnail" :alt="b.title || 'Clinic'" class="w-full h-full object-cover" decoding="async" fetchpriority="high" />
          </div>
        </div>
      </section>

      <section id="about" class="py-20 mx-auto max-w-3xl px-4">
        <h2 class="text-3xl font-bold mb-6">About Us</h2>
        <p class="text-gray-700 leading-relaxed text-balance">
          {{ b?.title }} provides comprehensive dental and aesthetic services located in Korangi, Karachi. 
          We are committed to providing professional care to our community.
        </p>
      </section>

      <section id="hours" class="py-20 bg-gray-50">
        <div class="mx-auto max-w-3xl px-4">
          <h2 class="text-3xl font-bold mb-10 text-center">Opening Hours</h2>
          <div class="grid gap-2 text-center">
            <div v-for="(times, day) in b?.open_hours" :key="day" class="grid grid-cols-2 gap-4 py-2 border-b border-gray-100">
              <span class="font-semibold">{{ day }}</span>
              <span>{{ times.join(', ') }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold mb-12">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-16">
          <div class="grid gap-6">
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0" />
              <div>
                <p class="font-semibold">Address</p>
                <p class="text-gray-600">{{ b?.address }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0" />
              <div>
                <p class="font-semibold">Phone</p>
                <a :href="`tel:${phone}`" class="text-(--brand) hover:underline">{{ phone }}</a>
              </div>
            </div>
          </div>

          <form @submit.prevent="submitForm" class="grid gap-4 bg-gray-50 p-6 rounded-xl">
            <div class="hidden"><label>Website <input name="website" tabindex="-1" /></label></div>
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full p-2 border rounded-md"></textarea>
            </div>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" class="bg-(--brand) w-full justify-center">Send Email</UButton>
            <p v-if="status === 'success'" class="text-sm text-green-600" aria-live="polite">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t bg-gray-900 text-gray-400">
      <div class="mx-auto max-w-7xl px-4 text-center text-sm">
        <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
      </div>
    </footer>

    <div v-if="phone" class="md:hidden fixed bottom-0 inset-x-0 p-4 bg-white border-t z-40 pb-[env(safe-area-inset-bottom)] flex gap-4">
      <UButton :to="`tel:${phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton :to="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" target="_blank" variant="outline" class="flex-1 justify-center">Map</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
