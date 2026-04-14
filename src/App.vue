<script setup>
import { computed, onMounted, ref } from 'vue'

const API_URL = 'https://pokeapi.co/api/v2/pokemon?limit=151'

const pokemonList = ref([])
const loading = ref(true)
const error = ref('')

const search = ref('')
const selectedType = ref('all')
const sortBy = ref('id')
const selectedPokemon = ref(null)

const typeOptions = computed(() => {
  const allTypes = new Set()
  for (const pokemon of pokemonList.value) {
    for (const type of pokemon.types) {
      allTypes.add(type)
    }
  }

  return ['all', ...Array.from(allTypes).sort((a, b) => a.localeCompare(b))]
})

const filteredPokemon = computed(() => {
  const query = search.value.trim().toLowerCase()

  const list = pokemonList.value.filter((pokemon) => {
    const matchesSearch =
      pokemon.name.toLowerCase().includes(query) ||
      String(pokemon.id).includes(query)
    const matchesType =
      selectedType.value === 'all' || pokemon.types.includes(selectedType.value)

    return matchesSearch && matchesType
  })

  if (sortBy.value === 'name') {
    list.sort((a, b) => a.name.localeCompare(b.name))
  } else if (sortBy.value === 'weight') {
    list.sort((a, b) => b.weight - a.weight)
  } else {
    list.sort((a, b) => a.id - b.id)
  }

  return list
})

const featuredStats = computed(() => {
  if (!selectedPokemon.value) {
    return []
  }

  return selectedPokemon.value.stats.map((entry) => ({
    name: entry.stat.name.replace('-', ' '),
    value: entry.base_stat,
  }))
})

function formatNumber(id) {
  return `#${String(id).padStart(3, '0')}`
}

function capitalize(value) {
  if (!value) {
    return ''
  }
  return value[0].toUpperCase() + value.slice(1)
}

function resetFilters() {
  search.value = ''
  selectedType.value = 'all'
  sortBy.value = 'id'
}

function selectPokemon(pokemon) {
  selectedPokemon.value = pokemon
}

async function loadPokemon() {
  loading.value = true
  error.value = ''

  try {
    const listResponse = await fetch(API_URL)
    if (!listResponse.ok) {
      throw new Error('Impossible de charger la liste Pokemon.')
    }

    const listData = await listResponse.json()

    const detailPromises = listData.results.map(async (entry) => {
      const detailResponse = await fetch(entry.url)
      if (!detailResponse.ok) {
        throw new Error(`Impossible de charger ${entry.name}.`)
      }

      const detail = await detailResponse.json()
      return {
        id: detail.id,
        name: detail.name,
        image:
          detail.sprites.other['official-artwork'].front_default ||
          detail.sprites.front_default,
        types: detail.types.map((item) => item.type.name),
        weight: detail.weight,
        height: detail.height,
        stats: detail.stats,
      }
    })

    const data = await Promise.all(detailPromises)
    pokemonList.value = data.sort((a, b) => a.id - b.id)
    selectedPokemon.value = pokemonList.value[0] || null
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'Erreur inconnue.'
  } finally {
    loading.value = false
  }
}

onMounted(loadPokemon)
</script>

<template>
  <main class="app-shell">
    <section class="hero">
      <div class="hero-copy-block">
        <p class="eyebrow">Edition 2025</p>
        <h1>Pokedex Pokemon</h1>
        <p class="hero-copy">
          Recherche Pokemon, filtre par type, tri et fiche detaillee en temps reel avec
          PokeAPI.
        </p>
      </div>

      <div class="hero-visual" v-if="selectedPokemon">
        <img
          class="hero-pokemon"
          :src="selectedPokemon.image"
          :alt="selectedPokemon.name"
        />
        <img class="hero-pokeball" src="/pokeball.svg" alt="Pokeball" />
      </div>
    </section>

    <section class="toolbar">
      <label class="field">
        <span>Recherche</span>
        <input
          v-model="search"
          type="text"
          placeholder="Nom ou numero..."
          aria-label="Rechercher un pokemon"
        />
      </label>

      <label class="field">
        <span>Type</span>
        <select v-model="selectedType" aria-label="Filtrer par type">
          <option v-for="type in typeOptions" :key="type" :value="type">
            {{ capitalize(type) }}
          </option>
        </select>
      </label>

      <label class="field">
        <span>Tri</span>
        <select v-model="sortBy" aria-label="Trier les pokemon">
          <option value="id">Numero</option>
          <option value="name">Nom A-Z</option>
          <option value="weight">Poids</option>
        </select>
      </label>

      <button class="reset-btn" type="button" @click="resetFilters">
        Reinitialiser
      </button>
    </section>

    <p v-if="loading" class="status">Chargement du Pokedex...</p>
    <p v-else-if="error" class="status error">{{ error }}</p>

    <section v-else class="content">
      <div class="results-header">
        <h2>Collection</h2>
        <p>{{ filteredPokemon.length }} Pokemon affiches</p>
      </div>

      <div class="pokedex-grid">
        <article
          v-for="pokemon in filteredPokemon"
          :key="pokemon.id"
          class="pokemon-card"
          :class="{ active: selectedPokemon?.id === pokemon.id }"
          @click="selectPokemon(pokemon)"
        >
          <img :src="pokemon.image" :alt="pokemon.name" loading="lazy" />
          <div>
            <p class="pokemon-id">{{ formatNumber(pokemon.id) }}</p>
            <h3>{{ capitalize(pokemon.name) }}</h3>
            <p class="chips">
              <span v-for="type in pokemon.types" :key="type">{{ capitalize(type) }}</span>
            </p>
          </div>
        </article>
      </div>

      <aside v-if="selectedPokemon" class="detail-panel">
        <img :src="selectedPokemon.image" :alt="selectedPokemon.name" />
        <p class="pokemon-id">{{ formatNumber(selectedPokemon.id) }}</p>
        <h2>{{ capitalize(selectedPokemon.name) }}</h2>

        <div class="meta">
          <p><strong>Taille:</strong> {{ selectedPokemon.height / 10 }} m</p>
          <p><strong>Poids:</strong> {{ selectedPokemon.weight / 10 }} kg</p>
        </div>

        <div class="stats">
          <p v-for="stat in featuredStats" :key="stat.name">
            <span>{{ capitalize(stat.name) }}</span>
            <progress :value="stat.value" max="255"></progress>
            <strong>{{ stat.value }}</strong>
          </p>
        </div>
      </aside>
    </section>
  </main>
</template>
