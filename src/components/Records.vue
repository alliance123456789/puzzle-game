<template>
    <div class="records-container">
        <h3>Records</h3>
        <button class="update-button" @click="getRecords">update</button>
        <div class="records-list">
         
        </div>
    </div>
</template>

<script>

export default {
    name: "Records-component",
    data(){
        return {
            // empy array for storing times logged by user
            records: [],
        }
    },
    created(){
        // once the component is created 
        // all previous times set by the user will be displayed automatically
        this.getRecords();

    },
    methods: {
        // method to obtain fastest time from local storage
        // returns an empty array if "records" isnt found
        getRecords(){
            const records = JSON.parse(localStorage.getItem('records')) || [];
            // reactive property set to localstoarge or default
            this.records = records;
        }

    }
}

</script>

<style scoped>


.records-container h3 {
  font-size: 1.3rem;
  font-weight: 700;
  color: #2c3e50;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 16px;
}

.update-button {
  margin-bottom: 20px;
  background: linear-gradient(135deg, #009f3f, #038d23);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 8px;
  color: #e0e0e0;
  padding: 8px 24px;
  font-size: 13px;
  letter-spacing: 1px;
  cursor: pointer;
  transition: transform 0.15s, box-shadow 0.15s;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  width: auto;
}

.update-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.4);
}

.records-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.record-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 10px 16px;
}

.rank {
  font-weight: 700;
  color: #e94560;
  font-size: 1rem;
}

.time {
  font-weight: 600;
  color: #42b983;
  font-size: 1rem;
  letter-spacing: 1px;
}

.empty {
  color: #999;
  font-size: 0.9rem;
  font-style: italic;
  padding: 10px 0;
}
</style>