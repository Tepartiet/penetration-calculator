<script setup lang="ts">
import { ref } from 'vue';


const vel = ref<number | ''>('');
const caliber = ref<number | ''>('');
const mass = ref<number | ''>('');
const krupp = ref<number | ''>('');

const pen = ref<number>();

function emptyInputs(): boolean {
  return (
    vel.value === '' ||
    caliber.value === '' ||
    mass.value === '' ||
    krupp.value === ''
  );
}

function calculatePen() {
  if (emptyInputs()) {
    pen.value = undefined;
    return;
  }

  const VELOCITY = vel.value as number;
  const CALIBER = caliber.value as number;
  const MASS = mass.value as number;
  const KRUPP = krupp.value as number;
  
  const kineticFactor = Math.pow(MASS * VELOCITY * VELOCITY, 0.69);
  const caliberFactor = Math.pow(CALIBER / 1000, -1.07);
  pen.value = Math.floor(KRUPP * kineticFactor * caliberFactor * 0.0000001);
}
</script>

<template>
  <div class="w-screen h-screen flex items-center justify-center">
    <div class="w-100 h-150 p-10 bg-slate-600 rounded flex flex-col items-center gap-5">
      <h1 class="main-text text-3xl mb-10">Penetration Calculator</h1>

      <input v-model="vel" type="number" class="bg-white rounded p-2 font-wows" placeholder="Velocity (m/s)" @input="calculatePen">
      <input v-model="caliber" type="number" class="bg-white rounded p-2 font-wows" placeholder="Caliber (mm)" @input="calculatePen">
      <input v-model="mass" type="number" class="bg-white rounded p-2 font-wows" placeholder="Mass (kg)" @input="calculatePen">
      <input v-model="krupp" type="number" class="bg-white rounded p-2 font-wows" placeholder="Krupp" @input="calculatePen">

      <p v-show="pen !== undefined" class="main-text mt-20 text-3xl">{{ pen }} mm</p>
    </div>
  </div>
</template>
