<script lang="ts" setup>
import { onMounted, onUnmounted, shallowRef, useTemplateRef } from 'vue'

import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import * as THREE from 'three'
import { SparkRenderer, SplatMesh } from '@sparkjsdev/spark'

const SPLAT_URL_0 = import.meta.env.BASE_URL + 'butterfly.spz'

// https://huggingface.co/datasets/Voxel51/gaussian_splatting/resolve/main/FO_dataset/train/point_cloud/iteration_30000/point_cloud.ply
// const SPLAT_URL = import.meta.env.BASE_URL + 'train_iteration_30000.ply'

// https://huggingface.co/datasets/Voxel51/gaussian_splatting/resolve/main/FO_dataset/train/point_cloud/iteration_7000/point_cloud.ply
// const SPLAT_URL = import.meta.env.BASE_URL + 'train_iteration_7000.spz'

// https://huggingface.co/datasets/Voxel51/gaussian_splatting/resolve/main/FO_dataset/playroom/point_cloud/iteration_7000/point_cloud.ply
const SPLAT_URL = import.meta.env.BASE_URL + 'playroom_iteration_30000.spz'

let renderer: THREE.WebGLRenderer | null = null
let scene: THREE.Scene<THREE.Object3DEventMap> | null = null
let camera: THREE.PerspectiveCamera | null = null
let controls: OrbitControls | null = null
let spark: SparkRenderer | null = null
let splatMesh: SplatMesh | null = null

let fpsFrameCount = 0
let fpsSampleStart = 0

const fps = shallowRef(0)
const threeRenderRef = useTemplateRef<HTMLDivElement>('threeRenderRef')

/**
 * 创建 Three.js 渲染器
 */
function initWebGLRenderer() {
  // 1. 创建 Three.js 渲染器
  renderer = new THREE.WebGLRenderer({
    antialias: true // 开启抗锯齿
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

  return renderer
}

function init() {
  // 1. 创建 Three.js 渲染器
  renderer = initWebGLRenderer()
  threeRenderRef.value?.appendChild(renderer.domElement)

  // 2. 创建场景和相机
  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(
    75, // 视野角度
    window.innerWidth / window.innerHeight, // 视野角度
    0.01, // 视野角度
    2000 // 最远能看到多远
  )
  // 把相机放在 3D 空间的某个位置, x(左右), y(上下), z(前后 朝向屏幕外是正，屏幕里是负)
  camera.position.set(0, 0, 0);
  camera.position.x = - Math.PI / 4

  // 3. 添加轨道控制器
  controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = false
  controls.enablePan = false; // 禁用右键平移（FPS常用）
  controls.rotateSpeed = -1.0; // 旋转速度
  controls.update();

  spark = new SparkRenderer({
    renderer,
    // lodSplatCount: 200_000,
    // lodSplatCount: 500_000,
  })
  scene.add(spark)

  splatMesh = new SplatMesh({ url: SPLAT_URL, lod: true })
  // x：上下翻转（抬头 / 低头）
  // y：左右转向（左转 / 右转）
  // z：顺时针 / 逆时针旋转（歪头）
  // w：方向角度（不用管，默认 1 = 不转）
  splatMesh.quaternion.set(1, 0, 0, 0)
  // x = 左右 y = 上下 z = 前后（远近）
  // splatMesh.position.set(0, 0, 2)
  scene.add(splatMesh)


  renderer.setAnimationLoop((time) => {
    if (fpsSampleStart === 0) {
      fpsSampleStart = time
    }

    fpsFrameCount += 1
    const elapsed = time - fpsSampleStart

    // Update the HUD a few times per second instead of every frame.
    if (elapsed >= 500) {
      fps.value = Math.round((fpsFrameCount * 1000) / elapsed)
      fpsFrameCount = 0
      fpsSampleStart = time
    }

    controls?.update();

    if (scene && camera) {
      renderer?.render(scene, camera)
      // spark?.render(scene, camera); // 不需要
    }
  })
}

onMounted(() => init())

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
  renderer?.setAnimationLoop(null)
  spark?.dispose()
  splatMesh?.dispose()
  renderer?.dispose()
  scene = null
  camera = null
  renderer = null
  spark = null
  splatMesh = null
  fps.value = 0
  fpsFrameCount = 0
  fpsSampleStart = 0
})

function handleResize() {
  if (camera) {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
  }
  renderer?.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer?.setSize(window.innerWidth, window.innerHeight);
}

onMounted(() => {
  window.addEventListener('resize', handleResize)
})
</script>

<template>
  <div class="spark-demo">
    <div ref="threeRenderRef" class="spark-demo__canvas"></div>
    <div class="spark-demo__fps">{{ fps }} FPS</div>
  </div>
</template>

<style scoped>
.spark-demo {
  position: relative;
}

.spark-demo__canvas {
  min-height: 100vh;
}

.spark-demo__fps {
  position: absolute;
  top: 16px;
  left: 16px;
  z-index: 1;
  padding: 6px 10px;
  border-radius: 999px;
  background: rgba(8, 10, 18, 0.72);
  color: #f8fafc;
  font: 600 12px/1 'SFMono-Regular', Consolas, 'Liberation Mono', monospace;
  letter-spacing: 0.08em;
  pointer-events: none;
  user-select: none;
}
</style>
