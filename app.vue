<script setup lang="ts">
import { Gender, Popularity, Length, names } from "@/data";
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
const activeClass = (
  property: "gender" | "popularity" | "length",
  val: Gender | Popularity | Length
) => {
  return options[property] === val ? "option-active" : "";
};
</script>

<template>
  <div class="container">
    <h1>Baby Name Generator</h1>
    <p>Choose your options and click the "Find Names" button bellow</p>
    <div class="options-container">
      <div class="option-container">
        <h4>1) Choose a gender</h4>
        <div class="option-buttons">
          <button
            class="option option-left"
            :class="activeClass('gender', Gender.BOY)"
            @click="options.gender = Gender.BOY"
          >
            Boy
          </button>
          <button
            class="option"
            :class="activeClass('gender', Gender.UNISEX)"
            @click="options.gender = Gender.UNISEX"
          >
            Unisex
          </button>
          <button
            class="option option-right"
            :class="activeClass('gender', Gender.GIRL)"
            @click="options.gender = Gender.GIRL"
          >
            Girl
          </button>
        </div>
      </div>
      <div class="option-container">
        <h4>2) Choose the name's popularity</h4>
        <div class="option-buttons">
          <button
            class="option option-left"
            :class="activeClass('popularity', Popularity.TRENDY)"
            @click="options.popularity = Popularity.TRENDY"
          >
            Trendy
          </button>
          <button
            class="option option-right"
            :class="activeClass('popularity', Popularity.UNIQUE)"
            @click="options.popularity = Popularity.UNIQUE"
          >
            Unique
          </button>
        </div>
      </div>
      <div class="option-container">
        <h4>3) Choose name's length</h4>
        <div class="option-buttons">
          <button
            class="option option-left"
            :class="activeClass('length', Length.LONG)"
            @click="options.length = Length.LONG"
          >
            Long
          </button>
          <button
            class="option"
            :class="activeClass('length', Length.ALL)"
            @click="options.length = Length.ALL"
          >
            All
          </button>
          <button
            class="option option-right"
            :class="activeClass('length', Length.SHORT)"
            @click="options.length = Length.SHORT"
          >
            Short
          </button>
        </div>
      </div>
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
.option-container {
  margin-bottom: 2rem;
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
.option-left {
  border-radius: 1rem 0 0 1rem;
}
.option-right {
  border-radius: 0 1rem 1rem 0;
}
.option-left-right {
  border-radius: 1rem;
  margin-top: 2rem;
}
.option-active {
  background-color: rgb(249, 87, 89);
  color: white;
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
