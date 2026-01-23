<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Card, CardContent, CardHeader, CardTitle } from '$lib/components/ui/card';

	const tiers = [
		{ name: 'Basic', price: '$0', desc: 'Perfect for casual listeners.' },
		{ name: 'Pro', price: '$9.99/mo', desc: 'Unlimited books and premium voices.' },
		{ name: 'Lifetime', price: '$149', desc: 'One-time purchase for power users.' }
	];
</script>

<section id="pricing" class="section-pad bg-secondary">
	<div class="page-container space-y-10">
		<div class="text-center space-y-3">
			<h2 class="section-title">Simple pricing.</h2>
			<p class="section-lead">Start free, upgrade for the full experience.</p>
		</div>
		<div class="grid gap-6 md:grid-cols-3">
			{#each tiers as tier}
				<Card class="rounded-3xl border-border">
					<CardHeader>
						<CardTitle class="text-lg text-foreground">{tier.name}</CardTitle>
					</CardHeader>
					<CardContent class="space-y-4">
						<p class="font-serif text-3xl text-foreground">{tier.price}</p>
						<p class="text-sm text-foreground/70">{tier.desc}</p>
						<Button variant="outline" class="w-full rounded-xl">
							Choose {tier.name}
						</Button>
					</CardContent>
				</Card>
			{/each}
		</div>
	</div>
</section>
