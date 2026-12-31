<script lang="ts">
	import type { ExactIngredient, IngredientUnit } from "#lib/types";
	import Fraction from "fraction.js";

	type Props = {
		unit: IngredientUnit;
		quantity: ExactIngredient["quantity"];
	};

	const props: Props = $props();

	const quantityAsFraction = $derived(new Fraction(props.quantity).toFraction(true));
</script>

{#if props.unit === "pound"}
	{quantityAsFraction} <abbr title="pound">lb</abbr>
{:else if props.unit === "ounce"}
	{quantityAsFraction} <abbr title="ounce">oz</abbr>
{:else if props.unit === "gram"}
	{quantityAsFraction} <abbr title="gram">g</abbr>
{:else if props.unit === "milliliter"}
	{quantityAsFraction} <abbr title="milliliter">mL</abbr>
{:else if props.unit === "teaspoon"}
	{quantityAsFraction} <abbr title="teaspoon">tsp</abbr>
{:else if props.unit === "tablespoon"}
	{quantityAsFraction} <abbr title="tablespoon">tbsp</abbr>
{:else if props.unit === "can"}
	{quantityAsFraction} {props.quantity === 1 ? "can" : "cans"}
{:else if props.unit === "item"}
	{quantityAsFraction}
{:else}
	{quantityAsFraction} {props.unit}
{/if}
