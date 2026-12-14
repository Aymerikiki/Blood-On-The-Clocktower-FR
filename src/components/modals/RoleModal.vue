<template>
  <Modal v-if="modals.role && availableRoles.length" @close="close">
    <h3 v-if="!pendingDrunkRole">
      Choisir un personnage pour
      {{
        playerIndex >= 0 && players.length
          ? players[playerIndex].name
          : "les bluffs"
      }}
    </h3>
    <h3 v-else>Le Bourré croit être…</h3>
    <div
      class="drunk-settings"
      v-if="currentPlayer && currentPlayer.role.id === 'drunk' && !pendingDrunkRole"
    >
      <p>
        Personnage montré au joueur :
        <strong>{{ currentPlayer.shownRole.name || "pas encore choisi" }}</strong>
      </p>
      <button type="button" class="button" @click="startDrunkBelief(currentPlayer.role)">
        Choisir son personnage supposé
      </button>
    </div>
    <button
      v-if="pendingDrunkRole"
      type="button"
      class="button back-button"
      @click="pendingDrunkRole = null"
    >
      Retour aux rôles
    </button>
    <ul
      class="tokens"
      v-if="!pendingDrunkRole && (tab === 'editionRoles' || !otherTravelers.size)"
    >
      <li
        v-for="role in availableRoles"
        :class="[role.team]"
        :key="role.id"
        @click="setRole(role)"
      >
        <Token :role="role" />
      </li>
    </ul>
    <ul class="tokens" v-if="!pendingDrunkRole && tab === 'otherTravelers' && otherTravelers.size">
      <li
        v-for="role in otherTravelers.values()"
        :class="[role.team]"
        :key="role.id"
        @click="setRole(role)"
      >
        <Token :role="role" />
      </li>
    </ul>
    <ul class="tokens" v-if="pendingDrunkRole">
      <li
        v-for="role in townsfolkRoles"
        :class="[role.team]"
        :key="role.id"
        @click="setDrunkBelief(role)"
      >
        <Token :role="role" />
      </li>
    </ul>
    <div
      class="button-group"
      v-if="!pendingDrunkRole && playerIndex >= 0 && otherTravelers.size && !session.isSpectator"
    >
      <span
        class="button"
        :class="{ townsfolk: tab === 'editionRoles' }"
        @click="tab = 'editionRoles'"
        >Personnages du script</span
      >
      <span
        class="button"
        :class="{ townsfolk: tab === 'otherTravelers' }"
        @click="tab = 'otherTravelers'"
        >Autres Voyageurs</span
      >
    </div>
  </Modal>
</template>

<script>
import { mapMutations, mapState } from "vuex";
import Modal from "./Modal";
import Token from "../Token";

export default {
  components: { Token, Modal },
  props: ["playerIndex"],
  computed: {
    currentPlayer() {
      return this.playerIndex >= 0 ? this.players[this.playerIndex] : null;
    },
    townsfolkRoles() {
      return [...this.roles.values()].filter(
        role =>
          role.team === "townsfolk" &&
          !this.players.some(
            player => player !== this.currentPlayer && player.role.id === role.id
          )
      );
    },
    availableRoles() {
      const availableRoles = [];
      const players = this.$store.state.players.players;
      this.$store.state.roles.forEach(role => {
        // don't show bluff roles that are already assigned to players
        if (
          this.playerIndex >= 0 ||
          (this.playerIndex < 0 &&
            !players.some(player => player.role.id === role.id))
        ) {
          availableRoles.push(role);
        }
      });
      availableRoles.push({});
      return availableRoles;
    },
    ...mapState(["modals", "roles", "session"]),
    ...mapState("players", ["players"]),
    ...mapState(["otherTravelers"])
  },
  data() {
    return {
      tab: "editionRoles",
      pendingDrunkRole: null
    };
  },
  methods: {
    setRole(role) {
      if (this.playerIndex < 0) {
        // assign to bluff slot (index < 0)
        this.$store.commit("players/setBluff", {
          index: this.playerIndex * -1 - 1,
          role
        });
      } else {
        if (this.session.isSpectator) return;
        if (role.id === "drunk" && !this.session.isSpectator) {
          this.startDrunkBelief(role);
          return;
        }
        // assign to player
        const player = this.$store.state.players.players[this.playerIndex];
        this.$store.commit("players/update", {
          player,
          property: "role",
          value: role
        });
        this.$store.commit("players/update", {
          player,
          property: "shownRole",
          value: {}
        });
      }
      this.close();
    },
    startDrunkBelief(role) {
      this.pendingDrunkRole = role;
      this.tab = "drunkRole";
    },
    setDrunkBelief(role) {
      const player = this.currentPlayer;
      if (!player) return;
      if (this.session.areRolesRevealed) {
        this.$store.commit("session/setRolesRevealed", false);
      }
      this.$store.commit("players/update", {
        player,
        property: "shownRole",
        value: {}
      });
      this.$store.commit("players/update", {
        player,
        property: "role",
        value: this.pendingDrunkRole
      });
      this.$store.commit("players/update", {
        player,
        property: "shownRole",
        value: role
      });
      this.close();
    },
    close() {
      this.tab = "editionRoles";
      this.pendingDrunkRole = null;
      this.toggleModal("role");
    },
    ...mapMutations(["toggleModal"])
  }
};
</script>

<style scoped lang="scss">
@import "../../vars.scss";

ul.tokens li {
  border-radius: 50%;
  width: 6vw;
  margin: 1%;
  transition: transform 500ms ease;

  &.townsfolk {
    box-shadow: 0 0 10px $townsfolk, 0 0 10px #004cff;
  }
  &.outsider {
    box-shadow: 0 0 10px $outsider, 0 0 10px $outsider;
  }
  &.minion {
    box-shadow: 0 0 10px $minion, 0 0 10px $minion;
  }
  &.demon {
    box-shadow: 0 0 10px $demon, 0 0 10px $demon;
  }
  &.traveler {
    box-shadow: 0 0 10px $traveler, 0 0 10px $traveler;
  }
  &:hover {
    transform: scale(1.2);
    z-index: 10;
  }
}

#townsquare.spectator ul.tokens li.traveler {
  display: none;
}

.drunk-settings {
  margin: 8px auto 14px;
  text-align: center;
  p { margin: 4px 0 8px; }
}

.back-button { display: block; margin: 0 auto 10px; }
</style>
