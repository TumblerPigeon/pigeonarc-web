<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import type { Material, WebGLRenderer } from 'three'

const host = ref<HTMLDivElement | null>(null)
const isReady = ref(false)
const hasWebGL = ref(true)

let cleanupScene: (() => void) | undefined

onMounted(async () => {
  const element = host.value
  if (!element) return

  let THREE: typeof import('three')
  try {
    THREE = await import('three')
  } catch {
    hasWebGL.value = false
    return
  }

  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)')
  const compactViewport = window.matchMedia('(max-width: 768px)')
  const scene = new THREE.Scene()
  const camera = new THREE.PerspectiveCamera(33, 1, 0.1, 50)
  camera.position.set(0, 0, 8.2)

  let renderer: WebGLRenderer

  try {
    renderer = new THREE.WebGLRenderer({
      alpha: true,
      antialias: !compactViewport.matches,
      powerPreference: 'high-performance',
    })
  } catch {
    hasWebGL.value = false
    return
  }

  renderer.setClearColor(0x000000, 0)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, compactViewport.matches ? 1.2 : 1.5))
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.05
  renderer.domElement.setAttribute('aria-hidden', 'true')
  element.appendChild(renderer.domElement)

  const root = new THREE.Group()
  root.rotation.set(-0.13, -0.16, -0.1)
  root.position.set(0.1, 0.02, 0)
  root.scale.setScalar(compactViewport.matches ? 0.88 : 1)
  scene.add(root)

  const graphite = new THREE.MeshStandardMaterial({
    color: 0x34302b,
    metalness: 0.38,
    roughness: 0.58,
  })
  const cream = new THREE.MeshStandardMaterial({
    color: 0xe8ddc8,
    metalness: 0.14,
    roughness: 0.7,
  })
  const orange = new THREE.MeshStandardMaterial({
    color: 0xef6022,
    emissive: 0x401205,
    emissiveIntensity: 0.26,
    metalness: 0.16,
    roughness: 0.62,
  })

  const smoothstep = (edge0: number, edge1: number, value: number) => {
    const progress = THREE.MathUtils.clamp((value - edge0) / (edge1 - edge0), 0, 1)
    return progress * progress * (3 - 2 * progress)
  }

  const sweepPoint = (progress: number) => {
    const angle = THREE.MathUtils.lerp(-2.58, 1.12, progress)
    return new THREE.Vector2(
      Math.cos(angle) * 2.72 + progress * 0.18,
      Math.sin(angle) * 1.58 + Math.sin(progress * Math.PI) * 0.12,
    )
  }

  const sweepWidth = (progress: number) => {
    const middleMass = Math.pow(Math.max(0, Math.sin(Math.PI * progress)), 0.72) * 0.5
    const directionalMass = smoothstep(0.32, 0.62, progress)
      * (1 - smoothstep(0.78, 0.98, progress)) * 0.19
    return 0.065 + middleMass + directionalMass + progress * 0.045
  }

  const addBlade = (
    start: number,
    end: number,
    material: Material,
    depth: number,
    zOffset = 0,
    widthScale = 1,
    lateralOffset = 0,
  ) => {
    const steps = 28
    const outer: InstanceType<typeof THREE.Vector2>[] = []
    const inner: InstanceType<typeof THREE.Vector2>[] = []

    for (let index = 0; index <= steps; index += 1) {
      const progress = THREE.MathUtils.lerp(start, end, index / steps)
      const point = sweepPoint(progress)
      const previous = sweepPoint(Math.max(0, progress - 0.002))
      const next = sweepPoint(Math.min(1, progress + 0.002))
      const tangent = next.sub(previous).normalize()
      const normal = new THREE.Vector2(-tangent.y, tangent.x)
      const center = point.addScaledVector(normal, lateralOffset)
      const halfWidth = sweepWidth(progress) * widthScale
      outer.push(center.clone().addScaledVector(normal, halfWidth))
      inner.push(center.clone().addScaledVector(normal, -halfWidth))
    }

    const shape = new THREE.Shape()
    shape.moveTo(outer[0].x, outer[0].y)
    outer.slice(1).forEach((point) => shape.lineTo(point.x, point.y))
    inner.reverse().forEach((point) => shape.lineTo(point.x, point.y))
    shape.closePath()

    const geometry = new THREE.ExtrudeGeometry(shape, {
      depth,
      bevelEnabled: true,
      bevelSegments: 2,
      bevelSize: Math.min(0.045, depth * 0.22),
      bevelThickness: Math.min(0.05, depth * 0.24),
      curveSegments: 8,
      steps: 1,
    })
    geometry.translate(0, 0, zOffset - depth / 2)
    const mesh = new THREE.Mesh(geometry, material)
    root.add(mesh)
  }

  addBlade(0, 0.5, graphite, 0.3)
  addBlade(0.525, 0.735, cream, 0.24, 0.05)
  addBlade(0.765, 0.89, graphite, 0.2, 0.1)
  addBlade(0.92, 0.975, orange, 0.15, 0.14)
  addBlade(0.2, 0.52, cream, 0.09, 0.31, 0.16, -0.43)

  const fragmentGroup = new THREE.Group()
  root.add(fragmentGroup)

  const fragmentCount = compactViewport.matches ? 9 : 19
  const endPoint = sweepPoint(0.985)
  const endTangent = sweepPoint(1).sub(sweepPoint(0.97)).normalize()
  const endNormal = new THREE.Vector2(-endTangent.y, endTangent.x)
  const fragmentData = Array.from({ length: fragmentCount }, (_, index) => {
    const progress = index / Math.max(fragmentCount - 1, 1)
    const size = (0.1 - progress * 0.045) * (0.75 + (index % 4) * 0.13)
    const geometry = new THREE.BoxGeometry(size * 1.7, size, size * 0.7)
    const material = index % 7 === 0 ? cream : index % 5 === 0 ? graphite : orange
    const mesh = new THREE.Mesh(geometry, material)
    const travel = 0.18 + progress * 1.5
    const spread = Math.sin(index * 1.73) * (0.08 + progress * 0.34)
    const base = new THREE.Vector3(
      endPoint.x + endTangent.x * travel + endNormal.x * spread,
      endPoint.y + endTangent.y * travel + endNormal.y * spread,
      0.12 + Math.cos(index * 1.31) * (0.08 + progress * 0.28),
    )
    mesh.position.copy(base)
    mesh.rotation.set(index * 0.16, index * 0.27, index * 0.11)
    fragmentGroup.add(mesh)
    return { mesh, base, phase: index * 0.73 }
  })

  scene.add(new THREE.HemisphereLight(0xf2e9d6, 0x100d0a, 2.8))
  const keyLight = new THREE.DirectionalLight(0xffdcc3, 4.8)
  keyLight.position.set(4, 5, 6)
  scene.add(keyLight)
  const orangeLight = new THREE.PointLight(0xef6022, 13, 7, 2)
  orangeLight.position.set(2.8, 1.6, 2.8)
  scene.add(orangeLight)

  const pointerTarget = new THREE.Vector2()
  const pointerCurrent = new THREE.Vector2()
  const clock = new THREE.Clock()
  let animationFrame = 0
  let introProgress = 0
  let isVisible = !document.hidden

  let contextLost = false

  const renderScene = () => {
    if (contextLost) return false

    try {
      renderer.render(scene, camera)
      if (!isReady.value) isReady.value = true
      return true
    } catch {
      hasWebGL.value = false
      isReady.value = false
      window.cancelAnimationFrame(animationFrame)
      return false
    }
  }

  const resize = () => {
    const { width, height } = element.getBoundingClientRect()
    if (!width || !height) return
    renderer.setSize(width, height, false)
    camera.aspect = width / height
    camera.updateProjectionMatrix()
    renderScene()
  }

  const onPointerMove = (event: PointerEvent) => {
    if (compactViewport.matches || reducedMotion.matches) return
    const bounds = element.getBoundingClientRect()
    const inside = event.clientX >= bounds.left && event.clientX <= bounds.right
      && event.clientY >= bounds.top && event.clientY <= bounds.bottom

    if (!inside) {
      pointerTarget.set(0, 0)
      return
    }

    pointerTarget.set(
      ((event.clientX - bounds.left) / bounds.width - 0.5) * 2,
      ((event.clientY - bounds.top) / bounds.height - 0.5) * 2,
    )
  }

  const renderFrame = () => {
    if (!isVisible) return

    const elapsed = clock.getElapsedTime()
    pointerCurrent.lerp(pointerTarget, 0.04)
    introProgress = Math.min(1, introProgress + 0.018)
    const easedIntro = 1 - Math.pow(1 - introProgress, 3)

    if (!reducedMotion.matches) {
      root.rotation.y = -0.22 + easedIntro * 0.06 + pointerCurrent.x * 0.038 + elapsed * 0.012
      root.rotation.x = -0.18 + easedIntro * 0.05 - pointerCurrent.y * 0.03
      root.position.y = 0.02 + Math.sin(elapsed * 0.34) * 0.03

      fragmentData.forEach(({ mesh, base, phase }, index) => {
        mesh.position.copy(base)
        mesh.position.x += Math.sin(elapsed * 0.28 + phase) * 0.025
        mesh.position.y += Math.cos(elapsed * 0.34 + phase) * 0.035
        mesh.position.z += pointerCurrent.x * (index / fragmentCount) * 0.07
        mesh.rotation.z += 0.0008 + (index % 3) * 0.00025
      })
    }

    if (!renderScene()) return
    if (!reducedMotion.matches) {
      animationFrame = window.requestAnimationFrame(renderFrame)
    }
  }

  const onVisibilityChange = () => {
    isVisible = !document.hidden
    window.cancelAnimationFrame(animationFrame)
    if (isVisible) {
      clock.start()
      renderFrame()
    }
  }

  const onMotionChange = () => {
    window.cancelAnimationFrame(animationFrame)
    pointerTarget.set(0, 0)
    renderFrame()
  }

  const onContextLost = (event: { preventDefault: () => void }) => {
    event.preventDefault()
    contextLost = true
    hasWebGL.value = false
    isReady.value = false
    window.cancelAnimationFrame(animationFrame)
  }

  const resizeObserver = new ResizeObserver(resize)
  resizeObserver.observe(element)
  window.addEventListener('pointermove', onPointerMove, { passive: true })
  document.addEventListener('visibilitychange', onVisibilityChange)
  reducedMotion.addEventListener('change', onMotionChange)
  renderer.domElement.addEventListener('webglcontextlost', onContextLost)

  resize()
  renderFrame()

  cleanupScene = () => {
    window.cancelAnimationFrame(animationFrame)
    resizeObserver.disconnect()
    window.removeEventListener('pointermove', onPointerMove)
    document.removeEventListener('visibilitychange', onVisibilityChange)
    reducedMotion.removeEventListener('change', onMotionChange)
    renderer.domElement.removeEventListener('webglcontextlost', onContextLost)
    scene.traverse((object) => {
      if (!(object instanceof THREE.Mesh)) return
      object.geometry.dispose()
      const materials = Array.isArray(object.material) ? object.material : [object.material]
      materials.forEach((material) => material.dispose())
    })
    renderer.dispose()
    renderer.domElement.remove()
  }
})

onBeforeUnmount(() => cleanupScene?.())
</script>

<template>
  <div
    ref="host"
    class="arc-scene"
    :class="{ 'arc-scene--ready': isReady && hasWebGL }"
    aria-hidden="true"
  />
</template>
