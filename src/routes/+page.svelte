<script lang="ts">
  import {
    CompassIcon,
    FileIcon,
    FilePlusIcon,
    FolderIcon,
    FolderOpenIcon,
  } from "phosphor-svelte";
  import WelcomeAction from "$lib/components/welcome-action.svelte";
  import RecentItem from "$lib/components/recent-item.svelte";
</script>

<main
  class="bg-background w-full h-screen flex items-center justify-center p-3"
>
  <div class="flex flex-col w-[70%] h-[80%] py-5">

    <header class="flex items-center w-auto gap-2.5 mb-20">
      <CompassIcon size={48} weight="regular" class="text-accent mb-0.5" />
      <h1 class="text-foreground text-5xl font-serif">ScoutPad</h1>
    </header>

    <div class="flex p-2.5">

        <section class="w-[50%] flex flex-col gap-1">
          <p class="text-foreground text-xl mb-2">Get Started</p>
          <WelcomeAction label="New File" icon={FilePlusIcon} />
          <WelcomeAction label="Open File" icon={FileIcon} />
          <WelcomeAction label="Open Folder" icon={FolderOpenIcon} />
        </section>

        <section class="w-[50%] flex flex-col">
          <p class="text-foreground text-xl mb-2">Recent</p>
          <RecentItem name="Messaging-API" path="~/Documents/Messaging-API" type="folder" onclick={() => {}} onremove={() => {}} />
          <RecentItem name="README.md" path="~/Documents/My-Notes" type="file" onclick={() => {}} onremove={() => {}} />
          <RecentItem name="Notepad" path="~/Documents/Notepad" type="folder" onclick={() => {}} onremove={() => {}} />
          <RecentItem name="ScoutPad" path="~/Documents/ScoutPad" type="folder" onclick={() => {}} onremove={() => {}} />
          <RecentItem name="main.cpp" path="~/Documents/http-server" type="file" onclick={() => {}} onremove={() => {}} />

        </section>

    </div>

  </div>
</main>
