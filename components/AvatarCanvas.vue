<script setup>
import { computed } from 'vue'
import { hostUrl } from '@/common/api'

const props = defineProps({
  gender: {
    type: String,
    default: '남'
  },
  equipped: {
    type: Object,
    default: () => ({ hair: null, outfit: null, acc: null })
  },
  size: {
    type: String,
    default: 'md'
  }
})

const isFemale = computed(() => props.gender === '여')

const sizeClass = computed(() => {
  if (props.size === 'sm') return 'w-20 h-20'
  if (props.size === 'lg') return 'w-52 h-52'
  return 'w-36 h-36'
})

const resolveImg = (url) => {
  if (!url) return ''
  return url.startsWith('http') || url.startsWith('data:') || url.startsWith('/')
    ? url
    : `${hostUrl}${url}`
}

const baseSrc = computed(() => (isFemale.value ? '/avatar/base_female.png' : '/avatar/base_male.png'))
const outfitSrc = computed(() =>
  props.equipped?.outfit?.image_url
    ? resolveImg(props.equipped.outfit.image_url)
    : isFemale.value
      ? '/avatar/outfit_female_default.png'
      : '/avatar/outfit_male_default.png'
)
const hairSrc = computed(() =>
  props.equipped?.hair?.image_url
    ? resolveImg(props.equipped.hair.image_url)
    : isFemale.value
      ? '/avatar/hair_female_default.png'
      : '/avatar/hair_male_default.png'
)
const accSrc = computed(() =>
  props.equipped?.acc?.image_url ? resolveImg(props.equipped.acc.image_url) : ''
)
</script>

<template>
  <div :class="['relative select-none flex items-center justify-center', sizeClass]">
    <!-- 레이어 0: 남/여 픽셀 베이스 바디 -->
    <img
      :src="baseSrc"
      :alt="isFemale ? '여학생 아바타' : '남학생 아바타'"
      class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-0 drop-shadow-md"
    />

    <!-- 레이어 1: 의상 파츠 -->
    <img
      :src="outfitSrc"
      :alt="equipped?.outfit?.item_name || '기본 의상'"
      class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10"
    />

    <!-- 레이어 2: 헤어 파츠 -->
    <img
      :src="hairSrc"
      :alt="equipped?.hair?.item_name || '기본 헤어'"
      class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-20"
    />

    <!-- 레이어 3: 악세사리 파츠 -->
    <img
      v-if="accSrc"
      :src="accSrc"
      :alt="equipped?.acc?.item_name || '악세사리'"
      class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-30"
    />
  </div>
</template>

<style scoped>
.pixel-art {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
</style>
