<template>
  <section class="developer-core">
    <div class="developer-core__header">
      <span class="developer-core__line"></span>

      <p class="developer-core__title">
        {{ title }}
      </p>

      <span class="developer-core__line"></span>
    </div>

    <div
      ref="sceneContainer"
      class="developer-core__scene"
    >
      <canvas
        ref="canvas"
        class="developer-core__canvas"
        :class="{
          'is-hovered': coreHovered,
        }"
        tabindex="0"
        role="button"
        :aria-label="ariaLabel"
        :aria-pressed="expanded"
        @keydown="handleCanvasKeydown"
      ></canvas>

      <div
        class="developer-core__glow"
        aria-hidden="true"
      ></div>

      <div
        class="developer-core__hint"
        :class="{
          'is-expanded': expanded,
        }"
      >
        <span class="developer-core__hint-dot"></span>

        {{ hintText }}
      </div>
    </div>
  </section>
</template>

<script setup>
import {
  computed,
  onBeforeUnmount,
  onMounted,
  ref,
} from 'vue'

import * as THREE from 'three'

const props = defineProps({
  lang: {
    type: String,
    default: 'uk',
  },
})

const canvas = ref(null)
const sceneContainer = ref(null)

const expanded = ref(false)
const coreHovered = ref(false)

const title = computed(() => {
  return props.lang === 'uk'
    ? 'ЯДРО РОЗРОБНИКА'
    : 'DEVELOPER CORE'
})

const hintText = computed(() => {
  if (expanded.value) {
    return props.lang === 'uk'
      ? 'НАТИСНИ, ЩОБ ЗІБРАТИ'
      : 'CLICK TO COLLAPSE'
  }

  return props.lang === 'uk'
    ? 'НАТИСНИ НА ЯДРО'
    : 'CLICK THE CORE'
})

const ariaLabel = computed(() => {
  return props.lang === 'uk'
    ? 'Інтерактивне ядро навичок. Натисніть, щоб показати або приховати технології.'
    : 'Interactive skills core. Click to show or hide technologies.'
})

const skills = [
  {
    name: 'Vue.js',
    position: [-1.3, 0.82, 0.35],
  },
  {
    name: 'Three.js',
    position: [1.3, 0.82, 0.35],
  },
  {
    name: 'GSAP',
    position: [-1.48, -0.02, 0.4],
  },
  {
    name: 'JavaScript',
    position: [1.48, -0.02, 0.4],
  },
  {
    name: 'SCSS',
    position: [-1.2, -0.9, 0.35],
  },
  {
    name: 'Vite',
    position: [1.2, -0.9, 0.35],
  },
]

let renderer
let scene
let camera

let sceneGroup
let artifactGroup
let skillsGroup

let coreMesh
let coreMaterial
let coreLight

let particleField
let decorativeShards

let animationFrame
let resizeObserver
let intersectionObserver
let removePointerEvents

let isSceneVisible = true
let isDragging = false

let previousTime = 0
let elapsedTime = 0
let toggleTime = 0
let corePulse = 0

const pointer = new THREE.Vector2()
const pointerTarget = new THREE.Vector2()

const targetRotation = new THREE.Vector2()
const angularVelocity = new THREE.Vector2()

const raycaster = new THREE.Raycaster()
const rayPointer = new THREE.Vector2()

const skillObjects = []
const energyRings = []

const geometries = []
const materials = []
const textures = []

const addGeometry = geometry => {
  geometries.push(geometry)

  return geometry
}

const addMaterial = material => {
  materials.push(material)

  return material
}

const addTexture = texture => {
  textures.push(texture)

  return texture
}

const createRoundedPath = (
  context,
  x,
  y,
  width,
  height,
  radius,
) => {
  context.beginPath()

  context.moveTo(
    x + radius,
    y,
  )

  context.lineTo(
    x + width - radius,
    y,
  )

  context.quadraticCurveTo(
    x + width,
    y,
    x + width,
    y + radius,
  )

  context.lineTo(
    x + width,
    y + height - radius,
  )

  context.quadraticCurveTo(
    x + width,
    y + height,
    x + width - radius,
    y + height,
  )

  context.lineTo(
    x + radius,
    y + height,
  )

  context.quadraticCurveTo(
    x,
    y + height,
    x,
    y + height - radius,
  )

  context.lineTo(
    x,
    y + radius,
  )

  context.quadraticCurveTo(
    x,
    y,
    x + radius,
    y,
  )

  context.closePath()
}

