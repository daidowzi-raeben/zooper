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
  },
  walkFrame: {
    type: Number,
    default: 0 // 0: idle, 1: step A, 2: step B
  },
  direction: {
    type: String,
    default: 'S' // 'S' (front), 'N' (back), 'E' (side; mirrored by parent for 'W')
  },
  sleeping: {
    type: Boolean,
    default: false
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

const useDirectionalSprite = computed(() => {
  return !props.sleeping && (props.direction === 'N' || props.direction === 'E')
})

const directionalSrc = computed(() => {
  const g = isFemale.value ? 'female' : 'male'
  const tag = props.direction === 'N' ? 'back' : 'side'
  const step = props.walkFrame === 2 ? 2 : 1
  return `/avatar/avatar_${g}_${tag}_walk${step}.png`
})

const baseSrc = computed(() => {
  const prefix = isFemale.value ? 'base_female' : 'base_male'
  if (props.walkFrame === 1) return `/avatar/${prefix}_walk1.png`
  if (props.walkFrame === 2) return `/avatar/${prefix}_walk2.png`
  return `/avatar/${prefix}.png`
})

const upperOffsetStyle = computed(() => {
  if (props.walkFrame === 1 || props.walkFrame === 2) {
    return { transform: 'translateY(-2px)' }
  }
  return {}
})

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
    <!-- 침낭 취침 모션 (기숙사 미건설 야간) -->
    <div v-if="sleeping" class="relative w-full h-full flex items-end justify-center">
      <!-- 픽셀 침낭 그래픽 -->
      <svg viewBox="0 0 64 40" class="pixel-art w-full h-11 drop-shadow-md">
        <!-- 침낭 본체 -->
        <rect x="6" y="14" width="44" height="20" rx="8" :fill="isFemale ? '#F472B6' : '#38BDF8'" stroke="#1E1B2E" stroke-width="3" />
        <rect x="12" y="18" width="32" height="6" rx="3" :fill="isFemale ? '#FBCFE8' : '#BAE6FD'" />
        <!-- 베개 & 머리 -->
        <rect x="44" y="12" width="14" height="20" rx="5" fill="#FFFBEB" stroke="#1E1B2E" stroke-width="3" />
        <circle cx="50" cy="22" r="7" fill="#FCD5B5" stroke="#1E1B2E" stroke-width="2.5" />
        <!-- 감은 눈 -->
        <path d="M47 22 Q49 24 51 22" fill="none" stroke="#1E1B2E" stroke-width="1.8" stroke-linecap="round" />
        <!-- 헤어 캡 -->
        <path d="M44 18 Q50 13 56 18 L56 16 Q50 11 44 16 Z" :fill="isFemale ? '#6B4226' : '#1E293B'" />
      </svg>
      <span class="absolute -top-2 right-1 text-[11px] font-black text-sky-200 animate-pulse drop-shadow">Zzz</span>
    </div>

    <!-- 북쪽(뒷모습) / 동·서쪽(옆모습) 방향별 픽셀 걷기 스프라이트 -->
    <img
      v-else-if="useDirectionalSprite"
      :src="directionalSrc"
      :alt="isFemale ? '여학생 아바타' : '남학생 아바타'"
      class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10 drop-shadow-md"
    />

    <!-- 정면(남쪽) 4단 커스텀 레이어 (베이스 + 의상 + 헤어 + 악세사리) -->
    <template v-else>
      <img
        :src="baseSrc"
        :alt="isFemale ? '여학생 아바타' : '남학생 아바타'"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-0 drop-shadow-md"
      />
      <img
        :src="outfitSrc"
        :alt="equipped?.outfit?.item_name || '기본 의상'"
        :style="upperOffsetStyle"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10"
      />
      <img
        :src="hairSrc"
        :alt="equipped?.hair?.item_name || '기본 헤어'"
        :style="upperOffsetStyle"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-20"
      />
      <img
        v-if="accSrc"
        :src="accSrc"
        :alt="equipped?.acc?.item_name || '악세사리'"
        :style="upperOffsetStyle"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-30"
      />
    </template>
  </div>
</template>

<style scoped>
.pixel-art {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
</style>
