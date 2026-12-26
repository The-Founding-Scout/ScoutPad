<script lang="ts">
  import type { Component } from "svelte";

  type Props = {
    label: string;
    icon: Component;
    uri?: string;
    onclick?: () => void;
  };

  let { label, icon: Icon, uri, onclick }: Props = $props();

</script>

{#if uri}
  <a href={uri} class="no-underline text-accent flex items-center gap-3 cursor-pointer hover:text-foreground font-medium">
    <Icon size={18} />
    <span class="text-lg">{label}</span>
  </a>
{:else}
  <button type="button" onclick={onclick} class="no-underline text-accent flex items-center gap-3 cursor-pointer hover:text-foreground font-medium">
    <Icon size={18} />
    <span class="text-lg" >{label}</span>
  </button>
{/if}