<script lang="ts">
	import { Card, CardContent, CardHeader, CardTitle } from '$lib/components/ui/card';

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
			<h2 class="section-title">Packed with power.</h2>
		</div>
		<div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
			{#each features as feature}
				<Card class="rounded-2xl border-border">
					<CardHeader>
						<CardTitle class="text-lg text-foreground">{feature}</CardTitle>
					</CardHeader>
					<CardContent class="text-sm text-foreground/70">
						Feature detail placeholder.
					</CardContent>
				</Card>
			{/each}
		</div>
	</div>
</section>
