<script>
    import favicon from '#lib/assets/favicon.svg';
    import '#lib/styles/style.css';
    import Footer from '#lib/components/footer.svelte';

    let { children } = $props();
</script>

<svelte:head>
    <link rel="icon" href={favicon} />
</svelte:head>

<main>
	{@render children()}
</main>

<Footer />