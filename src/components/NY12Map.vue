<template>
  <div class="map-container">
    <div class="courtesy">Courtesy of <a href="http://varelaforcongress.com" target="_blank" rel="noopener">varelaforcongress.com</a></div>
    <div v-if="loading" class="loading">Loading map…</div>
    <div v-if="error" class="error">{{ error }}</div>

    <div class="controls">
      <label :class="{ active: layer === 'district' }" @click="setLayer('district')">
        <span class="swatch district-swatch"></span> District outline
      </label>
      <label :class="{ active: layer === 'hispanic' }" @click="setLayer('hispanic')">
        <span class="swatch hispanic-swatch"></span> Spanish-speaking (% Hispanic/Latino)
      </label>
      <label :class="{ active: layer === 'young' }" @click="setLayer('young')">
        <span class="swatch young-swatch"></span> Young voters (% age 18–34)
      </label>
      <label :class="{ active: layer === 'democrat' }" @click="setLayer('democrat')">
        <span class="swatch democrat-swatch"></span> Registered Democrats (% of voters)
      </label>
      <label :class="{ active: layer === 'unaffiliated' }" @click="setLayer('unaffiliated')">
        <span class="swatch unaffiliated-swatch"></span> Unaffiliated voters (% of voters)
      </label>
      <label :class="{ active: layer === 'republican' }" @click="setLayer('republican')">
        <span class="swatch republican-swatch"></span> Registered Republicans (% of voters)
      </label>
      <label :class="{ active: layer === 'male_unaff_over50' }" @click="setLayer('male_unaff_over50')">
        <span class="swatch male-unaff-over50-swatch"></span> Male unaffiliated voters 50+ (% of voters)
      </label>
      <label :class="{ active: layer === 'arab_unaff_over50' }" @click="setLayer('arab_unaff_over50')">
        <span class="swatch arab-unaff-over50-swatch"></span> Arab-speaking male unaffiliated voters 50+ (% of voters)
      </label>
    </div>

    <div id="ny-map" ref="mapEl"></div>

    <div v-if="layer !== 'district'" class="legend">
      <div class="legend-title">
        {{ layer === 'hispanic'           ? '% Hispanic/Latino'
         : layer === 'young'              ? '% age 18–34'
         : layer === 'democrat'           ? '% Registered Democrat'
         : layer === 'republican'         ? '% Registered Republican'
         : layer === 'male_unaff_over50'  ? '% Male unaffiliated, age 50+'
         : layer === 'arab_unaff_over50'  ? '% Arab-speaking male unaffiliated, age 50+'
         :                                  '% Unaffiliated' }}
      </div>
      <div class="legend-scale">
        <span v-for="item in activeLegend" :key="item.label" class="legend-item">
          <span class="legend-color" :style="{ background: item.color }"></span>
          {{ item.label }}
        </span>
      </div>
      <div class="legend-note">
        {{ layer === 'hispanic'          ? 'Source: ACS 2023 5-yr, Census tracts within NY-12'
         : layer === 'young'             ? 'Source: ACS 2023 5-yr, voting-age pop.'
         : layer === 'male_unaff_over50' ? 'Source: NY BOE enrollment by gender/age (placeholder data)'
         : layer === 'arab_unaff_over50' ? 'Source: ACS Arabic-speaking pop. × BOE enrollment (placeholder data)'
         :                                 'Source: NY Board of Elections enrollment by Assembly District' }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

type LayerName = 'district' | 'hispanic' | 'young' | 'democrat' | 'unaffiliated' | 'republican' | 'male_unaff_over50' | 'arab_unaff_over50'

const mapEl = ref<HTMLElement | null>(null)
const loading = ref(true)
const error = ref('')
const layer = ref<LayerName>('district')

let map: L.Map | null = null
let districtLayer: L.GeoJSON | null = null
let hispanicLayer: L.GeoJSON | null = null
let youngLayer: L.GeoJSON | null = null
let democratLayer: L.GeoJSON | null = null
let unaffiliatedLayer: L.GeoJSON | null = null
let republicanLayer: L.GeoJSON | null = null
let maleUnaffOver50Layer: L.GeoJSON | null = null
let arabUnaffOver50Layer: L.GeoJSON | null = null
let demoData: any = null
let voterData: any = null

// Color scales — tuned for NY-12's demographic profile
const hispanicBreaks = [0, 5, 10, 20, 35, 100]
const hispanicColors = ['#fff5f0', '#fca082', '#fb5b34', '#cb1a1c', '#67000d']

const youngBreaks = [0, 10, 15, 20, 25, 100]
const youngColors  = ['#f7fbff', '#9ecae1', '#4292c6', '#2171b5', '#084594']

// NY-12 is heavily Democratic; scale starts higher
const demBreaks = [0, 55, 65, 72, 80, 100]
const demColors = ['#edf8e9', '#bae4b3', '#74c476', '#31a354', '#006d2c']

const unaffBreaks = [0, 10, 15, 20, 25, 100]
const unaffColors = ['#feedde', '#fdbe85', '#fd8d3c', '#e6550d', '#a63603']

// NY-12 has low Republican registration
const repBreaks = [0, 5, 8, 12, 20, 100]
const repColors = ['#fee5d9', '#fcbba1', '#fc9272', '#fb6a4a', '#cb181d']

const maleUnaffOver50Breaks = [0, 3.0, 3.5, 4.0, 4.5, 100]
const maleUnaffOver50Colors = ['#f2f0f7', '#cbc9e2', '#9e9ac8', '#756bb1', '#54278f']

const arabUnaffOver50Breaks = [0, 0.15, 0.18, 0.21, 0.24, 100]
const arabUnaffOver50Colors = ['#f0f9e8', '#bae4bc', '#7bccc4', '#43a2ca', '#0868ac']

function colorFor(value: number, breaks: number[], colors: string[]): string {
  for (let i = 0; i < breaks.length - 1; i++) {
    if (value < breaks[i + 1]) return colors[i]
  }
  return colors[colors.length - 1]
}

const activeLegend = computed(() => {
  const [breaks, colors] =
    layer.value === 'hispanic'            ? [hispanicBreaks,         hispanicColors]
    : layer.value === 'young'             ? [youngBreaks,            youngColors]
    : layer.value === 'democrat'          ? [demBreaks,              demColors]
    : layer.value === 'republican'        ? [repBreaks,              repColors]
    : layer.value === 'male_unaff_over50' ? [maleUnaffOver50Breaks,  maleUnaffOver50Colors]
    : layer.value === 'arab_unaff_over50' ? [arabUnaffOver50Breaks,  arabUnaffOver50Colors]
    :                                       [unaffBreaks,            unaffColors]
  return colors.map((c, i) => ({
    color: c,
    label: `${breaks[i]}–${breaks[i + 1]}%`,
  }))
})

function buildDemoLayers() {
  if (!map) return

  if (demoData) {
    hispanicLayer = L.geoJSON(demoData, {
      style: (f) => ({
        fillColor: colorFor(f?.properties.pct_hispanic ?? 0, hispanicBreaks, hispanicColors),
        fillOpacity: 0.75,
        color: '#666',
        weight: 0.5,
      }),
      onEachFeature: (f, l) => {
        const p = f.properties
        l.bindTooltip(
          `<strong>Tract ${p.TRACT}</strong><br>` +
          `Hispanic/Latino: <b>${p.pct_hispanic}%</b><br>` +
          `Spanish-speaking: <b>${p.pct_spanish}%</b><br>` +
          `Pop: ${p.total_pop.toLocaleString()}`,
          { sticky: true }
        )
      },
    })

    youngLayer = L.geoJSON(demoData, {
      style: (f) => ({
        fillColor: colorFor(f?.properties.pct_young ?? 0, youngBreaks, youngColors),
        fillOpacity: 0.75,
        color: '#666',
        weight: 0.5,
      }),
      onEachFeature: (f, l) => {
        const p = f.properties
        l.bindTooltip(
          `<strong>Tract ${p.TRACT}</strong><br>` +
          `Age 18–34: <b>${p.pct_young}%</b><br>` +
          `Pop: ${p.total_pop.toLocaleString()}`,
          { sticky: true }
        )
      },
    })
  }

  if (voterData) {
    democratLayer = L.geoJSON(voterData, {
      style: (f) => ({
        fillColor: f?.properties.pct_dem != null
          ? colorFor(f.properties.pct_dem, demBreaks, demColors)
          : '#ccc',
        fillOpacity: 0.75,
        color: '#666',
        weight: 0.5,
      }),
      onEachFeature: (f, l) => {
        const p = f.properties
        l.bindTooltip(
          `<strong>AD-${p.ad_number} ${p.ad_name}</strong><br>` +
          (p.pct_dem != null
            ? `Registered Democrat: <b>${p.pct_dem}%</b>`
            : 'No data'),
          { sticky: true }
        )
      },
    })

    unaffiliatedLayer = L.geoJSON(voterData, {
      style: (f) => ({
        fillColor: f?.properties.pct_unaffiliated != null
          ? colorFor(f.properties.pct_unaffiliated, unaffBreaks, unaffColors)
          : '#ccc',
        fillOpacity: 0.75,
        color: '#666',
        weight: 0.5,
      }),
      onEachFeature: (f, l) => {
        const p = f.properties
        l.bindTooltip(
          `<strong>AD-${p.ad_number} ${p.ad_name}</strong><br>` +
          (p.pct_unaffiliated != null
            ? `Unaffiliated: <b>${p.pct_unaffiliated}%</b>`
            : 'No data'),
          { sticky: true }
        )
      },
    })

    republicanLayer = L.geoJSON(voterData, {
      style: (f) => ({
        fillColor: f?.properties.pct_rep != null
          ? colorFor(f.properties.pct_rep, repBreaks, repColors)
          : '#ccc',
        fillOpacity: 0.75,
        color: '#666',
        weight: 0.5,
      }),
      onEachFeature: (f, l) => {
        const p = f.properties
        l.bindTooltip(
          `<strong>AD-${p.ad_number} ${p.ad_name}</strong><br>` +
          (p.pct_rep != null
            ? `Registered Republican: <b>${p.pct_rep}%</b>`
            : 'No data'),
          { sticky: true }
        )
      },
    })

    maleUnaffOver50Layer = L.geoJSON(voterData, {
      style: (f) => ({
        fillColor: f?.properties.pct_male_unaff_over50 != null
          ? colorFor(f.properties.pct_male_unaff_over50, maleUnaffOver50Breaks, maleUnaffOver50Colors)
          : '#ccc',
        fillOpacity: 0.75,
        color: '#666',
        weight: 0.5,
      }),
      onEachFeature: (f, l) => {
        const p = f.properties
        l.bindTooltip(
          `<strong>AD-${p.ad_number} ${p.ad_name}</strong><br>` +
          (p.pct_male_unaff_over50 != null
            ? `Male unaffiliated voters 50+: <b>${p.pct_male_unaff_over50}%</b>`
            : 'No data'),
          { sticky: true }
        )
      },
    })

    arabUnaffOver50Layer = L.geoJSON(voterData, {
      style: (f) => ({
        fillColor: f?.properties.pct_arab_unaff_over50 != null
          ? colorFor(f.properties.pct_arab_unaff_over50, arabUnaffOver50Breaks, arabUnaffOver50Colors)
          : '#ccc',
        fillOpacity: 0.75,
        color: '#666',
        weight: 0.5,
      }),
      onEachFeature: (f, l) => {
        const p = f.properties
        l.bindTooltip(
          `<strong>AD-${p.ad_number} ${p.ad_name}</strong><br>` +
          (p.pct_arab_unaff_over50 != null
            ? `Arab-speaking male unaffiliated voters 50+: <b>${p.pct_arab_unaff_over50}%</b>`
            : 'No data'),
          { sticky: true }
        )
      },
    })
  }
}

function setLayer(name: LayerName) {
  if (!map) return
  layer.value = name
  hispanicLayer?.remove()
  youngLayer?.remove()
  democratLayer?.remove()
  unaffiliatedLayer?.remove()
  republicanLayer?.remove()
  maleUnaffOver50Layer?.remove()
  arabUnaffOver50Layer?.remove()
  districtLayer?.remove()

  if (name === 'district') {
    districtLayer?.addTo(map)
  } else if (name === 'hispanic') {
    hispanicLayer?.addTo(map)
    districtLayer?.addTo(map)
  } else if (name === 'young') {
    youngLayer?.addTo(map)
    districtLayer?.addTo(map)
  } else if (name === 'democrat') {
    democratLayer?.addTo(map)
    districtLayer?.addTo(map)
  } else if (name === 'unaffiliated') {
    unaffiliatedLayer?.addTo(map)
    districtLayer?.addTo(map)
  } else if (name === 'republican') {
    republicanLayer?.addTo(map)
    districtLayer?.addTo(map)
  } else if (name === 'male_unaff_over50') {
    maleUnaffOver50Layer?.addTo(map)
    districtLayer?.addTo(map)
  } else if (name === 'arab_unaff_over50') {
    arabUnaffOver50Layer?.addTo(map)
    districtLayer?.addTo(map)
  }
}

watch(layer, setLayer)

onMounted(async () => {
  if (!mapEl.value) return

  map = L.map(mapEl.value).setView([40.77, -73.98], 12)
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>',
    maxZoom: 18,
  }).addTo(map)

  try {
    const [districtRes, demoRes] = await Promise.all([
      fetch('/ny12.geojson'),
      fetch('/ny12-demo.geojson'),
    ])
    if (!districtRes.ok) throw new Error(`district HTTP ${districtRes.status}`)
    if (!demoRes.ok)     throw new Error(`demo HTTP ${demoRes.status}`)

    const districtGeojson = await districtRes.json()
    demoData = await demoRes.json()

    const voterRes = await fetch('/ny12-voters.geojson').catch(() => null)
    if (voterRes?.ok) voterData = await voterRes.json()

    districtLayer = L.geoJSON(districtGeojson, {
      style: { color: '#c0392b', weight: 3, fillOpacity: 0, interactive: false },
    })

    buildDemoLayers()
    setLayer('district')

    districtLayer!.addTo(map)
    map.fitBounds(districtLayer!.getBounds(), { padding: [30, 30] })

  } catch (e: any) {
    error.value = `Failed to load map data: ${e.message}`
  } finally {
    loading.value = false
  }
})

