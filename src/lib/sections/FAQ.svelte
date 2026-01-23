<script lang="ts">
	const faqs = [
		{ q: 'What file formats are supported?', a: 'EPUB and PDF are supported today, with more formats planned.' },
		{ q: 'Do the voices sound natural?', a: 'Ulim uses neural TTS models for realistic pacing and tone.' },
		{ q: 'Can I listen offline?', a: 'Yes, download audiobooks and listen without a connection.' }
	];
</script>

<section id="faq" class="section-pad bg-secondary">
	<div class="page-container space-y-10">
		<h2 class="text-center font-serif text-3xl font-medium text-foreground md:text-4xl">
			Frequently asked questions
		</h2>
		<div class="space-y-4">
			{#each faqs as faq}
				<div class="rounded-xl border border-border bg-card p-6 text-card-foreground">
					<h3 class="text-base font-semibold text-foreground">{faq.q}</h3>
					<p class="mt-2 text-sm text-foreground/70">{faq.a}</p>
				</div>
			{/each}
		</div>
	</div>
</section>
