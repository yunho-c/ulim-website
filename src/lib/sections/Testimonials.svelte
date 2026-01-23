<script lang="ts">
	import { Card, CardContent } from '$lib/components/ui/card';

	const testimonials = [
		{ quote: 'I finished more books in a month than I did all year.', name: 'Elena R.' },
		{ quote: 'The voices are shockingly good and feel human.', name: 'Marcus C.' },
		{ quote: 'The reading and listening combo is a game changer.', name: 'Sarah J.' }
	];
</script>

<section class="section-pad">
	<div class="page-container space-y-10">
		<h2 class="section-title text-center">Loved by readers.</h2>
		<div class="grid gap-6 md:grid-cols-3">
			{#each testimonials as item}
				<figure>
					<Card class="rounded-2xl border-border">
						<CardContent class="space-y-4">
							<blockquote class="text-base text-foreground">“{item.quote}”</blockquote>
						</CardContent>
					</Card>
					<figcaption class="mt-4 text-sm font-semibold text-foreground/70">{item.name}</figcaption>
				</figure>
			{/each}
		</div>
	</div>
</section>
