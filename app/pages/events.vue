<script setup lang="ts">
useHead({ title: "Events | Chicagoland Homebrew" })

const calendarId = useRuntimeConfig().public.eventsCalendarId.trim()
const params = new URLSearchParams({
  src: calendarId,
  ctz: "America/Chicago",
  mode: "AGENDA",
  showTitle: "0",
})
const calendarUrl = `https://calendar.google.com/calendar/embed?${params}`
</script>

<template>
  <main class="space-y-6">
    <nav aria-label="Breadcrumb" class="text-sm text-slate-600">
      <NuxtLink class="hover:underline" to="/">Home</NuxtLink> / Events
    </nav>
    <h1 class="text-4xl font-bold tracking-tight text-slate-900">Events</h1>
    <template v-if="calendarId">
      <p class="text-slate-700">
        Upcoming Chicagoland homebrew events are shown in Chicago time.
        <a class="text-emerald-800 underline" :href="calendarUrl">Open in Google Calendar</a>
      </p>
      <iframe
        :src="calendarUrl"
        title="Chicagoland homebrew events calendar"
        class="h-[70vh] min-h-96 w-full rounded-xl border border-slate-200 bg-white"
      ></iframe>
    </template>
    <p v-else class="text-slate-700">
      The community calendar is coming soon.
      <NuxtLink class="text-emerald-800 underline" to="/clubs">Find a local club</NuxtLink>
      for meeting details.
    </p>
  </main>
</template>
