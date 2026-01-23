<script lang="ts">
	import { onMount } from 'svelte';
	import { BookOpen, Menu, X } from '@lucide/svelte';
	import { Button } from '$lib/components/ui/button';

	const navItems = [
		{ label: 'How it works', href: '#how-it-works' },
		{ label: 'Voices', href: '#voices' },
		{ label: 'Reader', href: '#reader' },
		{ label: 'Pricing', href: '#pricing' },
		{ label: 'FAQ', href: '#faq' }
	];

	let scrolled = false;
	let mobileMenuOpen = false;

	onMount(() => {
		const handleScroll = () => {
			scrolled = window.scrollY > 50;
		};
		handleScroll();
		window.addEventListener('scroll', handleScroll);
		return () => window.removeEventListener('scroll', handleScroll);
	});
</script>

<header
	class={`fixed left-0 right-0 top-0 z-50 border-b transition-all duration-300 ${
		scrolled
			? 'border-ink-900/5 bg-paper-50/90 py-3 shadow-sm backdrop-blur-md'
			: 'border-transparent bg-transparent py-6'
	}`}
>
	<div class="page-container flex items-center justify-between">
		<a href="#hero" class="group flex items-center gap-2">
			<div
				class="relative flex h-8 w-8 items-center justify-center rounded-lg bg-ink-900 text-paper-50 transition-colors group-hover:bg-clay-500"
			>
				<BookOpen size={16} strokeWidth={3} class="absolute" />
			</div>
			<span class="font-serif text-xl font-bold tracking-tight text-ink-900">Ulim</span>
		</a>

		<nav class="hidden items-center gap-8 md:flex">
			{#each navItems as item}
				<a
					href={item.href}
					class="text-sm font-medium text-ink-900/70 transition-colors hover:text-clay-500"
				>
					{item.label}
				</a>
			{/each}
		</nav>

		<div class="hidden items-center gap-4 md:flex">
			<a href="#pricing" class="text-sm font-semibold text-ink-900 hover:text-clay-500">
				Sign In
			</a>
			<Button
				class="rounded-full bg-ink-900 px-5 py-2.5 text-sm font-medium text-white shadow-md transition-all hover:scale-105 hover:bg-clay-500"
			>
				Get the App
			</Button>
		</div>

		<button
			class="text-ink-900 md:hidden"
			aria-label="Toggle menu"
			on:click={() => (mobileMenuOpen = !mobileMenuOpen)}
		>
			{#if mobileMenuOpen}
				<X size={24} />
			{:else}
				<Menu size={24} />
			{/if}
		</button>
	</div>

	{#if mobileMenuOpen}
		<div class="absolute left-0 right-0 top-full border-b border-ink-900/10 bg-paper-50 p-6 shadow-xl md:hidden">
			<nav class="flex flex-col gap-6">
				{#each navItems as item}
					<a
						href={item.href}
						class="border-b border-dashed border-ink-900/10 pb-2 font-serif text-lg font-medium text-ink-900"
						on:click={() => (mobileMenuOpen = false)}
					>
						{item.label}
					</a>
				{/each}
				<Button class="w-full rounded-lg bg-clay-500 py-3 text-white">Get Ulim</Button>
			</nav>
		</div>
	{/if}
</header>
