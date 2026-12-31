<script lang="ts">
	export let name: string;
	export let hideCheckbox: boolean | undefined;

	const nameHtmlSafe = name.replace(/[^a-z0-9]/gi, "-").toLowerCase();
</script>

<div class="inline-flex items-baseline text-lg">
	<input
		id="checkable-thing--{nameHtmlSafe}"
		class={"peer mr-2 has-checked:line-through " + (hideCheckbox ? "sr-only" : "")}
		type="checkbox"
	/>
	<label
		class="inline-block grow peer-checked:text-gray-500 peer-checked:italic peer-checked:line-through"
		for="checkable-thing--{nameHtmlSafe}"
	>
		<slot />
	</label>
</div>
