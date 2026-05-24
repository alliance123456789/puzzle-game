<template>
  <div id="app">
    <h1>PUZZLE GAME DONE BY ALLIANCE</h1>
    <PuzzlePage @puzzle-changed="($event) => (selectedPuzzleID = $event)" />
    <RecordsPage />
    <SliderPuzzle :puzzleId="selectedPuzzleID"/>
  </div>
</template>

<script>
import SliderPuzzle from "./components/SliderPuzzle.vue";
import PuzzlePage from "./components/Puzzles.vue";
import RecordsPage from "./components/Records.vue";
export default {
  name: "App",
  components: {
    SliderPuzzle,
    PuzzlePage,
    RecordsPage,
  },
  data() {
    console.log("Hello World");
    return { selectedPuzzleID: "cut-easy" };
  },
};
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #ffffff;
  color: #2c3e50;
}

#app {
  font-family: 'Segoe UI', Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  min-height: 100vh;
  background: #ffffff;
  padding: 40px 20px;
}

#app h1 {
  font-size: 2.2rem;
  font-weight: 800;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #1b0a0d;
  margin-bottom: 40px;
}

button {
  padding: 10px 24px;
  border: none;
  border-radius: 8px;
  background: linear-gradient(135deg, #e94560, #c0392b);
  color: white;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 1px;
  cursor: pointer;
  transition: transform 0.15s, box-shadow 0.15s;
  box-shadow: 0 4px 15px rgba(233, 69, 96, 0.35);
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(233, 69, 96, 0.55);
}

button:active {
  transform: translateY(0);
}
</style>
