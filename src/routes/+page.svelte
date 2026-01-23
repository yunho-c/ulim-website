<script lang="ts">
	import FAQ from '$lib/sections/FAQ.svelte';
	import Features from '$lib/sections/Features.svelte';
	import FinalCTA from '$lib/sections/FinalCTA.svelte';
	import Footer from '$lib/sections/Footer.svelte';
	import Header from '$lib/sections/Header.svelte';
	import Hero from '$lib/sections/Hero.svelte';
	import HowItWorks from '$lib/sections/HowItWorks.svelte';
	import Pricing from '$lib/sections/Pricing.svelte';
	import ReaderShowcase from '$lib/sections/ReaderShowcase.svelte';
	import Testimonials from '$lib/sections/Testimonials.svelte';
	import VoiceDemo from '$lib/sections/VoiceDemo.svelte';
</script>

<Header />

<main>
	<Hero />
	<VoiceDemo />
	<HowItWorks />
	<ReaderShowcase />
	<Features />
	<Pricing />
	<Testimonials />
	<FAQ />
	<FinalCTA />
</main>

<Footer />
