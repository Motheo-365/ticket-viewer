<!-- u24666981 Motheo Morena -->
<template>
  <h1> Ticket Viewer </h1>
  <div class = "Ticket">
    <TicketInput @ticketAdded="addTicket" />

    <TicketQueueView
      :tickets="sortedTickets"
      @deleteTicket="removeTicket"
    />
  </div>
</template>

<script>
  import TicketInput from './components/TicketInput.vue'
  import TicketQueueView from './components/TicketQueueView.vue'

  export default {
    components: { TicketInput, TicketQueueView },

    data() {
      return {
        tickets: [],
        nextId: 1
      }
    },

    computed: {
      sortedTickets() {
        return [...this.tickets].sort((a, b) => a.id - b.id)
      }
    },

    methods: {
      addTicket(ticket) {
        const newTicket = {
          id: this.nextId++,
          summary: ticket.summary,
          priority: ticket.priority
        }
        this.tickets.push(newTicket)
      },

      removeTicket(id) {
        this.tickets = this.tickets.filter(ticket => ticket.id !== id)
      }
    }
  }
</script>

<style>
  h1 {
    position: relative;
    top: -8rem;
    left: 12rem;
    text-align: center;
    color: black;
  }

  .Ticket {
    display: block;
    transform: translateX(-15vw);
  }
</style>