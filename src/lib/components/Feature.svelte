<!-- Features.svelte -->
<section class="py-16 bg-linear-to-b from-white to-green-50" id="features">
	<div class="container mx-auto px-6 max-w-5xl">
		<h2 class="text-4xl md:text-7xl font-bold text-center text-gray-800 mb-12 Jersey">
			See the <span class="text-blue-600">magic</span> behind the math
		</h2>

		<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
			<!-- Feature 1: Variables & REPL -->
			<div
				class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm hover:shadow-md transition"
			>
				<div class="font-mono text-sm font-bold text-green-600 mb-2">💻 REPL</div>
				<h3 class="font-semibold text-2xl text-gray-800 mb-2 Jersey">Interactive shell</h3>
				<p class="text-gray-600">
					Like Python’s shell—but for math. Assign variables, compute expressions, and explore.
				</p>
				<pre class="mt-3 text-xs text-gray-800 bg-gray-50 p-2 rounded"><code class="font-mono"
						>>>> x = 5
>>> x * 2
10</code
					></pre>
			</div>

			<!-- Feature 2: Step-by-Step Tracing -->
			<div
				class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm hover:shadow-md transition"
			>
				<div class="font-mono text-sm font-bold text-cyan-600 mb-2">🔍 RPN TRACE</div>
				<h3 class="font-semibold text-2xl text-gray-800 mb-2 Jersey">Watch the stack evolve</h3>
				<p class="text-gray-600">
					See every step of evaluation: how <code>(x + 2) * 3</code> becomes a sequence of stack operations.
				</p>
				<pre class="mt-3 text-xs text-gray-800 bg-gray-50 p-2 rounded"><code class="font-mono"
						>Step 3: Apply '+' → Result: 7
Stack: [7]</code
					></pre>
			</div>

			<!-- Feature 3: Shunting Yard -->
			<div
				class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm hover:shadow-md transition"
			>
				<div class="font-mono text-sm font-bold text-purple-600 mb-2">⚙️ PARSING</div>
				<h3 class="font-semibold text-2xl text-gray-800 mb-2 Jersey">Infix → RPN, correctly</h3>
				<p class="text-gray-600">
					Uses Dijkstra’s <span class="font-mono">Shunting Yard</span> algorithm—handles precedence and
					parentheses flawlessly.
				</p>
				<pre class="mt-3 text-xs text-gray-800 bg-gray-50 p-2 rounded"><code class="font-mono"
						>2 + 3 * 4 → 2 3 4 * +</code
					></pre>
			</div>

			<!-- Feature 4: Error Recovery -->
			<div
				class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm hover:shadow-md transition"
			>
				<div class="font-mono text-sm font-bold text-red-600 mb-2">🚨 ERRORS</div>
				<h3 class="font-semibold text-2xl text-gray-800 mb-2 Jersey">Clear, actionable feedback</h3>
				<p class="text-gray-600">
					Know exactly what went wrong—unmatched parentheses, undefined variables, or division by
					zero.
				</p>
				<pre class="mt-3 text-xs text-gray-800 bg-gray-50 p-2 rounded"><code class="font-mono"
						>❌ Error: Undefined variable 'y'</code
					></pre>
			</div>
		</div>

		<div class="text-center mt-12 text-gray-600">
			<p>
				Built in <span class="text-blue-600 font-bold">pure Rust</span> — zero unsafe, zero bloat.
			</p>
		</div>
	</div>
</section>

<style>
	.font-mono {
		font-family:
			'Fira Code', monospace, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
			'Liberation Mono', 'Courier New', monospace;
	}
</style>
