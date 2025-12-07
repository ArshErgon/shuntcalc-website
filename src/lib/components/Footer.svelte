<!-- Footer.svelte -->
<footer class="py-8 border-t border-gray-200 bg-gray-50">
	<div class="container mx-auto px-6 max-w-5xl text-center text-gray-600 text-sm">
		<p class="mb-2">Built with ❤️ in Rust — zero unsafe, zero bloat.</p>
		<p class="mb-2">
			Inspired by Dijkstra’s <span class="font-mono">Shunting Yard</span> algorithm and the joy of understanding
			how things work.
		</p>
		<div class="flex justify-center space-x-6 mt-4">
			<a href="https://crates.io/crates/shuntcalc" class="hover:text-gray-900 transition"
				>Crates.io</a
			>
			<a href="https://github.com/ArshErgon/shuntcalc" class="hover:text-gray-900 transition"
				>GitHub</a
			>
			<span>MIT License</span>
		</div>
		<p class="mt-4 opacity-75">
			© {new Date().getFullYear()} shuntcalc
		</p>
	</div>
</footer>

<style>
	.font-mono {
		font-family:
			'Fira Code', monospace, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
			'Liberation Mono', 'Courier New', monospace;
	}
</style>
