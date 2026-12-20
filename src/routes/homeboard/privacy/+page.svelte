<script lang="ts">
	import Head from '$lib/components/Head.svelte';
	import type { PageMeta } from '$lib/content';

	const page: PageMeta = {
		title: 'Home Board privacy policy — Mikhail Karan',
		description: 'How the Home Board family dashboard uses Google user data.',
		path: '/homeboard/privacy',
		image: '/og.png',
		imageAlt: 'Mikhail Karan',
	};
</script>

<Head {page} />

<main class="shell">
	<div class="column">
		<h1>Home Board privacy policy</h1>
		<p>Last updated: December 20, 2026</p>
		<h2>What the app accesses</h2>
		<p>
			With the account owner's consent, Home Board requests read-only access to Google Calendar
			events (<code>calendar.readonly</code>) and read/write access to Google Tasks
			(<code>tasks</code>) so it can display events and let household members check off or add
			list items on the tablet.
		</p>
		<h2>How data is used and stored</h2>
		<p>
			Calendar events and tasks are fetched directly from Google by the tablet and cached only on
			that tablet so the display keeps working offline. The data is never sent to any server
			operated by us or anyone else, never sold, never shared, and never used for advertising or
			to train models. Weather is fetched from Open-Meteo using the tablet's fixed city
			coordinates; no personal data is sent.
		</p>
		<p>
			Home Board's use of information received from Google APIs adheres to the
			<a href="https://developers.google.com/terms/api-services-user-data-policy"
				>Google API Services User Data Policy</a
			>, including the Limited Use requirements.
		</p>
		<h2>Removing access</h2>
		<p>
			Access can be revoked at any time at
			<a href="https://myaccount.google.com/permissions">myaccount.google.com/permissions</a>.
			Uninstalling the app deletes its cached data from the tablet.
		</p>
		<h2>Contact</h2>
		<p>Questions: reach Mikhail Karan via the contact links on <a href="/">mikek.me</a>.</p>
	</div>
</main>
