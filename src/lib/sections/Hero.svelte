<script lang="ts">
	import { Badge } from '$lib/components/ui/badge';
	import { Button } from '$lib/components/ui/button';
	import { Check, FileText, Play, Smartphone } from '@lucide/svelte';
</script>

<section class="relative overflow-hidden pb-20 pt-32 lg:pb-32 lg:pt-48">
	<div class="page-container">
		<div class="flex flex-col items-center gap-16 lg:flex-row lg:gap-24">
			<div class="flex w-full flex-col items-start text-left lg:w-1/2">
				<Badge class="mb-6 gap-2 border-transparent bg-clay-500/10 text-xs font-bold uppercase tracking-wider text-clay-600">
					<span class="h-2 w-2 rounded-full bg-clay-500"></span>
					New: Ulim 1.0 available
				</Badge>

				<h1 class="mb-6 font-serif text-5xl font-medium leading-[1.1] text-ink-900 lg:text-7xl">
					Your ebooks,<br />
					<span class="italic text-clay-600">now audiobooks.</span>
				</h1>

				<p class="mb-10 max-w-lg text-lg text-ink-900/70 lg:text-xl">
					Import EPUB or PDF, choose a studio-quality voice, and listen with chapter navigation—plus
					a Books-style reader built-in.
				</p>

				<div class="flex w-full flex-col gap-4 sm:w-auto sm:flex-row">
					<Button
						class="rounded-full bg-ink-900 px-8 py-4 text-lg font-medium text-white shadow-lg shadow-ink-900/20 transition-all hover:-translate-y-1 hover:bg-clay-500"
					>
						<Smartphone size={20} />
						Get Ulim
					</Button>
					<Button
						variant="outline"
						class="rounded-full border-ink-900/10 bg-white px-8 py-4 text-lg font-medium text-ink-900 hover:bg-paper-100"
					>
						<Play size={20} class="fill-ink-900" />
						Hear a sample
					</Button>
				</div>

				<div class="mt-8 flex flex-wrap gap-x-8 gap-y-3 border-t border-ink-900/10 pt-8 text-sm font-medium text-ink-900/60">
					<div class="flex items-center gap-2">
						<Check size={16} class="text-clay-500" /> Supports EPUB & PDF
					</div>
					<div class="flex items-center gap-2">
						<Check size={16} class="text-clay-500" /> Built-in Reader
					</div>
					<div class="flex items-center gap-2">
						<Check size={16} class="text-clay-500" /> Offline Listening
					</div>
				</div>
			</div>

			<div class="relative w-full lg:w-1/2">
				<div class="absolute left-1/2 top-1/2 h-[120%] w-[120%] -translate-x-1/2 -translate-y-1/2 rounded-full bg-gradient-to-tr from-clay-500/10 to-indigo-500/10 blur-3xl"></div>

				<div class="relative mx-auto flex h-[600px] w-[300px] flex-col overflow-hidden rounded-[2.5rem] border-[14px] border-gray-800 bg-gray-800 shadow-2xl">
					<div class="absolute -left-[17px] top-[72px] h-[32px] w-[3px] rounded-l-lg bg-gray-800"></div>
					<div class="absolute -left-[17px] top-[124px] h-[46px] w-[3px] rounded-l-lg bg-gray-800"></div>
					<div class="absolute -left-[17px] top-[178px] h-[46px] w-[3px] rounded-l-lg bg-gray-800"></div>
					<div class="absolute -right-[17px] top-[142px] h-[64px] w-[3px] rounded-r-lg bg-gray-800"></div>

					<div class="relative flex h-full w-full flex-col overflow-hidden rounded-[2rem] bg-paper-50">
						<div class="flex h-10 w-full items-center justify-between px-6 pt-2 text-[10px] font-bold text-ink-900/80">
							<span>9:41</span>
							<div class="flex gap-1">
								<div class="h-2.5 w-4 rounded-sm bg-ink-900/80"></div>
								<div class="h-2.5 w-0.5 rounded-sm bg-ink-900/30"></div>
							</div>
						</div>

						<div class="flex items-center justify-between border-b border-ink-900/5 px-6 py-4">
							<span class="text-xs font-medium uppercase tracking-wide text-clay-600">Ulim</span>
							<FileText size={16} class="text-ink-900/40" />
						</div>

						<div class="flex flex-1 flex-col items-center px-6 py-6">
							<div class="relative mb-6 h-48 w-32 overflow-hidden rounded-md bg-ink-900 shadow-xl">
								<div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
								<div class="absolute bottom-3 left-3 right-3 h-1 overflow-hidden rounded-full bg-white/20">
									<div class="h-full w-1/3 bg-clay-500"></div>
								</div>
							</div>

							<h3 class="mb-1 text-center font-serif text-xl font-bold text-ink-900">
								The Great Gatsby
							</h3>
							<p class="mb-8 text-sm text-ink-900/50">F. Scott Fitzgerald</p>

							<div class="w-full rounded-2xl border border-ink-900/5 bg-white p-4 shadow-sm">
								<div class="mb-4 flex items-center justify-between text-xs font-mono text-ink-900/40">
									<span>04:21</span>
									<span>-12:04</span>
								</div>
								<div class="flex items-center justify-between px-2">
									<button class="text-ink-900/60">
										<Play size={20} class="rotate-180" />
									</button>
									<button class="flex h-14 w-14 items-center justify-center rounded-full bg-ink-900 text-white shadow-lg shadow-ink-900/30">
										<Play size={24} fill="currentColor" class="ml-1" />
									</button>
									<button class="text-ink-900/60">
										<Play size={20} />
									</button>
								</div>
							</div>
						</div>

						<div class="h-32 rounded-t-3xl border-t border-ink-900/5 bg-white p-6 shadow-lg">
							<p class="font-serif text-lg leading-relaxed text-ink-900/80">
								In my younger and more vulnerable years my father gave me some advice that I’ve been
								turning over in my mind ever since.
							</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>
