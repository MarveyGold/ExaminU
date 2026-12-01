<!-- src/routes/+layout.svelte -->
<script lang="ts">
  import { App, Block } from "konsta/svelte";
  let { children } = $props();
</script>

<App theme="ios">
  <svelte:boundary>
    {@render children()}

    {#snippet pending()}
      <Block>Loading…</Block>
    {/snippet}

    {#snippet failed(error, reset)}
      <Block>
        <p>Something went wrong: {String(error)}</p>
        <button onclick={reset}>Retry</button>
      </Block>
    {/snippet}
  </svelte:boundary>
</App>
