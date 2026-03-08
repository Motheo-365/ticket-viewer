<!-- u24666981 Motheo Morena -->
<template>
  <button class="delete-btn" @click="$emit('delete')">
    🗑
  </button>
</template>

<script>
  export default {
    name: "DeleteTicket"
  }
</script>

<style scoped>
  .delete-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 18px;
  }

  .delete-btn:hover {
    transform: scale(1.2);
  }
</style>