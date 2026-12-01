<script lang="ts">
  import { page } from "$app/state";
  import { Navbar, Block, Chip } from "konsta/svelte";
  import { getPost } from "#lib/blog/blog.remote.ts";

  const post = $derived(await getPost(page.params.slug!));
</script>

<svelte:head>
  <title>{post.title} | ExaminU</title>
  <meta name="description" content={post.excerpt || post.title} />
</svelte:head>

<Navbar title="ExaminU Blog" />

<Block class="text-white">
  <a href="/blog" class="text-sm no-underline">← All posts</a>

  <h1 class="mt-2 text-2xl font-bold">{post.title}</h1>

  <p class="mt-1 text-sm opacity-70">
    {post.publishedAt?.toLocaleDateString("en-NG", { dateStyle: "medium" })}
  </p>

  <div class="mt-2 flex flex-wrap gap-1">
    {#each post.tags as tag}<Chip>{tag}</Chip>{/each}
  </div>

  <article class="prose mt-4 max-w-none">
    {@html post.html}
  </article>
</Block>
