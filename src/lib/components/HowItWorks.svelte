<!-- HowItWorks.svelte -->
<section class="py-16 bg-white" id="how-it-works">
	<div class="container mx-auto px-6 max-w-5xl">
		<h2 class="text-4xl md:text-7xl font-bold text-center text-gray-800 mb-4 Jersey">
			How <span class="text-purple-600">shuntcalc</span> works
		</h2>
		<p class="text-gray-600 text-center max-w-2xl mx-auto mb-12">
			From your keystrokes to a final number—here’s the journey your expression takes.
		</p>

		<!-- Pipeline Diagram -->
		<div class="flex flex-col md:flex-row items-center justify-between mb-12">
			<div class="flex flex-col items-center mb-6 md:mb-0">
				<div class="w-12 h-12 rounded-full bg-blue-100 flex items-center justify-center mb-2">
					<span class="font-mono text-blue-700 font-bold">1</span>
				</div>
				<span class="font-mono text-sm text-gray-600">Input</span>
			</div>
			<div class="hidden md:block w-16 h-px bg-gray-300"></div>
			<div class="flex flex-col items-center mb-6 md:mb-0">
				<div class="w-12 h-12 rounded-full bg-cyan-100 flex items-center justify-center mb-2">
					<span class="font-mono text-cyan-700 font-bold">2</span>
				</div>
				<span class="font-mono text-sm text-gray-600">Tokenize</span>
			</div>
			<div class="hidden md:block w-16 h-px bg-gray-300"></div>
			<div class="flex flex-col items-center mb-6 md:mb-0">
				<div class="w-12 h-12 rounded-full bg-purple-100 flex items-center justify-center mb-2">
					<span class="font-mono text-purple-700 font-bold">3</span>
				</div>
				<span class="font-mono text-sm text-gray-600">Shunting Yard</span>
			</div>
			<div class="hidden md:block w-16 h-px bg-gray-300"></div>
			<div class="flex flex-col items-center">
				<div class="w-12 h-12 rounded-full bg-green-100 flex items-center justify-center mb-2">
					<span class="font-mono text-green-700 font-bold">4</span>
				</div>
				<span class="font-mono text-sm text-gray-600">RPN Evaluate</span>
			</div>
		</div>

		<!-- Example Terminal -->
		<div class="terminal mx-auto max-w-3xl overflow-hidden mb-8">
			<pre class="text-green-400 text-sm md:text-base"><code class="font-mono"
					>>>> (x + 2) * 3
<span class="text-cyan-300"># 1. Tokenize</span>
Tokens: ['(', 'x', '+', '2', ')', '*', '3']

<span class="text-cyan-300"># 2. Shunting Yard → RPN</span>
RPN:    x 2 + 3 *

<span class="text-cyan-300"># 3. Evaluate with stack</span>
Stack:  [5] → [5,2] → [7] → [7,3] → [21]

<span class="text-blue-300">21</span></code
				></pre>
		</div>

		<div class="grid grid-cols-1 md:grid-cols-4 gap-4 text-center text-sm text-gray-600">
			<div>
				<h3 class="font-mono font-bold text-blue-600">Tokenization</h3>
				<p>Splits input into numbers, operators, variables, and parentheses.</p>
			</div>
			<div>
				<h3 class="font-mono font-bold text-cyan-600">Shunting Yard</h3>
				<p>Converts infix → RPN using Dijkstra’s algorithm with full precedence.</p>
			</div>
			<div>
				<h3 class="font-mono font-bold text-purple-600">RPN Evaluation</h3>
				<p>Stack-based execution—fast, simple, and easy to trace.</p>
			</div>
			<div>
				<h3 class="font-mono font-bold text-green-600">Error Recovery</h3>
				<p>Clear messages for unmatched parens, undefined vars, or div/0.</p>
			</div>
		</div>
	</div>
</section>

<style>
	.terminal {
		font-family: 'Fira Code', monospace;
		line-height: 1.6;
		padding: 1.5rem;
		border-radius: 0.75rem;
		background: #111827;
		box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
		border: 1px solid #374151;
	}
	.font-mono {
		font-family:
			'Fira Code', monospace, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
			'Liberation Mono', 'Courier New', monospace;
	}
</style>
