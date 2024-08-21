<script setup lang="ts">
import {
  Gender,
  Popularity,
  Length,
  names,
  type optionArrayInt,
  Category,
} from "@/data";
interface OptionsState {
  gender: Gender;
  popularity: Popularity;
  length: Length;
}
const options: OptionsState = reactive({
  gender: Gender.BOY,
  popularity: Popularity.TRENDY,
  length: Length.ALL,
});
const selectedNames = ref<String[]>([]);

const optionsArray: optionArrayInt[] = [
  {
    title: "1) Choose a gender",
    category: Category.gender,
    buttons: [Gender.BOY, Gender.GIRL, Gender.UNISEX],
  },
  {
    title: "2) Choose the name's popularity",
    category: Category.popularity,
    buttons: [Popularity.TRENDY, Popularity.UNIQUE],
  },
  {
    title: "3) Choose name's length",
    category: Category.length,
    buttons: [Length.LONG, Length.SHORT, Length.ALL],
  },
];

const computeSelectedNames = () => {
  const filteredNames = names
    .filter((name) => name.gender === options.gender)
    .filter((name) => name.popularity === options.popularity)
    .filter((name) => {
      if (options.length === Length.ALL) return true;
      else return name.length === options.length;
    });
  selectedNames.value = filteredNames.map((name) => name.name);
};
</script>

<template>
  <div class="container">
    <h1>Baby Name Generator</h1>
    <p>Choose your options and click the "Find Names" button bellow</p>
    <div class="options-container">
      <Option
        v-for="option in optionsArray"
        :key="option.title"
        :option="option"
        :options="options"
      />
      <button
        class="option option-left-right option-active"
        @click="computeSelectedNames"
      >
        Find Names
      </button>
    </div>
    <div class="card-container">
      <div v-for="name in selectedNames" :key="name.toString()" class="card">
        {{ name }}
        <p>x</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  font-display: Arial, Helvetica, sans-serif;
  color: rgb(27, 60, 138);
  max-width: 50rem;
  margin: 0 auto;
  text-align: center;
}
.container h1 {
  font-size: 3rem;
}
.options-container {
  background-color: rgb(255, 238, 236);
  border-radius: 2rem;
  padding: 1rem;
  width: 95%;
  margin: 0 auto;
  margin-top: 4rem;
  position: relative;
}
.option {
  background: white;
  outline: 0.15rem solid rgb(249, 87, 89);
  border: none;
  padding: 0.75rem;
  width: 12rem;
  font-size: 1rem;
  color: rgb(27, 60, 138);
  cursor: pointer;
  font-weight: 200;
}
.option-left-right {
  border-radius: 1rem;
  margin-top: 2rem;
}
.card-container {
  display: flex;
  margin-top: 3rem;
  flex-wrap: wrap;
}
.card {
  background-color: rgb(27, 60, 138);
  width: 28%;
  color: white;
  border-radius: 1rem;
  padding: 1rem;
  margin-right: 0.5rem;
  margin-bottom: 1rem;
  position: relative;
}
.card p {
  position: absolute;
  top: -30%;
  left: 92.5%;
  cursor: pointer;
  color: rgba(255, 255, 255, 0.178);
}
</style>
