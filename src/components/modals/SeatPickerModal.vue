<template>
  <Modal
    class="seat-picker"
    v-if="showSeatPicker"
    @close="dismissed = true"
  >
    <h3>Choisis ta place</h3>
    <p>
      Sélectionne ton nom dans la liste. Le Conteur t’attribuera ensuite ton personnage.
    </p>
    <div v-if="!players.length" class="empty-state">
      Le Conteur n’a pas encore créé de places.
    </div>
    <div v-else class="seat-list">
      <button
        v-for="(player, index) in players"
        :key="player.id || index"
        type="button"
        :disabled="!!player.id || pending"
        @click="claimSeat(index)"
      >
        <span>{{ player.name }}</span>
        <small>{{ player.id ? "Place prise" : pending ? "Connexion…" : "Prendre cette place" }}</small>
      </button>
    </div>
    <p class="hint">Tu pourras libérer ta place en touchant ton nom.</p>
  </Modal>
</template>

<script>
import { mapState } from "vuex";
import Modal from "./Modal";

export default {
  components: { Modal },
  data() {
    return {
      dismissed: false,
      pending: false
    };
  },
  computed: {
    showSeatPicker() {
      return (
        this.session.isSpectator &&
        this.session.sessionId &&
        !this.players.some(player => player.id === this.session.playerId) &&
        !this.dismissed
      );
    },
    ...mapState(["session"]),
    ...mapState("players", ["players"])
  },
  methods: {
    claimSeat(index) {
      if (this.pending || this.players[index].id) return;
      this.pending = true;
      this.$store.commit("session/claimSeat", index);
      window.setTimeout(() => {
        if (this.showSeatPicker) this.pending = false;
      }, 2500);
    }
  },
  watch: {
    "session.sessionId"() {
      this.dismissed = false;
      this.pending = false;
    }
  }
};
</script>

<style lang="scss" scoped>
.seat-picker .modal {
  width: min(460px, 92vw);
  max-width: 92vw;
  text-align: center;
}

h3 { margin: 0 42px 10px; }
p { color: rgba(245, 242, 234, 0.78); }

.seat-list {
  display: grid;
  gap: 8px;
  max-height: 55vh;
  overflow-y: auto;
  margin: 12px 0;
}

.seat-list button {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 11px 13px;
  border: 1px solid rgba(225, 190, 112, 0.4);
  border-radius: 11px;
  color: #f5f2ea;
  background: rgba(255, 255, 255, 0.06);
  font: inherit;
  text-align: left;
  cursor: pointer;
}

.seat-list button:hover:not(:disabled) {
  border-color: #e1be70;
  background: rgba(225, 190, 112, 0.14);
}

.seat-list button:disabled { opacity: 0.55; cursor: not-allowed; }
.seat-list small { color: #f1cf8b; }
.empty-state, .hint { font-size: 0.86rem; opacity: 0.7; }
</style>