const createLabelSprite = name => {
  const labelCanvas =
    document.createElement('canvas')

  labelCanvas.width = 640
  labelCanvas.height = 180

  const context =
    labelCanvas.getContext('2d')

  const background =
    context.createLinearGradient(
      0,
      0,
      labelCanvas.width,
      labelCanvas.height,
    )

  background.addColorStop(
    0,
    'rgba(4, 7, 20, 0.97)',
  )

  background.addColorStop(
    1,
    'rgba(30, 12, 66, 0.97)',
  )

  createRoundedPath(
    context,
    10,
    10,
    620,
    160,
    40,
  )

  context.fillStyle = background
  context.fill()

  context.strokeStyle =
    'rgba(168, 85, 247, 0.9)'

  context.lineWidth = 4
  context.stroke()

  context.font =
    '700 58px Arial, sans-serif'

  context.textAlign = 'center'
  context.textBaseline = 'middle'

  context.fillStyle =
    '#f7f2ff'

  context.shadowColor =
    '#a855f7'

  context.shadowBlur = 20

  context.fillText(
    name,
    labelCanvas.width / 2,
    labelCanvas.height / 2 + 3,
  )

  const texture =
    addTexture(
      new THREE.CanvasTexture(
        labelCanvas,
      ),
    )

  texture.colorSpace =
    THREE.SRGBColorSpace

  texture.minFilter =
    THREE.LinearFilter

  texture.magFilter =
    THREE.LinearFilter

  const material =
    addMaterial(
      new THREE.SpriteMaterial({
        map: texture,
        transparent: true,
        opacity: 0,
        depthTest: false,
        depthWrite: false,
      }),
    )

  const sprite =
    new THREE.Sprite(material)

  const width =
    Math.min(
      1.35,
      Math.max(
        0.75,
        0.48 +
          name.length * 0.08,
      ),
    )

  sprite.scale.set(
    width,
    0.28,
    1,
  )

  sprite.position.set(
    0,
    0.32,
    0.08,
  )

  sprite.renderOrder = 10

  return {
    sprite,
    material,
  }
}

const createCore = () => {
  const coreGeometry =
    addGeometry(
      new THREE.IcosahedronGeometry(
        0.82,
        3,
      ),
    )

  coreMaterial =
    addMaterial(
      new THREE.MeshStandardMaterial({
        color: 0x8b2cff,
        emissive: 0x5f12b8,
        emissiveIntensity: 2.2,
        metalness: 0.32,
        roughness: 0.2,
        transparent: true,
        opacity: 0.96,
      }),
    )

  coreMesh =
    new THREE.Mesh(
      coreGeometry,
      coreMaterial,
    )

  artifactGroup.add(coreMesh)

  const innerGeometry =
    addGeometry(
      new THREE.IcosahedronGeometry(
        0.62,
        2,
      ),
    )

  const innerMaterial =
    addMaterial(
      new THREE.MeshBasicMaterial({
        color: 0xd78aff,
        transparent: true,
        opacity: 0.36,
        blending:
          THREE.AdditiveBlending,
        depthWrite: false,
      }),
    )

  const innerCore =
    new THREE.Mesh(
      innerGeometry,
      innerMaterial,
    )

  coreMesh.add(innerCore)

  const wireGeometry =
    addGeometry(
      new THREE.IcosahedronGeometry(
        0.845,
        2,
      ),
    )

  const wireMaterial =
    addMaterial(
      new THREE.MeshBasicMaterial({
        color: 0xf1c7ff,
        wireframe: true,
        transparent: true,
        opacity: 0.72,
        blending:
          THREE.AdditiveBlending,
      }),
    )

  const wireframe =
    new THREE.Mesh(
      wireGeometry,
      wireMaterial,
    )

  coreMesh.add(wireframe)

  coreLight =
    new THREE.PointLight(
      0xa855f7,
      18,
      7,
      2,
    )

  coreLight.position.set(
    0,
    0,
    1.1,
  )

  artifactGroup.add(coreLight)
}

