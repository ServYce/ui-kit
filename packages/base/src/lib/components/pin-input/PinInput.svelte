<script lang="ts" module>
	import type { WithElementRef } from 'bits-ui';
	import { type VariantProps, tv } from 'tailwind-variants';
	import { cn } from '../../utils';
	import type { HTMLAttributes } from 'svelte/elements';

	export const pinInputVariants = tv({
		base: 'flex items-center gap-2',
		variants: {
			size: {
				sm: 'gap-1',
				default: 'gap-2',
				lg: 'gap-3'
			}
		},
		defaultVariants: {
			size: 'default'
		}
	});

	export const pinInputItemVariants = tv({
		base: 'focus:ring-2 ring-1 ring-inset border-0 focus:transition-transform rounded-2xl text-center font-medium transition-all disabled:pointer-events-none disabled:opacity-50 disabled:cursor-not-allowed duration-300 active:duration-100',
		variants: {
			variant: {
				primary:
					'focus:ring-accent-500 dark:focus:ring-accent-500 ring-accent-500/30 dark:ring-accent-500/20 bg-accent-400/5 dark:bg-accent-600/5 text-accent-700 dark:text-accent-400',
				secondary:
					'focus:ring-base-800 dark:focus:ring-base-200 bg-base-100/50 dark:bg-base-900/50 text-base-900 dark:text-base-50 ring-base-200 dark:ring-base-800'
			},
			size: {
				sm: 'w-8 h-8 text-sm',
				default: 'w-12 h-12 text-base',
				lg: 'w-16 h-16 text-lg'
			}
		},
		defaultVariants: {
			variant: 'primary',
			size: 'default'
		}
	});

	export type PinInputVariant = VariantProps<typeof pinInputVariants>['size'];
	export type PinInputSize = VariantProps<typeof pinInputItemVariants>['size'];
	export type PinInputItemVariant = VariantProps<typeof pinInputItemVariants>['variant'];

	export type PinInputProps = WithElementRef<HTMLAttributes<HTMLDivElement>> & {
		value?: string;
		length?: number;
		variant?: PinInputItemVariant;
		size?: PinInputSize;
		type?: 'text' | 'number';
		placeholder?: string;
		disabled?: boolean;
		mask?: boolean;
		oninput?: (value: string) => void;
		oncomplete?: (value: string) => void;
	};
</script>

<script lang="ts">
	let {
		ref = $bindable(null),
		value = $bindable(''),
		length = 4,
		variant = 'primary',
		size = 'default',
		type = 'text',
		placeholder = '',
		disabled = false,
		mask = false,
		class: className,
		oninput,
		oncomplete,
		...restProps
	}: PinInputProps = $props();

	let inputs: HTMLInputElement[] = [];
	let values = $state(Array(length).fill(''));

	// Sync values with external value prop
	$effect(() => {
		if (value !== values.join('')) {
			values = value.split('').concat(Array(length - value.length).fill(''));
		}
	});

	function handleInput(index: number, event: Event) {
		const target = event.target as HTMLInputElement;
		const inputValue = target.value;
		
		// Handle paste
		if (inputValue.length > 1) {
			const pastedValue = inputValue.slice(0, length);
			const newValues = pastedValue.split('').concat(Array(length - pastedValue.length).fill(''));
			values = newValues;
			value = newValues.join('');
			
			// Focus the next empty input or the last one
			const nextEmptyIndex = newValues.findIndex((v, i) => i > index && v === '');
			const targetIndex = nextEmptyIndex !== -1 ? nextEmptyIndex : Math.min(index + pastedValue.length, length - 1);
			inputs[targetIndex]?.focus();
			
			oninput?.(value);
			if (value.length === length) {
				oncomplete?.(value);
			}
			return;
		}

		// Handle single character input
		if (type === 'number' && inputValue && !/^\d$/.test(inputValue)) {
			target.value = values[index];
			return;
		}

		values[index] = inputValue;
		value = values.join('');
		
		// Move to next input if current is filled
		if (inputValue && index < length - 1) {
			inputs[index + 1]?.focus();
		}
		
		oninput?.(value);
		if (value.length === length) {
			oncomplete?.(value);
		}
	}

	function handleKeydown(index: number, event: KeyboardEvent) {
		const target = event.target as HTMLInputElement;
		
		if (event.key === 'Backspace') {
			if (!target.value && index > 0) {
				// Move to previous input if current is empty
				inputs[index - 1]?.focus();
			} else if (target.value) {
				// Clear current input
				values[index] = '';
				value = values.join('');
				oninput?.(value);
			}
		} else if (event.key === 'ArrowLeft' && index > 0) {
			inputs[index - 1]?.focus();
		} else if (event.key === 'ArrowRight' && index < length - 1) {
			inputs[index + 1]?.focus();
		}
	}

	function handleFocus(index: number) {
		// Select all text when focusing
		inputs[index]?.select();
	}

	function handlePaste(index: number, event: ClipboardEvent) {
		event.preventDefault();
		const pastedText = event.clipboardData?.getData('text') || '';
		
		if (!pastedText) return;
		
		// Filter pasted text based on type
		const filteredText = type === 'number' 
			? pastedText.replace(/\D/g, '') 
			: pastedText;
		
		if (!filteredText) return;
		
		// Take only what we need starting from current index
		const availableLength = length - index;
		const textToUse = filteredText.slice(0, availableLength);
		
		// Update values starting from current index
		const newValues = [...values];
		for (let i = 0; i < textToUse.length; i++) {
			newValues[index + i] = textToUse[i];
		}
		
		values = newValues;
		value = newValues.join('');
		
		// Focus the next empty input or the last filled one
		const nextIndex = Math.min(index + textToUse.length, length - 1);
		inputs[nextIndex]?.focus();
		
		oninput?.(value);
		if (value.length === length) {
			oncomplete?.(value);
		}
	}
</script>

<div
	class={cn(pinInputVariants({ size }), className)}
	bind:this={ref}
	{...restProps}
>
	{#each Array.from({ length }, (_, i) => i) as index (index)}
		<input
			bind:this={inputs[index]}
			class={cn(pinInputItemVariants({ variant, size }))}
			type={mask ? 'password' : 'text'}
			inputmode={type === 'number' ? 'numeric' : 'text'}
			value={values[index]}
			{placeholder}
			{disabled}
			oninput={(event) => handleInput(index, event)}
			onkeydown={(event) => handleKeydown(index, event)}
			onfocus={() => handleFocus(index)}
			onpaste={(event) => handlePaste(index, event)}
		/>
	{/each}
</div>