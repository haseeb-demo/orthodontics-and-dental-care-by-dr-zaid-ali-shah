<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Orthodontics in Karachi`,
  description: 'Expert orthodontic and dental care in Karachi. Providing professional treatments for a confident smile in a comfortable, hygienic, and friendly environment.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Orthodontics in Karachi`,
  ogDescription: 'Expert orthodontic and dental care in Karachi. Providing professional treatments for a confident smile.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'}`,
  twitterDescription: 'Professional orthodontic and dental care in Karachi.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

const sections = [
  { id: 'about', label: 'About' },
  { id: 'reviews', label: 'Reviews' },
  { id: 'hours', label: 'Hours' },
  { id: 'location', label: 'Location' },
  { id: 'contact', label: 'Contact' }
]

const cleanString = (val: unknown): string => (typeof val === 'string' ? val.trim() : '')

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '',
  status: 'idle' as 'idle' | 'sending' | 'success' | 'error'
})

const submitForm = () => {
  if (contactForm.website) return // Honeypot
  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  contactForm.status = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via the website`)
  const body = encodeURIComponent(`Name: ${contactForm.name}\nEmail: ${contactForm.email}\nPhone: ${contactForm.phone}\nMessage: ${contactForm.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactForm.status = 'success'
  }, 500)
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <a href="#main" class="sr-only">Skip to content</a>

    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <span class="font-bold text-lg text-balance line-clamp-1 max-w-[200px]">{{ b?.title }}</span>
        
        <nav class="hidden md:flex gap-6">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium hover:text-(--brand)">{{ s.label }}</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-2 rounded-md text-sm font-medium hover:bg-(--brand-dark)">Contact</a>
        </nav>

        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>

      <div v-if="isMobileMenuOpen" class="md:hidden border-t bg-white p-4 flex flex-col gap-4">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" @click="isMobileMenuOpen = false" class="py-2">{{ s.label }}</a>
      </div>
    </header>

    <main id="main">
      <section class="py-20 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold mb-6 text-pretty">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Providing expert orthodontic and dental care in {{ b?.complete_address?.city || 'Karachi' }}.</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-8 py-3 rounded-lg font-bold hover:bg-(--brand-dark)">Call Now</a>
          <a :href="b?.link" target="_blank" class="border border-gray-300 px-8 py-3 rounded-lg font-bold hover:bg-gray-50">Get Directions</a>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">About Us</h2>
          <p class="text-lg leading-relaxed">
            Led by Dr. Zaid Ali Shah, our clinic is dedicated to providing high-quality dental and orthodontic treatments. 
            We pride ourselves on creating a comfortable, hygienic, and friendly environment where every patient receives personalized care for a healthy, beautiful smile.
          </p>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4">
        <div class="max-w-6xl mx-auto">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in (b?.user_reviews || []).slice(0, 6)" :key="rev.review_id" class="p-6 border rounded-xl bg-white shadow-sm">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <p class="font-bold text-sm">{{ rev.Name }}</p>
                  <p class="text-xs text-gray-500">{{ rev.When }}</p>
                </div>
              </div>
              <p class="text-gray-700 text-sm italic line-clamp-4">{{ rev.text_original || rev.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="hours" class="py-20 px-4 bg-(--brand-soft)">
        <div class="max-w-2xl mx-auto">
          <h2 class="text-3xl font-bold mb-10">Opening Hours</h2>
          <div class="space-y-4">
            <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between border-b pb-2">
              <span class="font-semibold">{{ day }}</span>
              <span class="text-gray-600">{{ hours.join(', ') }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="location" class="py-20 px-4">
        <div class="max-w-4xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Location</h2>
            <p class="mb-4 text-lg">{{ b?.address }}</p>
            <a :href="b?.link" target="_blank" class="text-(--brand) font-bold hover:underline">Open in Maps</a>
          </div>
          <div class="h-64 bg-gray-100 rounded-xl overflow-hidden">
             <iframe 
               width="100%" height="100%" frameborder="0" style="border:0"
               :src="`https://www.google.com/maps/embed/v1/place?q=${encodeURIComponent(b?.address || '')}&key=`" 
               allowfullscreen loading="lazy">
             </iframe>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-gray-50 px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-12">Contact Us</h2>
          <div class="grid md:grid-cols-2 gap-12">
            <div class="space-y-6">
              <p>For appointments or enquiries, please contact us:</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.city }}</p>
            </div>
            
            <form @submit.prevent="submitForm" class="bg-white p-6 rounded-xl border space-y-4">
              <input v-model="contactForm.website" type="text" tabindex="-1" class="hidden" aria-hidden="true" />
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="contactForm.name" required type="text" class="w-full border rounded-md p-2" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="contactForm.email" required type="email" class="w-full border rounded-md p-2" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="contactForm.message" required class="w-full border rounded-md p-2" rows="4"></textarea>
              </div>
              <button type="submit" class="w-full bg-(--brand) text-white py-2 rounded-md hover:bg-(--brand-dark)" :disabled="contactForm.status === 'sending'">
                {{ contactForm.status === 'sending' ? 'Sending...' : 'Send Enquiry' }}
              </button>
              <p class="text-xs text-gray-500 mt-2">This form opens your email app with your message ready to send.</p>
              <div v-if="contactForm.status === 'success'" class="text-sm text-green-600 mt-2">Your email app should have opened. If it did not, contact us directly.</div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <footer class="py-10 text-center border-t text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t flex pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-4 font-bold text-(--brand)">Call</a>
      <a :href="b?.link" class="flex-1 text-center py-4 font-bold border-l">Directions</a>
    </div>
  </div>
</template>

<style>
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand\) { color: var(--brand); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
</style>
