<script>
	import { PinInput } from '@fuxui/base';

	let value = $state('');
</script>

<div class="space-y-4">
	<div class="text-base-900 dark:text-base-50 text-sm font-semibold">PIN Input</div>
	<PinInput bind:value placeholder="•" />
	{#if value}
		<div class="text-xs text-base-600 dark:text-base-400">Value: {value}</div>
	{/if}
</div>