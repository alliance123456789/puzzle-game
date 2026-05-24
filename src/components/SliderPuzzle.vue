<template>
  <div class="puzzle-wrapper">
    <h1>Swap the Images to Win</h1>
    <div class="controls">
      <button @click="start" id="start-button">Start Game</button>
       <button @click="stop" id="stop-button">Quit</button>
      <span class="timer-display"> {{ elapsedTime }}</span>
     
    </div>
    <h1 class="win-banner" v-if="won">🎉 You Have Won!!</h1>
    <!-- Shuffled puzzle -->
    <div class="row">
      <!-- Individual image slice -->
      <div
        class="column"
        v-for="(s, index) of shuffledPuzzleArray"
        :key="s"
        :class="{ selected: indexesToSwap.includes(index) }"
        @click="swap(index)"
      >
        <img :src="require(`../assets/${puzzleId}/${s}`)" />
      </div>
    </div>
  </div>
</template>

<script>
import moment from "moment";

const puzzleFiles = {
  "cut-easy": Array.from({ length: 9 }, (_, i) => `part_${i + 1}.jpg`),
  "cut-medium": Array.from({ length: 9 }, (_, i) => `mountain_part_${i + 1}.jpg`),
  "cut-hard": Array.from({ length: 9 }, (_, i) => `neon_part_${i + 1}.jpg`),
};

export default {
  name: "SliderPuzzle",
  props: {
    puzzleId: {
      type: String,
      default: "cut-easy",
    },
  },
  data() {
    const correctArr = puzzleFiles[this.puzzleId] || puzzleFiles["cut-easy"];
    return {
      correctPuzzleArray: correctArr,
      shuffledPuzzleArray: [...correctArr].sort(() => Math.random() - 0.5),
      indexesToSwap: [],
      won: false,
      timer: undefined,
      startDateTime: new Date(),
      currentDateTime: new Date(),
    };
  },
  watch: {
    puzzleId(newId) {
      this.stop();
      const correctArr = puzzleFiles[newId] || puzzleFiles["cut-easy"];
      this.correctPuzzleArray = correctArr;
      this.shuffledPuzzleArray = [...correctArr].sort(() => Math.random() - 0.5);
      this.indexesToSwap = [];
      this.won = false;
    },
  },
  computed: {
    isWinning() {
      for (let i = 0; i < this.correctPuzzleArray.length; i++) {
        if (this.correctPuzzleArray[i] !== this.shuffledPuzzleArray[i]) {
          return false;
        }
      }
      return true;
    },
    elapsedDiff() {
      return moment(this.currentDateTime).diff(moment(this.startDateTime));
    },
    elapsedTime() {
      return moment.utc(this.elapsedDiff).format("HH:mm:ss");
    },
  },
  methods: {
    swap(index) {
      if (!this.timer) return;

      if (this.indexesToSwap.length < 2) {
        this.indexesToSwap.push(index);
      }

      if (this.indexesToSwap.length === 2) {
        const [index1, index2] = this.indexesToSwap;
        const updated = [...this.shuffledPuzzleArray];
        [updated[index1], updated[index2]] = [updated[index2], updated[index1]];
        this.shuffledPuzzleArray = updated;
        this.indexesToSwap = [];

        // check win immediately after every swap
        if (this.isWinning) {
          this.won = true;
          this.recordSpeedRecords();
          clearInterval(this.timer);
          this.timer = undefined;
        }
      }
    },
    start() {
      clearInterval(this.timer);
      this.won = false;
      this.startDateTime = new Date();
      this.currentDateTime = new Date();
      this.shuffledPuzzleArray = [...this.correctPuzzleArray].sort(
        () => Math.random() - 0.5
      );
      this.indexesToSwap = [];
      this.timer = setInterval(() => {
        this.currentDateTime = new Date();
      }, 1000);
    },
    stop() {
      clearInterval(this.timer);
      this.timer = undefined;
      this.won = false;
      this.startDateTime = new Date();
      this.currentDateTime = new Date();
    },
    recordSpeedRecords() {
      let records = JSON.parse(localStorage.getItem("records")) || [];
      const { elapsedTime, elapsedDiff } = this;
      records.push({ elapsedTime, elapsedDiff });
      const sortedRecords = records
        .sort((a, b) => a.elapsedDiff - b.elapsedDiff)
        .slice(0, 10);
      localStorage.setItem("records", JSON.stringify(sortedRecords));
    },
  },
  beforeDestroy() {
    clearInterval(this.timer);
  },
};
</script>

<style scoped>
.puzzle-wrapper {
  max-width: 800px;
  margin: 0 auto 60px;
  padding: 0 16px;
}

.puzzle-wrapper h1 {
  font-size: 1.6rem;
  font-weight: 700;
  color: #2c3e50;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 20px;
}

.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 16px;
}

#start-button {
  background: linear-gradient(135deg, #0b631c, #03741a);
  box-shadow: 0 4px 15px rgba(66, 185, 131, 0.35);
}

#start-button:hover {
  box-shadow: 0 6px 20px rgba(66, 185, 131, 0.55);
}

#stop-button {
  background: linear-gradient(135deg, #046115, #296f2c);
  box-shadow: 0 4px 15px rgba(233, 69, 96, 0.35);
}

#stop-button:hover {
  box-shadow: 0 6px 20px rgba(233, 69, 96, 0.55);
}

.timer-display {
  font-size: 1rem;
  font-weight: 700;
  color: #2c3e50;
  background: #f5f5f5;
  border: 1px solid #e0e0e0;
  padding: 8px 20px;
  border-radius: 50px;
  letter-spacing: 1px;
}

.win-banner {
  font-size: 2rem;
  font-weight: 800;
  color: #42b983;
  margin: 16px 0;
}

.row {
  display: flex;
  flex-wrap: wrap;
  max-width: 100%;
  margin: 0 auto;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
  border: 2px solid #e0e0e0;
}

.column {
  flex-grow: 1;
  width: 33.333%;
  cursor: pointer;
  transition: opacity 0.15s;
  position: relative;
}

.column img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
}

.column.selected::after {
  content: '';
  position: absolute;
  inset: 0;
  border: 4px solid #e94560;
  box-shadow: inset 0 0 12px rgba(233, 69, 96, 0.6);
  pointer-events: none;
}

@media (max-width: 768px) {
  .puzzle-wrapper {
    padding: 0 8px;
  }
}
</style>
