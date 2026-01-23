<script lang="ts">
	const steps = [
		{ title: 'Import your book', desc: 'Upload EPUB or PDF files from your device or cloud.' },
		{ title: 'Choose a voice', desc: 'Select an expressive neural voice for your book.' },
		{ title: 'Listen anywhere', desc: 'Download and listen offline with synced progress.' }
	];
</script>

<section id="how-it-works" class="section-pad bg-secondary">
	<div class="page-container space-y-10">
		<div class="text-center space-y-3">
			<span class="text-xs font-semibold uppercase tracking-widest text-accent">Simple process</span>
			<h2 class="font-serif text-3xl font-medium text-foreground md:text-4xl">
				From text to speech in seconds.
			</h2>
		</div>
		<div class="grid gap-6 md:grid-cols-3">
			{#each steps as step, index}
				<div class="rounded-2xl border border-border bg-card p-6 text-card-foreground">
					<div class="text-sm font-semibold uppercase tracking-wide text-foreground/50">
						Step {index + 1}
					</div>
					<h3 class="mt-4 text-xl font-semibold text-foreground">{step.title}</h3>
					<p class="mt-2 text-sm text-foreground/70">{step.desc}</p>
				</div>
			{/each}
		</div>
	</div>
</section>
