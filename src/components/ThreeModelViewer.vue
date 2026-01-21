<template>
  <div class="viewer-container" ref="containerRef" v-loading="loading" element-loading-text="Loading 3D Model...">
    <!-- Controls Overlay -->
    <el-card class="controls-card" :body-style="{ padding: isPanelCollapsed ? '0px' : '20px' }">
      <template #header>
        <div class="card-header" @click="isPanelCollapsed = !isPanelCollapsed">
          <span>3D Model Viewer</span>
          <el-icon class="header-icon" :class="{ 'is-collapsed': isPanelCollapsed }">
            <ArrowDown />
          </el-icon>
        </div>
      </template>
      
      <div v-show="!isPanelCollapsed" class="controls-content">
        <el-collapse v-model="activeCollapseItems">
          <!-- File Upload -->
          <el-collapse-item title="Model Source" name="1">
             <el-upload
              class="upload-demo"
              :auto-upload="false"
              :show-file-list="false"
              :on-change="handleFileChange"
              accept=".glb,.gltf"
            >
              <el-button type="primary" size="small" style="width: 100%">Upload Local Model</el-button>
              <template #tip>
                <div class="el-upload__tip">Support GLB/GLTF files</div>
              </template>
            </el-upload>
          </el-collapse-item>

          <!-- View & Environment -->
          <el-collapse-item title="Environment" name="2">
             <el-form label-position="top" size="small">
               <el-form-item label="Background Color">
                  <el-color-picker v-model="config.bgColor" show-alpha />
               </el-form-item>
               
               <el-form-item label="Ambient Light Intensity">
                  <el-slider v-model="config.ambientIntensity" :min="0" :max="2" :step="0.1" />
               </el-form-item>

               <el-form-item label="Directional Light Intensity">
                  <el-slider v-model="config.directionalIntensity" :min="0" :max="2" :step="0.1" />
               </el-form-item>
               
               <el-form-item label="Helpers">
                  <el-checkbox v-model="config.showGrid">Grid</el-checkbox>
                  <el-checkbox v-model="config.showAxes">Axes</el-checkbox>
               </el-form-item>
             </el-form>
          </el-collapse-item>

          <!-- Model Transform -->
          <el-collapse-item title="Transform" name="3">
             <el-form label-position="top" size="small">
                <el-form-item label="Scale">
                   <el-slider v-model="config.scale" :min="0.1" :max="5" :step="0.1" @input="updateScale"/>
                </el-form-item>
                
                <el-form-item label="Position (X, Y, Z)">
                  <el-row :gutter="10">
                    <el-col :span="8"><el-input-number v-model="config.positionX" :step="0.1" controls-position="right" style="width: 100%" /></el-col>
                    <el-col :span="8"><el-input-number v-model="config.positionY" :step="0.1" controls-position="right" style="width: 100%" /></el-col>
                    <el-col :span="8"><el-input-number v-model="config.positionZ" :step="0.1" controls-position="right" style="width: 100%" /></el-col>
                  </el-row>
                </el-form-item>

                <el-form-item label="Rotation (X, Y, Z)">
                  <el-row :gutter="10">
                    <el-col :span="8"><el-input-number v-model="config.rotationX" :step="1" controls-position="right" style="width: 100%" /></el-col>
                    <el-col :span="8"><el-input-number v-model="config.rotationY" :step="1" controls-position="right" style="width: 100%" /></el-col>
                    <el-col :span="8"><el-input-number v-model="config.rotationZ" :step="1" controls-position="right" style="width: 100%" /></el-col>
                  </el-row>
                </el-form-item>
                
                <el-form-item label="Display Mode">
                   <el-checkbox v-model="config.wireframe">Wireframe</el-checkbox>
                </el-form-item>
             </el-form>
          </el-collapse-item>
          
          <!-- Animation Controls -->
           <el-collapse-item title="Animation" name="4">
             <el-form label-position="top" size="small">
                <el-form-item label="Auto Rotate">
                  <el-switch v-model="config.autoRotate" />
                </el-form-item>
                <el-form-item label="Rotation Speed">
                  <el-slider v-model="config.rotationSpeed" :min="0" :max="20" :step="0.5" />
                </el-form-item>
             </el-form>
           </el-collapse-item>

        </el-collapse>
      </div>
    </el-card>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { RoomEnvironment } from 'three/examples/jsm/environments/RoomEnvironment.js';
