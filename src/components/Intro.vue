<template>
  <div class="intro">
    <img src="static/apple-icon.png" alt="" class="logo" />
    <div>
      <h1>La nuit tombe sur le village</h1>
      <p>Ajoutez des joueurs pour former le cercle, ou rejoignez une partie.</p>
      <span class="button" @click="toggleMenu">
        <font-awesome-icon icon="cog" /> Ouvrir le menu
      </span>
      <p>Raccourcis : <b>A</b> ajoute un joueur, <b>J</b> rejoint une partie.</p>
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
  width: min(540px, 90%);
  font-size: 110%;
  position: absolute;
  padding: 24px 32px;
  background: rgba(18, 20, 43, 0.9);
  border: 1px solid #c9a24b;
  border-radius: 200px 200px 16px 16px;
  padding-top: 64px;
  z-index: 3;
  display: flex;
  justify-content: center;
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
    background: rgba(0, 0, 0, 0.5);
    border: 3px solid black;
    border-radius: 10px;

    &:hover {
      color: red;
    }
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
    margin-bottom: 2vh;
    max-width: 192px;
    border-radius: 50%;
    box-shadow: 0 0 10px black;
    border: 3px solid black;
  }
  .footer {
    font-size: 60%;
    opacity: 0.75;
  }
}
</style>
