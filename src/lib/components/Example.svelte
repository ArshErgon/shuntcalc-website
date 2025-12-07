<!-- Examples.svelte -->
<section class="py-16 bg-white" id="examples">
	<div class="container mx-auto px-6 max-w-5xl">
		<h2 class="text-4xl md:text-7xl font-bold text-center text-gray-800 mb-4 Jersey">
			Real examples, <span class="text-red-600">real errors</span>
		</h2>
		<p class="text-gray-600 text-center max-w-2xl mx-auto mb-12">
			shuntcalc doesn’t just compute—it teaches you what went wrong.
		</p>

		<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
			<!-- Success Case -->
			<div class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm">
				<h3 class="font-mono text-sm font-bold text-green-600 mb-3">✅ Correct expression</h3>
				<div class="terminal">
					<pre class="text-green-400 text-sm"><code class="font-mono"
							>&gt;&gt;&gt; 2 ^ 3 + 1
Step 1: Push 2 → Stack: [2]
Step 2: Push 3 → Stack: [2, 3]
Step 3: Apply '^' → Result: 8 → Stack: [8]
Step 4: Push 1 → Stack: [8, 1]
Step 5: Apply '+' → Result: 9 → Stack: [9]
9</code
						></pre>
				</div>
			</div>

			<!-- Error Case -->
			<div class="bg-white p-6 rounded-lg border border-gray-200 shadow-sm">
				<h3 class="font-mono text-sm font-bold text-red-600 mb-3">❌ Syntax error</h3>
				<div class="terminal">
					<pre class="text-green-400 text-sm"><code class="font-mono"
							>&gt;&gt;&gt; (5 + 1 - 1
Shunting Yard: 5 1 + 1 - (
❌ Error: Invalid token '(' at end of expression</code
						></pre>
				</div>
				<p class="text-gray-600 text-sm mt-3">
					Clear feedback helps you fix mistakes fast—no guessing.
				</p>
			</div>
		</div>

		<div class="text-center mt-10 text-gray-600">
			<p>Handles division by zero, undefined variables, unmatched parentheses, and more.</p>
		</div>
	</div>
</section>

<style>
	.terminal {
		font-family: 'Fira Code', monospace;
		line-height: 1.5;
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