onUnmounted(() => {
  map?.remove()
})
</script>

<style scoped>
.map-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: sans-serif;
}

.courtesy {
  align-self: flex-start;
  font-size: 11px;
  color: #888;
  margin-bottom: 4px;
}

.courtesy a {
  color: #888;
}

.controls {
  display: flex;
  gap: 1rem;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
  justify-content: center;
}

.controls label {
  cursor: pointer;
  padding: 5px 12px;
  border-radius: 4px;
  border: 1px solid #ccc;
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 6px;
  user-select: none;
  background: #f9f9f9;
}

.controls label.active {
  border-color: #333;
  background: #fff;
  font-weight: 600;
}

.swatch {
  display: inline-block;
  width: 14px;
  height: 14px;
  border-radius: 2px;
}

.district-swatch           { background: #c0392b; }
.hispanic-swatch           { background: #fb5b34; }
.young-swatch              { background: #2171b5; }
.democrat-swatch           { background: #31a354; }
.unaffiliated-swatch       { background: #fd8d3c; }
.republican-swatch         { background: #fb6a4a; }
.male-unaff-over50-swatch  { background: #756bb1; }
.arab-unaff-over50-swatch  { background: #43a2ca; }

#ny-map {
  width: 700px;
  height: 550px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.loading, .error { margin-bottom: 0.5rem; color: #555; }
.error { color: #c0392b; }

.legend {
  margin-top: 0.5rem;
  font-size: 12px;
  text-align: center;
}

.legend-title { font-weight: 600; margin-bottom: 4px; }

.legend-scale {
  display: flex;
  gap: 4px;
  justify-content: center;
  flex-wrap: wrap;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 3px;
}

.legend-color {
  display: inline-block;
  width: 16px;
  height: 12px;
  border: 1px solid #aaa;
}

.legend-note { color: #888; margin-top: 4px; font-size: 11px; }
</style>
