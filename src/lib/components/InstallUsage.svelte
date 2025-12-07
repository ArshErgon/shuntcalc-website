<!-- InstallUsage.svelte -->
<section class="py-16 bg-gradient-to-b from-green-50 to-white" id="install">
	<div class="container mx-auto px-6 max-w-5xl">
		<h2 class="text-4xl md:text-7xl font-bold text-center text-gray-800 mb-4 Jersey">
			Get started in <span class="text-green-600">seconds</span>
		</h2>
		<p class="text-gray-600 text-center max-w-2xl mx-auto mb-12">
			Install with Cargo and start calculating—no setup, no config.
		</p>

		<!-- Install Tabs -->
		<div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-12">
			<!-- From Crates.io -->
			<div class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm">
				<h3 class="font-mono text-sm font-bold text-blue-600 mb-3">
					📦 From Crates.io (recommended)
				</h3>
				<div class="terminal">
					<pre class="text-green-400"><code class="font-mono">$ cargo install shuntcalc</code></pre>
				</div>
			</div>

			<!-- From Source -->
			<div class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm">
				<h3 class="font-mono text-sm font-bold text-gray-600 mb-3">🔧 From source</h3>
				<div class="terminal">
					<pre class="text-green-400 text-sm"><code class="font-mono"
							>$ git clone https://github.com/ArshErgon/shuntcalc
$ cd shuntcalc
$ cargo install --path .</code
						></pre>
				</div>
			</div>
		</div>

		<!-- Usage Examples -->
		<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
			<!-- One-off Calculation -->
			<div class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm">
				<h3 class="font-mono text-sm font-bold text-cyan-600 mb-3">🧮 One-off calculation</h3>
				<div class="terminal mb-3">
					<pre class="text-green-400"><code class="font-mono"
							>$ calc "(8 - 3) * 5"
25</code
						></pre>
				</div>
				<p class="text-gray-600 text-sm">Perfect for quick math in the terminal.</p>
			</div>

			<!-- Interactive REPL -->
			<div class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm">
				<h3 class="font-mono text-sm font-bold text-purple-600 mb-3">🧠 Interactive REPL</h3>
				<div class="terminal mb-3">
					<pre class="text-green-400 text-sm"><code class="font-mono"
							>$ calc
>>> x = 5
5
>>> x * 2
10
>>> exit</code
						></pre>
				</div>
				<p class="text-gray-600 text-sm">Like Python’s shell—but for expressions and variables.</p>
			</div>
		</div>

		<div class="text-center mt-8 text-gray-600 text-sm">
			💡 Requires <a
				href="https://www.rust-lang.org/tools/install"
				class="text-blue-600 hover:underline"
				target="_blank">Rust</a
			> (v1.70+)
		</div>
	</div>
</section>

<style>
	.terminal {
		font-family: 'Fira Code', monospace;
		line-height: 1.6;
		padding: 1rem;
		border-radius: 0.5rem;
		background: #111827;
		border: 1px solid #374151;
		overflow-x: auto;
	}
	.font-mono {
		font-family:
			'Fira Code', monospace, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
			'Liberation Mono', 'Courier New', monospace;
	}
</style>