const createSkillCrystals = () => {
  const crystalGeometry =
    addGeometry(
      new THREE.OctahedronGeometry(
        0.13,
        0,
      ),
    )

  const crystalMaterial =
    addMaterial(
      new THREE.MeshStandardMaterial({
        color: 0xc24cff,
        emissive: 0x8f19dc,
        emissiveIntensity: 3,
        metalness: 0.35,
        roughness: 0.14,
      }),
    )

  const crystalWireMaterial =
    addMaterial(
      new THREE.MeshBasicMaterial({
        color: 0xf3ccff,
        wireframe: true,
        transparent: true,
        opacity: 0.7,
      }),
    )

  const glowMaterial =
    addMaterial(
      new THREE.MeshBasicMaterial({
        color: 0xc85cff,
        transparent: true,
        opacity: 0.17,
        blending:
          THREE.AdditiveBlending,
        depthWrite: false,
      }),
    )

  skills.forEach(
    (skill, index) => {
      const group =
        new THREE.Group()

      const crystalContainer =
        new THREE.Group()

      const crystal =
        new THREE.Mesh(
          crystalGeometry,
          crystalMaterial,
        )

      const crystalWire =
        new THREE.Mesh(
          crystalGeometry,
          crystalWireMaterial,
        )

      crystalWire.scale.setScalar(
        1.035,
      )

      const glow =
        new THREE.Mesh(
          crystalGeometry,
          glowMaterial,
        )

      glow.scale.setScalar(1.8)

      crystalContainer.add(
        glow,
      )

      crystalContainer.add(
        crystal,
      )

      crystalContainer.add(
        crystalWire,
      )

      group.add(
        crystalContainer,
      )

      const {
        sprite,
        material,
      } = createLabelSprite(
        skill.name,
      )

      group.add(sprite)

      group.position.set(
        0,
        0,
        0,
      )

      group.scale.setScalar(
        0.001,
      )

      group.visible = false

      group.userData = {
        targetPosition:
          new THREE.Vector3(
            ...skill.position,
          ),

        progress: 0,

        velocity: 0,

        delay:
          index * 0.055,

        phase:
          index * 0.8,

        crystal:
          crystalContainer,

        labelMaterial:
          material,
      }

      skillObjects.push(
        group,
      )

      skillsGroup.add(
        group,
      )
    },
  )
}

const createDecorativeShards = () => {
  decorativeShards =
    new THREE.Group()

  const geometry =
    addGeometry(
      new THREE.TetrahedronGeometry(
        0.065,
        0,
      ),
    )

  const material =
    addMaterial(
      new THREE.MeshStandardMaterial({
        color: 0xa72cff,
        emissive: 0x7515bf,
        emissiveIntensity: 2.4,
        metalness: 0.25,
        roughness: 0.2,
      }),
    )

  const amount = 12

  for (
    let index = 0;
    index < amount;
    index += 1
  ) {
    const shard =
      new THREE.Mesh(
        geometry,
        material,
      )

    const angle =
      (
        index /
        amount
      ) *
      Math.PI *
      2

    const radius =
      1.05 +
      Math.random() * 0.28

    shard.position.set(
      Math.cos(angle) *
        radius,

      Math.sin(angle) *
        radius *
        0.72,

      (
        Math.random() -
        0.5
      ) *
        0.7,
    )

    const scale =
      0.55 +
      Math.random() *
        0.85

    shard.scale.setScalar(
      scale,
    )

    shard.rotation.set(
      Math.random() *
        Math.PI,

      Math.random() *
        Math.PI,

      Math.random() *
        Math.PI,
    )

    shard.userData = {
      speed:
        0.4 +
        Math.random() *
          0.7,
    }

    decorativeShards.add(
      shard,
    )
  }

  artifactGroup.add(
    decorativeShards,
  )
}

