<script setup>
const navItems = [
  { label: 'Profile', href: '#profile' },
  { label: 'Experience', href: '#experience' },
  { label: 'Skills', href: '#skills' },
  { label: 'Education', href: '#education' },
  { label: 'Contact', href: '#contact' },
]

const metrics = [
  { value: '2023-present', label: 'Client Service Associate at BDO Unibank' },
  { value: 'BA Communication', label: 'New Era University graduate' },
  { value: '2 industries', label: 'Banking and consultative sales experience' },
  { value: '5 core skills', label: 'Built around service, accounts, and communication' },
]

const experiences = [
  {
    company: 'BDO Unibank Inc',
    years: '2023 - Present',
    role: 'Client Service Associate',
    body:
      'Provides client-focused support for banking transactions, account inquiries, and financial products while maintaining accurate records, resolving concerns, and following bank policies and procedures.',
    points: ['Banking transaction support', 'Account inquiry resolution', 'Policy-aware client service'],
  },
  {
    company: 'JBW Floor Center Inc',
    years: '2022 - 2023',
    role: 'Sales Representative',
    body:
      'Promoted tile products to residential and commercial clients, prepared quotations, provided product consultations, and maintained customer relationships to support sales growth.',
    points: ['Product consultation', 'Quotation preparation', 'Customer relationship care'],
  },
]

const skills = [
  {
    title: 'Client Care',
    items: ['Customer Service Excellence', 'Customer Inquiry Resolution', 'Client Relationship Management'],
  },
  {
    title: 'Banking Support',
    items: ['Account Management Support', 'Accurate Records', 'Policy and Procedure Awareness'],
  },
  {
    title: 'Communication',
    items: ['Clear Verbal Communication', 'Organized Follow-through', 'Problem Solving'],
  },
]

const education = [
  {
    level: 'Bachelor Degree',
    title: 'Bachelor of Arts Major in Communication',
    school: 'New Era University',
    year: 'Graduate | 2022',
  },
  {
    level: 'Senior High School',
    title: 'Humanities and Social Sciences',
    school: 'New Era University Integrated School',
    year: 'Graduate | 2018',
  },
]
</script>

