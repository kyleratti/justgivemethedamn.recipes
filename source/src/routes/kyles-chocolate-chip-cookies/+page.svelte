<script lang="ts">
	import IngredientsList from "$components/IngredientsList.svelte";
	import RecipeTime from "$components/RecipeTime.svelte";
	import StepsList from "$components/StepsList.svelte";
	import { createTitle } from "$lib/titleUtil";
	import type { Contributor, CookingRecipe } from "$lib/types";
	import Fraction from "fraction.js";
	import RecipeNote from "$components/RecipeNote.svelte";

	const contributors: Contributor[] = [{ kind: "person", name: "Kyle" }];

	const recipe: CookingRecipe = {
		prepTimeMinutes: 10,
		cookTimeMinutes: 10,
		ingredients: [
			{ kind: "approximate", description: "Sea salt grinder", notes: "Optional" },
			{ kind: "exact", quantity: 1, unit: "cup", name: "salted butter" },
			{ kind: "exact", quantity: 1, unit: "cup", name: "granulated sugar" },
			{ kind: "exact", quantity: 1, unit: "cup", name: "light brown sugar, packed" },
			{ kind: "exact", quantity: 2, unit: "teaspoon", name: "pure vanilla extract" },
			{ kind: "exact", quantity: 1, unit: "teaspoon", name: "DaVinci Gourmet Naturals Madagascar Vanilla Syrup" },
			{ kind: "exact", quantity: 2, unit: "item", name: "large egg" },
			{ kind: "exact", quantity: 3, unit: "cup", name: "bread flour", notes: "Recommended unbleached; all-purpose flour can work too." },
			{ kind: "exact", quantity: 1, unit: "teaspoon", name: "baking soda" },
			{ kind: "exact", quantity: 1, unit: "teaspoon", name: "baking powder" },
			{ kind: "exact", quantity: 1, unit: "teaspoon", name: "sea salt", notes: "I usually do 2/3 teaspoon as standard table salt, 1/3 as sea salt" },
			{ kind: "exact", quantity: 2, unit: "cup", name: "chocolate chips", notes: "Optional" },
		],
		steps: [
			{ description: "In an oven-safe dish, melt 1 cup of butter.", notes: "Be careful not to burn the butter. Break the sticks up so they melt evenly. Stirring occasionally helps, too." },
			{ description: "In a medium bowl, mix flour, baking soda, baking powder, and salt. Set aside." },
			{ description: "Cream together butter and sugars until combined." },
			{ description: "Beat in eggs, vanilla extract, and vanilla syrup until  light (about 1 minute)." },
			{ description: "Mix in the dry ingredients until combined." },
			{ description: "If adding chocolate chips, fold them in now.", notes: "Optional; recommended to mix in by hand as a stand mixer may crush the chocolate chips." },
			{ description: "Cover with plastic wrap and refrigerate for at least an hour.", notes: "Optional; recommended for shape and texture." },
			{ description: "Preheat oven to 340 degrees." },
			{ description: "Line the baking sheets with parchment paper or silicone baking mats." },
			{ description: "Apply a light layer of ground sea salt to the baking sheets." },
			{ description: "Roll 2-3 tablespoons of dough into balls and place on baking sheets." },
			{ description: "Press an indent into the top of each ball of dough." },
			{ description: "Apply a very light layer of ground seat salt to the top of cookies." },
			{ description: "Bake for about 7-10 minutes. Take them out when the outer edges are just barely starting to brown." },
			{ description: "Let stand for 1 minute and move them to a wire rack to cool." },
		],
	};
</script>

<svelte:head>
	<title>{createTitle("Kyle's Chocolate Chip Cookies")}</title>
</svelte:head>

<h2 class="mb-2 text-2xl font-bold">Kyle's Chocolate Chip Cookies</h2>

<div class="bg-slate-50 border border-slate-200 rounded-md md:p-8 p-4 mb-4">
	<h3 class="mb-4 text-3xl font-bold">Jump To</h3>

	<div>
		<ol class="list-disc pl-6">
			<li><a class="text-blue-500" href="#ingredients">Ingredients</a></li>
			<li><a class="text-blue-500" href="#instructions">Instructions</a></li>
			<li><a class="text-blue-500" href="#reheating">Reheating</a></li>
		</ol>
	</div>
</div>

<div class="bg-slate-50 border border-slate-200 rounded-md mb-4">
	<RecipeTime prepTimeMinutes={recipe.prepTimeMinutes} cookTimeMinutes={recipe.cookTimeMinutes} />
</div>

<div class="bg-slate-50 scroll-mt-16 border border-slate-200 rounded-md md:p-8 p-4 mb-4" id="ingredients">
	<IngredientsList ingredients={recipe.ingredients} />
</div>

<div class="bg-slate-50 scroll-mt-16 border border-slate-200 rounded-md md:p-8 p-4 mb-4" id="instructions">
	<StepsList steps={recipe.steps} />

	<RecipeNote>
		<div class="font-bold text-xl border-b-2 mb-2">
			Baking Notes
		</div>

		<ol class="list-disc pl-6">
			<li>
				<span class="font-bold">These steps are for baking cookies that yield a soft, chewy center.</span>
				If you don't like that, you will need to adjust times and temperatures a bit.
			</li>
			<li>
				<span class="font-bold">If you are consistently seeing the bottoms burned</span> with the middle not baked enough, try moving the baking rack higher up in the oven.
				In most ovens, the bottom is hotter than the top.
			</li>
		</ol>
	</RecipeNote>
</div>

<div class="bg-slate-50 border border-slate-200 rounded-md md:p-8 p-4 mb-4">
	<h3 class="mb-4 text-3xl font-bold scroll-mt-16" id="reheating">Reheating</h3>

	<p class="my-2">
		These cookies will harden once cooled. Some people like that. If you prefer them chewier, there are two ways to quickly re-heat them:
	</p>

	<ol class="list-disc pl-6">
		<li>
			<span class="font-bold">(Toaster) Oven - recommended:</span>
			Place the cookies on a baking sheet. Sprinkle cookies with a few drops of water. Bake in the oven at 350 degrees for 2-3 minutes.
		</li>
		<li>
			<span class="font-bold">Microwave:</span>
			Place the cookies on a plate. Sprinkle cookies with a few drops of water. Nuke in microwave for ~10 seconds.</li>
	</ol>
</div>
