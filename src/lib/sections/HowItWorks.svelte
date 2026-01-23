<script lang="ts">
	import { Headphones, Mic, UploadCloud } from '@lucide/svelte';

	const steps = [
		{
			icon: UploadCloud,
			title: '1. Import eBook',
			desc: 'Upload your EPUB or PDF files directly from your device or cloud storage.'
		},
		{
			icon: Mic,
			title: '2. Choose Voice',
			desc: 'Select from ultra-realistic AI voices in multiple languages and accents.'
		},
		{
			icon: Headphones,
			title: '3. Listen Anywhere',
			desc: 'Enjoy your new audiobook offline, in the car, or while walking the dog.'
		}
	];
</script>

<section id="how-it-works" class="section-pad bg-paper-100">
	<div class="page-container">
		<div class="mb-16 text-center">
			<span class="section-eyebrow text-clay-600">Simple process</span>
			<h2 class="section-title mt-3 text-ink-900">From text to speech in seconds.</h2>
		</div>

		<div class="grid gap-8 md:grid-cols-3">
			{#each steps as step, index}
				<div class="relative group">
					{#if index < steps.length - 1}
						<div
							class="absolute left-1/2 top-12 hidden h-0.5 w-full -translate-x-0 bg-ink-900/10 md:block -z-10"
						></div>
					{/if}
					<div class="flex flex-col items-center text-center">
						<div
							class="mb-6 flex h-24 w-24 items-center justify-center rounded-2xl border border-ink-900/10 bg-white text-clay-500 shadow-sm transition-transform duration-300 group-hover:scale-110"
						>
							<svelte:component this={step.icon} size={32} />
						</div>
						<h3 class="mb-3 font-serif text-xl font-bold text-ink-900">{step.title}</h3>
						<p class="max-w-xs text-ink-900/60">{step.desc}</p>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>
