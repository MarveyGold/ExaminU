<script lang="ts">
  import { Navbar, List, ListItem, Button, Block, Page } from "konsta/svelte";
  import { getAdminPosts, deletePost } from "#lib/blog/admin.remote.ts";

  const posts = $derived(await getAdminPosts());

  async function remove(id: string) {
    if (!confirm("Delete this post?")) return;
    await deletePost(id);
    await getAdminPosts().refresh();
  }
</script>

<Page>
  <Navbar title="Blog posts" />

  <Block>
    <Button href="/me/admin/blog/new">New post</Button>
  </Block>

  <List strong inset>
    {#each posts as post (post.id)}
      <ListItem
        link
        href="/me/admin/blog/{post.id}"
        title={post.title}
        subtitle={post.status}
        after={post.slug}
      />
    {:else}
      <ListItem title="No posts yet" />
    {/each}
  </List>

  <Block>
    {#each posts as post (post.id)}
      <Button small outline class="mb-2" onclick={() => remove(post.id)}>
        Delete {post.title}
      </Button>
    {/each}
  </Block>
</Page>
