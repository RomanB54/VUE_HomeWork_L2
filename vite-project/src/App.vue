<script setup>
import { ref } from 'vue';

const inputColor = ref();

const showList = ref(true);
const showAge = ref(null);
const textColor = ref('black');
const hoverIndex = ref(null);

const users = [
  {name: "Sam", age: "25"},
  {name: "Tony", age: "26"},
  {name: "Jane", age: "29"},
  {name: "Ron", age: "40"},]

function changeColorText () {
  textColor.value = inputColor.value;
}

function onMouseOver(index) {
  hoverIndex.value = index;
}

function onMouseOut () {
  hoverIndex.value = null;
}

function hideList () {
  showList.value = !showList.value;
}

function showOrHideAge (index) {
  showAge.value = showAge.value === index ? null : index ;
}
</script>

<template>
  <div class = "main">
    <h1>User list</h1>
    <button v-on:click="hideList()">Show list</button>
    <input type="text" v-model="inputColor"></input>
    <button v-on:click="changeColorText()">Change color</button>
    <ol v-show="showList">
      <li v-for="(user, i) in users" key ="i" @mouseover="onMouseOver(i)"
       @mouseout="onMouseOut()"
      :class="{ userLiOnMouseOver: hoverIndex === i }"
      @click=showOrHideAge(i)>{{user.name}} <span v-if="showAge === i">(Age : {{ user.age }})
      </span> </li>
    </ol>
  </div>
</template>

<style scoped>

.userLiOnMouseOver {
  color: v-bind(textColor);
}

</style>