import { ArrowDown } from '@element-plus/icons-vue'

const props = defineProps({
  modelUrl: {
    type: String,
    required: true
  }
})

const containerRef = ref(null)
const loading = ref(true)
const isPanelCollapsed = ref(false)
const activeCollapseItems = ref(['1', '2', '3', '4']) // Expand all by default or adjust as needed

const config = ref({
  autoRotate: true,
  rotationSpeed: 2.0,
  bgColor: '#f0f2f5',
  scale: 1.0,
  // Lighting
  ambientIntensity: 0.5,
  directionalIntensity: 1.0,
  // Helpers
  showGrid: false,
  showAxes: false,
  // Transform
  positionX: 0,
  positionY: 0,
  positionZ: 0,
  rotationX: 0,
  rotationY: 0,
  rotationZ: 0,
  // Material
  wireframe: false
})
const currentModelUrl = ref(props.modelUrl)

// Three.js variables
let scene, camera, renderer, controls, model
let ambientLight, directionalLight, gridHelper, axesHelper
let animationId

const initThree = () => {
  if (!containerRef.value) return;

  // Scene
  scene = new THREE.Scene()
  scene.background = new THREE.Color(config.value.bgColor)

  // Camera
  const width = containerRef.value.clientWidth
  const height = containerRef.value.clientHeight
  camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 100)
  camera.position.set(0, 0, 3)

  // Renderer
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(width, height)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.shadowMap.enabled = true
  renderer.outputColorSpace = THREE.SRGBColorSpace;
  containerRef.value.appendChild(renderer.domElement)

  // Environment & Lighting
  const pmremGenerator = new THREE.PMREMGenerator(renderer);
  scene.environment = pmremGenerator.fromScene(new RoomEnvironment(), 0.04).texture;
  
  ambientLight = new THREE.AmbientLight(0xffffff, config.value.ambientIntensity)
  scene.add(ambientLight)

  directionalLight = new THREE.DirectionalLight(0xffffff, config.value.directionalIntensity)
  directionalLight.position.set(5, 10, 7.5)
  scene.add(directionalLight)

  // Helpers
  gridHelper = new THREE.GridHelper(10, 10)
  gridHelper.visible = config.value.showGrid
  scene.add(gridHelper)

  axesHelper = new THREE.AxesHelper(5)
  axesHelper.visible = config.value.showAxes
  scene.add(axesHelper)

  // Controls
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.autoRotate = config.value.autoRotate
  controls.autoRotateSpeed = config.value.rotationSpeed

  loadModel(currentModelUrl.value)
  animate()
  
  window.addEventListener('resize', onWindowResize)
}

const loadModel = (url) => {
  loading.value = true
  // Clean up previous model
  if (model) {
    scene.remove(model)
    model.traverse((child) => {
        if (child.isMesh) {
            child.geometry.dispose()
            if (child.material.isMaterial) {
                child.material.dispose()
            }
        }
    })
    model = null
  }

  const loader = new GLTFLoader()
  
  loader.load(url, (gltf) => {
    model = gltf.scene
    
    // Center the model logic (Calculate offset but don't move geometry itself, move group)
    const box = new THREE.Box3().setFromObject(model)
    const center = box.getCenter(new THREE.Vector3())
    const size = box.getSize(new THREE.Vector3())
    
    // Instead of modifying geometry position, we can just center it initially
    // But since we want user manual control, let's just center it once and let user offset from there
    // Or we reset position to 0,0,0 relative to parent scene
    
    // Initial centering adjustment
    const offsetX = -center.x
    const offsetY = -center.y
    const offsetZ = -center.z
    
    model.position.set(offsetX, offsetY, offsetZ)
    
    // Initial auto scale
    const maxDim = Math.max(size.x, size.y, size.z)
    const targetSize = 2 
    const scale = targetSize / maxDim
    
    model.scale.set(scale, scale, scale)
    
    // Sync config with initial state (keeping user manual controls at 0 relative to centered state might be confusing,
    // but let's assume 0,0,0 means "Centered Position")
    // For simplicity, we just set the model position and update config to match
    config.value.scale = scale
    config.value.positionX = model.position.x
    config.value.positionY = model.position.y
    config.value.positionZ = model.position.z
    config.value.rotationX = 0
    config.value.rotationY = 0
    config.value.rotationZ = 0
    
    scene.add(model)
    updateWireframe()
    loading.value = false
  }, (xhr) => {
    // Progress
  }, (error) => {
    console.error('An error happened', error)
    loading.value = false
  })
}

