<script lang="ts">
	import Head from '$lib/components/Head.svelte';
	import type { PageMeta } from '$lib/content';

	const page: PageMeta = {
		title: 'Home Board — Mikhail Karan',
		description: 'A private wall-mounted family dashboard: calendar, to-do and shopping lists, weather.',
		path: '/homeboard',
		image: '/og.png',
		imageAlt: 'Mikhail Karan',
	};
</script>

<Head {page} />

<main class="shell">
	<div class="column">
		<h1>Home Board</h1>
		<p>
			Home Board is a personal, non-commercial app that runs on a single wall-mounted tablet in
			our home. It shows our family Google Calendar, our Google Tasks to-do and shopping lists,
			and the local weather.
		</p>
		<p>It is not offered to the public and has no other users.</p>
		<p><a href="/homeboard/privacy">Privacy policy</a></p>
	</div>
</main>
