<script>
  // import Counter from './lib/Counter.svelte'
  import CoverPage from './lib/CoverPage.svelte';
  import Page from './lib/Page.svelte';

  let currentPage = "cover"

  function goToPage() {
    currentPage = 'form';
  }
</script>

<main>
  {#if currentPage === 'cover'}
    <CoverPage on:proceed={goToPage} />
  {:else if currentPage === 'form'}
    <Page />
  {/if}
</main>

<style>

</style>



