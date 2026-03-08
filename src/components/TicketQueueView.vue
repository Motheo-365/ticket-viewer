<!-- u24666981 Motheo Morena -->
<template>
  <div>
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Priority</th>
          <th>Message</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="ticket in tickets" :key="ticket.id">
          <td>{{ ticket.id }}</td>
          <td>{{ ticket.priority }}</td>
          <td>{{ ticket.summary }}</td>
          <td>
            <DeleteTicket @delete="$emit('deleteTicket', ticket.id)" />
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
  import DeleteTicket from './DeleteTicket.vue'

  export default {
    props: {
      tickets: {
        type: Array,
        required: true
      }
    },
    components: {
      DeleteTicket
    },
    mounted() {
      console.log('initial tickets:', this.tickets);
    },
    watch: {
      tickets(newTickets) {
        console.log('tickets updated:', newTickets);
      }
    }
  }
</script>

<style scoped>
    * {
        color: black;
    }
    
    table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 20px;
    }

    th {
        background-color: #2c3e50;
        color: white;
        padding: 10px;
        text-align: left;
    }

    td {
        padding: 10px;
        border-bottom: 1px solid #ddd;
    }

    tr:hover {
        background-color: #f5f5f5;
    }
</style>