const createParticles = () => {
  const count = 150

  const positions =
    new Float32Array(
      count * 3,
    )

  for (
    let index = 0;
    index < count;
    index += 1
  ) {
    const offset =
      index * 3

    positions[offset] =
      (
        Math.random() -
        0.5
      ) *
      6

    positions[
      offset + 1
    ] =
      (
        Math.random() -
        0.5
      ) *
      4.5

    positions[
      offset + 2
    ] =
      -1.5 +
      (
        Math.random() -
        0.5
      ) *
        3
  }

  const geometry =
    addGeometry(
      new THREE.BufferGeometry(),
    )

  geometry.setAttribute(
    'position',

    new THREE.BufferAttribute(
      positions,
      3,
    ),
  )

  const material =
    addMaterial(
      new THREE.PointsMaterial({
        color: 0xb866ff,
        size: 0.018,
        transparent: true,
        opacity: 0.62,
        blending:
          THREE.AdditiveBlending,
        depthWrite: false,
      }),
    )

  particleField =
    new THREE.Points(
      geometry,
      material,
    )

  scene.add(
    particleField,
  )
}

const createEnergyRings = () => {
  const settings = [
    {
      radius: 0.65,
      opacity: 0.9,
    },
    {
      radius: 0.92,
      opacity: 0.58,
    },
    {
      radius: 1.2,
      opacity: 0.25,
    },
  ]

  settings.forEach(
    (
      {
        radius,
        opacity,
      },
      index,
    ) => {
      const geometry =
        addGeometry(
          new THREE.TorusGeometry(
            radius,
            0.012,
            8,
            120,
          ),
        )

      const material =
        addMaterial(
          new THREE.MeshBasicMaterial({
            color: 0xa855f7,
            transparent: true,
            opacity,
            blending:
              THREE.AdditiveBlending,
            depthWrite: false,
          }),
        )

      const ring =
        new THREE.Mesh(
          geometry,
          material,
        )

      ring.position.set(
        0,
        -1.22,
        -0.05,
      )

      ring.rotation.x =
        Math.PI / 2

      ring.userData = {
        speed:
          0.18 +
          index * 0.08,

        direction:
          index % 2 === 0
            ? 1
            : -1,

        phase:
          index * 1.2,
      }

      sceneGroup.add(
        ring,
      )

      energyRings.push(
        ring,
      )
    },
  )
}

const toggleSkills = () => {
  expanded.value =
    !expanded.value

  toggleTime =
    elapsedTime

  corePulse = 1

  skillObjects.forEach(
    (skill, index) => {
      skill.userData.velocity +=
        expanded.value
          ? 0.22 +
            index * 0.025
          : -0.18
    },
  )
}

const getPointerPosition = event => {
  const bounds =
    canvas.value
      .getBoundingClientRect()

  rayPointer.x =
    (
      (
        event.clientX -
        bounds.left
      ) /
      bounds.width
    ) *
      2 -
    1

  rayPointer.y =
    -(
      (
        event.clientY -
        bounds.top
      ) /
      bounds.height
    ) *
      2 +
    1
}

const isCoreHit = event => {
  if (
    !camera ||
    !coreMesh ||
    !canvas.value
  ) {
    return false
  }

  getPointerPosition(
    event,
  )

  scene.updateMatrixWorld(
    true,
  )

  raycaster.setFromCamera(
    rayPointer,
    camera,
  )

  const intersections =
    raycaster.intersectObject(
      coreMesh,
      true,
    )

  return (
    intersections.length > 0
  )
}

