<template>
  <div class="options-container">
    <h3>Select a Puzzle Challenge</h3>

   

    <div class="card">
      <div v-for="p of puzzles" :key="p.id" class="row">
        <div>
          <img :src="require(`../assets/${p.image}`)" />
        </div>

        <div>
          <h2>{{ p.title }}</h2>
        </div>

        <div class="play-button">
          <button @click="selectPuzzle(p)">
            Play
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Puzzle-component",

  data() {
    return {
      // array object containing puzzle id, image & title
      puzzles: [
        {
          id: "cut-easy",
          image: "easy.jpg",
          title: "Easy",
        },
        {
          id: "cut-medium",
          image: "medium.jpg",
          title: "Medium",
        },
        {
          id: "cut-hard",
          image: "hard.jpg",
          title: "Hard",
        },
      ],

      // timer
      time: 0,
      timer: null,
      gameStarted: false,
    };
  },

  methods: {
    // on click will set the choice of puzzle by user
    // puzzle-change event will be emitted
    selectPuzzle(puzzle) {
      console.log(puzzle);

      // Start game timer
      this.startTimer();

      // Emit selected puzzle
      this.$emit("puzzle-changed", puzzle.id);
    },

    // start timer
    startTimer() {
      // reset old timer
      clearInterval(this.timer);

      this.time = 0;
      this.gameStarted = true;

      this.timer = setInterval(() => {
        this.time++;
      }, 1000);
    },

    // stop timer
    stopTimer() {
      clearInterval(this.timer);
    },
  },

  beforeUnmount() {
    clearInterval(this.timer);
  },
};
</script>

<style scoped>
.options-container {
  text-align: center;
  margin-bottom: 50px;
}

.options-container h3 {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2c3e50;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 24px;
}

.timer {
  display: inline-block;
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 24px;
  color: #fff;
  background: linear-gradient(135deg, #e94560, #c0392b);
  padding: 8px 24px;
  border-radius: 50px;
  box-shadow: 0 4px 15px rgba(233, 69, 96, 0.4);
}

.card {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 24px;
  max-width: 1100px;
  margin: 0 auto;
}

.row {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  background: #f5f5f5;
  border: 1px solid #e0e0e0;
  border-radius: 16px;
  padding: 24px 20px;
  width: 260px;
  transition: box-shadow 0.2s;
}

.row img {
  width: 100%;
  height: 160px;
  object-fit: cover;
  border-radius: 10px;
  border: 2px solid rgba(255, 255, 255, 0.1);
}

.row h2 {
  font-size: 1.2rem;
  font-weight: 700;
  color: #2c3e50;
  letter-spacing: 1px;
}

.play-button button {
  padding: 10px 36px;
  border: none;
  background: linear-gradient(135deg, #42b983, #2f9e6f);
  color: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 1px;
  transition: transform 0.15s, box-shadow 0.15s;
  box-shadow: 0 4px 15px rgba(66, 185, 131, 0.35);
  width: auto;
}

.play-button button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(66, 185, 131, 0.55);
}

@media (max-width: 768px) {
  .card {
    gap: 16px;
  }
  .row {
    width: 100%;
    max-width: 340px;
    flex-direction: row;
    padding: 16px;
  }
  .row img {
    width: 90px;
    height: 90px;
    flex-shrink: 0;
  }
  .row h2 {
    font-size: 1rem;
  }
}
</style>