<template>
  <main class="min-h-screen overflow-hidden text-slate-950">
    <header
      class="sticky top-0 z-50 border-b border-blue-950/10 bg-white/82 backdrop-blur-xl"
      aria-label="Primary navigation"
    >
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-5 py-4 sm:px-8">
        <a href="#top" class="group flex items-center gap-3 rounded-full focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-600">
          <span class="flex h-10 w-10 items-center justify-center rounded-full bg-blue-950 text-sm font-semibold text-white shadow-lg shadow-blue-950/20">
            CS
          </span>
          <span class="hidden text-sm font-semibold tracking-[0.18em] text-blue-950 uppercase sm:inline">
            Catlyn Segui
          </span>
        </a>

        <div class="hidden items-center gap-1 rounded-full border border-blue-950/10 bg-white/70 p-1 shadow-sm md:flex">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="rounded-full px-4 py-2 text-sm font-medium text-slate-600 transition hover:bg-blue-50 hover:text-blue-950 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-600"
          >
            {{ item.label }}
          </a>
        </div>

        <a
          href="mailto:segui.catlyn@gmail.com"
          class="rounded-full bg-[#0a4ea3] px-4 py-2.5 text-sm font-semibold text-white shadow-lg shadow-blue-900/20 transition hover:-translate-y-0.5 hover:bg-blue-800 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-600 focus-visible:ring-offset-2"
        >
          Email Catlyn
        </a>
      </nav>
    </header>

    <section id="top" class="relative isolate">
      <div class="ledger-grid absolute inset-0 -z-10"></div>
      <div class="mx-auto grid max-w-7xl gap-10 px-5 py-16 sm:px-8 sm:py-20 lg:grid-cols-[1.08fr_0.92fr] lg:items-center lg:py-24">
        <div class="reveal">
          <p class="mb-5 inline-flex rounded-full border border-blue-900/15 bg-white/75 px-4 py-2 text-xs font-bold tracking-[0.22em] text-[#0a4ea3] uppercase shadow-sm">
            Client Service Associate / Marketing Assistant
          </p>
          <h1 class="max-w-4xl text-5xl font-semibold leading-[0.95] tracking-normal text-blue-950 sm:text-6xl lg:text-7xl">
            Catlyn Joy Segui
          </h1>
          <p class="mt-6 max-w-2xl text-lg leading-8 text-slate-700 sm:text-xl">
            Customer-focused banking professional with experience in client service,
            relationship management, inquiry resolution, and communication-led support.
          </p>

          <div class="mt-9 flex flex-col gap-3 sm:flex-row">
            <a
              href="#experience"
              class="inline-flex items-center justify-center rounded-full bg-blue-950 px-6 py-3 text-sm font-bold text-white shadow-xl shadow-blue-950/20 transition hover:-translate-y-0.5 hover:bg-[#0a4ea3] focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-600 focus-visible:ring-offset-2"
            >
              View Experience
            </a>
            <a
              href="tel:+639912869003"
              class="inline-flex items-center justify-center rounded-full border border-blue-950/15 bg-white/75 px-6 py-3 text-sm font-bold text-blue-950 transition hover:-translate-y-0.5 hover:border-[#0a4ea3] hover:bg-white focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-600 focus-visible:ring-offset-2"
            >
              Call +63 991 286 9003
            </a>
          </div>
        </div>

        <aside class="reveal hero-card relative rounded-[2rem] border border-white/70 bg-white/78 p-6 shadow-2xl shadow-blue-950/12 backdrop-blur">
          <div class="absolute right-6 top-6 h-3 w-24 rounded-full bg-[#f4bd18]"></div>
          <div class="rounded-[1.5rem] bg-blue-950 p-6 text-white">
            <p class="text-xs font-bold tracking-[0.24em] text-blue-200 uppercase">Current Role</p>
            <h2 class="mt-5 text-3xl font-semibold tracking-normal">BDO Unibank Inc</h2>
            <p class="mt-2 text-blue-100">Client Service Associate · 2023 - Present</p>
            <div class="mt-8 grid gap-3">
              <div class="rounded-2xl border border-white/12 bg-white/8 p-4">
                <p class="text-sm text-blue-100">Service focus</p>
                <p class="mt-1 font-semibold">Banking transactions, account inquiries, and client concerns</p>
              </div>
              <div class="rounded-2xl border border-white/12 bg-white/8 p-4">
                <p class="text-sm text-blue-100">Strength</p>
                <p class="mt-1 font-semibold">Clear communication with careful record handling</p>
              </div>
            </div>
          </div>
          <div class="mt-5 grid grid-cols-2 gap-3">
            <div class="rounded-2xl border border-blue-950/10 bg-blue-50 p-4">
              <p class="text-2xl font-semibold text-blue-950">2022</p>
              <p class="mt-1 text-sm text-slate-600">BA Communication graduate</p>
            </div>
            <div class="rounded-2xl border border-blue-950/10 bg-[#fff8df] p-4">
              <p class="text-2xl font-semibold text-blue-950">CSA</p>
              <p class="mt-1 text-sm text-slate-600">Client-facing banking support</p>
            </div>
          </div>
        </aside>
      </div>
    </section>

    <section class="mx-auto max-w-7xl px-5 pb-12 sm:px-8">
      <div class="grid gap-3 sm:grid-cols-2 lg:grid-cols-4">
        <article
          v-for="metric in metrics"
          :key="metric.value"
          class="rounded-3xl border border-blue-950/10 bg-white/78 p-5 shadow-sm transition hover:-translate-y-1 hover:shadow-xl hover:shadow-blue-950/8"
        >
          <p class="text-xl font-semibold text-blue-950">{{ metric.value }}</p>
          <p class="mt-2 text-sm leading-6 text-slate-600">{{ metric.label }}</p>
        </article>
      </div>
    </section>

    <section id="profile" class="mx-auto max-w-7xl px-5 py-12 sm:px-8 sm:py-16">
      <div class="grid gap-8 lg:grid-cols-[0.82fr_1.18fr] lg:items-start">
        <div>
          <p class="section-kicker">Profile</p>
          <h2 class="section-title">Reliable service, clear communication, careful follow-through.</h2>
        </div>
        <div class="rounded-[2rem] border border-blue-950/10 bg-white p-7 shadow-xl shadow-blue-950/7 sm:p-9">
          <p class="text-lg leading-8 text-slate-700">
            Catlyn is a customer-focused banking professional with experience in client service
            and marketing support. She builds client relationships, handles inquiries, supports
            account-related needs, and brings strong organization and problem-solving to every
            client interaction.
          </p>
          <div class="mt-7 border-l-4 border-[#f4bd18] pl-5">
            <p class="font-semibold text-blue-950">Professional promise</p>
            <p class="mt-2 leading-7 text-slate-600">
              Deliver excellent service with patience, accuracy, and a steady client-first mindset.
            </p>
          </div>
        </div>
      </div>
    </section>

    <section id="experience" class="bg-blue-950 py-16 text-white sm:py-20">
      <div class="mx-auto max-w-7xl px-5 sm:px-8">
        <div class="mb-10 flex flex-col justify-between gap-4 md:flex-row md:items-end">
          <div>
            <p class="section-kicker on-dark">Experience</p>
            <h2 class="max-w-3xl text-4xl font-semibold tracking-normal sm:text-5xl">
              Client-facing work across banking and consultative sales.
            </h2>
          </div>
          <p class="max-w-md leading-7 text-blue-100">
            A practical timeline showing service growth, account support, and relationship-building experience.
          </p>
        </div>

        <div class="grid gap-5 lg:grid-cols-2">
          <article
            v-for="(job, index) in experiences"
            :key="job.company"
            class="relative rounded-[2rem] border border-white/12 bg-white/8 p-6 shadow-2xl shadow-black/10 backdrop-blur transition hover:-translate-y-1 hover:bg-white/12 sm:p-8"
          >
            <span class="absolute right-6 top-6 flex h-11 w-11 items-center justify-center rounded-full bg-white text-sm font-bold text-blue-950">
              0{{ index + 1 }}
            </span>
            <p class="text-sm font-bold tracking-[0.22em] text-[#f4bd18] uppercase">{{ job.years }}</p>
            <h3 class="mt-5 max-w-[80%] text-3xl font-semibold tracking-normal">{{ job.role }}</h3>
            <p class="mt-2 font-semibold text-blue-100">{{ job.company }}</p>
            <p class="mt-5 leading-7 text-blue-50">{{ job.body }}</p>
            <div class="mt-6 flex flex-wrap gap-2">
              <span
                v-for="point in job.points"
                :key="point"
                class="rounded-full border border-white/15 bg-white/10 px-3 py-1.5 text-sm text-blue-50"
              >
                {{ point }}
              </span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="skills" class="mx-auto max-w-7xl px-5 py-16 sm:px-8 sm:py-20">
      <div class="mb-10 max-w-3xl">
        <p class="section-kicker">Skills</p>
        <h2 class="section-title">Strengths shaped around trust, service, and account support.</h2>
      </div>
      <div class="grid gap-5 md:grid-cols-3">
        <article
          v-for="group in skills"
          :key="group.title"
          class="rounded-[2rem] border border-blue-950/10 bg-white p-6 shadow-xl shadow-blue-950/6"
        >
          <h3 class="text-2xl font-semibold text-blue-950">{{ group.title }}</h3>
          <ul class="mt-5 space-y-3">
            <li v-for="item in group.items" :key="item" class="flex gap-3 text-slate-700">
              <span class="mt-2 h-2 w-2 shrink-0 rounded-full bg-[#f4bd18]"></span>
              <span>{{ item }}</span>
            </li>
          </ul>
        </article>
      </div>
    </section>

    <section id="education" class="mx-auto max-w-7xl px-5 pb-16 sm:px-8 sm:pb-20">
      <div class="rounded-[2rem] border border-blue-950/10 bg-white/80 p-6 shadow-xl shadow-blue-950/7 sm:p-8">
        <div class="grid gap-8 lg:grid-cols-[0.65fr_1.35fr]">
          <div>
            <p class="section-kicker">Education</p>
            <h2 class="section-title">Communication foundation with people-centered training.</h2>
          </div>
          <div class="grid gap-4">
            <article
              v-for="item in education"
              :key="item.title"
              class="rounded-3xl border border-blue-950/10 bg-white p-5 sm:flex sm:items-center sm:justify-between sm:gap-5"
            >
              <div>
                <p class="text-xs font-bold tracking-[0.22em] text-[#0a4ea3] uppercase">{{ item.level }}</p>
                <h3 class="mt-2 text-xl font-semibold text-blue-950">{{ item.title }}</h3>
                <p class="mt-1 text-slate-600">{{ item.school }}</p>
              </div>
              <p class="mt-4 rounded-full bg-blue-50 px-4 py-2 text-sm font-semibold text-blue-950 sm:mt-0">
                {{ item.year }}
              </p>
            </article>
          </div>
        </div>
      </div>
    </section>

    <section id="contact" class="px-5 pb-8 sm:px-8">
      <div class="mx-auto max-w-7xl rounded-[2rem] bg-[#0a4ea3] p-8 text-white shadow-2xl shadow-blue-950/20 sm:p-10 lg:flex lg:items-center lg:justify-between lg:gap-8">
        <div>
          <p class="text-sm font-bold tracking-[0.22em] text-blue-100 uppercase">Contact</p>
          <h2 class="mt-3 max-w-2xl text-4xl font-semibold tracking-normal sm:text-5xl">
            Ready for client service, banking support, and communication-driven work.
          </h2>
        </div>
        <div class="mt-8 flex flex-col gap-3 sm:flex-row lg:mt-0 lg:flex-col">
          <a
            href="mailto:segui.catlyn@gmail.com"
            class="rounded-full bg-white px-6 py-3 text-center text-sm font-bold text-blue-950 transition hover:-translate-y-0.5 hover:bg-blue-50 focus:outline-none focus-visible:ring-2 focus-visible:ring-white focus-visible:ring-offset-2 focus-visible:ring-offset-[#0a4ea3]"
          >
            segui.catlyn@gmail.com
          </a>
          <a
            href="tel:+639912869003"
            class="rounded-full border border-white/35 px-6 py-3 text-center text-sm font-bold text-white transition hover:-translate-y-0.5 hover:bg-white/10 focus:outline-none focus-visible:ring-2 focus-visible:ring-white focus-visible:ring-offset-2 focus-visible:ring-offset-[#0a4ea3]"
          >
            +63 991 286 9003
          </a>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.ledger-grid {
  background-image:
    linear-gradient(rgba(10, 78, 163, 0.08) 1px, transparent 1px),
    linear-gradient(90deg, rgba(10, 78, 163, 0.08) 1px, transparent 1px);
  background-size: 44px 44px;
  mask-image: linear-gradient(180deg, black, transparent 92%);
}

.hero-card::before {
  content: "";
  position: absolute;
  inset: -1px;
  z-index: -1;
  border-radius: 2rem;
  background: linear-gradient(135deg, rgba(10, 78, 163, 0.28), rgba(244, 189, 24, 0.28));
}

.section-kicker {
  margin-bottom: 0.75rem;
  font-size: 0.75rem;
  font-weight: 800;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: #0a4ea3;
}

.section-kicker.on-dark {
  color: #bfdbfe;
}

.section-title {
  font-size: clamp(2.25rem, 4vw, 3.5rem);
  font-weight: 650;
  line-height: 1.02;
  letter-spacing: 0;
  color: #08214a;
}

.reveal {
  animation: rise-in 720ms ease both;
}

.reveal + .reveal {
  animation-delay: 120ms;
}

@keyframes rise-in {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
