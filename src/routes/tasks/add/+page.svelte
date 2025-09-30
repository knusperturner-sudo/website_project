<script lang="ts">
  import { pb } from '$lib/pocketbase';
  import { onMount } from 'svelte';

  // Eingabefeld
  let text = "";

  // Liste der Tasks
  type Task = {
    id: string;
    task: string;
    created: string;
  };

  let tasks: Task[] = [];

  // Task erstellen
  async function createTask(e: Event) {
    e.preventDefault(); // Formular soll nicht Seite neuladen
    if (!text) return;
    await pb.collection('tasks').create({ task: text });
    text = ""; // Eingabe leeren
  }

  // Tasks beim Laden holen + auf Änderungen lauschen
  onMount(async () => {
    // Initial laden
    tasks = await pb.collection('tasks').getFullList<Task>({ sort: '-created' });

    // Live-Updates abonnieren
    const unsubscribe = pb.collection('tasks').subscribe<Task>('*', async () => {
      tasks = await pb.collection('tasks').getFullList<Task>({ sort: '-created' });
    });

    // Cleanup bei Verlassen der Seite
    return () => unsubscribe();
  });
</script>

<div>
  <form on:submit|preventDefault={createTask}>
    <input
      type="text"
      placeholder="What needs to be done?"
      bind:value={text}
    />
    <button type="submit" disabled={!text}>Add Todo</button>
  </form>

  <ul>
    {#each tasks as task}
      <li>{task.task}</li>
    {/each}
  </ul>
</div>
