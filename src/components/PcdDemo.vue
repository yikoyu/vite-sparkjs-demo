<script setup lang="ts">
import { computed, onMounted, onUnmounted, shallowRef, useTemplateRef } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'
import Stats from 'three/addons/libs/stats.module.js'
import { PCDLoader } from 'three/addons/loaders/PCDLoader.js'

const PCD_URL = `${import.meta.env.BASE_URL}reconstructed.pcd`
const numberFormatter = new Intl.NumberFormat('en-US')

const canvasRef = useTemplateRef<HTMLDivElement>('canvasRef')
const status = shallowRef<'loading' | 'ready' | 'error'>('loading')
const errorMessage = shallowRef('')
const pointCount = shallowRef<number | null>(null)
const pointCountLabel = computed(() => {
  return pointCount.value === null ? '--' : numberFormatter.format(pointCount.value)
})

let renderer: THREE.WebGLRenderer | null = null
let scene: THREE.Scene | null = null
let camera: THREE.PerspectiveCamera | null = null
let controls: OrbitControls | null = null
let pointCloud: THREE.Points<THREE.BufferGeometry, THREE.PointsMaterial> | null = null
let resizeObserver: ResizeObserver | null = null
let stats: Stats | null = null
let isUnmounted = false

/**
 * 读取当前渲染容器尺寸，避免在容器初始布局阶段拿到 0 宽高。
 *
 * @returns 当前画布应使用的宽高。
 */
function getCanvasSize() {
  const container = canvasRef.value

  return {
    width: Math.max(container?.clientWidth ?? window.innerWidth, 1),
    height: Math.max(container?.clientHeight ?? window.innerHeight, 1),
  }
}

/**
 * 同步渲染器输出尺寸和相机纵横比。
 */
function updateRendererSize() {
  if (!renderer || !camera) {
    return
  }

  const { width, height } = getCanvasSize()

  camera.aspect = width / height
  camera.updateProjectionMatrix()
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(width, height)
}

/**
 * 根据点云包围盒自动设置相机位置和控制器目标点。
 *
 * @param points 已加载完成的点云对象。
 */
function fitCameraToPointCloud(points: THREE.Points<THREE.BufferGeometry, THREE.PointsMaterial>) {
  if (!camera || !controls) {
    return
  }

  const box = new THREE.Box3().setFromObject(points)
  const center = box.getCenter(new THREE.Vector3())
  const size = box.getSize(new THREE.Vector3())
  const maxDimension = Math.max(size.x, size.y, size.z, 1)
  const fovInRadians = THREE.MathUtils.degToRad(camera.fov)
  const distance = (maxDimension / 2) / Math.tan(fovInRadians / 2)

  camera.near = Math.max(distance / 200, 0.01)
  camera.far = Math.max(distance * 40, 100)
  camera.position.set(
    center.x + distance * 0.8,
    center.y + distance * 0.45,
    center.z + distance * 1.15,
  )
  camera.updateProjectionMatrix()

  controls.target.copy(center)
  controls.update()
}

/**
 * 调整点云的中心点、点大小和默认材质表现。
 *
 * @param points 需要显示的点云对象。
 */
function configurePointCloud(points: THREE.Points<THREE.BufferGeometry, THREE.PointsMaterial>) {
  points.geometry.center()
  points.geometry.computeBoundingSphere()

  const radius = points.geometry.boundingSphere?.radius ?? 1

  points.material.size = THREE.MathUtils.clamp(radius / 120, 0.003, 0.05)
  points.material.sizeAttenuation = true
  points.material.transparent = true
  points.material.opacity = 0.95

  if (!points.material.vertexColors) {
    points.material.color = new THREE.Color('#7dd3fc')
  }
}

/**
 * 初始化 Three.js 场景、相机、控制器和渲染循环。
 *
 * @param container 承载 WebGL canvas 的 DOM 容器。
 */
function createScene(container: HTMLDivElement) {
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setClearColor('#020617')
  container.appendChild(renderer.domElement)

  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(60, 1, 0.01, 5000)
  camera.position.set(0, 0.6, 2.5)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  controls.minDistance = 0.1
  controls.maxDistance = 5000

  updateRendererSize()
  initStats(container)

  renderer.setAnimationLoop(() => {
    controls?.update()
    stats?.update()

    if (renderer && scene && camera) {
      renderer.render(scene, camera)
    }
  })
}

/**
 * 创建 FPS 统计面板，并固定在画布右上角。
 *
 * @param container 承载 WebGL canvas 的 DOM 容器。
 */
function initStats(container: HTMLDivElement) {
  stats = new Stats()
  stats.dom.style.position = 'absolute'
  stats.dom.style.top = '8px'
  stats.dom.style.right = '8px'
  stats.dom.style.left = 'auto'
  container.appendChild(stats.dom)
}

/**
 * 销毁当前点云占用的几何体和材质资源。
 */
function cleanupPointCloud() {
  if (!pointCloud) {
    return
  }

  pointCloud.removeFromParent()
  pointCloud.geometry.dispose()
  pointCloud.material.dispose()
  pointCloud = null
}

