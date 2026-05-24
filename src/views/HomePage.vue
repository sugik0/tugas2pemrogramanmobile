<template>
  <ion-page>
    <ion-header class="ion-no-border">
      
      <ion-toolbar color="light">
        <ion-title class="judul-aplikasi">Aplikasi Prakiraan Suhu</ion-title>
      </ion-toolbar>

      <WeatherWidget 
        v-if="!isLoading" 
        :weather="currentWeather" 
        :theme="temaWidget" 
        :salam="salamText"
        :formatTime="formatTanggalWaktu"
      />
      
      <ion-segment v-if="!isLoading" v-model="pilihanTab" class="segmen-tab">
        <ion-segment-button value="prakiraan">Prakiraan</ion-segment-button>
        <ion-segment-button value="histori">Histori</ion-segment-button>
      </ion-segment>
 
    </ion-header>

    <ion-content color="light">
      <div v-if="isLoading" class="loading-center">
        <ion-spinner name="crescent" color="primary"></ion-spinner>
      </div>

      <WeatherList 
        v-else-if="pilihanTab === 'prakiraan'"
        title="Tren 24 Jam ke Depan"
        :data="weatherData"
        :formatJam="formatJamList"
      />
      
      <WeatherList 
        v-else
        title="Histori 24 Jam Terakhir"
        :data="historyData"
        :formatJam="formatJamList"
      />
    </ion-content>
  </ion-page>
</template>

<script setup>
import WeatherWidget from '../components/WeatherWidget.vue';
import WeatherList from '../components/WeatherList.vue';
import { ref, onMounted } from 'vue';
import { 
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent, 
  IonSpinner, IonSegment, IonSegmentButton
} from '@ionic/vue';

const jamLokal = new Date().getHours();

let temaNow = '';
let salamNow = '';

if (jamLokal >= 4 && jamLokal < 11) {
  temaNow = 'tema-pagi';
  salamNow = 'Pagi';
} else if (jamLokal >= 11 && jamLokal < 15) {
  temaNow = 'tema-siang';
  salamNow = 'Siang';
} else if (jamLokal >= 15 && jamLokal < 18) {
  temaNow = 'tema-sore';
  salamNow = 'Sore';
} else {
  temaNow = 'tema-malam';
  salamNow = 'Malam';
}

const salamText = ref(salamNow);
const temaWidget = ref(temaNow);
const weatherData = ref([]);
const historyData = ref([]);
const currentWeather = ref(null); 
const isLoading = ref(true);      
const pilihanTab = ref('prakiraan');

const fetchWeather = async () => {
  try {
    const response = await fetch('https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m');
    const data = await response.json();

    const waktuSekarang = new Date();
    let indexSekarang = data.hourly.time.findIndex(timeStr => {
      const apiTime = new Date(timeStr);
      return apiTime.getDate() === waktuSekarang.getDate() && 
             apiTime.getHours() === waktuSekarang.getHours();
    });
    if (indexSekarang === -1) indexSekarang = 0;

    currentWeather.value = {
      time: data.hourly.time[indexSekarang],
      temperature: data.hourly.temperature_2m[indexSekarang]
    };

    const timesPrakiraan = data.hourly.time.slice(indexSekarang + 1, indexSekarang + 25);
    const tempsPrakiraan = data.hourly.temperature_2m.slice(indexSekarang + 1, indexSekarang + 25);

    weatherData.value = timesPrakiraan.map((waktu, i) => ({
      time: waktu,
      temperature: tempsPrakiraan[i]
    }));

    const timesHistori = data.hourly.time.slice(0, indexSekarang).reverse();
    const tempsHistori = data.hourly.temperature_2m.slice(0, indexSekarang).reverse();
    
    historyData.value = timesHistori.map((waktu, i) => ({
      time: waktu,
      temperature: tempsHistori[i]
    }));

  } catch (error) {
    console.error('Gagal mengambil data:', error);
  } finally {
    isLoading.value = false;
  }
};

const formatTanggalWaktu = (waktu) => {
  const d = new Date(waktu);
  const tgl = d.toLocaleDateString('id-ID', { day: 'numeric', month: 'short' , year: 'numeric' }); 
  const jam = d.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' }); 
  return `${tgl} | Pukul ${jam}`;
};

const formatJamList = (waktu) => {
  const d = new Date(waktu);
  const tgl = d.toLocaleDateString('id-ID', { weekday: 'short', day: 'numeric', month: 'short' });
  const jam = d.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
  return `${tgl} - ${jam}`;
};

onMounted(() => {
  fetchWeather();
});
</script>

<style scoped>
.loading-center { display: flex; justify-content: center; align-items: center; height: 60vh; }

.judul-aplikasi { font-weight: 700; color: var(--ion-text-color); letter-spacing: 0.5px; }

/* CSS Segment */
.segmen-tab {
  margin: 15px;
  border-radius: 8px;
  --background: var(--ion-color-light); /* Background segment */
}

/* 2. Atur TOMBOLNYA secara spesifik (INI KUNCI SOLUSINYA) */
.segmen-tab { margin: 15px 15px 5px 15px; background-color: var(--ion-color-light); color: var(--ion-text-color); border-radius: 8px; }
.segmen-tab ion-label { color: var(--ion-text-color); font-weight: 600; font-size : 1rem; } 

</style>