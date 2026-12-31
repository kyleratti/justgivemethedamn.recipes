<script lang="ts">
	import Footer from "$components/Footer.svelte";
	import Header from "$components/Header.svelte";
	import "../app.css";
</script>

<div class="min-h-screen bg-gray-100 text-slate-800">
	<div class="mx-auto max-w-5xl">
		<Header />

		<section class="mt-2 p-2 md:p-4">
			<div class="mx-auto w-full lg:max-w-(--breakpoint-md)">
				<slot />
			</div>
		</section>

		<Footer />
	</div>
</div>
