<h1>Nice-School Login</h1>

<form method="POST">
  <input type="text" name="username" placeholder="Nom d'utilisateur"
         aria-label="Nom d'utilisateur" autocomplete="username" required>

  <input type="password" name="password" placeholder="Mot de passe"
         aria-label="Mot de passe" autocomplete="current-password" required>

  <button type="submit">Se connecter</button>
</form>

<style>
  h1 {
    margin-top: 2rem;
    font-size: clamp(1.75rem, 6vw, 2.5rem);
    font-weight: 900;
    text-align: center;
  }

  form {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    max-width: 320px;
    margin: 2rem auto;
    padding: 0 1rem;
  }

  input,
  button {
    padding: 0.75rem 1rem;
    border: none;
    border-radius: 8px;
    font: inherit;
  }

  button {
    background: #e775d0;
    color: white;
    font-weight: 800;
    cursor: pointer;
  }
</style>