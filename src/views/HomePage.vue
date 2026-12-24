<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <div v-if="loading" class="ion-text-center ion-padding">
        <ion-spinner></ion-spinner>
        <p>Memuat data cuaca...</p>
      </div>

      <div v-else-if="error" class="ion-text-center ion-padding">
        <p>{{ error }}</p>
      </div>

      <ion-list v-else>
        <ion-item v-for="(item, index) in hourlyWeather" :key="index">
          <ion-label>
            <h2>{{ item.time }}</h2>
            <p>{{ item.temp }} °C</p>
          </ion-label>
        </ion-item>
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonItem,
  IonLabel,
  IonSpinner
} from '@ionic/vue';
import axios from 'axios';
import { defineComponent } from 'vue';

interface WeatherEntry {
  time: string;
  temp: number;
}

export default defineComponent({
  name: 'HomePage',
  components: {
    IonPage,
    IonHeader,
    IonToolbar,
    IonTitle,
    IonContent,
    IonList,
    IonItem,
    IonLabel,
    IonSpinner
  },
  data() {
    return {
      loading: true,
      error: '',
      hourlyWeather: [] as WeatherEntry[]
    };
  },
  mounted() {
    this.fetchWeather();
  },
  methods: {
    async fetchWeather() {
      this.loading = true;
      this.error = '';
      try {
        const url =
          'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m';
        const response = await axios.get(url);
        const times: string[] = response.data.hourly.time || [];
        const temps: number[] = response.data.hourly.temperature_2m || [];

        this.hourlyWeather = times.slice(0, 10).map((time, idx) => ({
          time,
          temp: temps[idx]
        }));
      } catch {
        this.error = 'Gagal memuat data cuaca.';
      } finally {
        this.loading = false;
      }
    }
  }
});
</script>
