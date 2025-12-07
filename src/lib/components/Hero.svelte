<div
	class="min-h-10 md:min-h-screen flex items-center justify-center p-6 bg-linear-to-br from-white to-green-50"
>
	<div class="max-w-5xl w-full text-center">
		<h1 class="text-4xl md:text-7xl font-bold text-gray-800 mb-4 Jersey">
			See how <span class="text-blue-600">(8 - 3) * 5</span> becomes
			<span class="text-green-600">25</span> — step by step.
		</h1>
		<p class="text-xl text-black mb-12 max-w-3xl mx-auto">
			A REPL-powered calculator that reveals the magic of parsing, variables, and RPN.
		</p>

		<!-- Terminal Mockup -->
		<div class="terminal mx-auto max-w-3xl overflow-hidden">
			<pre class="text-green-400 text-sm md:text-base leading-relaxed text-left">
            <span class="mt-3"></span>
            <span class="text-cyan-400">&gt;&gt;&gt;</span> x = 5
            5
            <span class="text-cyan-400">&gt;&gt;&gt;</span> (x + 2) * 3
            <span class="text-green-300">Step 1: Push 5 → Stack: [5]</span>
            <span class="text-green-300">Step 2: Push 2 → Stack: [5, 2]</span>
            <span class="text-green-300">Step 3: Apply '+' → Result: 7 → Stack: [7]</span>
            <span class="text-green-300">Step 4: Push 3 → Stack: [7, 3]</span>
            <span class="text-green-300">Step 5: Apply '*' → Result: 21 → Stack: [21]</span>
            <span class="text-blue-400">21</span>
        </pre>
		</div>

		<!-- Badges -->
		<div class="flex flex-wrap justify-center gap-4 mt-10">
			<span
				class="inline-flex items-center px-3 py-1 rounded-full text-xs md:text-sm font-medium bg-blue-100 text-blue-800"
			>
				<i class="fab fa-rust mr-1"></i> Rust
			</span>
			<span
				class="inline-flex items-center px-3 py-1 rounded-full text-xs md:text-sm font-medium bg-gray-100 text-gray-800"
			>
				<i class="fas fa-cogs mr-1"></i> Shunting Yard
			</span>
			<span
				class="inline-flex items-center px-3 py-1 rounded-full text-xs md:text-sm font-medium bg-teal-100 text-teal-800"
			>
				<i class="fas fa-layer-group mr-1"></i> RPN
			</span>
			<span
				class="inline-flex items-center px-3 py-1 rounded-full text-xs md:text-sm font-medium bg-emerald-100 text-emerald-800"
			>
				<i class="fas fa-terminal mr-1"></i> REPL
			</span>
			<span
				class="inline-flex items-center px-3 py-1 rounded-full text-xs md:text-sm font-medium bg-green-100 text-green-800"
			>
				<i class="fas fa-book mr-1"></i> MIT License
			</span>
		</div>

        <div class="flex flex-row space-x-4 mx-auto items-center justify-center mt-8">
  <a 
    href="#install" 
    class="px-6 py-2.5 bg-white border border-gray-300 text-gray-800 font-medium text-sm rounded-lg hover:bg-gray-50 hover:border-gray-400 transition-all duration-200 shadow-sm"
  >
    Get Started
  </a>
  <a 
    href="https://github.com/ArshErgon/shuntcalc" 
    target="_blank"
    rel="noopener"
    class="px-6 py-2.5 bg-gray-800 text-white font-medium text-sm rounded-lg hover:bg-gray-700 transition-colors duration-200 shadow-sm"
  >
    View GitHub
  </a>
</div>
	</div>
</div>

<style>
	.terminal {
		font-family: 'Fira Code', monospace;
		line-height: 1.6;
		padding: 1.5rem;
		border-radius: 0.75rem;
		background: #111827;
		box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
		border: 1px solid #374151;
		position: relative;
	}
	.terminal::before {
		content: '';
		position: absolute;
		top: 10px;
		left: 15px;
		width: 12px;
		height: 12px;
		border-radius: 50%;
		background: #ef4444;
		box-shadow:
			15px 0 0 #f59e0b,
			30px 0 0 #10b981;
	}
</style>