const addPointerEvents = () => {
  const element =
    canvas.value

  let startX = 0
  let startY = 0

  let previousX = 0
  let previousY = 0

  const updatePointerTarget =
    event => {
      const bounds =
        element
          .getBoundingClientRect()

      pointerTarget.x =
        (
          (
            event.clientX -
            bounds.left
          ) /
            bounds.width -
          0.5
        ) *
        2

      pointerTarget.y =
        -(
          (
            event.clientY -
            bounds.top
          ) /
            bounds.height -
          0.5
        ) *
        2
    }

  const onPointerDown =
    event => {
      isDragging = true

      startX =
        event.clientX

      startY =
        event.clientY

      previousX =
        event.clientX

      previousY =
        event.clientY

      angularVelocity.set(
        0,
        0,
      )

      element.setPointerCapture(
        event.pointerId,
      )
    }

  const onPointerMove =
    event => {
      updatePointerTarget(
        event,
      )

      if (
        !isDragging
      ) {
        if (
          event.pointerType ===
          'mouse'
        ) {
          coreHovered.value =
            isCoreHit(
              event,
            )
        }

        return
      }

      const deltaX =
        event.clientX -
        previousX

      const deltaY =
        event.clientY -
        previousY

      targetRotation.y +=
        deltaX * 0.008

      targetRotation.x +=
        deltaY * 0.006

      targetRotation.x =
        THREE.MathUtils.clamp(
          targetRotation.x,
          -0.85,
          0.85,
        )

      angularVelocity.y =
        deltaX * 0.0028

      angularVelocity.x =
        deltaY * 0.0022

      previousX =
        event.clientX

      previousY =
        event.clientY
    }

  const onPointerUp =
    event => {
      const movement =
        Math.hypot(
          event.clientX -
            startX,

          event.clientY -
            startY,
        )

      isDragging = false

      if (
        element.hasPointerCapture(
          event.pointerId,
        )
      ) {
        element.releasePointerCapture(
          event.pointerId,
        )
      }

      if (
        movement < 8 &&
        isCoreHit(event)
      ) {
        toggleSkills()
      }

      if (
        event.pointerType ===
        'mouse'
      ) {
        coreHovered.value =
          isCoreHit(
            event,
          )
      }
    }

  const onPointerCancel =
    event => {
      isDragging = false

      coreHovered.value =
        false

      if (
        element.hasPointerCapture(
          event.pointerId,
        )
      ) {
        element.releasePointerCapture(
          event.pointerId,
        )
      }
    }

  const onPointerLeave =
    () => {
      if (
        !isDragging
      ) {
        pointerTarget.set(
          0,
          0,
        )

        coreHovered.value =
          false
      }
    }

  element.addEventListener(
    'pointerdown',
    onPointerDown,
  )

  element.addEventListener(
    'pointermove',
    onPointerMove,
  )

  element.addEventListener(
    'pointerup',
    onPointerUp,
  )

  element.addEventListener(
    'pointercancel',
    onPointerCancel,
  )

  element.addEventListener(
    'pointerleave',
    onPointerLeave,
  )

  removePointerEvents =
    () => {
      element.removeEventListener(
        'pointerdown',
        onPointerDown,
      )

      element.removeEventListener(
        'pointermove',
        onPointerMove,
      )

      element.removeEventListener(
        'pointerup',
        onPointerUp,
      )

      element.removeEventListener(
        'pointercancel',
        onPointerCancel,
      )

      element.removeEventListener(
        'pointerleave',
        onPointerLeave,
      )
    }
}

const handleCanvasKeydown =
  event => {
    if (
      event.key ===
        'Enter' ||
      event.key === ' '
    ) {
      event.preventDefault()

      toggleSkills()
    }
  }

const resizeScene = () => {
  if (
    !renderer ||
    !camera ||
    !sceneContainer.value
  ) {
    return
  }

  const width =
    sceneContainer.value
      .clientWidth

  const height =
    sceneContainer.value
      .clientHeight

  if (
    width <= 0 ||
    height <= 0
  ) {
    return
  }

  renderer.setSize(
    width,
    height,
    false,
  )

  camera.aspect =
    width / height

  camera.updateProjectionMatrix()
}

