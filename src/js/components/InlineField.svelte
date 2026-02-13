<script lang="ts">
  let { label, value = $bindable(), type = "text" } = $props<{label: string; value: string; type?: "text" | "email" | "textarea"; }>();

  let isEditing: boolean = $state(false);
  let originalValue: string = value;
  let buttonRef: HTMLElement | null = null;

  const startEdit = () => {
    isEditing = true;
    originalValue = value;
  }

  const commitEdit = () => {
    isEditing = false;
    buttonRef?.focus();
  }

  const cancelEdit = () => {
    isEditing = false;
    value = originalValue;
    buttonRef?.focus();
  }

  const onInputKeydown = (e: KeyboardEvent) => {
    if (e.key === "Enter" && type !== "textarea") {
      e.preventDefault();
      commitEdit();
    }
    if (e.key === "Escape") {
      e.preventDefault();
      cancelEdit();
    }
  }
</script>


<div class="field">
  <div class="label">{label}</div>
  {#if isEditing}
    {#if type === "textarea"}
    <textarea
      bind:value
      onblur={commitEdit}
      onkeydown={onInputKeydown}
      autofocus
    />
    {:else}
      <input
        {type}
        bind:value
        onblur={commitEdit}
        onkeydown={onInputKeydown}
        autofocus
      />
    {/if}
  {:else}
    <button 
      class="value" 
      onclick={startEdit} 
      aria-label="Edit {label}"
      bind:this={buttonRef}
    >
      {value}
    </button>
  {/if}
</div>

<style>
  .field {
    margin-bottom: 1rem;
  }
  .label {
    font-size: 0.75rem;
    color: #666;
  }
  .value {
    cursor: pointer;
    padding: 0.25rem 0.5rem;
  }
  .value:hover {
    background: #f5f5f5;
  }
</style>