<template>
  <main class='dashboard'>
    <section class='widget clock-card'>
      <div class='widget-header'>
        <h2>Current Time</h2>
        <span class='micro-label'>Live updates</span>
      </div>
      <p class='time'>{{ formattedTime }}</p>
      <p class='date'>{{ formattedDate }}</p>
      <p class='location-label'>{{ locationDefaults.label }}</p>
    </section>

    <section class='widget weather-card'>
      <div class='widget-header'>
        <h2>Weather</h2>
        <button type='button' class='ghost' @click='fetchWeather' :disabled='weatherLoading'>
          Refresh
        </button>
      </div>
      <div v-if='weatherLoading' class='status'>Loading weather…</div>
      <div v-else-if='weatherError' class='status error'>{{ weatherError }}</div>
      <div v-else-if='weatherData?.current_weather' class='weather-body'>
        <p class='weather-temp'>{{ Math.round(weatherData.current_weather.temperature) }}°C</p>
        <p class='weather-description'>{{ weatherDescription }}</p>
        <p class='weather-meta'>
          <span>Wind {{ Math.round(weatherData.current_weather.windspeed) }} km/h</span>
          <span v-if='weatherTimestamp'>Updated {{ weatherTimestamp }}</span>
        </p>
      </div>
      <p v-else class='status'>Weather data is not available yet.</p>
    </section>

    <section class='widget todo-card'>
      <div class='widget-header'>
        <h2>Todo List</h2>
        <span class='micro-label'>{{ pendingCount }} pending</span>
      </div>
      <form class='todo-form' @submit.prevent='addTodo'>
        <input v-model='newTodo' type='text' placeholder='What needs to get done?' autocomplete='off' />
        <button type='submit'>Add</button>
      </form>
      <p class='todo-summary' v-if='totalTodos'>
        Completed {{ completedCount }} / {{ totalTodos }}
      </p>
      <p class='todo-summary' v-else>Start by adding a task.</p>
      <ul class='todo-list'>
        <li v-for='todo in todos' :key='todo.id' :class='{ done: todo.done }'>
          <label>
            <input type='checkbox' :checked='todo.done' @change='toggleTodoStatus(todo)' />
            <span>{{ todo.text }}</span>
          </label>
          <button type='button' class='ghost' @click='removeTodo(todo.id)'>Remove</button>
        </li>
      </ul>
    </section>

    <section class='widget quote-card'>
      <div class='widget-header'>
        <h2>Motivational Quote</h2>
        <button type='button' class='ghost' @click='fetchQuote' :disabled='quoteLoading'>
          New quote
        </button>
      </div>
      <p v-if='quoteLoading' class='status'>Fetching inspiration…</p>
      <p v-else-if='quoteError' class='status error'>{{ quoteError }}</p>
      <p v-else class='quote'>“{{ quoteData.text }}”</p>
      <p class='quote-author' v-if='quoteData.author'>— {{ quoteData.author }}</p>
    </section>
  </main>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';

const currentTime = ref(new Date());
const formattedTime = computed(() =>
  currentTime.value.toLocaleTimeString('en-US', {
    hour: 'numeric',
    minute: '2-digit',
    second: '2-digit',
  })
);
const formattedDate = computed(() =>
  currentTime.value.toLocaleDateString('en-US', {
    weekday: 'long',
    month: 'long',
    day: 'numeric',
    year: 'numeric',
  })
);

let clockTimer;

const locationDefaults = {
  label: 'San Francisco, CA',
  latitude: 37.7749,
  longitude: -122.4194,
};

const weatherData = ref(null);
const weatherLoading = ref(false);
const weatherError = ref('');
const weatherDescriptions = {
  0: 'Clear sky',
  1: 'Mainly clear',
  2: 'Partly cloudy',
  3: 'Overcast',
  45: 'Foggy',
  48: 'Depositing rime fog',
  51: 'Light drizzle',
  53: 'Moderate drizzle',
  55: 'Dense drizzle',
  56: 'Freezing drizzle',
  57: 'Freezing drizzle',
  61: 'Light rain',
  63: 'Moderate rain',
  65: 'Heavy rain',
  66: 'Freezing rain',
  67: 'Freezing rain',
  71: 'Light snow',
  73: 'Moderate snow',
  75: 'Heavy snow',
  77: 'Snow grains',
  80: 'Light showers',
  81: 'Moderate showers',
  82: 'Violent showers',
  85: 'Light snow showers',
  86: 'Heavy snow showers',
  95: 'Thunderstorms',
  96: 'Thunderstorm with hail',
  99: 'Thunderstorm with heavy hail',
};

const weatherDescription = computed(() =>
  weatherDescriptions[weatherData.value?.current_weather?.weathercode] ?? 'Clear sky'
);

const weatherTimestamp = computed(() => {
  const timestamp = weatherData.value?.current_weather?.time;
  if (!timestamp) {
    return '';
  }
  return new Date(timestamp).toLocaleTimeString('en-US', {
    hour: 'numeric',
    minute: '2-digit',
  });
});

async function fetchWeather() {
  weatherLoading.value = true;
  weatherError.value = '';
  try {
    const response = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${locationDefaults.latitude}&longitude=${locationDefaults.longitude}&current_weather=true&timezone=auto`
    );
    if (!response.ok) {
      throw new Error('Weather service is unreachable.');
    }
    weatherData.value = await response.json();
  } catch (error) {
    weatherError.value = error.message || 'Unable to load weather.';
    weatherData.value = null;
  } finally {
    weatherLoading.value = false;
  }
}

const quoteData = ref({ text: '', author: '' });
const quoteLoading = ref(false);
const quoteError = ref('');

async function fetchQuote() {
  quoteLoading.value = true;
  quoteError.value = '';
  try {
    const response = await fetch('https://api.quotable.io/random?maxLength=120');
    if (!response.ok) {
      throw new Error('Quote service is unreachable.');
    }
    const payload = await response.json();
    quoteData.value = {
      text: payload.content,
      author: payload.author,
    };
  } catch (error) {
    quoteError.value = error.message || 'Unable to load a quote right now.';
  } finally {
    quoteLoading.value = false;
  }
}

const todos = ref([]);
const newTodo = ref('');
const pendingCount = computed(() => todos.value.filter((todo) => !todo.done).length);
const completedCount = computed(() => todos.value.filter((todo) => todo.done).length);
const totalTodos = computed(() => todos.value.length);

function addTodo() {
  const trimmed = newTodo.value.trim();
  if (!trimmed) {
    return;
  }
  todos.value.unshift({
    id: Date.now(),
    text: trimmed,
    done: false,
  });
  newTodo.value = '';
}

function toggleTodoStatus(todo) {
  todo.done = !todo.done;
}

function removeTodo(id) {
  todos.value = todos.value.filter((todo) => todo.id !== id);
}

onMounted(() => {
  clockTimer = setInterval(() => {
    currentTime.value = new Date();
  }, 1000);
  fetchWeather();
  fetchQuote();
});

onBeforeUnmount(() => {
  if (clockTimer) {
    clearInterval(clockTimer);
  }
});
</script>
