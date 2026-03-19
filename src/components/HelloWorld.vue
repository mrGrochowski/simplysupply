<script setup lang="ts">
import { ref } from 'vue'

defineProps<{ msg: string }>()

const count = ref(0)
</script>

<template>
  <div class="grid">
    <aside class="video-container">
      <video
        class="video"
        autoplay
        loop
        preload="metadata"
      >
        <source src="/public/splash.mp4" type="video/mp4" />
      </video>
      <img class="slogan" src="/public/slogan_no_bg.png" />
    </aside>
    <nav>
      <span> GŁÓWNA </span>
      <span> DOSTAWY </span>
      <span> O NAS </span>
      <span> KONTAKT </span>
      <span> FAQ </span>
    </nav>
    <figure class="square">
      <img class="square-picture" src="/public/work-gloves_bw.jpg" />
      <span>OFERTA <svg version="1.1" viewBox="0 0 67 64" xmlns="http://www.w3.org/2000/svg">
 <g transform="translate(-.8 .2)">
  <path d="m36-0.2-11 11 14 14h-39v15h39l-14 14 11 11 21-21 0.02 0.02 11-11-7-7v-0.2h-0.2z" stroke-linecap="round" stroke-linejoin="round" stroke-width="5" />
 </g>
</svg>
</span>
    </figure>
    <figure class="square">
      <img class="square-picture" src="/public/drukarka_bw.jpg" />
      <span>NADRUKI <svg version="1.1" viewBox="0 0 67 64" xmlns="http://www.w3.org/2000/svg">
 <g transform="translate(-.8 .2)">
  <path d="m36-0.2-11 11 14 14h-39v15h39l-14 14 11 11 21-21 0.02 0.02 11-11-7-7v-0.2h-0.2z" stroke-linecap="round" stroke-linejoin="round" stroke-width="5" />
 </g>
</svg>
</span>
    </figure>
  </div>
</template>

<style scoped>
.grid {
  width: clamp(800px,80%,1024px);
  max-height: 100%;
  aspect-ratio: 18 / 9;
  display: inline-grid;
  grid-template-columns: auto 1fr 1fr;
  /* Trik: minmax(0, 1fr) zapobiega rozpychaniu wiersza przez zawartość */
  grid-template-rows: minmax(0, 1fr);
  grid-column-gap: 1rem;
  grid-row-gap: 1rem;
  overflow: hidden;

  font-family: "Montserrat", sans-serif;
  font-optical-sizing: auto;
  font-weight: 900;
  font-style: normal;
}

.video-container {
  display: flex;
  position: relative;
  /* aspect-ratio: 9/16; usunięte - kontener wideo i tak musi zająć swój obszar grid-area */
  aspect-ratio: 9 / 16;
  grid-area: 1 / 1 / 3 / 2;
  height: 100%;
  overflow: hidden;
}

.video {
  width: 100%;
  height: 100%;
  object-fit: cover; /* Wypełnia całą dostępną wysokość 2 wierszy */
}

.slogan {
  position: absolute;
  top: 50%;
  left: 50%;
  z-index: 1;
  transform: translateX(-50%) translateY(-50%);
  mix-blend-mode: overlay; 
  width: 80%; /* Dodane, aby logo nie wychodziło poza wideo */
}

nav {
  container-type: inline-size;
  grid-area: 1 / 2 / 2 / 4;
  height: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: clamp(1rem, 3.333cqw, 1.5rem);
  color: #d0d0d0;
}

nav * {
  cursor: pointer;
}

.square {
  padding: 0px;
  margin: 0px;
  position: relative;
  
  /* KLUCZOWA LOGIKA DLA KWADRATÓW */
  aspect-ratio: 1 / 1;
  width: 100%;          /* Zajmij całą szerokość kolumny 1fr... */
  max-height: 100%;     /* ...ale nigdy nie przekraczaj wysokości wiersza */
  align-self: end;      /* Wyrównaj do dołu kontenera (ładnie zgrywa się z linią wideo) */
  justify-self: center; /* Jeśli max-height obetnie wymiary, wyśrodkuj w kolumnie */
  
  overflow: hidden;     /* Żeby obrazek nie wylewał się poza border-radius (jeśli dodasz) */
}

.square-picture {
  width: 100%; /* Poprawiona literówka z 'width: 100' */
  height: 100%;
  object-fit: cover;
  display: block;
}

.square span {
  display:flex;
  justify-content: space-between;
  align-items: center;
  position: absolute;
  width:100%;
  bottom: 0px;
  left: 0px;
  z-index: 2;
  font-size: clamp(1rem, 12cqw, 2.5rem);
  height:auto;
  color: #eaeaea; /* Przykład zrzutu ekranu sugeruje ciemny napis na jasnym tle */
  padding: 0.5rem; /* Drobny odstęp od krawędzi */
  cursor:pointer;

}

.square svg { fill:currentColor; height:clamp(1rem, 12cqw, 2.5rem);}

</style>
