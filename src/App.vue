<script setup lang="ts">
const projects = [
  {
    number: '01',
    name: 'NotifyX',
    category: 'JAVA FULL STACK · DISTRIBUTED SYSTEMS',
    description:
      'A multi-tenant notification platform built as a Java 25 and Spring Boot modular monolith, with a React and TypeScript dashboard.',
    outcomes: [
      'JWT, RBAC, hashed API keys, and project-level tenant isolation.',
      'Reliable async delivery with RabbitMQ and a PostgreSQL transactional outbox.',
    ],
    tags: ['Java 25', 'Spring Boot', 'React', 'RabbitMQ', 'PostgreSQL', 'Redis'],
    flow: ['Client', 'NotifyX API', 'Queue', 'Provider'],
    diagramTitle: 'MULTI-TENANT NOTIFICATIONS',
    diagramFooter: 'OUTBOX · RETRIES · DELIVERY',
    links: [{
      label: 'API Docs',
      href: 'https://beanstackz.github.io/notifyX/API-reference.html',
      type: 'docs',
      icon: 'DOC',
    }],
    source: 'https://github.com/BeanStackz/notifyX',
    sourceLabel: 'Source Code',
    visualLabel: 'Notification delivery architecture',
  },
  {
    number: '02',
    name: 'ProActinet',
    category: 'NETWORK MONITORING · FULL STACK',
    description:
      'A network-monitoring system spanning a Django backend, Go telemetry daemon, installer, and Next.js visualization panel.',
    outcomes: [
      'Streams Suricata network events from the daemon to the backend over WebSockets.',
      'The live panel requires the backend deployment at proactinet.200630.xyz.',
    ],
    tags: ['Python', 'Django', 'Go', 'Next.js', 'TypeScript', 'WebSockets'],
    flow: ['Suricata', 'Go daemon', 'Django API', 'Web panel'],
    diagramTitle: 'NETWORK EVENT PIPELINE',
    diagramFooter: 'TELEMETRY · ALERTS · VISUALIZATION',
    links: [
      { label: 'Live Frontend', href: 'https://proactinet.200630.xyz/', type: 'live', icon: 'LIVE' },
      { label: 'Video Demo', href: 'https://www.youtube.com/watch?v=GC65GEMmGZc', type: 'video', icon: '▶' },
    ],
    source: 'https://github.com/ProActinet',
    sourceLabel: 'Source Code',
    visualLabel: 'ProActinet network telemetry architecture',
  },
  {
    number: '03',
    name: 'Deploy-IT',
    category: 'CLOUD INFRASTRUCTURE · AUTOMATION',
    description:
      'A Terraform-based Azure resource provisioner that brings together Linux VM infrastructure, Cloudflare networking, and remote state.',
    outcomes: [
      'Provisions a resource group, virtual network, subnet, public IP, and Linux VM.',
      'Configures SSH-key access, Cloudflare-proxied DNS, and Cloudflare R2 state.',
    ],
    tags: ['Terraform', 'Azure', 'Cloudflare', 'Linux', 'HCL'],
    flow: ['Terraform', 'Azure VM', 'Network', 'Cloudflare'],
    diagramTitle: 'INFRASTRUCTURE PROVISIONING',
    diagramFooter: 'PLAN · PROVISION · ROUTE',
    links: [{
      label: 'Terraform Config',
      href: 'https://github.com/D-VSec/Deploy-IT/blob/main/main.tf',
      type: 'docs',
      icon: 'TF',
    }],
    source: 'https://github.com/D-VSec/Deploy-IT',
    sourceLabel: 'Source Code',
    visualLabel: 'Azure and Cloudflare infrastructure architecture',
  },
  {
    number: '04',
    name: 'Rate Limiter',
    category: 'JAVA · CONCURRENCY · DEVELOPER TOOLS',
    description:
      'A thread-safe Java fixed-window rate-limiter library with per-channel quotas, a Spring Boot demo, and a k6 results dashboard.',
    outcomes: [
      'Independent request limits per sales channel; over-limit calls return HTTP 429.',
      'JUnit 5 tests cover concurrency, window resets, validation, and registry behavior.',
    ],
    tags: ['Java 25', 'Spring Boot', 'Maven', 'JUnit 5', 'k6'],
    flow: ['Request', 'Controller', 'Limiter', 'Decision'],
    diagramTitle: 'PER-CHANNEL RATE LIMITING',
    diagramFooter: 'CHECK · ALLOW · THROTTLE',
    links: [{ label: 'k6 Dashboard', href: 'https://dedsec2050.github.io/rate-limiter/', type: 'live', icon: 'LIVE' }],
    source: 'https://github.com/DedSec2050/rate-limiter',
    sourceLabel: 'Source Code',
    visualLabel: 'Per-channel rate limiting flow',
  },
]

