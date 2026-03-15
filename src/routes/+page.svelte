<script lang="ts">
	let x = $state(0);
</script>

<button onclick={() => { x++ }}>Counter: {x}</button>

<p>
	Basic frontend
	<a class="m {x % 5 == 0 ? 'blur dynamic-blur' : ''}" href="https://example.com">some link</a>
</p>

<style>
	:root {
		--blur-amount: 1px;
		--blur-amount2: 1px;
	}

	p {
		color: red;
	}

	a {
		text-decoration: overline;
		color: inherit;
	}

	p > :not(button) {
		font-weight: 700;
	}

	.blur {
		filter: blur(1px);
	}

	.blur:hover {
		filter: blur(var(--blur-amount2));
	}

	.dynamic-blur {
		filter: blur(var(--blur-amount));
	}

	.m {
		margin: 4px 2px;
	}

	p {
		font-family: monospace;
	}
</style>
