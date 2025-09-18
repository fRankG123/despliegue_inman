<template>
  <div class="space-y-8">
    <div class="card-elevated p-8">
      <div class="flex justify-between items-center mb-6">
        <h3 class="text-2xl font-bold text-gray-900 font-heading">Gestión de Equipos</h3>
        <button
          v-if="userPermissions?.can_manage_equipos"
          @click="showCreateModal = true"
          class="btn-primary"
        >
          <i class="fas fa-plus mr-2"></i>Agregar Equipo
        </button>
      </div>

      <!-- Empty state when no equipment -->
      <div v-if="equipos.length === 0" class="text-center py-16 bg-gradient-to-br from-gray-50 to-gray-100 rounded-xl border-2 border-dashed border-gray-300">
        <div class="icon-large bg-gray-100 mx-auto mb-6">
          <i class="fas fa-desktop text-4xl text-gray-400"></i>
        </div>
        <h3 class="text-xl font-semibold text-gray-700 font-heading mb-2">No hay equipos registrados</h3>
        <p class="text-gray-500 font-body">Los equipos aparecerán aquí cuando sean agregados al sistema.</p>
      </div>

      <!-- Equipment cards when there are records -->
      <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div v-for="equipo in equipos" :key="equipo.id"
             class="card-elevated p-6 hover:shadow-xl transition-all duration-300 transform hover:-translate-y-1">
          <div class="flex items-start justify-between mb-4">
            <div class="flex items-center space-x-3">
              <div class="icon-container bg-indigo-100">
                <i class="fas fa-desktop text-indigo-600 text-xl"></i>
              </div>
              <div>
                <h4 class="text-lg font-semibold text-gray-900 font-heading">{{ equipo.tipo_equipo }}</h4>
                <p class="text-sm text-gray-500 font-body">ID: {{ equipo.id }}</p>
              </div>
            </div>
            <span :class="getStatusClass(equipo.estado)" class="status-badge">
              {{ equipo.estado }}
            </span>
          </div>

          <div class="space-y-3 mb-4">
            <div>
              <p class="text-xs text-gray-500 font-medium font-body uppercase tracking-wide">Marca</p>
              <p class="text-sm font-medium text-gray-900 font-body">{{ equipo.marca_nombre }}</p>
            </div>
            <div>
              <p class="text-xs text-gray-500 font-medium font-body uppercase tracking-wide">Modelo</p>
              <p class="text-sm font-medium text-gray-900 font-body">{{ equipo.modelo }}</p>
            </div>
          </div>

          <div class="flex items-center justify-between pt-4 border-t border-gray-100">
            <button @click="showQRCode(equipo)"
                    class="flex items-center space-x-2 text-indigo-600 hover:text-indigo-800 transition-colors duration-200 px-3 py-2 rounded-lg hover:bg-indigo-50">
              <i class="fas fa-qrcode text-lg"></i>
              <span class="text-sm font-medium font-body">QR</span>
            </button>

            <button v-if="userPermissions?.can_manage_equipos"
                    @click="deleteEquipo(equipo)"
                    class="flex items-center space-x-2 text-red-600 hover:text-red-800 transition-colors duration-200 px-3 py-2 rounded-lg hover:bg-red-50">
              <i class="fas fa-trash text-lg"></i>
              <span class="text-sm font-medium font-body">Eliminar</span>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Create Equipment Modal -->
    <div v-if="showCreateModal" class="modal-overlay">
      <div class="modal-content">
        <h3 class="text-2xl font-bold text-gray-900 mb-6 font-heading">Agregar Nuevo Equipo</h3>
        <form @submit.prevent="createEquipo" class="space-y-6">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label class="form-label">Tipo de Equipo</label>
              <select v-model="equipoForm.tipoEquipo_id" required class="form-input">
                <option value="">Seleccionar tipo</option>
                <option v-for="tipo in tiposEquipo" :key="tipo.id" :value="tipo.id">{{ tipo.nombre }}</option>
              </select>
            </div>
            <div>
              <label class="form-label">Marca</label>
              <select v-model="equipoForm.marca_id" required class="form-input">
                <option value="">Seleccionar marca</option>
                <option v-for="marca in marcas" :key="marca.id" :value="marca.id">{{ marca.nombre }}</option>
              </select>
            </div>
            <div>
              <label class="form-label">Modelo</label>
              <input v-model="equipoForm.modelo" type="text" required class="form-input">
            </div>
            <div>
              <label class="form-label">Procesador</label>
              <input v-model="equipoForm.procesador" type="text" class="form-input">
            </div>
            <div>
              <label class="form-label">RAM</label>
              <input v-model="equipoForm.RAM" type="text" class="form-input">
            </div>
            <div>
              <label class="form-label">Disco</label>
              <input v-model="equipoForm.disco" type="text" class="form-input">
            </div>
          </div>
          <div>
            <label class="form-label">Descripción</label>
            <textarea v-model="equipoForm.descripcion" rows="4" class="form-textarea"></textarea>
          </div>
          <div class="flex justify-end space-x-4 pt-4">
            <button type="button" @click="showCreateModal = false" class="btn-secondary">
              Cancelar
            </button>
            <button type="submit" :disabled="submitting" class="btn-primary disabled:opacity-50 disabled:cursor-not-allowed">
              {{ submitting ? 'Creando...' : 'Crear Equipo' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue'
import { useAuth } from '../composables/useAuth'
import { useApi } from '../composables/useApi'

export default {
  name: 'EquiposView',
  setup() {
    const { userPermissions } = useAuth()
    const { apiCall, loading } = useApi()

    const equipos = ref([])
    const tiposEquipo = ref([])
    const marcas = ref([])
    const showCreateModal = ref(false)
    const submitting = ref(false)
    const equipoForm = ref({
      tipoEquipo_id: '',
      marca_id: '',
      modelo: '',
      procesador: '',
      RAM: '',
      disco: '',
      descripcion: ''
    })

    const loadEquipos = async () => {
      try {
        equipos.value = await apiCall('GET', '/api/equipos')
      } catch (error) {
        console.error('Error loading equipos:', error)
      }
    }

    const loadBaseData = async () => {
      try {
        const [tiposResponse, marcasResponse] = await Promise.all([
          apiCall('GET', '/api/tipos-equipo'),
          apiCall('GET', '/api/marcas')
        ])
        tiposEquipo.value = tiposResponse
        marcas.value = marcasResponse
      } catch (error) {
        console.error('Error loading base data:', error)
      }
    }

    const createEquipo = async () => {
      submitting.value = true
      try {
        await apiCall('POST', '/api/equipos', equipoForm.value)
        showCreateModal.value = false
        equipoForm.value = {
          tipoEquipo_id: '',
          marca_id: '',
          modelo: '',
          procesador: '',
          RAM: '',
          disco: '',
          descripcion: ''
        }
        await loadEquipos()
        alert('Equipo creado exitosamente')
      } catch (error) {
        alert('Error al crear equipo: ' + error.message)
      } finally {
        submitting.value = false
      }
    }

    const deleteEquipo = async (equipo) => {
      if (!confirm(`¿Estás seguro de eliminar ${equipo.modelo}?`)) return

      try {
        await apiCall('DELETE', `/api/equipos/${equipo.id}`)
        equipos.value = equipos.value.filter(e => e.id !== equipo.id)
        alert('Equipo eliminado exitosamente')
      } catch (error) {
        alert('Error al eliminar equipo: ' + error.message)
      }
    }

    const getStatusClass = (estado) => {
      const classes = {
        'Disponible': 'bg-green-100 text-green-800',
        'En mantenimiento': 'bg-yellow-100 text-yellow-800',
        'Dañado': 'bg-red-100 text-red-800'
      }
      return classes[estado] || 'bg-gray-100 text-gray-800'
    }

    const showQRCode = (equipo) => {
      alert(`Código QR: ${equipo.codigo_qr}`)
    }

    onMounted(async () => {
      await Promise.all([loadEquipos(), loadBaseData()])
    })

    return {
      userPermissions,
      equipos,
      tiposEquipo,
      marcas,
      showCreateModal,
      submitting,
      equipoForm,
      loading,
      createEquipo,
      deleteEquipo,
      getStatusClass,
      showQRCode
    }
  }
}
</script>
