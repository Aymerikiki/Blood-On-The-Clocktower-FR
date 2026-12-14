<template>
  <div id="controls">
    <span
      class="nomlog-summary"
      v-show="session.voteHistory.length && session.sessionId"
      @click="toggleModal('voteHistory')"
      :title="
        `${session.voteHistory.length} ${
          session.voteHistory.length == 1 ? 'nomination récente' : 'nominations récentes'
        }`
      "
    >
      <font-awesome-icon icon="book-dead" />
      {{ session.voteHistory.length }}
    </span>
    <span
      class="session"
      :class="{
        spectator: session.isSpectator,
        reconnecting: session.isReconnecting
      }"
      v-if="session.sessionId"
      @click="leaveSession"
      :title="
        `${session.playerCount} ${session.playerCount === 1 ? 'autre joueur' : 'autres joueurs'} dans cette partie${
          session.ping ? ' (latence : ' + session.ping + ' ms)' : ''
        }`
      "
    >
      <font-awesome-icon icon="broadcast-tower" />
      {{ session.playerCount }}
    </span>
    <div class="menu" :class="{ open: grimoire.isMenuOpen }">
      <button
        class="menu-toggle"
        type="button"
        @click="toggleMenu"
        :aria-expanded="grimoire.isMenuOpen"
        aria-label="Ouvrir ou fermer le menu"
        title="Ouvrir ou fermer le menu"
      >
        <font-awesome-icon icon="cog" />
      </button>
      <ul>
        <li class="tabs" :class="tab">
          <button
            type="button"
            :class="{ active: tab === 'grimoire' }"
            title="Réglages du grimoire"
            @click="tab = 'grimoire'"
          >
            <font-awesome-icon icon="book-open" /><span>Grimoire</span>
          </button>
          <button
            type="button"
            :class="{ active: tab === 'session' }"
            title="Créer ou rejoindre une partie"
            @click="tab = 'session'"
          >
            <font-awesome-icon icon="broadcast-tower" /><span>En ligne</span>
          </button>
          <button
            type="button"
            v-if="!session.isSpectator"
            :class="{ active: tab === 'players' }"
            title="Gérer les joueurs"
            @click="tab = 'players'"
          >
            <font-awesome-icon icon="users" /><span>Joueurs</span>
          </button>
          <button
            type="button"
            :class="{ active: tab === 'characters' }"
            title="Choisir les personnages"
            @click="tab = 'characters'"
          >
            <font-awesome-icon icon="theater-masks" /><span>Rôles</span>
          </button>
          <button
            type="button"
            :class="{ active: tab === 'help' }"
            title="Aide et fiches"
            @click="tab = 'help'"
          >
            <font-awesome-icon icon="question" /><span>Aide</span>
          </button>
        </li>

        <template v-if="tab === 'grimoire'">
          <!-- Grimoire -->
          <li class="headline">Grimoire</li>
          <li @click="toggleGrimoire" v-if="players.length">
            <template v-if="!grimoire.isPublic">Afficher le grimoire</template>
            <template v-if="grimoire.isPublic">Masquer le grimoire</template>
            <em>[G]</em>
          </li>
          <li @click="toggleNight" v-if="!session.isSpectator">
            <template v-if="!grimoire.isNight">Passer à la nuit</template>
            <template v-if="grimoire.isNight">Passer au jour</template>
            <em>[S]</em>
          </li>
          <li @click="toggleNightOrder" v-if="players.length">
            Ordre de nuit
            <em>
              <font-awesome-icon
                :icon="[
                  'fas',
                  grimoire.isNightOrder ? 'check-square' : 'square'
                ]"
              />
            </em>
          </li>
          <li v-if="players.length">
            Zoom
            <em>
              <font-awesome-icon
                @click="setZoom(grimoire.zoom - 1)"
                icon="search-minus"
              />
              {{ Math.round(100 + grimoire.zoom * 10) }}%
              <font-awesome-icon
                @click="setZoom(grimoire.zoom + 1)"
                icon="search-plus"
              />
            </em>
          </li>
          <li @click="setBackground">
            Image de fond
            <em><font-awesome-icon icon="image"/></em>
          </li>
          <li v-if="!edition.isOfficial" @click="imageOptIn">
            <small>Afficher les images personnalisées</small>
            <em
              ><font-awesome-icon
                :icon="[
                  'fas',
                  grimoire.isImageOptIn ? 'check-square' : 'square'
                ]"
            /></em>
          </li>
          <li @click="toggleStatic">
            Réduire les animations
            <em
              ><font-awesome-icon
                :icon="['fas', grimoire.isStatic ? 'check-square' : 'square']"
            /></em>
          </li>
          <li @click="toggleMuted">
            Couper le son
            <em
              ><font-awesome-icon
                :icon="['fas', grimoire.isMuted ? 'volume-mute' : 'volume-up']"
            /></em>
          </li>
        </template>

        <template v-if="tab === 'session'">
          <!-- Session -->
          <li class="headline" v-if="session.sessionId">
            {{ session.isSpectator ? "Joueur" : "Conteur" }} · Partie {{ session.sessionId }}
          </li>
          <li class="headline" v-else>
            Partie en ligne
          </li>
          <template v-if="!session.sessionId">
            <li @click="hostSession">Créer une partie<em>[H]</em></li>
            <li @click="joinSession">Rejoindre une partie<em>[J]</em></li>
          </template>
          <template v-else>
            <li v-if="session.ping">
              Délai vers {{ session.isSpectator ? "le Conteur" : "les joueurs" }}
              <em>{{ session.ping }}ms</em>
            </li>
            <li @click="copySessionUrl">
              {{ linkCopied ? "Lien copié !" : "Copier le lien d’invitation" }}
              <em><font-awesome-icon :icon="linkCopied ? 'check-square' : 'copy'" /></em>
            </li>
            <li v-if="!session.isSpectator" @click="toggleRoleVisibility">
              {{ session.areRolesRevealed ? "Masquer les rôles sur les téléphones" : "Révéler les rôles sur les téléphones" }}
              <em><font-awesome-icon :icon="session.areRolesRevealed ? 'eye-slash' : 'eye'" /></em>
            </li>
            <li
              v-if="session.voteHistory.length || !session.isSpectator"
              @click="toggleModal('voteHistory')"
            >
              Historique des votes<em>[V]</em>
            </li>
            <li @click="leaveSession">
              Quitter la partie
              <em>{{ session.sessionId }}</em>
            </li>
          </template>
        </template>

        <template v-if="tab === 'players' && !session.isSpectator">
          <!-- Users -->
          <li class="headline">Joueurs</li>
          <li class="seat-counter">
            <span>Places autour de la table</span>
            <em>
              <button
                type="button"
                class="counter-button"
                aria-label="Retirer une place"
                :disabled="!players.length"
                @click.stop="removeSeat"
              >−</button>
              <strong>{{ players.length }}</strong>
              <button
                type="button"
                class="counter-button"
                aria-label="Ajouter une place"
                :disabled="players.length >= 20"
                @click.stop="addSeat"
              >+</button>
            </em>
          </li>
          <li class="menu-hint">
            Les noms se modifient sur chaque place. Les joueurs prennent un siège libre avec leur lien.
          </li>
          <li @click="randomizeSeatings" v-if="players.length > 2">
            Mélanger les sièges
            <em><font-awesome-icon icon="dice"/></em>
          </li>
          <li @click="clearPlayers" v-if="players.length">
            Vider le cercle
            <em><font-awesome-icon icon="trash-alt"/></em>
          </li>
        </template>

        <template v-if="tab === 'characters'">
          <!-- Characters -->
          <li class="headline">Personnages</li>
          <li v-if="!session.isSpectator" @click="toggleModal('edition')">
            Choisir un script
            <em>[E]</em>
          </li>
          <li v-if="!session.isSpectator" @click="toggleModal('tokenPicker')">
            Afficher les jetons
            <em><font-awesome-icon icon="address-card" /></em>
          </li>
          <li
            @click="openRolesModal"
            v-if="!session.isSpectator"
            :class="{ disabled: nonTravelers < 5 }"
            :title="nonTravelers < 5 ? 'Il faut au moins 5 joueurs hors Voyageurs' : ''"
          >
            Répartir les rôles au hasard
            <em>{{ nonTravelers < 5 ? '5 joueurs min.' : '[C]' }}</em>
          </li>
          <li class="menu-hint" v-if="!session.isSpectator && players.length">
            Pour attribuer un rôle individuellement, cliquez sur le jeton d’un joueur.
          </li>
          <li v-if="!session.isSpectator" @click="toggleModal('fabled')">
            Ajouter une Légende
            <em><font-awesome-icon icon="dragon"/></em>
          </li>
          <li @click="clearRoles" v-if="players.length && !session.isSpectator">
            Tout retirer
            <em><font-awesome-icon icon="trash-alt"/></em>
          </li>
        </template>

        <template v-if="tab === 'help'">
          <!-- Help -->
          <li class="headline">Aide</li>
          <li @click="toggleModal('reference')">
            Fiche des personnages
            <em>[R]</em>
          </li>
          <li @click="toggleModal('nightOrder')">
            Fiche de nuit
            <em>[N]</em>
          </li>
          <li @click="toggleModal('gameState')">
            État de la partie (JSON)
            <em><font-awesome-icon icon="file-code"/></em>
          </li>
          <li>
            <a href="https://discord.gg/Gd7ybwWbFk" target="_blank">
              Rejoindre le Discord
            </a>
            <em>
              <a href="https://discord.gg/Gd7ybwWbFk" target="_blank">
                <font-awesome-icon :icon="['fab', 'discord']" />
              </a>
            </em>
          </li>
          <li>
            <a href="https://github.com/bra1n/townsquare" target="_blank">
              Code source
            </a>
            <em>
              <a href="https://github.com/bra1n/townsquare" target="_blank">
                <font-awesome-icon :icon="['fab', 'github']" />
              </a>
            </em>
          </li>
        </template>
      </ul>
    </div>
  </div>