const achievements = [
  {
    category: 'LEETCODE',
    mark: 'LC',
    metric: '500+',
    title: 'Problems solved',
    detail: 'Peak contest rating · 1,723',
    href: 'https://leetcode.com/u/DedSec_py/',
  },
  {
    category: 'CODEFORCES',
    mark: 'CF',
    metric: 'SPECIALIST',
    title: 'Competitive rank',
    detail: 'Problem solving & algorithms',
    href: 'https://codeforces.com/profile/dedsec.py',
  },
  {
    category: 'HACKATHON',
    mark: 'Q2',
    metric: 'RUNNER-UP',
    title: 'Quantamaze 2.0',
    detail: 'Team hackathon placement',
    href: 'https://lnkd.in/p/d8jzxgTG',
  },
]

const experience = [
  {
    role: 'Intern',
    company: 'MathCo',
    period: 'JAN 2026 — MAY 2026',
    location: 'Bengaluru, India · On-site',
    details: [
      'Analyzed marketing effectiveness across healthcare provider-period records, measuring incremental TRx, NBRx, growth, lift, and ROI to evaluate campaign performance and commercial impact.',
      'Designed and implemented statistical modeling frameworks to estimate the incremental impact of provider registrations and omnichannel engagement programs, isolating campaign-driven outcomes from baseline trends.',
      'Calculated and monitored key commercial KPIs including incremental lift, ROI, conversion rate, cost efficiency, engagement rate, and prescription growth to guide marketing investment and campaign optimization.',
    ],
  },
  {
    role: 'SDE Intern',
    company: 'AnantKaal',
    period: 'JUN 2024 — JAN 2025',
    location: 'Remote',
    details: [
      'Built e-learning APIs for 500+ users across authentication, progress tracking, assessments, gamification, and analytics; learner engagement increased 35%.',
      'Integrated Razorpay payments with Firebase Cloud Functions, verification, webhooks, retries, and status sync; payment failures fell 20% and manual billing fell 40%.',
      'Profiled request workflows with Postman and Newman, reducing average API response latency by 25%.',
    ],
  },
]

const stack = [
  { category: 'LANGUAGES', items: ['Java', 'Python', 'Go', 'JavaScript'] },
  { category: 'JAVA & FULL STACK', items: ['Spring Boot', 'Spring Security', 'Hibernate', 'React', 'Node.js', 'REST APIs'] },
  { category: 'CLOUD & DEVOPS', items: ['Azure', 'AWS', 'Cloudflare', 'Terraform', 'Docker', 'Podman', 'Ansible', 'Linux', 'Caddy'] },
  { category: 'DATA & MESSAGING', items: ['PostgreSQL', 'MySQL', 'MongoDB', 'Firebase', 'Redis', 'RabbitMQ'] },
  { category: 'MONITORING & TESTING', items: ['Postman', 'Newman', 'Firebase Performance', 'Google Analytics', 'Cloud Logging'] },
  { category: 'CORE FUNDAMENTALS', items: ['DSA', 'OOP', 'OS', 'Networks', 'DBMS'] },
]

const education = {
  school: 'Sir M. Visvesvaraya Institute of Technology, Bengaluru',
  degree: 'B.Tech. in Electronics and Communication Engineering',
  period: 'NOV 2022 — JUL 2026',
  result: '8.29',
}
</script>

