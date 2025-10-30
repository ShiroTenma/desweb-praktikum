<template>
  <div class="login">
    <h2>Login</h2>
    <form @submit.prevent="handleLogin">
      <div>
        <label for="username">Username:</label>
        <input id="username" type="text" v-model.trim="username" required />
      </div>
      <div>
        <label for="password">Password:</label>
        <input id="password" type="password" v-model="password" required />
      </div>
      <button type="submit">Login</button>

      <!-- SOAL: tambahkan directive percabangan -->
      <p class="error" v-if="errorMessage">{{ errorMessage }}</p>
    </form>
  </div>
</template>

<script>
export default {
  name: 'UserLogin',
  data() {
    return {
      username: '',
      password: '',
      errorMessage: ''
    };
  },
  methods: {
    handleLogin() {
      // SOAL: cek jika user dan pass yang diinputkan adalah "admin"
      if (this.username === 'admin' && this.password === 'admin') {
        this.errorMessage = '';
        this.$emit('loginSuccess'); // Emit the event if login is successful
      } else {
        // SOAL: Definisikan kalimat "invalid user or pass" jika gagal login
        this.errorMessage = 'invalid user or pass';
      }
    }
  }
};
</script>

<style>
.error {
  color: red;
}
</style>
