<template>
  <div>
    <h3 class="list-title">{{ title }}</h3>
    <ion-list inset="true" class="custom-list">
      <ion-item v-for="(item, index) in data" :key="index">
        <ion-label>
          <h2>{{ formatJam(item.time) }}</h2>
        </ion-label>
        <ion-note slot="end" class="list-temp">
          {{ item.temperature }}°C
        </ion-note>
      </ion-item>
    </ion-list>
  </div>
</template>

<script setup>
import { IonList, IonItem, IonLabel, IonNote } from '@ionic/vue';
defineProps(['data', 'title', 'formatJam']);
</script>

<style scoped>
.list-title { color: var(--ion-text-color); font-weight: 600; margin: 15px 0 10px 20px; font-size: 1rem; }
.custom-list { background: transparent; }
ion-item ion-label h2 { font-size: 1rem; color: var(--ion-text-color); }
.list-temp { color: var(--ion-text-color); font-size: 1rem; }
</style>