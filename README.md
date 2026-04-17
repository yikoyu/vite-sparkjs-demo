## sparkjsdev

### 模型下载

使用前需下载 3DGS模型，我找到模型 https://huggingface.co/datasets/Voxel51/gaussian_splatting/tree/main

### 模型区别

| 格式 | 全称/类型 | 精度 | 压缩比 | 优点 | 缺点 | 适用场景 |
|-----|-----------|------|--------|------|------|----------|
| **.ply** | 标准3DGS点云 | 无损 float32 | 1x（无压缩） | 1. 全精度无损<br>2. 通用兼容所有3DGS工具<br>3. 支持渐进加载 | 1. 文件巨大<br>2. 加载慢、占带宽 | 训练输出、编辑、调试、通用兼容 |
| **.pyz** | Spark压缩包 | 量化近似无损 | 8~15x | 1. 体积极小<br>2. 加载速度快<br>3. 专为Spark引擎优化 | 1. 专用格式，兼容性差<br>2. 非渐进加载 | Web/前端部署、Spark渲染、生产环境 |
| **.spz** | Niantic标准压缩 | 量化近似无损 | 8~12x | 1. 标准3DGS压缩格式<br>2. 压缩率高 | 1. 需专用解析器<br>2. 不通用 | 轻量化部署、跨引擎3DGS |
| **.npz** | NumPy数组 | 无损 | 2~4x | 1. Python训练友好<br>2. 方便数据处理 | 1. 不能直接渲染<br>2. 压缩一般 | 训练、预处理、模型转储 |
| **.splat** | 二进制简化格式 | 半精度 | 3~5x | 1. 轻量、Web友好<br>2. 兼容性比SPZ好 | 1. 精度低于PLY<br>2. 压缩不如SPZ/PYZ | Web快速预览、轻量展示 |

### ply压缩

推荐使用官方仓库脚本 [compress-to-spz](https://github.com/sparkjsdev/spark/blob/main/scripts/compress-to-spz.js), 脚本无法通过 npx执行，只能复制脚本或者 git clone 仓库

```shell
npm run assets:compress ./public/train_iteration_7000.ply

# 执行结果
# > vite-sparkjs-demo@0.0.0 convert-spz /Users/ruhr/mycode/vite-sparkjs-demo
# > tsx ./scripts/convert-spz ./public/train_iteration_7000.ply

# Loading ./public/train_iteration_7000.ply...
# Processing 1 input file(s) with transcodeSpz...
# Compressed 48222411 bytes to 14815458 bytes
# Wrote public/train_iteration_7000.spz (14815458 bytes)
```

最后会生成一个 ./public/train_iteration_7000.spz

### 安装
```shell
pnpm add @sparkjsdev/spark three
```

### 使用
```vue
<script lang="ts" setup>
import { onMounted, ref, shallowRef, watchEffect, type ShallowRef } from 'vue'

import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import * as THREE from 'three'
import { SparkRenderer, SplatMesh } from '@sparkjsdev/spark'

// const SPLAT_URL = import.meta.env.BASE_URL + 'butterfly.spz'

// 大场景、室外
// https://huggingface.co/datasets/Voxel51/gaussian_splatting/resolve/main/FO_dataset/train/point_cloud/iteration_30000/point_cloud.ply
// const SPLAT_URL = import.meta.env.BASE_URL + 'train_iteration_30000.ply'

// 小场景、室内
// https://huggingface.co/datasets/Voxel51/gaussian_splatting/resolve/main/FO_dataset/playroom/point_cloud/iteration_7000/point_cloud.ply
const SPLAT_URL = import.meta.env.BASE_URL + 'playroom_iteration_30000.spz'

let renderer: THREE.WebGLRenderer | null = null
let scene: THREE.Scene<THREE.Object3DEventMap> | null = null
let camera: THREE.PerspectiveCamera | null = null
let controls: OrbitControls | null = null
let spark: SparkRenderer | null = null

const threeRenderRef = ref<HTMLDivElement>()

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

onMounted(() => {
  watchEffect((effect) => {    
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
    camera.position.set(0, 1.7, -1);

    // 3. 添加轨道控制器
    controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true // 开启顺滑惯性效果
    controls.dampingFactor = 0.05 // 阻力大小
    controls.touches.ONE = THREE.TOUCH.ROTATE; // 单指旋转
    controls.rotateSpeed = -1.0; // 负数 = 反转旋转方向（解决触摸反向）

    spark = new SparkRenderer({
      renderer,
      // lodSplatCount: 500_000,
    })
    scene.add(spark)

    const butterfly = new SplatMesh({ url: SPLAT_URL, lod: true })
    butterfly.quaternion.set(1, 0, 0, 0)
    scene.add(butterfly)

    renderer.setAnimationLoop((time) => {
      controls?.update();

      if (scene && camera) {
        renderer?.render(scene, camera)
      }
    })

    effect(() => {
      spark?.dispose()
      butterfly.dispose()
      renderer?.dispose()
      scene = null
      camera = null
      renderer = null
      spark = null
    })
  })
})

function handleResize() {
  if (camera) {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
  }
  renderer?.setSize(window.innerWidth, window.innerHeight);
}

onMounted(() => {
  watchEffect((effect) => {
    window.addEventListener('resize', handleResize)

    effect(() => {
      window.removeEventListener('resize', handleResize)
    })
  })
})
</script>

<template>
  <div ref="threeRenderRef"></div>
</template>
```

#### SparkRenderer.lodSplatCount
如果未设置，则会根据平台自动设置：
- Oculus: 50万
- Vision Pro: 75万
- 安卓: 15万
- iOS: 150万
- 桌面: 250万