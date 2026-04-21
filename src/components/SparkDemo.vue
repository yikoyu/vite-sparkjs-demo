<script lang="ts" setup>
import { onMounted, onUnmounted, useTemplateRef } from 'vue'

import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import Stats from 'three/addons/libs/stats.module.js';
import * as THREE from 'three'
import { SparkRenderer, SplatMesh } from '@sparkjsdev/spark'

// const SPLAT_URL = import.meta.env.BASE_URL + 'butterfly.spz'

// https://huggingface.co/datasets/Voxel51/gaussian_splatting/resolve/main/FO_dataset/train/point_cloud/iteration_30000/point_cloud.ply
// const SPLAT_URL = import.meta.env.BASE_URL + 'train_iteration_30000.ply'

// https://huggingface.co/datasets/Voxel51/gaussian_splatting/resolve/main/FO_dataset/train/point_cloud/iteration_7000/point_cloud.ply
// const SPLAT_URL = import.meta.env.BASE_URL + 'train_iteration_7000.spz'

// https://huggingface.co/datasets/Voxel51/gaussian_splatting/resolve/main/FO_dataset/playroom/point_cloud/iteration_7000/point_cloud.ply
// const SPLAT_URL = import.meta.env.BASE_URL + 'playroom_iteration_30000.spz'
const SPLAT_URL = import.meta.env.BASE_URL + 'playroom_iteration_30000-lod.rad'

// const SPLAT_URL = import.meta.env.BASE_URL + 'playroom_iteration_30000.spz'
// const SPLAT_URL = import.meta.env.BASE_URL + 'drjohnson_iteration_30000-lod.rad'
// const SPLAT_URL = import.meta.env.BASE_URL + 'drjohnson_iteration_30000.spz'

let renderer: THREE.WebGLRenderer | null = null
let scene: THREE.Scene<THREE.Object3DEventMap> | null = null
let camera: THREE.PerspectiveCamera | null = null
let controls: OrbitControls | null = null
let spark: SparkRenderer | null = null
let splatMesh: SplatMesh | null = null
let stats: Stats | null = null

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
  camera.position.x = - Math.PI / 2

  // 3. 添加轨道控制器
  controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = false
  controls.enablePan = false; // 禁用右键平移（FPS常用）
  controls.rotateSpeed = -1.0; // 旋转速度
  controls.update();

  spark = new SparkRenderer({
    renderer,
    // lodSplatCount: 200_000,
    // lodSplatCount: 200_000,
  })
  scene.add(spark)

  console.time('SplatMesh loaded')
  splatMesh = new SplatMesh({
    url: SPLAT_URL,
    lod: true,
    paged: true,
    onLoad: () => {
      console.timeEnd('SplatMesh loaded')

      setTimeout(() => {
        stats = new Stats();
        threeRenderRef.value?.appendChild(stats.dom)
      }, 2000)
    }
  })
  // x：上下翻转（抬头 / 低头）
  // y：左右转向（左转 / 右转）
  // z：顺时针 / 逆时针旋转（歪头）
  // w：方向角度（不用管，默认 1 = 不转）
  splatMesh.quaternion.set(1, 0, 0, 0)
  // x = 左右 y = 上下 z = 前后（远近）
  // splatMesh.position.set(0, 0, 2)
  scene.add(splatMesh)


  renderer.setAnimationLoop(() => {
    controls?.update();
    stats?.update();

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
  stats = null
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
  </div>
</template>

<style scoped>
.spark-demo {
  position: relative;
}

.spark-demo__canvas {
  min-height: 100vh;
}
</style>
