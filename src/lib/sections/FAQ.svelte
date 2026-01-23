<script lang="ts">
	import {
		Accordion,
		AccordionContent,
		AccordionItem,
		AccordionTrigger
	} from '$lib/components/ui/accordion';

	const faqs = [
		{ q: 'What file formats are supported?', a: 'EPUB and PDF are supported today, with more formats planned.' },
		{ q: 'Do the voices sound natural?', a: 'Ulim uses neural TTS models for realistic pacing and tone.' },
		{ q: 'Can I listen offline?', a: 'Yes, download audiobooks and listen without a connection.' }
	];
</script>

<section id="faq" class="section-pad bg-secondary">
	<div class="page-container space-y-10">
		<h2 class="section-title text-center">Frequently asked questions</h2>
		<Accordion type="single" collapsible class="rounded-2xl border border-border bg-card px-6">
			{#each faqs as faq, index}
				<AccordionItem value={`faq-${index}`}>
					<AccordionTrigger class="text-base font-semibold text-foreground">
						{faq.q}
					</AccordionTrigger>
					<AccordionContent class="text-sm text-foreground/70">
						{faq.a}
					</AccordionContent>
				</AccordionItem>
			{/each}
		</Accordion>
	</div>
</section>
