<script>
	import BasicExample from './BasicExample.svelte';
	import Example from './Example.svelte';
	import Api from '$lib/site-components/API.svelte';
	import { Tabs } from '@fuxui/base';

	let activeTab = $state('Examples');
</script>

# Pin Input

A component for entering PIN codes, verification codes, or other short sequences of characters.

## Basic Example

<BasicExample />

## Usage

```svelte
<script>
	import { PinInput } from '@fuxui/base';

	let value = $state('');
</script>

<PinInput bind:value />
```

<Api
	props={{
		title: 'PinInput',
		props: {
			value: {
				type: 'string',
				description: 'The current value of the PIN input',
				default: "''",
				bindable: true
			},
			length: {
				type: 'number',
				description: 'Number of input fields',
				default: '4'
			},
			variant: {
				type: { type: 'enum', definition: "'primary' | 'secondary'" },
				description: 'Visual variant',
				default: "'primary'"
			},
			size: {
				type: { type: 'enum', definition: "'sm' | 'default' | 'lg'" },
				description: 'Size of the input fields',
				default: "'default'"
			},
			type: {
				type: { type: 'enum', definition: "'text' | 'number'" },
				description: 'Input type - number restricts to digits only',
				default: "'text'"
			},
			placeholder: {
				type: 'string',
				description: 'Placeholder text for each input',
				default: "''"
			},
			disabled: {
				type: 'boolean',
				description: 'Whether the inputs are disabled',
				default: 'false'
			},
			mask: {
				type: 'boolean',
				description: 'Whether to mask the input values (like password fields)',
				default: 'false'
			},
			oninput: {
				type: { type: 'function', definition: '(value: string) => void' },
				description: 'Callback fired on each input change'
			},
			oncomplete: {
				type: { type: 'function', definition: '(value: string) => void' },
				description: 'Callback fired when all fields are filled'
			}
		}
	}}
/>

## Further Examples

<Example />