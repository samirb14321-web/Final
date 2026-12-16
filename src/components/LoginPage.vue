
<template>
<h1> Caridnals Bookstore </h1>
  <div class="container">
    <h2>Login Box</h2>

    <form @submit.prevent="login">
      <div>
        <label>Password:</label>
        <input
          type="password"
          v-model="password"
          placeholder="Enter your password"
          required
        />
      </div>

      <button type="submit" :disabled="loading">
        {{ loading ? 'Logging in...' : 'Login' }}
      </button>
    </form>

    <p v-if="errorMessage" class="error">
      {{ errorMessage }}
    </p>
  </div>
</template>

<script>
export default {
  name: 'LoginPage',

  data() {
    return {
      password: '',
      errorMessage: '',
      loading: false
    };
  },

  methods: {
    async login() {
      this.loading = true;
      this.errorMessage = '';

      try {
        const res = await fetch("https://final-n027.onrender.com/api", {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            password: this.password
          })
        });

        if (!res.ok) {
          const error = await res.json();
          this.errorMessage =
            error.message || 'Incorrect password. Try again.';
          return;
        }

        const data = await res.json();

        this.$emit('login-success', data.books);

      } catch (error) {
        this.errorMessage = 'Unable to connect to the server.';
        console.error(error);

      } finally {
        this.loading = false;
      }
    }
  }
};
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 50px auto;
  border: 2px solid black;
  border-radius: 5px;
  padding: 30px;
}

input {
  width: 100%;
  padding: 10px;
  margin: 10px 0;
}

button {
  width: 100%;
  padding: 10px;
  background: green;
  color: white;
  border: none;
  cursor: pointer;
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.error {
  color: red;
  margin-top: 10px;
}
</style>