/**
 * 从 public 目录加载 PCD 文件并挂载到场景中。
 *
 * @returns 点云加载和挂载完成后结束。
 */
async function loadPointCloud() {
  const loader = new PCDLoader()
  const loadedPointCloud = await loader.loadAsync(PCD_URL)

  if (isUnmounted) {
    loadedPointCloud.geometry.dispose()
    loadedPointCloud.material.dispose()
    return
  }

  configurePointCloud(loadedPointCloud)
  pointCount.value = loadedPointCloud.geometry.getAttribute('position')?.count ?? 0
  pointCloud = loadedPointCloud
  scene?.add(pointCloud)
  fitCameraToPointCloud(pointCloud)
  status.value = 'ready'
}

/**
 * 监听容器尺寸变化，保证自适应布局时画布不会拉伸变形。
 */
function observeCanvasSize() {
  const container = canvasRef.value

  if (!container) {
    return
  }

  resizeObserver = new ResizeObserver(() => {
    updateRendererSize()
  })
  resizeObserver.observe(container)
}

/**
 * 组件挂载后初始化整个点云预览流程。
 *
 * @returns 初始化流程结束后完成。
 */
async function init() {
  const container = canvasRef.value

  if (!container) {
    return
  }

  try {
    createScene(container)
    observeCanvasSize()
    await loadPointCloud()
  } catch (error) {
    status.value = 'error'
    errorMessage.value = error instanceof Error ? error.message : 'PCD 点云加载失败'
  }
}

/**
 * 释放场景和监听器，避免组件卸载后的 WebGL 资源泄漏。
 */
function disposeScene() {
  resizeObserver?.disconnect()
  resizeObserver = null

  renderer?.setAnimationLoop(null)
  controls?.dispose()
  cleanupPointCloud()

  if (stats?.dom.parentElement) {
    stats.dom.parentElement.removeChild(stats.dom)
  }

  if (renderer?.domElement.parentElement) {
    renderer.domElement.parentElement.removeChild(renderer.domElement)
  }

  renderer?.dispose()
  renderer = null
  scene = null
  camera = null
  controls = null
  stats = null
}

onMounted(() => {
  void init()
})

onUnmounted(() => {
  isUnmounted = true
  disposeScene()
})
</script>

<template>
  <section class="pcd-demo">
    <div ref="canvasRef" class="pcd-demo__canvas"></div>

    <header class="pcd-demo__panel">
      <p class="pcd-demo__eyebrow">Three.js PCD Demo</p>
      <h1 class="pcd-demo__title">reconstructed.pcd</h1>
      <p class="pcd-demo__hint">左键旋转，滚轮缩放，右键平移。</p>
      <dl class="pcd-demo__metrics">
        <div class="pcd-demo__metric">
          <dt class="pcd-demo__metric-label">Points</dt>
          <dd class="pcd-demo__metric-value">{{ pointCountLabel }}</dd>
        </div>
      </dl>
      <p v-if="status === 'loading'" class="pcd-demo__status">正在加载点云...</p>
      <p v-else-if="status === 'error'" class="pcd-demo__status pcd-demo__status--error">
        {{ errorMessage }}
      </p>
    </header>
  </section>
</template>

<style scoped>
.pcd-demo {
  position: relative;
  min-height: 100vh;
  overflow: hidden;
  background:
    radial-gradient(circle at top, rgb(22 78 99 / 0.32), transparent 40%),
    linear-gradient(180deg, #04121f 0%, #020617 55%, #01030a 100%);
}

.pcd-demo__canvas {
  min-height: 100vh;
}

.pcd-demo__panel {
  position: absolute;
  top: 24px;
  left: 24px;
  z-index: 1;
  width: min(360px, calc(100% - 32px));
  padding: 18px 20px;
  border: 1px solid rgb(148 163 184 / 0.18);
  border-radius: 18px;
  color: #e2e8f0;
  background: rgb(2 6 23 / 0.62);
  backdrop-filter: blur(18px);
  box-shadow: 0 18px 60px rgb(2 6 23 / 0.35);
}

.pcd-demo__eyebrow {
  margin: 0 0 8px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: #7dd3fc;
}

.pcd-demo__title {
  margin: 0;
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  line-height: 1.05;
}

.pcd-demo__hint {
  margin: 12px 0 0;
  color: rgb(226 232 240 / 0.78);
}

.pcd-demo__metrics {
  margin: 16px 0 0;
}

.pcd-demo__metric {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 16px;
  padding-top: 14px;
  border-top: 1px solid rgb(148 163 184 / 0.16);
}

.pcd-demo__metric-label {
  margin: 0;
  font-size: 12px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: rgb(148 163 184 / 0.88);
}

.pcd-demo__metric-value {
  margin: 0;
  font-size: 1.1rem;
  font-weight: 600;
  color: #f8fafc;
}

.pcd-demo__status {
  margin: 14px 0 0;
  color: #bae6fd;
}

.pcd-demo__status--error {
  color: #fca5a5;
}

@media (max-width: 768px) {
  .pcd-demo__panel {
    top: 16px;
    left: 16px;
    width: min(320px, calc(100% - 32px));
    padding: 16px;
  }
}
</style>
