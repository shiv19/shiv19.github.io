---
layout: page
permalink: /about/
published: true
---
<style>
.about-timeline {
	margin: 2rem 0;
	padding-left: 0;
	list-style: none;
	position: relative;
	color: var(--color-text-primary);
}
.about-timeline::before {
	content: '';
	position: absolute;
	left: 12px;
	top: 0;
	bottom: 0;
	width: 2px;
	background: var(--color-border, #e0e0e0);
}
.about-timeline li {
	margin: 0 0 1.75rem 0;
	padding-left: 2.5rem;
	position: relative;
}

.about-timeline li::before {
	content: '';
	position: absolute;
	left: 5px;
	top: 6px;
	width: 16px;
	height: 16px;
	border-radius: 50%;
	border: 3px solid var(--color-accent, #1a73e8);
	background: var(--color-bg, #fff);
}

.testimonial-card {
	border-radius: 14px;
	border: 1px solid var(--color-border, #f0f0f0);
	padding: 1.5rem;
	margin: 1.5rem 0;
	background: var(--color-code-bg, #faf8ff);
	color: var(--color-text-primary);
	box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
}
.testimonial-card blockquote {
	margin: 0;
	font-style: italic;
	color: var(--color-text-primary);
}
.testimonial-card cite {
	display: block;
	margin-top: 1rem;
	font-weight: 600;
	color: var(--color-text-muted, #555);
}
</style>

{% assign birthdate = '1995-08-19' | date: '%s' %}
{% assign now_ts = 'now' | date: '%s' %}
{% assign age = now_ts | minus: birthdate | divided_by: 31556926 | floor %}
{% assign son_birthdate = '2024-12-30' | date: '%s' %}
{% assign son_age_seconds = now_ts | minus: son_birthdate %}
{% if son_age_seconds < 0 %}
	{% assign son_age_seconds = 0 %}
{% endif %}
{% assign son_age_months = son_age_seconds | divided_by: 2629746 | floor %}
{% assign son_age_years = son_age_months | divided_by: 12 | floor %}
{% assign son_age_remaining_months = son_age_months | modulo: 12 %}

<div class="hero">
  <h1 class="hero-title">About Me</h1>
  <p class="hero-text">
    Kia ora! I'm Shiva Prasad, a {{ age }}-year-old engineering manager and lifelong builder based in Auckland, New Zealand.
  </p>
  <p class="hero-text">
    I’ve always been a builder at heart. I started out hacking together prototypes and diving deep into NativeScript plugins, driven by the pure joy of making things work. Over the last decade, that journey has taken me from writing code to leading the teams that write it. Today, I focus on the bigger picture: architecting scalable platforms, mentoring engineers, and bridging the gap between ambitious product ideas and rock-solid technical execution.
  </p>
</div>

### Quick Facts

- **Current Role:** Engineering Manager at Simpro Group
- **Home Base:** Auckland, New Zealand (originally from Karnataka, India)
- **Tech Roots:** NativeScript, Angular, Node.js, and Mobile Architecture
- **Experience:** 10+ years of shipping apps and solving problems
- **Favorite Role:** Dad to a December 2024 baby who is currently {% if son_age_years > 0 %}{{ son_age_years }} year{% if son_age_years > 1 %}s{% endif %}{% if son_age_remaining_months > 0 %} and {{ son_age_remaining_months }} month{% if son_age_remaining_months > 1 %}s{% endif %}{% endif %}{% else %}{{ son_age_months }} month{% if son_age_months > 1 %}s{% endif %}{% endif %} old

## What I Do

- **Empowering Teams:** I don't just manage; I mentor. I help engineers grow from task-completers to product-owners, fostering a culture where technical excellence meets delivery speed.
- **Building Platforms:** My focus has shifted from individual apps to the shared services and systems that power them, ensuring our tech stack is as scalable as it is maintainable.
- **Solving the Hard Stuff:** Whether it's a complex UX challenge, a performance bottleneck, or a tricky architectural trade-off, I love diving into the problems that stump others.

## Career Journey

<ul class="about-timeline">
	<li>
		<strong>Engineering Manager · Simpro Group (Dec 2025—Present)</strong><br>
		Building shared services for the field service platform that powers Simpro's global suite of products. Leading a team of mobile and backend engineers to deliver scalable, high-performance solutions that enhance technician productivity and customer satisfaction.
	</li>
	<li>
		<strong>Technical Lead · Simpro Group (2024—Dec 2025)</strong><br>
		Guiding a talented crew of mobile engineers as we evolve the Simpro Mobile app. Recent highlights include a new Task Management system, richer asset workflows, Stripe-powered payments, and an attachments refresh that boosted technician productivity.
	</li>
	<li>
		<strong>Senior Software Engineer · Bevie / Grainfather (2019—2024)</strong><br>
		Rebuilt the Grainfather brewing companion from the ground up, rolling out guided brew sessions, recipe intelligence, and lab-grade calculators while introducing automated testing and AI-assisted tooling.
	</li>
	<li>
		<strong>Partner · <a href="https://nstudio.io">nStudio</a> (2018—Present)</strong><br>
		Still a partner, though my hands-on years are behind me. Back then I worked with founders to ship apps like Portable North Pole, TriviaSpar, Sweet.io, and Blackout Lighting Console—often parachuting in to unblock UX or performance puzzles.
	</li>
	<li>
		<strong>Earlier Chapters</strong><br>
		Led AnyGo at Bfit Technologies, crafted ride-matching intelligence at Jyopal Technologies, and prototyped immersive VR safety training during a Wipro internship. Graduated from Acharya Institute of Technology as the Computer Science department's best outgoing student.
	</li>
</ul>

## Community & Recognition

- Progress NativeScript Developer Expert (India's first, 2018)
- Regular conference speaker across NativeScript Dev Days, JS Mobile Conf, DevConf India, and more
- Open-source contributor behind @nativescript/ui-charts, nativescript-imagecropper, and other plugins
- Marathoner and volunteer fundraiser for New Zealand mental health and cancer charities

## Life Beyond Shipping Apps

Family life keeps me grounded: I'm married to an incredible Vietnamese partner, and together we're raising our son{% if son_age_years > 0 %} ({{ son_age_years }}y{% if son_age_remaining_months > 0 %} {{ son_age_remaining_months }}m{% endif %}){% else %} ({{ son_age_months }} months){% endif %}, born in December 2024. When I manage to steal solo time, you'll find me chasing miles on Auckland's coastal runways or geeking out over the latest VR headset. Evenings turn into AI coding sprees: pairing with coding agents on whatever idea grabbed me that week, most recently a self-hosted mini-app stack running on an old Mac in the corner. Weekends are for tinkering on that Mac, catching up on AI and tech news, e-bike rides, and hikoi around Aotearoa's trails. Anime still gets a look-in now and then (Frieren, Death Note, and Re:Zero remain favorites), and I'm counting down the days to GTA 6.

If we ever meet in person, there's a decent chance I'll show up straight from a run, ask what AI tools you're experimenting with, compare notes on VR headsets, and try to talk you into self-hosting something small just for the fun of it.

## Work With Me

Need a second set of eyes on a mobile architecture, a performance intervention, or help getting a team productive with AI coding agents? I take on the occasional consultation and remote debugging session for teams worldwide. I no longer do NativeScript work day to day, but a legacy NativeScript codebase does not scare me.

I also build websites and mobile apps for New Zealand businesses at [Shiv19Labs](https://labs.shiv19.com/), my software lab in Auckland. If your business needs a new site, a faster one, or an app, start there.

[sp@shiv19.com](mailto:sp@shiv19.com)

Curious about the full career timeline? Let's connect on [LinkedIn](https://www.linkedin.com/in/multishiv19/).

## Testimonials

<div class="testimonial-card">
	<blockquote>
		“ It was great working with Shiva. He did some Nativescript consultation for me and he solved every single one of my doubts/problems. He really knows what he’s talking about and he expresses it with the right words. I will happily work with him again! ”
	</blockquote>
	<cite>— Miguel Cabral, Co-founder Pequeño Cuervo</cite>
</div>
