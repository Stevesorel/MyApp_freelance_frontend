<template>
  <section>
    <!-- Bannière -->
    <section id="slot">
      <h1>WOLFDEV-SERVICES</h1>
    </section>

    <!-- Header -->
    <header>
      <!-- Burger (mobile) -->
      <div id="men">
        <button id="menu" @click="toggleMenu" aria-label="Ouvrir le menu">&#9776</button>
      </div>

      <!-- Menu principal -->
      <nav id="main" :class="{ active: isOpen }" aria-expanded="isOpen">
        <a href="#slot" @click="closeMenu">Home</a>
        <a href="#formule" @click="closeMenu">Formules</a>
        <a href="#process" @click="closeMenu">Processus</a>
        <a href="#p" @click="closeMenu">Contact</a>
      </nav>

      <!-- Logo -->
      <div id="img">
        <img src="../public/logo.svg" alt="logo" />
      </div>
    </header>

    <!-- Contenu -->
    <router-view />
    <Formule />
    <Processus />
    <Contact />
  </section>

  <footer>
    <div id="footer">
      <div>
        <img src="../public/logo.svg" alt="logo" />
        <p>&copy; 2025 WOLFDEV-SERVICES</p>
      </div>

      <div>
        <p>whatsapp : 650536195</p>
      </div>

      <div class="WOLF">
        <a href="#" style="font-size: 20px; margin: 10px 0;">Contactez via Email</a>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref } from 'vue'
import Formule from './component/formule.vue'
import Processus from './component/processus.vue'
import Contact from './component/contact.vue'

const isOpen = ref(false)

function toggleMenu() {
  isOpen.value = !isOpen.value
}

function closeMenu() {
  isOpen.value = false
}
</script>

<style scoped>
/* ---------- Desktop defaults ---------- */
#men,
#img {
  display: none;
}

.WOLF {
  display: flex;
  justify-content: center;
  align-items: center;
}

#footer {
  background-color: black;
  display: flex;
  justify-content: space-between;
  color: aliceblue;
}
#footer div {
  display: flex;
  justify-content: center;
  align-items: center;
}
#footer img { width: 60px; }

footer {
  background-color: black;
  color: white;
  padding: 10px 20px;
}

#slot {
  height: 110px;
  background-color: rgb(0, 0, 0);
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
}

/* Header */
header {
  position: sticky;
  top: 0;
  padding: 20px;
  display: flex;
  align-items: center;
  background-color: rgb(41, 40, 40);
  justify-content: center;
  z-index: 100;
  border-bottom: 2px solid black;
}

header a {
  padding: 10px 30px;
  color: rgb(255, 255, 255);
  text-decoration: none;
  font-size: 18px;
  margin: 0 10px;
  border-radius: 3px;
  transition: 0.3s;
}
header a:hover {
  color: rgb(255, 255, 255);
  background-color: rgba(255, 255, 255, 0.276);
}

/* ---------- Mobile ---------- */
@media screen and (max-width: 600px) {
  #footer { flex-direction: column; }

  header div img {
    width: 50px;
    border-radius: 100%;
  }

  #footer img {
    width: 35px;
    margin: 10px 10px;
    border-radius: 100px;
  }

  header {
    justify-content: space-between;
    padding: 15px;
  }

  /* burger button */
  #menu {
    font-size: 40px;
    color: white;
    cursor: pointer;
    background: transparent;
    border: none;
    padding: 0;
  }

  /* menu caché par défaut (positionné relativement à header) */
  #main {
    position: absolute;
    z-index: 200;
    left: -1500px;            /* hors écran */
    top: 80px;
    width: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    padding: 35px;
    background-color: rgb(42, 41, 43);
    transition: left 0.25s ease;
    box-sizing: border-box;
  }

  #main a {
    margin: 20px 0;
  }

  /* quand on ouvre le menu */
  #main.active {
    left: 0;
  }

  /* afficher burger et logo en mobile */
  #men,
  #img {
    display: flex;
  }
}
</style>