</template>

<script>
import { mapGetters, mapMutations, mapState } from "vuex";

export default {
  computed: {
    ...mapState(["grimoire", "session", "edition"]),
    ...mapState("players", ["players"]),
    ...mapGetters("players", ["nonTravelers"])
  },
  data() {
    return {
      tab: "grimoire",
      linkCopied: false
    };
  },
  methods: {
    setBackground() {
      const background = prompt(
        "Adresse de l’image de fond (laisser vide pour rétablir l’image par défaut)"
      );
      if (background || background === "") {
        this.$store.commit("setBackground", background);
      }
    },
    hostSession() {
      if (this.session.sessionId) return;
      const sessionId = prompt(
        "Choisis un code de partie que tes joueurs pourront saisir",
        Math.round(Math.random() * 10000)
      );
      if (sessionId) {
        this.$store.commit("session/clearVoteHistory");
        this.$store.commit("session/setSpectator", false);
        this.$store.commit("session/setSessionId", sessionId);
        this.copySessionUrl();
      }
    },
    copySessionUrl() {
      const url = window.location.href.split("#")[0];
      const link = url + "#" + this.session.sessionId;
      navigator.clipboard.writeText(link).then(() => {
        this.linkCopied = true;
        window.setTimeout(() => {
          this.linkCopied = false;
        }, 1800);
      });
    },
    toggleRoleVisibility() {
      if (this.session.isSpectator) return;
      if (this.session.areRolesRevealed) {
        this.$store.commit("session/setRolesRevealed", false);
        return;
      }
      const seatedPlayers = this.players.filter(player => player.id);
      if (!seatedPlayers.length) {
        alert("Aucun joueur n’a encore pris de siège. Les joueurs doivent d’abord choisir leur place.");
        return;
      }
      const missingRole = seatedPlayers.find(
        player =>
          !player.role.id ||
          (player.role.id === "drunk" && !player.shownRole.id)
      );
      if (missingRole) {
        const missingWhat =
          missingRole.role.id === "drunk" && !missingRole.shownRole.id
            ? "le personnage que croit être le Bourré"
            : "son personnage";
        alert(`Il manque ${missingWhat} pour ${missingRole.name}.`);
        return;
      }
      this.$store.commit("session/distributeRoles", true);
      this.$store.commit("session/setRolesRevealed", true);
      window.setTimeout(() => {
        this.$store.commit("session/distributeRoles", false);
      }, 2000);
    },
    imageOptIn() {
      const popup =
        "Afficher les images personnalisées ? Un script inconnu peut charger des images depuis un serveur externe.";
      if (this.grimoire.isImageOptIn || confirm(popup)) {
        this.toggleImageOptIn();
      }
    },
    joinSession() {
      if (this.session.sessionId) return this.leaveSession();
      let sessionId = prompt(
        "Saisis le code de la partie ou colle son lien d’invitation"
      );
      if (sessionId.match(/^https?:\/\//i)) {
        sessionId = sessionId.split("#").pop();
      }
      if (sessionId) {
        this.$store.commit("session/clearVoteHistory");
        this.$store.commit("players/clearPrivateRoles");
        this.$store.commit("session/setSpectator", true);
        this.$store.commit("toggleGrimoire", true);
        this.$store.commit("session/setSessionId", sessionId);
      }
    },
    leaveSession() {
      if (confirm("Quitter cette partie en ligne ?")) {
        if (this.session.isSpectator) {
          this.$store.commit("players/clearPrivateRoles");
        }
        this.$store.commit("session/setSpectator", false);
        this.$store.commit("session/setSessionId", "");
      }
    },
    addPlayer() {
      if (this.session.isSpectator) return;
      this.addSeat();
    },
    addSeat() {
      if (this.session.isSpectator || this.players.length >= 20) return;
      let seatNumber = 1;
      while (this.players.some(player => player.name === `Joueur ${seatNumber}`)) {
        seatNumber++;
      }
      this.$store.commit("players/add", `Joueur ${seatNumber}`);
    },
    removeSeat() {
      if (this.session.isSpectator || !this.players.length) return;
      const lastIndex = this.players.length - 1;
      const player = this.players[lastIndex];
      if (player.id && this.session.sessionId) {
        alert("Cette place est prise. Demandez au joueur de la libérer avant de la retirer.");
        return;
      }
      if (player.role.id && !confirm(`Retirer la place de ${player.name} et son personnage ?`)) {
        return;
      }
      if (this.session.nomination && this.session.nomination.includes(lastIndex)) {
        this.$store.commit("session/nomination");
      }
      this.$store.commit("players/remove", lastIndex);
    },
    randomizeSeatings() {
      if (this.session.isSpectator) return;
      if (confirm("Mélanger l’ordre des joueurs autour du cercle ?")) {
        this.$store.dispatch("players/randomize");
      }
    },
    clearPlayers() {
      if (this.session.isSpectator) return;
      if (
        confirm(
          "Retirer tous les joueurs du cercle ? Cette action ne peut pas être annulée."
        )
      ) {
        // abort vote if in progress
        if (this.session.nomination) {
          this.$store.commit("session/nomination");
        }
        this.$store.commit("players/clear");
      }
    },
    openRolesModal() {
      if (this.session.isSpectator) return;
      if (this.nonTravelers < 5) {
        alert("La répartition aléatoire nécessite au moins 5 joueurs, sans compter les Voyageurs.");
        return;
      }
      this.toggleModal("roles");
    },
    clearRoles() {
      if (confirm("Retirer les personnages attribués à tous les joueurs ?")) {
        if (this.session.areRolesRevealed) {
          this.$store.commit("session/setRolesRevealed", false);
        }
        this.$store.dispatch("players/clearRoles");
      }
    },
    toggleNight() {
      this.$store.commit("toggleNight");
      if (this.grimoire.isNight) {
        this.$store.commit("session/setMarkedPlayer", -1);
      }
    },
    ...mapMutations([
      "toggleGrimoire",
      "toggleMenu",
      "toggleImageOptIn",
      "toggleMuted",
      "toggleNightOrder",
      "toggleStatic",
      "setZoom",
      "toggleModal"
    ])
  }
};
</script>

<style scoped lang="scss">
@import "../vars.scss";

// Controls
#controls {
  position: absolute;
  right: 12px;
  top: 12px;
  text-align: right;
  padding-right: 50px;
  z-index: 75;

  svg {
    filter: drop-shadow(0 0 5px rgba(0, 0, 0, 1));
  }

  > span {
    display: inline-block;
    cursor: pointer;
    z-index: 5;
    margin-top: 7px;
    margin-left: 10px;
  }

  span.nomlog-summary {
    color: $townsfolk;
  }

  span.session {
    color: $demon;
    &.spectator {
      color: $townsfolk;
    }
    &.reconnecting {
      animation: blink 1s infinite;
    }
  }
}

