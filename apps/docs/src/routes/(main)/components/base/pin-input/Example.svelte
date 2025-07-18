<script>
	import { PinInput } from '@fuxui/base';

	let numberValue = $state('');
	let customValue = $state('');
	let maskedValue = $state('');
	let placeholderValue = $state('');
</script>

<div class="space-y-8">
	<div class="space-y-4">
		<h3 class="text-lg font-semibold">With Placeholder</h3>
		<PinInput bind:value={placeholderValue} placeholder="•" />

		<details class="mt-4">
			<summary class="cursor-pointer text-sm font-medium text-base-700 dark:text-base-300">Show code</summary>
			<div class="mt-2">
				<pre class="bg-base-100 dark:bg-base-900 p-4 rounded-lg text-sm overflow-x-auto"><code class="language-svelte">{`<script>
	import { PinInput } from '@fuxui/base';

	let value = $state('');
</script>

<PinInput bind:value placeholder="•" />`}</code></pre>
			</div>
		</details>
	</div>

	<div class="space-y-4">
		<h3 class="text-lg font-semibold">Number PIN Input</h3>
		<PinInput bind:value={numberValue} type="number" length={6} />

		<details class="mt-4">
			<summary class="cursor-pointer text-sm font-medium text-base-700 dark:text-base-300">Show code</summary>
			<div class="mt-2">
				<pre class="bg-base-100 dark:bg-base-900 p-4 rounded-lg text-sm overflow-x-auto"><code class="language-svelte">{`<script>
	import { PinInput } from '@fuxui/base';

	let value = $state('');
</script>

<PinInput bind:value type="number" length={6} />`}</code></pre>
			</div>
		</details>
	</div>

	<div class="space-y-4">
		<h3 class="text-lg font-semibold">Custom Size & Variant</h3>
		<PinInput 
			bind:value={customValue} 
			variant="secondary" 
			size="lg" 
			length={5}
			oncomplete={(val) => console.log('PIN completed:', val)}
		/>

		<details class="mt-4">
			<summary class="cursor-pointer text-sm font-medium text-base-700 dark:text-base-300">Show code</summary>
			<div class="mt-2">
				<pre class="bg-base-100 dark:bg-base-900 p-4 rounded-lg text-sm overflow-x-auto"><code class="language-svelte">{`<script>
	import { PinInput } from '@fuxui/base';

	let value = $state('');
</script>

<PinInput 
	bind:value 
	variant="secondary" 
	size="lg" 
	length={5}
	oncomplete={(val) => console.log('PIN completed:', val)}
/>`}</code></pre>
			</div>
		</details>
	</div>

	<div class="space-y-4">
		<h3 class="text-lg font-semibold">Masked PIN Input</h3>
		<PinInput bind:value={maskedValue} mask />

		<details class="mt-4">
			<summary class="cursor-pointer text-sm font-medium text-base-700 dark:text-base-300">Show code</summary>
			<div class="mt-2">
				<pre class="bg-base-100 dark:bg-base-900 p-4 rounded-lg text-sm overflow-x-auto"><code class="language-svelte">{`<script>
	import { PinInput } from '@fuxui/base';

	let value = $state('');
</script>

<PinInput bind:value mask />`}</code></pre>
			</div>
		</details>
	</div>
</div>