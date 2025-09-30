<script lang="ts">
  import { pb } from '$lib/pocketbase';
  import { goto } from '$app/navigation';

  let name = "";
  let email = "";
  let password = "";
  let errorMessage = "";

  async function registerUser() {
    try {
      // PocketBase User erstellen
      const user = await pb.collection('users').create({
        name,
        email,
        password,
        passwordConfirm: password  // PocketBase verlangt passwordConfirm
      });

      console.log("User erstellt:", user);
      // Nach Registrierung z. B. zur Homepage weiterleiten
      goto("/");
    } catch (error) {
      console.error(error);
      errorMessage = "Registrierung fehlgeschlagen!";
    }
  }
</script>

<h1>Registrierung</h1>

<form on:submit|preventDefault={registerUser}>
  <div>
    <label>Name:</label>
    <input type="text" placeholder="Dein Name" bind:value={name} required />
  </div>
  <div>
    <label>Email:</label>
    <input type="email" placeholder="Email" bind:value={email} required />
  </div>
  <div>
    <label>Passwort:</label>
    <input type="password" placeholder="Passwort" bind:value={password} required />
  </div>
  <button type="submit" disabled={!name || !email || !password}>Registrieren</button>
</form>

{#if errorMessage}
  <p style="color: red;">{errorMessage}</p>
{/if}

<style>
  form {
    display: flex;
    flex-direction: column;
    gap: 10px;
    max-width: 400px;
    margin: 20px auto;
  }

  label {
    font-weight: bold;
  }

  input {
    padding: 8px;
    font-size: 1rem;
  }

  button {
    padding: 10px;
    font-size: 1rem;
    cursor: pointer;
  }
</style>
