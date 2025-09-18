<template>
  <div class="space-y-8">
    <!-- Header Section -->
    <div class="card-elevated p-8">
      <div class="flex items-center">
        <div class="icon-container bg-blue-100 mr-4">
          <i class="fas fa-eye text-blue-600 text-xl"></i>
        </div>
        <div>
          <h3 class="text-2xl font-bold text-gray-900 font-heading">Monitoreo de Aulas</h3>
          <p class="text-gray-600 font-body mt-1">Visualiza el estado en tiempo real de los equipos en cada aula</p>
        </div>
      </div>
    </div>

    <!-- Area Selection Card -->
    <div class="card-elevated p-8 bg-gradient-to-br from-blue-50 to-indigo-50 border border-blue-200">
      <div class="flex items-center justify-center">
        <div class="flex items-center space-x-6 w-full max-w-2xl">
          <div class="icon-container bg-blue-100">
            <i class="fas fa-map-marker-alt text-blue-600 text-xl"></i>
          </div>
          <div class="flex-1">
            <label class="block text-sm font-semibold text-gray-700 font-body uppercase tracking-wide mb-2">
              Seleccionar Ambiente
            </label>
            <div class="relative">
              <select v-model="selectedArea" @change="loadAulaLayout"
                      class="appearance-none bg-white border-2 border-blue-200 rounded-xl px-6 py-4 pr-12 text-lg font-body focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500 hover:border-blue-300 transition-all duration-200 shadow-sm hover:shadow-md w-full">
                <option value="">Selecciona un aula para monitorear</option>
                <option v-for="area in areas" :key="area.id" :value="area.id">{{ area.nombre }}</option>
              </select>
              <div class="absolute inset-y-0 right-0 flex items-center px-4 pointer-events-none">
                <i class="fas fa-chevron-down text-blue-400"></i>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Content Section -->
    <div v-if="selectedArea" class="space-y-8">
      <!-- Equipment Layout Card -->
      <div class="card-elevated p-8">
        <div class="flex items-center justify-between mb-6">
          <div class="flex items-center">
            <div class="icon-container bg-purple-100 mr-4">
              <i class="fas fa-th text-purple-600 text-xl"></i>
            </div>
            <div>
              <h4 class="text-xl font-semibold text-gray-900 font-heading">Layout del Aula</h4>
              <p class="text-gray-600 font-body text-sm mt-1">Distribución visual de los equipos</p>
            </div>
          </div>
        </div>

        <!-- Equipment Grid -->
        <div class="bg-gradient-to-br from-gray-50 to-gray-100 p-8 rounded-xl border border-gray-200">
          <div class="grid grid-cols-6 gap-6">
            <div v-for="(equipo, index) in aulaEquipos" :key="index"
                  :class="getEquipmentStatusClass(equipo.estado)"
                  class="h-20 rounded-xl flex items-center justify-center cursor-pointer transform hover:scale-105 transition-all duration-200 shadow-sm hover:shadow-md">
              <div class="text-center">
                <i class="fas fa-desktop text-xl mb-2"></i>
                <div class="text-sm font-medium font-body">PC {{ index + 1 }}</div>
              </div>
            </div>

            <!-- Teacher's Desk -->
            <div class="col-span-2 h-20 bg-gradient-to-br from-indigo-200 to-indigo-300 rounded-xl flex items-center justify-center shadow-sm border border-indigo-300">
              <div class="text-center">
                <i class="fas fa-chalkboard-teacher text-indigo-600 text-xl mb-2"></i>
                <div class="text-sm font-medium text-indigo-800 font-body">Escritorio Instructor</div>
              </div>
            </div>
          </div>

          <!-- Legend -->
          <div class="mt-8 flex flex-wrap gap-6 text-sm">
            <div class="flex items-center bg-white px-4 py-3 rounded-lg shadow-sm border border-gray-200">
              <div class="w-5 h-5 bg-green-200 border-2 border-green-500 rounded mr-3"></div>
              <span class="font-medium text-gray-700 font-body">Disponible</span>
            </div>
            <div class="flex items-center bg-white px-4 py-3 rounded-lg shadow-sm border border-gray-200">
              <div class="w-5 h-5 bg-yellow-200 border-2 border-yellow-500 rounded mr-3"></div>
              <span class="font-medium text-gray-700 font-body">En mantenimiento</span>
            </div>
            <div class="flex items-center bg-white px-4 py-3 rounded-lg shadow-sm border border-gray-200">
              <div class="w-5 h-5 bg-red-200 border-2 border-red-500 rounded mr-3"></div>
              <span class="font-medium text-gray-700 font-body">Con reportes</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Equipment Summary Cards -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="card-elevated p-6 bg-gradient-to-br from-green-50 to-green-100 border border-green-200 hover:shadow-lg transition-all duration-200">
          <div class="flex items-center">
            <div class="icon-container bg-green-100 mr-4">
              <i class="fas fa-check text-green-600 text-xl"></i>
            </div>
            <div>
              <p class="text-sm font-medium text-gray-600 font-body uppercase tracking-wide">Equipos Disponibles</p>
              <p class="text-3xl font-bold text-green-600 font-heading">{{ aulaStats.disponibles }}</p>
            </div>
          </div>
        </div>
        <div class="card-elevated p-6 bg-gradient-to-br from-yellow-50 to-yellow-100 border border-yellow-200 hover:shadow-lg transition-all duration-200">
          <div class="flex items-center">
            <div class="icon-container bg-yellow-100 mr-4">
              <i class="fas fa-tools text-yellow-600 text-xl"></i>
            </div>
            <div>
              <p class="text-sm font-medium text-gray-600 font-body uppercase tracking-wide">En Mantenimiento</p>
              <p class="text-3xl font-bold text-yellow-600 font-heading">{{ aulaStats.mantenimiento }}</p>
            </div>
          </div>
        </div>
        <div class="card-elevated p-6 bg-gradient-to-br from-red-50 to-red-100 border border-red-200 hover:shadow-lg transition-all duration-200">
          <div class="flex items-center">
            <div class="icon-container bg-red-100 mr-4">
              <i class="fas fa-exclamation-triangle text-red-600 text-xl"></i>
            </div>
            <div>
              <p class="text-sm font-medium text-gray-600 font-body uppercase tracking-wide">Con Reportes</p>
              <p class="text-3xl font-bold text-red-600 font-heading">{{ aulaStats.reportes }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Empty State -->
    <div v-else class="card-elevated p-12 text-center">
      <div class="icon-container bg-gray-100 mx-auto mb-6">
        <i class="fas fa-eye text-gray-400 text-3xl"></i>
      </div>
      <h3 class="text-xl font-semibold text-gray-900 font-heading mb-2">Selecciona un Ambiente</h3>
      <p class="text-gray-600 font-body">Elige un aula para visualizar el estado de sus equipos en tiempo real</p>
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue'
import { useApi } from '../composables/useApi'

export default {
  name: 'MonitoreoView',
  setup() {
    const { apiCall } = useApi()

    const areas = ref([])
    const selectedArea = ref('')
    const aulaEquipos = ref([])
    const aulaStats = ref({ disponibles: 0, mantenimiento: 0, reportes: 0 })

    const loadAreas = async () => {
      try {
        areas.value = await apiCall('GET', '/api/areas')
      } catch (error) {
        console.error('Error loading areas:', error)
      }
    }

    const loadAulaLayout = () => {
      // Simulate loading classroom equipment
      aulaEquipos.value = Array(18).fill().map((_, index) => ({
        id: index + 1,
        tipo: 'computador',
        estado: ['disponible', 'mantenimiento', 'reportes'][Math.floor(Math.random() * 3)]
      }))

      aulaStats.value = {
        disponibles: aulaEquipos.value.filter(e => e.estado === 'disponible').length,
        mantenimiento: aulaEquipos.value.filter(e => e.estado === 'mantenimiento').length,
        reportes: aulaEquipos.value.filter(e => e.estado === 'reportes').length
      }
    }

    const getEquipmentStatusClass = (estado) => {
      const classes = {
        'disponible': 'bg-green-200 border-2 border-green-500 text-green-800',
        'mantenimiento': 'bg-yellow-200 border-2 border-yellow-500 text-yellow-800',
        'reportes': 'bg-red-200 border-2 border-red-500 text-red-800'
      }
      return classes[estado] || 'bg-gray-200 border-2 border-gray-500'
    }

    onMounted(loadAreas)

    return {
      areas,
      selectedArea,
      aulaEquipos,
      aulaStats,
      loadAulaLayout,
      getEquipmentStatusClass
    }
  }
}
</script>
