<template>
  <div class="intro">
    <img src="static/apple-icon.png" alt="" class="logo" />
    <div>
      <h1>La nuit tombe sur le village</h1>
      <p class="intro-copy">Prépare les places, attribue les rôles, puis partage un lien pour que chacun rejoigne la partie depuis son téléphone.</p>
      <button class="menu-trigger" type="button" @click="toggleMenu">
        <font-awesome-icon icon="cog" /> Ouvrir le menu
      </button>
      <div class="quick-start">
        <div><span class="step-number">1</span><span><strong>Créer les places</strong><small>Onglet Joueurs : ajuster le nombre, puis renommer les jetons</small></span></div>
        <div><span class="step-number">2</span><span><strong>Préparer les rôles</strong><small>Choisir un script, attribuer les personnages et régler le rôle du Bourré</small></span></div>
        <div><span class="step-number">3</span><span><strong>Inviter les joueurs</strong><small>Créer une partie en ligne ; chacun rejoint le lien et prend un siège libre</small></span></div>
        <div><span class="step-number">4</span><span><strong>Révéler puis masquer les rôles</strong><small>Le Conteur contrôle ce que chaque téléphone affiche</small></span></div>
      </div>
      <div class="footer">
        Projet libre (GPL-3.0), adapté de
        <a href="https://github.com/bra1n/townsquare" target="_blank">townsquare</a>.
        Jeu créé par Steven Medway, édité par The Pandemonium Institute. Non affilié à The Pandemonium Institute. « Blood on the Clocktower » est
        une marque de Steven Medway et The Pandemonium Institute.
      </div>
    </div>
    <a
      class="redirect"
      v-if="language === 'zh-CN'"
      href="https://clocktower.gstonegames.com"
    >
      <img src="../assets/gstone.png" class="gstone" alt="" />
      你想使用中文版魔典吗？
    </a>
  </div>
</template>

<script>
import { mapMutations } from "vuex";

export default {
  data() {
    return {
      language: window.navigator.userLanguage || window.navigator.language
    };
  },
  methods: mapMutations(["toggleMenu"])
};
</script>

<style scoped lang="scss">
// Intro
.intro {
  text-align: center;
  width: min(560px, calc(100vw - 32px));
  font-size: 100%;
  position: absolute;
  padding: 38px clamp(22px, 5vw, 42px) 28px;
  background: rgba(16, 20, 34, 0.88);
  border: 1px solid rgba(225, 190, 112, 0.52);
  border-radius: 26px;
  box-shadow: 0 18px 60px rgba(0, 0, 0, 0.42);
  backdrop-filter: blur(12px);
  z-index: 3;
  display: flex;
  justify-content: center;
  color: #f5f2ea;

  h1 {
    font-family: "Roboto Condensed", sans-serif;
    font-size: clamp(1.7rem, 5vw, 2.45rem);
    line-height: 1.12;
    letter-spacing: 0.01em;
    margin-bottom: 10px;
  }

  .intro-copy {
    max-width: 390px;
    margin: 0 auto 20px;
    color: rgba(245, 242, 234, 0.78);
    font-size: 0.95em;
  }

  .menu-trigger {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 9px;
    padding: 11px 18px;
    border: 1px solid rgba(238, 203, 125, 0.7);
    border-radius: 12px;
    background: #d7ad62;
    color: #1d1b19;
    font: 600 0.9rem "Roboto Condensed", sans-serif;
    cursor: pointer;
    transition: background 140ms ease, transform 140ms ease;

    &:hover {
      background: #e7c37d;
      transform: translateY(-1px);
    }
    &:focus-visible {
      outline: 3px solid #fff1c8;
      outline-offset: 3px;
    }
  }

  .quick-start {
    display: grid;
    gap: 9px;
    margin: 23px auto 20px;
    max-width: 390px;
    text-align: left;

    > div {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 9px 11px;
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.045);
    }
    strong, small { display: block; }
    strong { font-size: 0.88rem; font-weight: 600; }
    small { margin-top: 2px; color: rgba(245, 242, 234, 0.66); font-size: 0.76rem; }
  }

  .step-number {
    display: grid;
    flex: 0 0 27px;
    height: 27px;
    place-items: center;
    border-radius: 50%;
    background: rgba(215, 173, 98, 0.18);
    color: #f1cf8b;
    font-size: 0.8rem;
    font-weight: 700;
  }

  kbd {
    display: inline-block;
    min-width: 1.5em;
    padding: 0 4px;
    border: 1px solid rgba(255, 255, 255, 0.18);
    border-radius: 5px;
    background: rgba(255, 255, 255, 0.08);
    color: #f5f2ea;
    font: inherit;
    text-align: center;
  }
  a {
    color: white;
  }
  a.redirect {
    display: block;
    text-decoration: none;
    position: absolute;
    top: 100%;
    margin-top: 2vh;
    padding: 10px;
    background: rgba(16, 20, 34, 0.94);
    border: 1px solid rgba(225, 190, 112, 0.5);
    border-radius: 12px;

    &:hover { color: #f1cf8b; }
    img {
      width: 120px;
      display: block;
      margin: auto;
      margin-bottom: 1vh;
    }
  }

  img.logo {
    position: absolute;
    bottom: 100%;
    width: 25vh;
    margin-bottom: 18px;
    max-width: 192px;
    border-radius: 50%;
    box-shadow: 0 8px 26px rgba(0, 0, 0, 0.45);
    border: 2px solid rgba(225, 190, 112, 0.55);
  }
  .footer {
    max-width: 420px;
    margin: 0 auto;
    color: rgba(245, 242, 234, 0.55);
    font-size: 0.62rem;
    line-height: 1.45;
  }
}

@media (max-height: 680px) {
  .intro { padding-top: 26px; padding-bottom: 20px; }
  .intro img.logo { width: 15vh; margin-bottom: 10px; }
  .intro .quick-start { gap: 5px; margin: 14px auto; }
  .intro .quick-start > div { padding: 6px 9px; }
}
</style>