const handleFileChange = (uploadFile) => {
    if (uploadFile.raw) {
        const fileUrl = URL.createObjectURL(uploadFile.raw)
        currentModelUrl.value = fileUrl
        loadModel(fileUrl)
    }
}

const animate = () => {
  animationId = requestAnimationFrame(animate)
  controls.update()
  renderer.render(scene, camera)
}

const onWindowResize = () => {
  if (!containerRef.value) return
  const width = containerRef.value.clientWidth
  const height = containerRef.value.clientHeight
  camera.aspect = width / height
  camera.updateProjectionMatrix()
  renderer.setSize(width, height)
}

const updateScale = (val) => {
  if (model) model.scale.set(val, val, val)
}

const updateWireframe = () => {
  if (!model) return
  model.traverse((child) => {
    if (child.isMesh && child.material) {
      if (Array.isArray(child.material)) {
        child.material.forEach(m => m.wireframe = config.value.wireframe)
      } else {
        child.material.wireframe = config.value.wireframe
      }
    }
  })
}

// --- Watchers ---

watch(() => config.value.bgColor, (val) => {
  if (scene) scene.background = new THREE.Color(val)
})

watch(() => config.value.ambientIntensity, (val) => {
  if (ambientLight) ambientLight.intensity = val
})

watch(() => config.value.directionalIntensity, (val) => {
  if (directionalLight) directionalLight.intensity = val
})

watch(() => config.value.showGrid, (val) => {
  if (gridHelper) gridHelper.visible = val
})

watch(() => config.value.showAxes, (val) => {
  if (axesHelper) axesHelper.visible = val
})

watch(() => config.value.autoRotate, (val) => {
  if (controls) controls.autoRotate = val
})

watch(() => config.value.rotationSpeed, (val) => {
  if (controls) controls.autoRotateSpeed = val
})

// Transform Watchers
watch([() => config.value.positionX, () => config.value.positionY, () => config.value.positionZ], ([x, y, z]) => {
  if (model) model.position.set(x, y, z)
})

watch([() => config.value.rotationX, () => config.value.rotationY, () => config.value.rotationZ], ([x, y, z]) => {
  if (model) {
    model.rotation.set(
      THREE.MathUtils.degToRad(x),
      THREE.MathUtils.degToRad(y),
      THREE.MathUtils.degToRad(z)
    )
  }
})

watch(() => config.value.wireframe, () => {
  updateWireframe()
})

onMounted(() => {
  initThree()
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('resize', onWindowResize)
  if (renderer) {
    renderer.dispose()
    if (containerRef.value && renderer.domElement) {
        containerRef.value.removeChild(renderer.domElement)
    }
  }
})
</script>

<style scoped>
.viewer-container {
  width: 100%;
  height: 100vh;
  position: relative;
  overflow: hidden;
  background: #000;
}

.controls-card {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 320px;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  z-index: 10;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
}

.card-header {
  font-weight: bold;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  user-select: none;
}

.header-icon {
  transition: transform 0.3s;
}

.header-icon.is-collapsed {
  transform: rotate(-90deg);
}

.controls-content {
  overflow-y: auto;
  flex: 1;
  /* Custom scrollbar for webkit */
  scrollbar-width: thin; 
}

.controls-content::-webkit-scrollbar {
  width: 6px;
}
.controls-content::-webkit-scrollbar-thumb {
  background-color: #ccc;
  border-radius: 3px;
}

.upload-demo {
  width: 100%;
}
</style>
