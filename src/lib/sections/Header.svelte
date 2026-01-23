<script lang="ts">
	const navItems = [
		{ label: 'How it works', href: '#how-it-works' },
		{ label: 'Voices', href: '#voices' },
		{ label: 'Reader', href: '#reader' },
		{ label: 'Pricing', href: '#pricing' },
		{ label: 'FAQ', href: '#faq' }
	];
</script>

<header class="sticky top-0 z-50 border-b border-border bg-background/80 backdrop-blur">
	<div class="page-container flex items-center justify-between py-4">
		<a href="#" class="font-serif text-lg font-semibold text-foreground">Ulim</a>
		<nav class="hidden items-center gap-6 text-sm font-medium md:flex">
			{#each navItems as item}
				<a href={item.href} class="text-foreground/70 transition-colors hover:text-foreground">
					{item.label}
				</a>
			{/each}
		</nav>
		<div class="hidden items-center gap-3 md:flex">
			<a href="#voices" class="text-sm font-medium text-foreground/70 hover:text-foreground">
				Hear a sample
			</a>
			<button class="rounded-full bg-foreground px-4 py-2 text-sm font-semibold text-background">
				Get Ulim
			</button>
		</div>
	</div>
</header>
