<template>
  <div class="space-y-8">
    <div class="card-elevated p-8">
      <div class="flex justify-between items-center mb-6">
        <h3 class="text-2xl font-bold text-gray-900 font-heading">Reportes e Incidencias</h3>
        <button
          v-if="userPermissions?.can_create_reportes || userPermissions?.can_manage_reportes"
          @click="showReporteModal = true"
          class="btn-danger"
        >
          <i class="fas fa-plus mr-2"></i>Nuevo Reporte
        </button>
      </div>

      <!-- Empty state when no reports -->
      <div v-if="reportes.length === 0" class="text-center py-16 bg-gradient-to-br from-gray-50 to-gray-100 rounded-xl border-2 border-dashed border-gray-300">
        <div class="icon-large bg-red-100 mx-auto mb-6">
          <i class="fas fa-exclamation-triangle text-4xl text-red-400"></i>
        </div>
        <h3 class="text-xl font-semibold text-gray-700 font-heading mb-2">No hay reportes registrados</h3>
        <p class="text-gray-500 font-body">Los reportes de incidencias aparecerán aquí cuando sean creados.</p>
      </div>

      <!-- Reports cards when there are records -->
      <div v-else class="space-y-4">
        <div v-for="reporte in reportes" :key="reporte.id"
             class="card-elevated p-6 hover:shadow-lg transition-all duration-300">
          <div class="flex flex-col md:flex-row md:items-center md:justify-between space-y-4 md:space-y-0">
            <div class="flex-1 space-y-3">
              <div class="flex items-center justify-between">
                <h4 class="text-lg font-semibold text-gray-900 font-heading">
                  Reporte #{{ reporte.id }}
                </h4>
                <span :class="reporte.resuelto ? 'status-success' : 'status-danger'" class="status-badge">
                  {{ reporte.resuelto ? 'Resuelto' : 'Activo' }}
                </span>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 text-sm">
                <div class="space-y-1">
                  <p class="text-gray-500 font-medium font-body uppercase tracking-wide text-xs">Fecha</p>
                  <p class="text-gray-900 font-body">{{ formatDate(reporte.fechahora) }}</p>
                </div>
                <div class="space-y-1">
                  <p class="text-gray-500 font-medium font-body uppercase tracking-wide text-xs">Usuario</p>
                  <p class="text-gray-900 font-body">{{ reporte.usuario_nombre }}</p>
                </div>
                <div class="space-y-1">
                  <p class="text-gray-500 font-medium font-body uppercase tracking-wide text-xs">Equipo</p>
                  <p class="text-gray-900 font-body">{{ reporte.equipo_tipo }} - {{ reporte.equipo_modelo }}</p>
                </div>
              </div>

              <div class="space-y-1">
                <p class="text-gray-500 font-medium font-body uppercase tracking-wide text-xs">Observación</p>
                <p class="text-gray-700 font-body bg-gray-50 p-3 rounded-lg">{{ reporte.observacion }}</p>
              </div>
            </div>

            <div v-if="userPermissions?.can_manage_reportes && !reporte.resuelto" class="flex-shrink-0">
              <button
                @click="resolveReporte(reporte)"
                class="btn-primary"
              >
                <i class="fas fa-check mr-2"></i>Resolver
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Report Form Modal -->
    <div v-if="showReporteModal" class="modal-overlay">
      <div class="modal-content">
        <h3 class="text-2xl font-bold text-gray-900 mb-6 font-heading">Nuevo Reporte de Incidencia</h3>
        <form @submit.prevent="createReporte" class="space-y-6">
          <div class="space-y-6">
            <div>
              <label class="form-label">Área</label>
              <select v-model="reporteForm.area" required class="form-input">
                <option value="">Seleccionar área</option>
                <option v-for="area in areas" :key="area.id" :value="area.id">{{ area.nombre }}</option>
              </select>
            </div>
            <div>
              <label class="form-label">Espacio</label>
              <select v-model="reporteForm.espacio" required class="form-input">
                <option value="">Seleccionar espacio</option>
                <option v-for="espacio in filteredEspacios" :key="espacio.id" :value="espacio.id">{{ espacio.nombre }}</option>
              </select>
            </div>
            <div>
              <label class="form-label">Equipo</label>
              <select v-model="reporteForm.equipo" required class="form-input">
                <option value="">Seleccionar equipo</option>
                <option v-for="equipo in equipos" :key="equipo.id" :value="equipo.id">
                  {{ equipo.tipo_equipo }} - {{ equipo.marca_nombre }} {{ equipo.modelo }}
                </option>
              </select>
            </div>
            <div>
              <label class="form-label">Descripción del problema</label>
              <textarea v-model="reporteForm.observacion" required rows="4" class="form-textarea"></textarea>
            </div>
          </div>
          <div class="flex justify-end space-x-4 pt-4">
            <button type="button" @click="showReporteModal = false" class="btn-secondary">
              Cancelar
            </button>
            <button type="submit" :disabled="submitting" class="btn-danger disabled:opacity-50 disabled:cursor-not-allowed">
              {{ submitting ? 'Creando...' : 'Crear Reporte' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { useAuth } from '../composables/useAuth'
import { useApi } from '../composables/useApi'

export default {
  name: 'ReportesView',
  setup() {
    const { userPermissions } = useAuth()
    const { apiCall } = useApi()

    const reportes = ref([])
    const equipos = ref([])
    const areas = ref([])
    const espacios = ref([])
    const showReporteModal = ref(false)
    const submitting = ref(false)
    const reporteForm = ref({
      area: '',
      espacio: '',
      equipo: '',
      observacion: ''
    })

    const filteredEspacios = computed(() => {
      return espacios.value.filter(espacio => espacio.area_id == reporteForm.value.area)
    })

    const loadReportes = async () => {
      try {
        reportes.value = await apiCall('GET', '/api/reportes')
      } catch (error) {
        console.error('Error loading reportes:', error)
      }
    }

    const loadBaseData = async () => {
      try {
        const [equiposResponse, areasResponse, espaciosResponse] = await Promise.all([
          apiCall('GET', '/api/equipos'),
          apiCall('GET', '/api/areas'),
          apiCall('GET', '/api/espacios')
        ])
        equipos.value = equiposResponse
        areas.value = areasResponse
        espacios.value = espaciosResponse
      } catch (error) {
        console.error('Error loading base data:', error)
      }
    }

    const createReporte = async () => {
      submitting.value = true
      try {
        await apiCall('POST', '/api/reportes', reporteForm.value)
        showReporteModal.value = false
        reporteForm.value = { area: '', espacio: '', equipo: '', observacion: '' }
        await loadReportes()
        alert('Reporte creado exitosamente')
      } catch (error) {
        alert('Error al crear reporte: ' + error.message)
      } finally {
        submitting.value = false
      }
    }

    const resolveReporte = async (reporte) => {
      try {
        await apiCall('POST', `/api/reportes/${reporte.id}/resolver`)
        reporte.resuelto = true
        alert('Reporte resuelto exitosamente')
      } catch (error) {
        alert('Error al resolver reporte: ' + error.message)
      }
    }

    const formatDate = (dateString) => {
      return new Date(dateString).toLocaleDateString('es-ES', {
        year: 'numeric', month: '2-digit', day: '2-digit',
        hour: '2-digit', minute: '2-digit'
      })
    }

    onMounted(async () => {
      await Promise.all([loadReportes(), loadBaseData()])
    })

    return {
      userPermissions,
      reportes,
      equipos,
      areas,
      espacios,
      showReporteModal,
      submitting,
      reporteForm,
      filteredEspacios,
      createReporte,
      resolveReporte,
      formatDate
    }
  }
}
</script>
