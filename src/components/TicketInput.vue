<!-- u24666981 Motheo Morena -->
<template>
  <div class="form-grid">

    <!-- Priority on the left -->
    <select v-model="priority" id="dropDown">
      <option>Low</option>
      <option>Medium</option>
      <option>High</option>
    </select>

    <!-- Large textarea on the right -->
    <textarea
      id="input"
      v-model="issue"
      placeholder="Input for ticket issue/summary"
      @focus="isFocused = true"
      @blur="checkInput"
      :class="inputClass">
    </textarea>

    <!-- Button under textarea -->
    <button 
      class="add-btn"
      @click="submitTicket"
      :disabled="isDisabled">
      +
    </button>

  </div>
</template>

<script>
    export default {
        data () {
            return {
                issue: "",
                priority: "Low",
                isFocused: false
            };
        },

        computed: {
            inputClass() {
                if (!this.isFocused) return "";
                return this.issue.length < 4 ? "glowRed" : "glowGreen";
            },

            isDisabled() {
                return this.issue.length < 4;
            }
        },

        methods: {
            checkInput() {
                if (this.issue.length === 0) {
                    this.isFocused = false;
                }
            },

            submitTicket() {
                //Check for length of Input
                if (this.issue.length >= 4) {
                    this.$emit("ticketAdded", {
                        summary: this.issue,
                        priority: this.priority
                    });

                    // reset fields
                    this.issue = "";
                    this.priority = "Low";
                    this.isFocused = false;
                }
            }
        }
    };
</script>

<style scoped>
    .form-grid {
        display: grid;
        grid-template-columns: 180px 1fr;
        grid-template-rows: auto auto;
        column-gap: 1.5rem;
        row-gap: 1rem;
        align-items: start;
    }

    /*Place at top left */
    #dropDown {
        height: 50px;
        font-size: 1rem;
        border-radius: 10px;
    }

    /* Place at top right */
    #input {
        height: 150px;
        resize: none;
        padding: 0.8rem;
        font-size: 1rem;
        border-radius: 10px;
    }

    /* BPlace under text area box */
    .add-btn {
        grid-column: 2;        /* align under textarea */
        justify-self: end;     /* push to right */
        width: 50px;
        height: 40px;
        font-size: 1.5rem;
        border-radius: 10px;
    }

    /* Glow states */
    .glowRed {
        box-shadow: 0 0 15px red;
    }

    .glowGreen {
        box-shadow: 0 0 15px green;
    }

    button:disabled {
        background-color: grey;
        cursor: not-allowed;
    }
</style>