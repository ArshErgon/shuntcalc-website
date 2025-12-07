<script>
	import Example from '$lib/components/Example.svelte';
	import Feature from '$lib/components/Feature.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import Hero from '$lib/components/Hero.svelte';
	import HowItWorks from '$lib/components/HowItWorks.svelte';
	import InstallUsage from '$lib/components/InstallUsage.svelte';
	import Navbar from '$lib/components/Navbar.svelte';
</script>

<Navbar />
<main class=" font-sans antialiased">
	<Hero />
	<Feature />
	<HowItWorks />
	<InstallUsage />
	<Example />
</main>
<Footer />
