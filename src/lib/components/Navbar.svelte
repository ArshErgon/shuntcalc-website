<script>
	import { page } from '$app/stores';
</script>

<nav class="border-b border-gray-800 bg-gray-900 text-gray-200 py-3 px-6">
	<div class="container mx-auto flex justify-between items-center">
		<!-- Logo / App Name -->
		<a href="/"><div class="flex items-center space-x-2">
			<span class="font-mono font-bold text-green-400">$ shuntcalc</span>
		</div></a>

		<!-- Desktop Nav -->
		<div class="hidden md:flex items-center space-x-6">
			<a href="#features" class="font-mono text-sm hover:text-white transition"> Features </a>
			<a href="#install" class="font-mono text-sm hover:text-white transition"> Install </a>
			<a
				href="https://github.com/ArshErgon/shuntcalc"
				target="_blank"
				rel="noopener"
				class="font-mono text-sm hover:text-white transition flex items-center"
			>
				<i class="fab fa-github ml-1"></i>
				GitHub
			</a>
		</div>

		<!-- Mobile Menu (optional: add a hamburger if needed) -->
		<!-- For simplicity, we'll keep it desktop-first; mobile users can scroll -->
	</div>
</nav>
