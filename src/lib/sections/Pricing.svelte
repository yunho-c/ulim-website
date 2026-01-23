<script lang="ts">
	const tiers = [
		{ name: 'Basic', price: '$0', desc: 'Perfect for casual listeners.' },
		{ name: 'Pro', price: '$9.99/mo', desc: 'Unlimited books and premium voices.' },
		{ name: 'Lifetime', price: '$149', desc: 'One-time purchase for power users.' }
	];
</script>

<section id="pricing" class="section-pad bg-secondary">
	<div class="page-container space-y-10">
		<div class="text-center space-y-3">
			<h2 class="font-serif text-3xl font-medium text-foreground md:text-4xl">Simple pricing.</h2>
			<p class="text-base text-foreground/70">Start free, upgrade for the full experience.</p>
		</div>
		<div class="grid gap-6 md:grid-cols-3">
			{#each tiers as tier}
				<div class="rounded-3xl border border-border bg-card p-6 text-card-foreground shadow-sm">
					<h3 class="text-lg font-semibold text-foreground">{tier.name}</h3>
					<p class="mt-2 font-serif text-3xl text-foreground">{tier.price}</p>
					<p class="mt-3 text-sm text-foreground/70">{tier.desc}</p>
					<button class="mt-6 w-full rounded-xl border border-border px-4 py-2 text-sm font-semibold text-foreground">
						Choose {tier.name}
					</button>
				</div>
			{/each}
		</div>
	</div>
</section>
