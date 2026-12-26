<script lang="ts">
  import { FileIcon, FolderIcon, XIcon } from "phosphor-svelte";

  type Props = {
    name: string;
    path: string;
    type: "file" | "folder";
    onclick: () => void;
    onremove: () => void;
  };

  let { name, path, type, onclick, onremove }: Props = $props();

  const Icon = $derived(type === "folder" ? FolderIcon : FileIcon);
</script>

<div class="flex items-center gap-3 w-full py-3">
  <button
    type="button"
    class="flex min-w-0 flex-1 items-center gap-4 text-left cursor-pointer"
    onclick={onclick}
  >
    <Icon size={30} class="shrink-0 text-accent" />
    <div class="flex min-w-0 flex-col">
      <span class="truncate text-base font-medium">{name}</span>
      <span class="truncate text-sm text-muted-foreground">{path}</span>
    </div>
  </button>

  <button
    type="button"
    aria-label="Remove from history"
    onclick={onremove}
    class="shrink-0"
  >
    <XIcon size={16} class="text-secondary-foreground cursor-pointer" />
  </button>
</div>