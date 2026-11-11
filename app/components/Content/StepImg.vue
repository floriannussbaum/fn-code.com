<template>
  <div
    ref="sequenceRef"
    class="sticky top-0 left-0 h-[clamp(320px,60vh,513px)] max-w-[400px] overflow-hidden"
  >
    <img
      src="~/assets/images/backflip-sequence.jpg"
      alt="A sequence of a backflip, showing a person performing a backflip in 30 steps."
      class="absolute top-0 left-0 h-[513px] w-[12000px] max-w-none will-change-transform"
      :style="{
        transform: `translate3d(-${translateX}px, ${parallaxOffset}px, 0)`,
        filter: isLight ? '' : 'brightness(0.65) contrast(1) saturate(1.2)',
      }"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, inject, watch, type Ref } from 'vue'
import { useResize } from '~/composables/useResize'
import { useObserver } from '~/composables/useObserver'

const isLight = inject<Ref<string>>('isLight')
const { y: scrollY } = useWindowScroll()
const sequenceRef = ref<HTMLElement | null>(null)

// Sequence settings
const sequenceWidth = 12000
const frameCount = 30
const frameWidth = sequenceWidth / frameCount

// Animation settings
const mobileStartOffset = 200
const desktopStartOffset = 0
const mobileAnimationScrollDistance = 500
const desktopAnimationScrollDistance = 800
const parallaxDistance = 25

// Derived animation values
const translateX = ref<number>(0)
const parallaxOffset = ref<number>(0)

const animationStart = ref<number>(0)
const animationEnd = ref<number>(1)

const isAction = ref<boolean>(false)

onMounted(() => {
  if (!sequenceRef.value) return
  initScrollRange()
  updateAnimation(scrollY.value)
})

useResize(() => {
  if (!sequenceRef.value) return
  initScrollRange()
  updateAnimation(scrollY.value)
})

useObserver(sequenceRef, ([entry]) => {
  isAction.value = !!entry?.isIntersecting
})

function initScrollRange(): void {
  if (!sequenceRef.value) return

  const elementTop =
    sequenceRef.value.getBoundingClientRect().top + window.scrollY
  const elementHeight = sequenceRef.value.offsetHeight
  const viewportHeight = window.innerHeight

  // Responsive settings
  const hasHighViewport = window.innerWidth >= 1024 || viewportHeight >= 1200
  const startOffset = hasHighViewport ? desktopStartOffset : mobileStartOffset

  const maxAnimationDistance = hasHighViewport
    ? desktopAnimationScrollDistance
    : mobileAnimationScrollDistance

  const fullyVisibleStart = elementTop + elementHeight - viewportHeight

  // Animation start
  animationStart.value = fullyVisibleStart - startOffset

  // Animation End
  const naturalDistance = Math.max(
    1,
    viewportHeight - elementHeight + startOffset * 2,
  )
  const animationDistance = Math.min(naturalDistance, maxAnimationDistance)
  animationEnd.value = animationStart.value + animationDistance
}

function updateAnimation(scrollPosition: number): void {
  const progress = Math.min(
    1,
    Math.max(
      0,
      (scrollPosition - animationStart.value) /
        (animationEnd.value - animationStart.value),
    ),
  )
  const frameIndex = Math.round(progress * (frameCount - 1))

  // Horizontal sequence animation
  translateX.value = frameIndex * frameWidth
  // Vertical parallax animation
  parallaxOffset.value = (progress - 0.5) * 2 * parallaxDistance
}

watch(scrollY, (newValue) => {
  if (isAction.value) updateAnimation(newValue)
})
</script>
