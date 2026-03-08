<!-- u24666981 Motheo Morena -->
<template>
  <div class="ticket">
  </div>
</template>

<script>
    export default {
        props: {
           //Tickets come from TicketInput
            ticket: {
                type: Object,
                required: true,
                validator(value) {
                    return value && typeof value.summary === 'string' && typeof value.priority === 'string';
                }
            }
        }
    };
</script>

<style scoped>
    .ticket {
        color: white;
        padding: 10px;
        margin: 5px 0;
        border: 1px solid paleturquoise;
        border-radius: 5px;
        background-color: white;
        font-size: 18px;
    }
</style>