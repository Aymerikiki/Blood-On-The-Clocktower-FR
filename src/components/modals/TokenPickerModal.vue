<template>
  <Modal
    class="token-picker"
    v-if="modals.tokenPicker"
    @close="close"
  >
    <h3>{{ selectedRole ? "Jeton à montrer" : "Afficher un jeton" }}</h3>
    <p class="intro" v-if="!selectedRole">
      Choisissez un personnage pour afficher son jeton en grand. Cela ne l’attribue à personne.
    </p>

    <div v-if="selectedRole" class="token-preview">
      <button class="back-button" type="button" @click="selectedRole = null">
        ← Retour à la liste
      </button>
      <div class="large-token">
        <Token :role="selectedRole" />
      </div>
    </div>

    <template v-else>
      <label class="search-label">
        <span>Rechercher un personnage</span>
        <input v-model="search" type="search" placeholder="Ex. Empoisonneur" />
      </label>
      <div class="role-list">
        <section v-for="group in roleGroups" :key="group.team">
          <h4>{{ teamLabel(group.team) }}</h4>
          <div class="role-grid">
            <button
              v-for="role in group.roles"
              :key="role.id"
              class="role-choice"
              type="button"
              :title="role.name"
              @click="selectedRole = role"
            >
              <Token :role="role" />
              <span>{{ role.name }}</span>
            </button>
          </div>
        </section>
        <p v-if="!roleGroups.length" class="empty-state">
          Aucun personnage ne correspond à cette recherche.
        </p>
      </div>
    </template>
  </Modal>
</template>

<script>
import { mapMutations, mapState } from "vuex";
import Modal from "./Modal";
import Token from "../Token";

const TEAM_ORDER = ["townsfolk", "outsider", "minion", "demon", "traveler"];

export default {
  components: { Modal, Token },
  data() {
    return {
      search: "",
      selectedRole: null
    };
  },
  computed: {
    roleGroups() {
      const groups = {};
      [...this.roles.values(), ...this.otherTravelers.values()].forEach(role => {
        if (!groups[role.team]) groups[role.team] = [];
        groups[role.team].push(role);
      });
      const search = this.search.trim().toLocaleLowerCase();
      return TEAM_ORDER.filter(team => groups[team]).map(team => ({
        team,
        roles: groups[team]
          .filter(role => !search || role.name.toLocaleLowerCase().includes(search))
          .sort((a, b) => a.name.localeCompare(b.name, "fr"))
      })).filter(group => group.roles.length);
    },
    ...mapState(["modals", "roles", "otherTravelers"])
  },
  methods: {
    teamLabel(team) {
      return {
        townsfolk: "Villageois",
        outsider: "Étrangers",
        minion: "Sbires",
        demon: "Démons",
        traveler: "Voyageurs"
      }[team] || team;
    },
    close() {
      this.search = "";
      this.selectedRole = null;
      this.toggleModal("tokenPicker");
    },
    ...mapMutations(["toggleModal"])
  }
};
</script>

<style lang="scss" scoped>
.token-picker .modal {
  width: min(980px, 94vw);
  max-width: 94vw;
  max-height: 90vh;
  overflow-y: auto;
}

h3 {
  margin: 0 42px 12px;
  text-align: center;
}

.intro {
  margin: 0 auto 14px;
  max-width: 42rem;
  text-align: center;
  color: rgba(245, 242, 234, 0.72);
}

.search-label {
  display: grid;
  gap: 6px;
  margin: 0 auto 12px;
  width: min(420px, 100%);
  color: rgba(245, 242, 234, 0.78);
  font-size: 0.9rem;
}

.search-label input {
  box-sizing: border-box;
  width: 100%;
  padding: 9px 12px;
  border: 1px solid rgba(225, 190, 112, 0.55);
  border-radius: 10px;
  color: #f5f2ea;
  background: rgba(255, 255, 255, 0.08);
  font: inherit;
}

.role-list {
  max-height: 65vh;
  overflow-y: auto;
  padding: 0 4px;
}

section + section { margin-top: 12px; }

h4 {
  margin: 8px 0;
  padding-bottom: 5px;
  border-bottom: 1px solid rgba(225, 190, 112, 0.3);
}

.role-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(88px, 1fr));
  gap: 10px;
}

.role-choice {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
  min-width: 0;
  padding: 5px;
  border: 1px solid transparent;
  border-radius: 12px;
  color: #f5f2ea;
  background: transparent;
  font: inherit;
  font-size: 0.75rem;
  cursor: pointer;
}

.role-choice:hover, .role-choice:focus-visible {
  border-color: rgba(225, 190, 112, 0.7);
  background: rgba(225, 190, 112, 0.12);
  outline: none;
}

.role-choice span {
  text-align: center;
  overflow-wrap: anywhere;
}

.large-token {
  width: min(62vw, 430px);
  margin: 24px auto 10px;
}

.token-preview { text-align: center; }

.back-button {
  padding: 8px 12px;
  border: 1px solid rgba(225, 190, 112, 0.55);
  border-radius: 10px;
  color: #f5f2ea;
  background: rgba(255, 255, 255, 0.08);
  cursor: pointer;
}

.back-button:hover { background: rgba(225, 190, 112, 0.18); }

.empty-state { text-align: center; opacity: 0.72; }

@media (max-width: 480px) {
  .role-grid { grid-template-columns: repeat(auto-fill, minmax(70px, 1fr)); }
}
</style>
