<template>
  <div class="dashboard">
    <h2>Welcome to the Dashboard</h2>
    <p>You are logged in.</p>
    <button
      type="button"
      @click.once="logout"
      @keyup.enter="logout"
      @mouseover="handleHover"
      aria-label="Logout"
    >
      Logout
    </button>
  </div>
</template>

<script>
export default {
  name: 'UserDashboard',
  emits: ['logout'],
  methods: {
    logout() {
      this.$emit('logout');
    },
    handleHover() {
      console.log('Button hovered');
    }
  }
};
</script>

<style scoped>
.dashboard {
  text-align: center;
}
</style>
