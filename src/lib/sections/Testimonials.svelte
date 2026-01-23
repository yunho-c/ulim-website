<script lang="ts">
	const testimonials = [
		{ quote: 'I finished more books in a month than I did all year.', name: 'Elena R.' },
		{ quote: 'The voices are shockingly good and feel human.', name: 'Marcus C.' },
		{ quote: 'The reading and listening combo is a game changer.', name: 'Sarah J.' }
	];
</script>

<section class="section-pad">
	<div class="page-container space-y-10">
		<h2 class="text-center font-serif text-3xl font-medium text-foreground md:text-4xl">
			Loved by readers.
		</h2>
		<div class="grid gap-6 md:grid-cols-3">
			{#each testimonials as item}
				<figure class="rounded-2xl border border-border bg-card p-6 text-card-foreground shadow-sm">
					<blockquote class="text-base text-foreground">“{item.quote}”</blockquote>
					<figcaption class="mt-4 text-sm font-semibold text-foreground/70">{item.name}</figcaption>
				</figure>
			{/each}
		</div>
	</div>
</section>