<template>
  <div class="site-shell">
    <header class="site-header">
      <a class="wordmark" href="#home" aria-label="Marsal Soren home">
        <span class="wordmark-icon">MS</span>
        <span>Marsal Soren<span class="wordmark-period">.</span></span>
      </a>
      <nav class="main-nav" aria-label="Main navigation">
        <a href="#work">Work</a>
        <a href="#achievements">Highlights</a>
        <a href="#experience">Experience</a>
        <a class="nav-contact" href="mailto:marsal@200630.xyz">
          Get in touch <span aria-hidden="true">↗</span>
        </a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero section-wrap">
        <div class="hero-copy">
          <div class="availability"><span></span> OPEN TO JAVA FULL STACK & CLOUD ROLES</div>
          <p class="eyebrow hero-location">BENGALURU, INDIA <span>·</span> OPEN TO RELOCATE</p>
          <h1>Java full stack<br /><span>built for cloud</span><i>.</i></h1>
          <p class="hero-description">
            I’m Marsal — I build dependable Java services and full-stack products,
            then automate the cloud infrastructure that gets them into production.
          </p>
          <div class="hero-actions">
            <a class="button button-primary" href="/resume.txt" download>
              Download Resume <span aria-hidden="true">↓</span>
            </a>
            <a class="text-link" href="#work">Explore my work <span aria-hidden="true">↘</span></a>
          </div>
          <div class="social-links" aria-label="Social links">
            <a href="https://github.com/DedSec2050" target="_blank" rel="noreferrer">
              <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 .9a11.1 11.1 0 0 0-3.51 21.63c.56.1.76-.24.76-.54v-2.1c-3.1.67-3.76-1.32-3.76-1.32-.5-1.29-1.24-1.63-1.24-1.63-1.01-.7.08-.69.08-.69 1.12.08 1.71 1.15 1.71 1.15 1 .1.56 2.45 3.37 1.74.1-.73.39-1.23.7-1.51-2.48-.28-5.09-1.24-5.09-5.53 0-1.22.44-2.21 1.15-2.99-.12-.28-.5-1.42.11-2.95 0 0 .94-.3 3.05 1.14a10.6 10.6 0 0 1 5.55 0c2.11-1.43 3.04-1.14 3.04-1.14.61 1.53.23 2.67.11 2.95.72.78 1.15 1.77 1.15 2.99 0 4.3-2.61 5.25-5.1 5.52.4.35.75 1.03.75 2.08v3.08c0 .3.2.65.77.54A11.1 11.1 0 0 0 12 .9Z"/></svg>
              GitHub <span aria-hidden="true">↗</span>
            </a>
            <a href="https://www.linkedin.com/in/marsal-soren-535453277/" target="_blank" rel="noreferrer">
              <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20.45 2H3.55C2.69 2 2 2.68 2 3.52v16.96c0 .84.69 1.52 1.55 1.52h16.9c.86 0 1.55-.68 1.55-1.52V3.52c0-.84-.69-1.52-1.55-1.52ZM7.93 18.9H4.96V9.33h2.97v9.57ZM6.45 8.02a1.72 1.72 0 1 1 .02-3.44 1.72 1.72 0 0 1-.02 3.44ZM19.04 18.9h-2.96v-4.65c0-1.11-.02-2.55-1.56-2.55-1.56 0-1.8 1.22-1.8 2.47v4.73H9.76V9.33h2.84v1.31h.04c.4-.75 1.36-1.55 2.8-1.55 3 0 3.6 1.98 3.6 4.55v5.26Z"/></svg>
              LinkedIn <span aria-hidden="true">↗</span>
            </a>
            <a href="mailto:marsal@200630.xyz">
              <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20 4H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2Zm-.4 3.2-6.74 5.06a1.42 1.42 0 0 1-1.72 0L4.4 7.2a1 1 0 0 1 1.2-1.6l6.4 4.8 6.4-4.8a1 1 0 0 1 1.2 1.6Z"/></svg>
              Email <span aria-hidden="true">↗</span>
            </a>
          </div>
        </div>

        <div class="hero-art" aria-label="Illustration of connected systems">
          <div class="art-grid"></div>
          <div class="orbit orbit-one"></div>
          <div class="orbit orbit-two"></div>
          <div class="art-sun"><span></span></div>
          <div class="node node-api"><span class="node-icon">{ }</span><span>API</span></div>
          <div class="node node-data"><span class="node-icon">▤</span><span>DATA</span></div>
          <div class="node node-cloud"><span class="node-icon">⌁</span><span>CLOUD</span></div>
          <div class="art-caption"><span class="caption-line"></span> SYSTEMS IN MOTION <span>01 — 03</span></div>
          <span class="art-coordinate coordinate-one">BENGALURU</span>
          <span class="art-coordinate coordinate-two">INDIA</span>
        </div>
      </section>

      <div class="ticker" aria-label="Areas of focus">
        <div class="ticker-track">
          <span>JAVA & SPRING BOOT</span><i>✳</i><span>FULL STACK ENGINEERING</span><i>✳</i>
          <span>CLOUD INFRASTRUCTURE</span><i>✳</i><span>DEVOPS AUTOMATION</span><i>✳</i>
          <span>JAVA & SPRING BOOT</span><i>✳</i><span>FULL STACK ENGINEERING</span>
        </div>
      </div>

      <section id="work" class="work-section section-wrap">
        <div class="section-heading">
          <div>
            <p class="eyebrow">SELECTED WORK <span>— 2023 / 26</span></p>
            <h2>Things I’ve <span>made</span><i>.</i></h2>
          </div>
          <p class="section-note">Java products and cloud systems, ranked for the roles I’m pursuing.</p>
        </div>

        <div class="project-list">
          <article v-for="project in projects" :key="project.number" class="project-card">
            <div class="project-visual" role="img" :aria-label="project.visualLabel">
              <div class="diagram architecture-diagram" aria-hidden="true">
                <div class="diagram-label">{{ project.diagramTitle }} <span>ARCHITECTURE</span></div>
                <div class="architecture-flow">
                  <template v-for="(step, stepIndex) in project.flow" :key="step">
                    <div class="architecture-node" :class="{ 'architecture-node-primary': stepIndex === 1 }">
                      <span>0{{ stepIndex + 1 }}</span>{{ step }}
                    </div>
                    <span v-if="stepIndex < project.flow.length - 1" class="flow-arrow">→</span>
                  </template>
                </div>
                <div class="flow-foot"><span>{{ project.diagramFooter }}</span><span>{{ project.number }} / 04</span></div>
              </div>
              <span class="project-number">{{ project.number }}</span>
            </div>
            <div class="project-details">
              <div class="project-title-line">
                <div>
                  <p class="eyebrow project-category">{{ project.category }}</p>
                  <h3>{{ project.name }}</h3>
                </div>
              </div>
              <p class="project-description">{{ project.description }}</p>
              <ul class="outcome-list">
                <li v-for="outcome in project.outcomes" :key="outcome"><span>↗</span>{{ outcome }}</li>
              </ul>
              <div class="project-footer">
                <div class="project-links">
                  <a
                    v-for="link in project.links"
                    :key="link.href"
                    class="project-action"
                    :class="`project-action-${link.type}`"
                    :href="link.href"
                    target="_blank"
                    rel="noreferrer"
                  >
                    <span class="project-action-icon" aria-hidden="true">{{ link.icon }}</span>
                    <span>{{ link.label }}</span>
                    <span class="project-action-arrow" aria-hidden="true">↗</span>
                  </a>
                  <a class="project-action project-action-source" :href="project.source" target="_blank" rel="noreferrer">
                    <span class="project-action-icon" aria-hidden="true">SRC</span>
                    <span>{{ project.sourceLabel }}</span>
                    <span class="project-action-arrow" aria-hidden="true">↗</span>
                  </a>
                </div>
                <div class="tag-list"><span v-for="tag in project.tags" :key="tag">{{ tag }}</span></div>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section id="achievements" class="achievement-section">
        <div class="section-wrap achievement-inner">
          <div class="section-heading">
            <div>
              <p class="eyebrow">COMPETITIVE PROGRAMMING <span>— ACHIEVEMENTS</span></p>
              <h2>Milestones<span><i>.</i></span></h2>
            </div>
            <p class="section-note">Consistency in problem solving, distinction on the contest floor.</p>
          </div>
          <div class="achievement-grid">
            <a v-for="achievement in achievements" :key="achievement.category" class="achievement-card" :href="achievement.href" target="_blank" rel="noreferrer">
              <div class="achievement-card-top">
                <span class="achievement-mark">{{ achievement.mark }}</span>
                <span class="achievement-category">{{ achievement.category }}</span>
                <span class="achievement-arrow" aria-hidden="true">↗</span>
              </div>
              <p class="achievement-metric" :class="{ 'achievement-metric-long': achievement.metric.length > 7 }">
                {{ achievement.metric }}
              </p>
              <h3 class="achievement-title">{{ achievement.title }}</h3>
              <p class="achievement-detail">{{ achievement.detail }}</p>
              <div class="achievement-card-bottom"><span>VIEW PROFILE</span><span aria-hidden="true">↗</span></div>
            </a>
          </div>
        </div>
      </section>

      <section id="experience" class="experience-section section-wrap">
        <div class="section-heading experience-heading">
          <div>
            <p class="eyebrow">INDUSTRY EXPERIENCE <span>— 2024 / 26</span></p>
            <h2>How I’ve <span>contributed</span><i>.</i></h2>
          </div>
          <p class="section-note">Healthcare analytics and backend engineering.</p>
        </div>

        <div class="experience-layout">
          <div class="timeline">
            <article v-for="job in experience" :key="job.company" class="timeline-item">
              <div class="timeline-marker"><span></span></div>
              <div class="job-topline"><span>{{ job.period }}</span><span>{{ job.location }}</span></div>
              <h3>{{ job.role }} <span>@ {{ job.company }}</span></h3>
              <ul><li v-for="detail in job.details" :key="detail">{{ detail }}</li></ul>
            </article>
          </div>
          <aside class="stack-card">
            <div class="stack-card-heading">
              <span class="stack-mark">⌘</span>
              <div><p class="eyebrow">MY TOOLKIT</p><h3>Tools I reach for.</h3></div>
            </div>
            <div v-for="group in stack" :key="group.category" class="stack-group">
              <p class="stack-category">{{ group.category }}</p>
              <div class="tag-list"><span v-for="item in group.items" :key="item">{{ item }}</span></div>
            </div>
            <div class="stack-note"><span>✳</span> Always learning. Always building.</div>
          </aside>
        </div>
      </section>

      <section class="education-section section-wrap">
        <div class="education-card">
          <div class="education-mark" aria-hidden="true">SMVIT</div>
          <div class="education-details">
            <p class="eyebrow">EDUCATION <span>— {{ education.period }}</span></p>
            <h2>{{ education.degree }}</h2>
            <p>{{ education.school }}</p>
          </div>
          <div class="education-result"><span>CGPA</span><strong>{{ education.result }}</strong></div>
        </div>
      </section>

      <section class="contact-section section-wrap">
        <div class="contact-orb" aria-hidden="true"><span>✳</span></div>
        <p class="eyebrow">HAVE A GOOD ONE IN MIND?</p>
        <h2>Let’s build something<br /><span>that matters</span><i>.</i></h2>
        <p class="contact-copy">I’m open to Java full-stack and cloud roles. Let’s talk about what your team is building.</p>
        <div class="contact-actions">
          <a class="button button-dark" href="mailto:marsal@200630.xyz">Email me <span aria-hidden="true">↗</span></a>
          <a class="contact-phone" href="tel:+919801302230">+91 98013 02230</a>
        </div>
      </section>
    </main>

    <footer class="site-footer section-wrap">
      <a class="wordmark" href="#home"><span class="wordmark-icon">MS</span><span>Marsal Soren<span class="wordmark-period">.</span></span></a>
      <p>Java full stack · Cloud engineering <span>© 2026 Marsal Soren</span></p>
      <a class="back-top" href="#home">BACK TO TOP <span aria-hidden="true">↑</span></a>
    </footer>
  </div>
</template>
