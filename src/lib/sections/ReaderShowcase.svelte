<script lang="ts">
	import { AlignLeft, Moon, Type } from '@lucide/svelte';

	const highlights = [
		'Synced highlighting while listening',
		'Customizable fonts and themes',
		'Smart annotations and bookmarks',
		'Dark mode for night reading'
	];
</script>

<section id="reader" class="section-pad bg-ink-900 text-paper-50 overflow-hidden">
	<div class="page-container flex flex-col items-center gap-16 lg:flex-row">
		<div class="lg:w-1/2">
			<h2 class="mb-6 font-serif text-4xl font-medium md:text-5xl">
				A premium reading experience included.
			</h2>
			<p class="mb-8 text-xl font-light leading-relaxed text-paper-200/80">
				Ulim isn't just a player. It's a fully-featured e-reader designed for typography
				lovers. Switch seamlessly between listening and reading.
			</p>

			<ul class="space-y-4">
				{#each highlights as item}
					<li class="flex items-center gap-3 text-paper-100">
						<div class="h-1.5 w-1.5 rounded-full bg-clay-500"></div>
						{item}
					</li>
				{/each}
			</ul>
		</div>

		<div class="relative lg:w-1/2">
			<div class="absolute inset-0 rounded-full bg-gradient-to-r from-clay-500/20 to-purple-500/20 blur-3xl"></div>

			<div
				class="relative mx-auto max-w-md rotate-1 rounded-2xl bg-paper-50 p-8 text-ink-900 shadow-2xl transition-transform duration-500 hover:rotate-0 md:p-12"
			>
				<div class="mb-8 flex items-center justify-between border-b border-ink-900/10 pb-4">
					<AlignLeft size={20} class="text-ink-900/40" />
					<div class="flex gap-4 text-ink-900/40">
						<Type size={20} />
						<Moon size={20} />
					</div>
				</div>

				<div class="font-serif text-lg leading-loose">
					<p class="mb-6">
						"I am not afraid of storms, for I am learning how to sail my ship."
					</p>
					<p class="mb-6 -mx-1 rounded bg-yellow-200/50 px-1">
						The voice paused, letting the weight of the words sink in. This was the moment she
						had been waiting for.
					</p>
					<p>
						She turned the page, the digital ink flowing smoothly as if it were liquid on
						parchment.
					</p>
				</div>

				<div class="mt-8 flex justify-center">
					<div class="rounded-full bg-ink-900 px-3 py-1 text-xs text-paper-50 opacity-60">
						Page 42 of 308
					</div>
				</div>
			</div>
		</div>
	</div>
</section>
