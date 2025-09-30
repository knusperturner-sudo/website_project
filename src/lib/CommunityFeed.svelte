<script lang="ts">
  import { pb } from '$lib/pocketbase';
  import { onMount } from 'svelte';

  type CommunityMessage = {
    id: string;
    text: string;
    created: string;
  };

  let currentUser = pb.authStore.model;
  let messages: CommunityMessage[] = [];
  let newMessage = "";

  export let clearMessages: () => void;

  clearMessages = () => {
    messages = [];
  };

  async function loadMessages() {
    const { items } = await pb.collection('community_messages').getList<CommunityMessage>(1, 100, {
      sort: '-created'
    });

    messages = items.map(msg => ({
      id: msg.id,
      text: msg.text,
      created: msg.created
    }));
  }

  async function sendMessage() {
    if (!newMessage) return;

    const textWithName = `${currentUser.name}: ${newMessage}`;

    const createdMsg = await pb.collection('community_messages').create({
      user: currentUser.id,
      text: textWithName
    });

    messages = [
      ...messages,
      { id: createdMsg.id, text: textWithName, created: createdMsg.created }
    ];

    newMessage = "";
  }

  onMount(async () => {
    await loadMessages();

    pb.collection('community_messages').subscribe('*', async () => {
      await loadMessages();
    });
  });
</script>

<div class="community">
  <h2>Community-Aktivität</h2>
  <ul>
    {#each messages as msg}
      <li>{msg.text}</li>
    {/each}
  </ul>
  <div class="chat">
    <input type="text" placeholder="Nachricht schreiben..." bind:value={newMessage} />
    <button on:click={sendMessage} disabled={!newMessage}>Senden</button>
  </div>
</div>

<style>
  .community {
    width: 400px;
    border: 1px solid #aaa;
    border-radius: 8px;
    padding: 10px;
    text-align: left;
    margin-top: 30px;
  }

  .community ul {
    max-height: 200px;
    overflow-y: auto;
    padding-left: 20px;
    margin-bottom: 10px;
  }

  .chat {
    display: flex;
    gap: 10px;
  }

  .chat input {
    flex: 1;
    padding: 6px;
  }

  .chat button {
    padding: 6px 12px;
    cursor: pointer;
  }
</style>