const updateSkillCrystals =
  deltaTime => {
    skillObjects.forEach(
      (
        skill,
        index,
      ) => {
        const data =
          skill.userData

        const delayPassed =
          elapsedTime -
            toggleTime >=
          data.delay

        const target =
          expanded.value &&
          delayPassed
            ? 1
            : 0

        const spring = 70
        const damping = 13

        data.velocity +=
          (
            (
              target -
              data.progress
            ) *
              spring -

            data.velocity *
              damping
          ) *
          deltaTime

        data.progress +=
          data.velocity *
          deltaTime

        if (
          !expanded.value &&
          data.progress <
            0.002 &&
          Math.abs(
            data.velocity,
          ) < 0.02
        ) {
          data.progress = 0
          data.velocity = 0
        }

        const visibleProgress =
          Math.max(
            0,
            data.progress,
          )

        skill.visible =
          visibleProgress >
          0.002

        const movement =
          Math.min(
            1.12,
            visibleProgress,
          )

        skill.position
          .copy(
            data.targetPosition,
          )
          .multiplyScalar(
            movement,
          )

        skill.position.y +=
          Math.sin(
            elapsedTime *
              2.2 +
              data.phase,
          ) *
          0.035 *
          Math.min(
            movement,
            1,
          )

        const scale =
          Math.max(
            0.001,
            Math.min(
              1.15,
              visibleProgress,
            ),
          )

        skill.scale.setScalar(
          scale,
        )

        data.crystal.rotation.x +=
          (
            0.85 +
            index * 0.06
          ) *
          deltaTime

        data.crystal.rotation.y +=
          (
            1.1 +
            index * 0.08
          ) *
          deltaTime

        data.labelMaterial.opacity =
          THREE.MathUtils.clamp(
            (
              visibleProgress -
              0.25
            ) *
              2.3,

            0,
            1,
          )
      },
    )
  }

const animate = time => {
  animationFrame =
    requestAnimationFrame(
      animate,
    )

  if (
    !isSceneVisible
  ) {
    previousTime = time

    return
  }

  const deltaTime =
    Math.min(
      Math.max(
        (
          time -
          previousTime
        ) /
          1000,

        0.001,
      ),

      0.05,
    )

  previousTime = time

  elapsedTime +=
    deltaTime

  pointer.x +=
    (
      pointerTarget.x -
      pointer.x
    ) *
    (
      1 -
      Math.exp(
        -7 *
          deltaTime,
      )
    )

  pointer.y +=
    (
      pointerTarget.y -
      pointer.y
    ) *
    (
      1 -
      Math.exp(
        -7 *
          deltaTime,
      )
    )

  if (
    !isDragging
  ) {
    targetRotation.y +=
      0.17 *
      deltaTime

    targetRotation.x +=
      angularVelocity.x *
      deltaTime *
      60

    targetRotation.y +=
      angularVelocity.y *
      deltaTime *
      60

    const drag =
      Math.pow(
        0.9,
        deltaTime * 60,
      )

    angularVelocity.multiplyScalar(
      drag,
    )
  }

  targetRotation.x =
    THREE.MathUtils.clamp(
      targetRotation.x,
      -0.85,
      0.85,
    )

  const rotationLerp =
    1 -
    Math.exp(
      -10 *
        deltaTime,
    )

  artifactGroup.rotation.x =
    THREE.MathUtils.lerp(
      artifactGroup
        .rotation.x,

      targetRotation.x,

      rotationLerp,
    )

  artifactGroup.rotation.y =
    THREE.MathUtils.lerp(
      artifactGroup
        .rotation.y,

      targetRotation.y,

      rotationLerp,
    )

  sceneGroup.position.x +=
    (
      pointer.x *
        0.07 -

      sceneGroup
        .position.x
    ) *
    0.06

  sceneGroup.position.y +=
    (
      pointer.y *
        0.035 -

      sceneGroup
        .position.y
    ) *
    0.06

  artifactGroup.position.y =
    0.08 +
    Math.sin(
      elapsedTime *
        1.8,
    ) *
      0.025

  decorativeShards.rotation.z +=
    0.09 *
    deltaTime

  decorativeShards.children.forEach(
    shard => {
      shard.rotation.x +=
        shard.userData
          .speed *
        deltaTime

      shard.rotation.y +=
        shard.userData
          .speed *
        0.75 *
        deltaTime
    },
  )

  corePulse *=
    Math.exp(
      -4.8 *
        deltaTime,
    )

  const pulseScale =
    1 +
    Math.sin(
      elapsedTime *
        24,
    ) *
      corePulse *
      0.11

  coreMesh.scale.setScalar(
    pulseScale,
  )

  const hoverPower =
    coreHovered.value
      ? 0.65
      : 0

  coreMaterial.emissiveIntensity =
    2.1 +
    hoverPower +
    corePulse * 1.7 +
    Math.sin(
      elapsedTime *
        2.3,
    ) *
      0.12

  coreLight.intensity =
    17 +
    hoverPower * 8 +
    corePulse * 18

  updateSkillCrystals(
    deltaTime,
  )

  energyRings.forEach(
    (
      ring,
      index,
    ) => {
      ring.rotation.z +=
        ring.userData
          .speed *
        ring.userData
          .direction *
        deltaTime

      const pulse =
        1 +
        Math.sin(
          elapsedTime *
            2.2 +
            ring.userData
              .phase,
        ) *
          0.035

      ring.scale.setScalar(
        pulse,
      )

      ring.material.opacity =
        (
          index === 0
            ? 0.86
            : index === 1
              ? 0.52
              : 0.24
        ) +
        corePulse * 0.12
    },
  )

  particleField.rotation.y +=
    0.018 *
    deltaTime

  particleField.rotation.z +=
    0.008 *
    deltaTime

  renderer.render(
    scene,
    camera,
  )
}

