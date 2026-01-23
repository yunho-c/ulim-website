<script lang="ts">
	const features = [
		'Offline mode for commutes and flights',
		'Instant processing with neural voices',
		'Advanced PDF reflow and cleanup',
		'Sleep timer and listening controls',
		'Export audio for other devices',
		'Cross-device sync and bookmarks'
	];
</script>

<section class="section-pad">
	<div class="page-container space-y-10">
		<div class="text-center">
			<h2 class="font-serif text-3xl font-medium text-foreground md:text-4xl">Packed with power.</h2>
		</div>
		<div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
			{#each features as feature}
				<div class="rounded-2xl border border-border bg-card p-6 text-card-foreground shadow-sm">
					<h3 class="text-lg font-semibold text-foreground">{feature}</h3>
					<p class="mt-2 text-sm text-foreground/70">Feature detail placeholder.</p>
				</div>
			{/each}
		</div>
	</div>
</section>
