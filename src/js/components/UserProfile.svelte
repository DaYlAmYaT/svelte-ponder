<script lang="ts">
  import InlineField from "./InlineField.svelte";
  import { useInlineEdit } from "./useInlineEdit.svelte.ts";
  
  async function saveProfile(updated: any) {
    // add a short delay to simulate server latency
    await new Promise((r) => setTimeout(r, 500));
    Object.assign(user, updated);
    console.log("Profile saved:", user);
  }

  const user = {
    name: "Jane Doe",
    email: "jane@example.com",
    bio: "Frontend developer who loves Svelte."
  };

  const edit = useInlineEdit(user, saveProfile);
</script>

<InlineField label="name" bind:value={edit.draft.name}/>
<InlineField label="email" bind:value={edit.draft.email}/>
<InlineField label="bio" bind:value={edit.draft.bio}/>

{#if edit.isDirty()}
  <button onclick={edit.save}>Save</button>
  <button onclick={edit.cancel}>Cancel</button>
{/if}