const initScene = () => {
  if (
    !canvas.value ||
    !sceneContainer.value
  ) {
    return
  }

  scene =
    new THREE.Scene()

  camera =
    new THREE.PerspectiveCamera(
      40,
      1,
      0.1,
      100,
    )

  camera.position.set(
    0,
    0,
    5.2,
  )

  renderer =
    new THREE.WebGLRenderer({
      canvas:
        canvas.value,

      alpha: true,

      antialias: true,

      powerPreference:
        'high-performance',
    })

  renderer.setClearColor(
    0x000000,
    0,
  )

  renderer.setPixelRatio(
    Math.min(
      window.devicePixelRatio,
      1.7,
    ),
  )

  renderer.outputColorSpace =
    THREE.SRGBColorSpace

  renderer.toneMapping =
    THREE.ACESFilmicToneMapping

  renderer.toneMappingExposure =
    1.3

  const ambientLight =
    new THREE.AmbientLight(
      0xb999ff,
      1.8,
    )

  scene.add(
    ambientLight,
  )

  const leftLight =
    new THREE.PointLight(
      0x7c28ff,
      24,
      11,
      2,
    )

  leftLight.position.set(
    -2.5,
    1.8,
    3,
  )

  scene.add(
    leftLight,
  )

  const rightLight =
    new THREE.PointLight(
      0xd957ff,
      18,
      10,
      2,
    )

  rightLight.position.set(
    2.3,
    -0.5,
    2.5,
  )

  scene.add(
    rightLight,
  )

  sceneGroup =
    new THREE.Group()

  artifactGroup =
    new THREE.Group()

  skillsGroup =
    new THREE.Group()

  scene.add(
    sceneGroup,
  )

  sceneGroup.add(
    artifactGroup,
  )

  sceneGroup.add(
    skillsGroup,
  )

  createCore()

  createDecorativeShards()

  createSkillCrystals()

  createParticles()

  createEnergyRings()

  addPointerEvents()

  resizeObserver =
    new ResizeObserver(
      resizeScene,
    )

  resizeObserver.observe(
    sceneContainer.value,
  )

  intersectionObserver =
    new IntersectionObserver(
      entries => {
        isSceneVisible =
          entries[0]
            ?.isIntersecting ??
          true
      },

      {
        threshold: 0.01,
      },
    )

  intersectionObserver.observe(
    sceneContainer.value,
  )

  resizeScene()

  previousTime =
    performance.now()

  animationFrame =
    requestAnimationFrame(
      animate,
    )
}

onMounted(() => {
  initScene()
})

onBeforeUnmount(() => {
  cancelAnimationFrame(
    animationFrame,
  )

  resizeObserver?.disconnect()

  intersectionObserver?.disconnect()

  removePointerEvents?.()

  geometries.forEach(
    geometry => {
      geometry.dispose()
    },
  )

  materials.forEach(
    material => {
      material.dispose()
    },
  )

  textures.forEach(
    texture => {
      texture.dispose()
    },
  )

  scene?.clear()

  renderer?.dispose()
})
</script>

