<script setup lang="ts">
import type { Category, Gender, Length, Popularity } from "@/data";

interface OptionProps {
  option: {
    title: string;
    category: Category;
    buttons: Gender[] | Popularity[] | Length[];
  };
  options: {
    gender: Gender;
    popularity: Popularity;
    length: Length;
  };
}

const props = defineProps<OptionProps>();

const activeClass = (property: Category, val: Gender | Popularity | Length) => {
  return props.options[property] === val ? "option-active" : "";
};
</script>

<template>
  <div class="option-container">
    <h4>{{ option.title }}</h4>
    <div class="option-buttons">
      <button
        v-for="value in option.buttons"
        :key="value"
        class="option"
        :class="activeClass(option.category, value)"
        @click="
          (options[option.category] as Gender | Popularity | Length) = value
        "
      >
        {{ value }}
      </button>
    </div>
  </div>
</template>

<style scoped>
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
.option:nth-child(1) {
  border-radius: 1rem 0 0 1rem;
}
.option:nth-last-child(1) {
  border-radius: 0 1rem 1rem 0;
}
.option-active {
  background-color: rgb(249, 87, 89);
  color: white;
}
</style>
