<script lang="ts">
  import {
    CompassIcon,
    FileIcon,
    FilePlusIcon,
    FolderIcon,
    FolderOpenIcon,
    WindIcon,
  } from "phosphor-svelte";
  import WelcomeAction from "$lib/components/welcome-action.svelte";
  import RecentItem from "$lib/components/recent-item.svelte";

  type RecentItemData = {
    name: string;
    path: string;
    type: "file" | "folder";
  };

  let recentItems: RecentItemData[] = [
    // {
    //   name: "Messaging-API",
    //   path: "~/Documents/Messaging-API",
    //   type: "folder",
    // },
    // {
    //   name: "README.md",
    //   path: "~/Documents/My-Notes",
    //   type: "file",
    // },
    // {
    //   name: "Notepad",
    //   path: "~/Documents/Notepad",
    //   type: "folder",
    // },
    // {
    //   name: "ScoutPad",
    //   path: "~/Documents/ScoutPad",
    //   type: "folder",
    // },
    // {
    //   name: "main.cpp",
    //   path: "~/Documents/http-server",
    //   type: "file",
    // },
  ];
</script>

<main
  class="select-none bg-background w-full h-screen flex items-center justify-center p-3"
>
  <div class="flex flex-col w-[70%] h-[80%] py-5">
    <header class="flex items-center w-auto gap-2.5 mb-15">
      <CompassIcon size={48} weight="regular" class="text-accent mb-0.5" />
      <h1 class="text-foreground text-5xl font-serif">ScoutPad</h1>
    </header>

    <div class="flex p-2.5">
      <section class="w-[50%] flex flex-col gap-1">
        <p class="text-foreground text-xl mb-2 font-bold">Get Started</p>
        <WelcomeAction label="New File" icon={FilePlusIcon} />
        <WelcomeAction label="Open File" icon={FileIcon} />
        <WelcomeAction label="Open Folder" icon={FolderOpenIcon} />
      </section>

      <section class="w-[50%] flex flex-col">
        <p class="text-foreground text-xl mb-2 font-bold">Recent</p>
        {#if recentItems.length > 0}
          {#each recentItems as item (item.path)}
            <RecentItem {...item} onclick={() => {}} onremove={() => {}} />
          {/each}
        {:else}
          <div class="flex flex-col items-center py-12">
            <WindIcon size={48} class="text-accent" />
            <div class="flex flex-col items-center justify-center py-3">
              <p>No recent files or folders</p>
              <p class="text-sm text-muted-foreground">
                Files and folders you open will appear here.
              </p>
            </div>
          </div>
        {/if}
      </section>
    </div>
  </div>
</main>