<style scoped>
.developer-core {
  position: relative;

  width: 100%;

  overflow: hidden;

  border:
    1px solid
    rgb(139 92 246 / 24%);

  border-radius: 18px;

  background:
    radial-gradient(
      circle at 50% 45%,
      rgb(111 28 219 / 20%),
      transparent 42%
    ),
    linear-gradient(
      180deg,
      rgb(7 8 23 / 98%),
      rgb(2 4 14 / 99%)
    );

  box-shadow:
    inset
    0
    0
    42px
    rgb(111 28 219 / 8%),
    0
    20px
    55px
    rgb(0 0 0 / 24%);
}

.developer-core::before,
.developer-core::after {
  position: absolute;

  z-index: 5;

  width: 15px;
  height: 15px;

  content: "";

  pointer-events: none;
}

.developer-core::before {
  top: 11px;
  left: 11px;

  border-top:
    1px solid
    #8b5cf6;

  border-left:
    1px solid
    #8b5cf6;
}

.developer-core::after {
  right: 11px;
  bottom: 11px;

  border-right:
    1px solid
    #8b5cf6;

  border-bottom:
    1px solid
    #8b5cf6;
}

.developer-core__header {
  position: absolute;

  z-index: 6;

  top: 17px;
  right: 27px;
  left: 27px;

  display: flex;

  align-items: center;

  gap: 11px;

  pointer-events: none;
}

.developer-core__line {
  height: 1px;

  flex: 1;

  background:
    linear-gradient(
      90deg,
      transparent,
      rgb(168 85 247 / 50%)
    );
}

.developer-core__line:last-child {
  transform:
    scaleX(-1);
}

.developer-core__title {
  margin: 0;

  color: #d7a8ff;

  font-size: 8px;

  font-weight: 800;

  letter-spacing: 0.3em;

  white-space: nowrap;
}

.developer-core__scene {
  position: relative;

  width: 100%;

  height:
    clamp(
      340px,
      82vw,
      390px
    );

  overflow: hidden;

  touch-action: none;

  user-select: none;
}

.developer-core__canvas {
  position: relative;

  z-index: 2;

  display: block;

  width: 100%;
  height: 100%;

  cursor: grab;

  outline: none;
}

.developer-core__canvas.is-hovered {
  cursor: pointer;
}

.developer-core__canvas:active {
  cursor: grabbing;
}

.developer-core__canvas:focus-visible {
  border-radius: 17px;

  box-shadow:
    inset
    0
    0
    0
    2px
    rgb(192 132 252 / 70%);
}

.developer-core__glow {
  position: absolute;

  z-index: 1;

  top: 35%;
  left: 50%;

  width: 190px;
  height: 190px;

  border-radius: 50%;

  background:
    rgb(126 34 206 / 20%);

  filter:
    blur(55px);

  transform:
    translate(
      -50%,
      -50%
    );

  pointer-events: none;
}

.developer-core__hint {
  position: absolute;

  z-index: 7;

  right: 0;
  bottom: 16px;
  left: 0;

  display: flex;

  align-items: center;

  justify-content: center;

  gap: 8px;

  color:
    rgb(229 216 255 / 58%);

  font-size: 8px;

  font-weight: 700;

  letter-spacing: 0.14em;

  pointer-events: none;

  transition:
    color
    200ms ease;
}

.developer-core__hint.is-expanded {
  color:
    rgb(219 185 255 / 74%);
}

.developer-core__hint-dot {
  width: 6px;
  height: 6px;

  border-radius: 50%;

  background:
    #a855f7;

  box-shadow:
    0
    0
    12px
    #a855f7;

  animation:
    core-hint-pulse
    1.5s
    ease-in-out
    infinite;
}

@keyframes core-hint-pulse {
  0%,
  100% {
    opacity: 0.45;

    transform:
      scale(0.8);
  }

  50% {
    opacity: 1;

    transform:
      scale(1.2);
  }
}

@media (
  max-width: 390px
) {
  .developer-core__scene {
    height: 330px;
  }

  .developer-core__title {
    font-size: 7px;

    letter-spacing:
      0.24em;
  }
}

@media (
  prefers-reduced-motion:
  reduce
) {
  .developer-core__hint-dot {
    animation: none;
  }
}
</style>