@keyframes blink {
  50% {
    opacity: 0.5;
    color: gray;
  }
}

.menu {
  width: min(350px, calc(100vw - 24px));
  position: absolute;
  right: 0;
  top: 0;
  text-align: right;

  &.open > ul {
    opacity: 1;
    visibility: visible;
    pointer-events: auto;
    transform: translateY(0) scale(1);
  }

  .menu-toggle {
    display: inline-grid;
    place-items: center;
    width: 44px;
    height: 44px;
    cursor: pointer;
    color: #f5f2ea;
    background: rgba(18, 22, 36, 0.94);
    border: 1px solid rgba(225, 190, 112, 0.52);
    border-radius: 14px;
    box-shadow: 0 8px 26px rgba(0, 0, 0, 0.34);
    font-size: 17px;
    transition: background 130ms ease, border-color 130ms ease;

    &:hover { background: #303247; border-color: #e1be70; }
    &:focus-visible { outline: 3px solid #fff1c8; outline-offset: 3px; }
  }

  a {
    color: #f5f2ea;
    text-decoration: none;
    &:hover { color: #f1cf8b; }
  }

  > ul {
    display: flex;
    list-style-type: none;
    padding: 0;
    margin: 9px 0 0;
    flex-direction: column;
    overflow: hidden;
    color: #f5f2ea;
    text-align: left;
    background: rgba(16, 20, 34, 0.97);
    border: 1px solid rgba(225, 190, 112, 0.48);
    border-radius: 18px;
    box-shadow: 0 18px 48px rgba(0, 0, 0, 0.48);
    backdrop-filter: blur(14px);
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
    transform: translateY(-7px) scale(0.985);
    transform-origin: top right;
    transition: opacity 150ms ease, transform 150ms ease, visibility 150ms;

    li {
      padding: 10px 14px;
      color: rgba(245, 242, 234, 0.92);
      text-align: left;
      background: transparent;
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 42px;
      gap: 12px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.065);
      font-size: 0.88rem;
      line-height: 1.25;

      &.tabs {
        display: grid;
        grid-template-columns: repeat(5, minmax(0, 1fr));
        padding: 7px;
        gap: 4px;
        background: rgba(255, 255, 255, 0.035);

        button {
          min-width: 0;
          min-height: 54px;
          padding: 6px 2px;
          display: flex;
          flex-direction: column;
          align-items: center;
          justify-content: center;
          gap: 5px;
          color: rgba(245, 242, 234, 0.68);
          background: transparent;
          border: 1px solid transparent;
          border-radius: 10px;
          font: inherit;
          font-size: 0.64rem;
          cursor: pointer;
          transition: color 130ms ease, background 130ms ease;

          svg { font-size: 15px; }
          &:hover, &.active { color: #f1cf8b; background: rgba(215, 173, 98, 0.12); }
          &.active { border-color: rgba(225, 190, 112, 0.26); }
          &:focus-visible { outline: 2px solid #f1cf8b; outline-offset: 1px; }
        }
      }

      &.menu-hint {
        cursor: default;
        color: rgba(245, 242, 234, 0.62);
        font-size: 0.76rem;
      }

      &.seat-counter em {
        display: inline-flex;
        align-items: center;
        gap: 8px;
      }

      .counter-button {
        width: 30px;
        height: 30px;
        border: 1px solid rgba(225, 190, 112, 0.48);
        border-radius: 9px;
        color: #f5f2ea;
        background: rgba(255, 255, 255, 0.08);
        font: inherit;
        font-size: 1rem;
        cursor: pointer;
        &:hover:not(:disabled) { background: rgba(225, 190, 112, 0.18); }
        &:disabled { opacity: 0.4; cursor: not-allowed; }
      }

      &:not(.headline):not(.tabs):hover {
        cursor: pointer;
        color: #f1cf8b;
        background: rgba(255, 255, 255, 0.055);
      }

      em {
        flex: 0 0 auto;
        font-style: normal;
        color: rgba(245, 242, 234, 0.58);
        font-size: 0.76rem;
        white-space: nowrap;
      }
    }

    .headline {
      min-height: 38px;
      padding: 8px 14px;
      color: #f1cf8b;
      background: rgba(215, 173, 98, 0.09);
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.045em;
      text-transform: uppercase;
    }
  }
}

@media (max-width: 420px) {
  .menu { width: min(350px, calc(100vw - 20px)); }
}

@media (prefers-reduced-motion: reduce) {
  .menu *, .menu *::before, .menu *::after { transition-duration: 0.01ms !important; }
}
</style>
