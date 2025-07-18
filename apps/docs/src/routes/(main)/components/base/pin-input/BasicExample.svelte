<script>
	import { PinInput } from '@fuxui/base';

	let value = $state('');
</script>

<div class="space-y-4">
	<PinInput bind:value />
	<p class="text-sm text-base-600 dark:text-base-400">Value: {value}</p>
</div>