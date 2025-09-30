<script lang="ts">
  import { pb } from '$lib/pocketbase';
  import { goto } from '$app/navigation';

  
  let loginEmail = "";
  let loginPassword = "";
  let loginError = "";
</script>

<div class="homepage">
  
  <h1>Robins Produktivitätsseite</h1>

  
  <a href="/register">
    <button>Zur Registrierung</button>
  </a>

  
  <div class="login">
    <h2>Login</h2>
    <form on:submit|preventDefault={async () => {
      try {
        await pb.collection('users').authWithPassword(loginEmail, loginPassword);
        loginError = "";
        goto("/tasks/list-on-mount"); 
      } catch (err) {
        console.error(err);
        loginError = "Login fehlgeschlagen. Bitte Email und Passwort prüfen.";
      }
    }}>
      <div>
        <input type="email" placeholder="Email" bind:value={loginEmail} required />
      </div>
      <div>
        <input type="password" placeholder="Passwort" bind:value={loginPassword} required />
      </div>
      <button type="submit" disabled={!loginEmail || !loginPassword}>Login</button>
    </form>
    {#if loginError}
      <p style="color: red;">{loginError}</p>
    {/if}
  </div>
</div>

<style>
  .homepage {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: 100vh; 
    text-align: center;
    gap: 20px;
  }

  button {
    padding: 10px 20px;
    font-size: 1rem;
    cursor: pointer;
  }

  .login {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 20px;
    text-align: center;
  }

  .login input {
    padding: 8px;
    font-size: 1rem;
    width: 200px;
  }

  .login button {
    padding: 8px 16px;
    font-size: 1rem;
    cursor: pointer;
  }
</style>
