<script setup>
import { ref, onMounted } from 'vue'

const API_URL = 'https://railroute-api.ikibagas312.workers.dev'

const daftarStasiun = ref([])
const stasiunAsal = ref('')
const stasiunTujuan = ref('')
const daftarRute = ref([])
const loading = ref(false)
const pesan = ref('')

onMounted(async () => {
  console.log('Data stasiun:', daftarStasiun.value)

  try {
    const response = await fetch(`${API_URL}/api/stations`)
    if (!response.ok) throw new Error('Gagal mengambil data stasiun')

    daftarStasiun.value = await response.json()
  } catch (error) {
    pesan.value = 'Data stasiun belum berhasil dimuat.'
    console.error(error)
  }
})

async function cariRute() {
  pesan.value = ''
  daftarRute.value = []

  if (!stasiunAsal.value || !stasiunTujuan.value) {
    pesan.value = 'Silakan pilih stasiun asal dan tujuan.'
    return
  }

  if (stasiunAsal.value === stasiunTujuan.value) {
    pesan.value = 'Stasiun asal dan tujuan tidak boleh sama.'
    return
  }

  loading.value = true

  try {
    const response = await fetch(`${API_URL}/api/connections`)
    if (!response.ok) throw new Error('Gagal mengambil koneksi')

    const koneksi = await response.json()
    const rute = cariDenganBFS(
      Number(stasiunAsal.value),
      Number(stasiunTujuan.value),
      koneksi
    )

    if (rute.length === 0) {
      pesan.value = 'Rute belum ditemukan.'
    } else {
      daftarRute.value = [rute]
    }
  } catch (error) {
    pesan.value = 'Terjadi kesalahan saat mencari rute.'
    console.error(error)
  } finally {
    loading.value = false
  }
}

// Algoritma BFS untuk mencari rute terpendek
function cariDenganBFS(asal, tujuan, koneksi) {
  const graph = {}

  koneksi.forEach(item => {
    if (!graph[item.stasiun_asal]) graph[item.stasiun_asal] = []
    if (!graph[item.stasiun_tujuan]) graph[item.stasiun_tujuan] = []

    graph[item.stasiun_asal].push(item.stasiun_tujuan)
    graph[item.stasiun_tujuan].push(item.stasiun_asal)
  })

  const antrean = [[asal]]
  const dikunjungi = new Set([asal])

  while (antrean.length > 0) {
    const rute = antrean.shift()
    const posisi = rute[rute.length - 1]

    if (posisi === tujuan) return rute

    for (const tetangga of graph[posisi] || []) {
      if (!dikunjungi.has(tetangga)) {
        dikunjungi.add(tetangga)
        antrean.push([...rute, tetangga])
      }
    }
  }

  return []
}

function namaStasiun(id) {
  return daftarStasiun.value.find(
    stasiun => stasiun.id_stasiun === id
  )?.nama_stasiun || 'Stasiun tidak dikenal'
}
</script>

<template>
  <div class="app">
    <header class="navbar">
      <div class="logo">Rail<span>Route</span></div>
      <nav>
        <a href="#beranda">Beranda</a>
        <a href="#cari rute">Cari Rute</a>
        <a href="#tentang">Tentang</a>
      </nav>
    </header>

    <main id="beranda">
      <section class="hero">
        <p class="eyebrow">TEMUKAN PERJALANANMU</p>
        <h1>Jelajahi Perjalanan<br />Kereta Api dengan Mudah</h1>
        <p class="hero-text">
          Ayo berkelana dan capai semua wishlistmu.
        </p>
      </section>

      <section id="cari-rute" class="search-card">
        <h2>Cari Rute Perjalanan</h2>
        <p class="description">
          Pilih stasiun asal dan tujuan perjalananmu.
        </p>

        <div class="form-grid">
          <div class="form-group">
            <label>Stasiun Asal</label>
            <select v-model="stasiunAsal">
              <option value="">Pilih stasiun asal</option>
              <option
                v-for="stasiun in daftarStasiun"
                :key="stasiun.id_stasiun"
                :value="stasiun.id_stasiun"
              >
                {{ stasiun.nama_stasiun }}
              </option>
            </select>
          </div>

          <div class="form-group">
            <label>Stasiun Tujuan</label>
            <select v-model="stasiunTujuan">
              <option value="">Pilih stasiun tujuan</option>
              <option
                v-for="stasiun in daftarStasiun"
                :key="stasiun.id_stasiun"
                :value="stasiun.id_stasiun"
              >
                {{ stasiun.nama_stasiun }}
              </option>
            </select>
          </div>
        </div>

        <button @click="cariRute" :disabled="loading">
          {{ loading ? 'Mencari...' : 'Cari Rute' }}
        </button>

        <p v-if="pesan" class="message">{{ pesan }}</p>
      </section>

      <section v-if="daftarRute.length" class="result-card">
        <h2>Hasil Pencarian Rute</h2>

        <div v-for="(rute, index) in daftarRute" :key="index" class="route">
          <h3>Rute {{ index + 1 }}</h3>
          <div class="station-list">
            <div
              v-for="(id, i) in rute"
              :key="id"
              class="station-item"
            >
              <span class="station-dot"></span>
              <div>
                <strong>{{ namaStasiun(id) }}</strong>
                <p>{{ i === 0 ? 'Stasiun asal' : i === rute.length - 1 ? 'Stasiun tujuan' : 'Stasiun transit' }}</p>
              </div>
            </div>
          </div>
          <p class="route-info">
            Jumlah segmen: {{ rute.length - 1 }}
          </p>
        </div>
      </section>
    </main>

    <footer id="tentang">
      <p>Aplikasi pencarian rute kereta api untuk memudahkan perjalanan.</p>
    </footer>
  </div>
</template>
