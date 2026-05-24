<!-- components/WeatherWidget.vue -->
<template>
  <div class="widget-wrapper">
    <ion-card class="weather-widget" :class="theme">
      <ion-card-content>
        <div class="widget-header">
          <span class="widget-greeting">Selamat {{ salam }} !</span>
          <span class="widget-location">Jakarta</span>
        </div>
        <div class="widget-body">
          <div class="widget-temp-group">
            <div class="widget-icon">🌡️</div>
            <div class="widget-temp">
              <span class="temp-value">{{ weather.temperature }}</span>
              <span class="temp-unit">°C</span>
            </div>
          </div>
          <div class="widget-time-badge">
            <span class="time-text">Terakhir diperbarui:</span>
            <span class="time-value">{{ formatTime(weather.time) }}</span>
          </div>
        </div>
      </ion-card-content>
    </ion-card>
  </div>
</template>

<script setup>
import { IonCard, IonCardContent } from '@ionic/vue';
defineProps(['weather', 'theme', 'salam', 'formatTime']);
</script>

<style scoped>
/* Pindahkan semua CSS terkait widget dari file utama ke sini */
.widget-wrapper { background-color: var(--ion-color-light); padding: 5px 0; }
.weather-widget { margin: 0 15px; border-radius: 20px; color: white; box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2); transition: background 0.5s ease; }

/* CSS di Widget */
.widget-header { display: flex; justify-content: space-between; font-size: 1rem; font-weight: 600; padding-bottom: 10px; border-bottom: 1px solid rgba(255, 255, 255, 0.3); margin-bottom: 15px; }
.widget-body { display: flex; flex-direction: column; align-items: center; }
.widget-temp-group { display: flex; align-items: center; gap: 10px; }
.widget-icon { font-size: 3.5rem; filter: drop-shadow(0px 4px 4px rgba(0,0,0,0.3)); }
.widget-temp .temp-value { font-size: 4rem; font-weight: bold; }
.widget-temp .temp-unit { font-size: 1.5rem; vertical-align: top; }
.widget-time-badge { display: flex; flex-direction: column; align-items: center; margin-top: 15px; background-color: rgba(0, 0, 0, 0.2); padding: 8px 15px; border-radius: 16px; letter-spacing: 1px; }

/* CSS tema Widget */
.tema-pagi { background: linear-gradient(135deg, #2193b0 0%, #6dd5ed 100%); }
.tema-siang { background: linear-gradient(135deg, #2980B9 0%, #6DD5FA 100%); }
.tema-sore { background: linear-gradient(135deg, #FF7E5F 0%, #FEB47B 100%); }
.tema-malam { background: linear-gradient(135deg, #141E30 0%, #243B55 100%); }

</style>