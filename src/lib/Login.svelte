<script lang="ts">
  const loginHandler = () => {
    console.log('Log In button clicked');
  }
</script>

<form class="login-form" onsubmit={loginHandler}>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>
  <label for="password">Password:</label>
  <input type="password" id="password" name="password" minlength="6" required>
  <button type="submit" class="login-button">Log In</button>
</form>

<style>
  .login-form {
    display: flex;
    flex-direction: column;

    padding: 10px;
    border: solid 1px black;
    border-radius: 10px;
  }

  .login-button {
    margin-top: 10px;
    border: none;
    &:hover {
      background-color: color-mix(in oklch, white 40%, black);
      color: white;
    }
  }
</style>