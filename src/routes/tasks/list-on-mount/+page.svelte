<script lang="ts">
  import { pb } from '$lib/pocketbase';
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  import CommunityFeed from '$lib/CommunityFeed.svelte';

  type Task = {
    id: string;
    task: string;
    done: boolean;
    user: string;
    created: string;
  };

  let tasks: Task[] = [];
  let newTask = "";
  let currentUser = pb.authStore.model;

  async function loadTasks() {
    if (!currentUser) return;
    tasks = await pb.collection('tasks').getFullList<Task>({
      filter: `user="${currentUser.id}"`,
      sort: '-created'
    });
  }

  async function addTask() {
    if (!newTask || !currentUser) return;
    await pb.collection('tasks').create({
      task: newTask,
      done: false,
      user: currentUser.id
    });
    newTask = "";
    await loadTasks();
  }

  async function deleteTask(id: string) {
    await pb.collection('tasks').delete(id);
    await loadTasks();
  }

  async function toggleDone(task: Task) {
    await pb.collection('tasks').update(task.id, {
      done: !task.done
    });
    await loadTasks();

    const showTaskName = confirm(`Möchtest du den Task "${task.task}" im Community-Feed zeigen?`);

    let messageText = showTaskName
      ? `${currentUser.name} hat den Task "${task.task}" erledigt`
      : `${currentUser.name} hat gerade einen Task erledigt`;

    await pb.collection('community_messages').create({
      user: currentUser.id,
      text: messageText
    });
  }

  async function logout() {
    await pb.authStore.clear();
    goto('/'); // zurück zur Homepage
  }

  onMount(async () => {
    currentUser = pb.authStore.model;
    await loadTasks();

    const unsubscribe = pb.collection('tasks').subscribe('*', async () => {
      await loadTasks();
    });

    return () => unsubscribe();
  });
</script>

<div class="container">
  <h1>Meine Tasks</h1>

  <div class="buttons">
    <button on:click={logout}>Abmelden</button>
  </div>

  <div class="add-task">
    <input type="text" placeholder="Neue Aufgabe..." bind:value={newTask} />
    <button on:click={addTask} disabled={!newTask}>Hinzufügen</button>
  </div>

  <ul>
    {#each tasks as task}
      <li class:done={task.done}>
        <input type="checkbox" checked={task.done} on:change={() => toggleDone(task)} />
        {task.task}
        <button on:click={() => deleteTask(task.id)}>Löschen</button>
      </li>
    {/each}
  </ul>

  <CommunityFeed />
</div>

<style>
  .container {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    gap: 20px;
    padding-top: 50px;
  }

  .buttons {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
  }

  .buttons button {
    padding: 6px 12px;
    cursor: pointer;
  }

  .add-task {
    display: flex;
    gap: 10px;
  }

  .add-task input {
    padding: 8px;
    font-size: 1rem;
    width: 250px;
  }

  .add-task button {
    padding: 8px 16px;
    font-size: 1rem;
    cursor: pointer;
  }

  ul {
    list-style: none;
    padding: 0;
    width: 350px;
  }

  li {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 10px;
    padding: 5px 10px;
    border: 1px solid #ccc;
    border-radius: 6px;
  }

  li.done {
    text-decoration: line-through;
    color: gray;
  }

  li button {
    cursor: pointer;
  }
</style>
