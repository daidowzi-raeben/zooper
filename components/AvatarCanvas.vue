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
  walking: {
    type: Boolean,
    default: false
  },
  walkFrame: {
    type: Number,
    default: 0 // 0..7 SmartFarm 8-frame cycle
  },
  direction: {
    type: String,
    default: 'SE' // 'SE' | 'SW' | 'NE' | 'NW'
  },
  sleeping: {
    type: Boolean,
    default: false
  },
  sitting: {
    type: Boolean,
    default: false
  },
  sitFrame: {
    type: Number,
    default: 0 // 0..1 gentle seated foot swing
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

const hasCustomEquipped = computed(() =>
  Boolean(
    props.equipped?.hair?.image_url ||
    props.equipped?.outfit?.image_url ||
    props.equipped?.acc?.image_url
  )
)

const isWizard3D = computed(() =>
  props.size === 'sm' &&
  Boolean(
    props.equipped?.outfit?.image_url?.includes('wizard') ||
    props.equipped?.hair?.image_url?.includes('twintail')
  )
)

const walk8Src = computed(() => {
  const g = isWizard3D.value ? 'wizard' : (isFemale.value ? 'female' : 'male')
  const d = (props.direction === 'NE' || props.direction === 'NW') ? 'ne' : 'se'
  const f = ((Math.floor(props.walkFrame) % 8) + 8) % 8
  return `/avatar/walk8/${g}_${d}_${f}.png`
})

const sitSrc = computed(() => {
  const g = isWizard3D.value ? 'wizard' : (isFemale.value ? 'female' : 'male')
  const f = ((Math.floor(props.sitFrame) % 2) + 2) % 2
  return `/avatar/sit/${g}_${f}.png`
})

const baseSrc = computed(() => {
  const g = isFemale.value ? 'female' : 'male'
  if (props.walking) {
    const step = ((Math.floor(props.walkFrame) % 4) + 4) % 4
    if (step === 0) return `/avatar/base_${g}_walk1.png`
    if (step === 2) return `/avatar/base_${g}_walk2.png`
  }
  return `/avatar/base_${g}.png`
})

const customMotionClass = computed(() => {
  if (props.walking) {
    const step = ((Math.floor(props.walkFrame) % 4) + 4) % 4
    return (step === 0 || step === 2) ? '-translate-y-[2px]' : 'translate-y-0'
  }
  if (props.sitting) {
    const f = ((Math.floor(props.sitFrame) % 2) + 2) % 2
    return f === 0 ? 'translate-y-[2px] scale-y-[0.94]' : 'translate-y-[3px] scale-y-[0.94]'
  }
  return ''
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
    <!-- 1. 침낭 취침 모션 (기숙사 미건설 야간) -->
    <div v-if="sleeping" class="relative w-full h-full flex items-end justify-center">
      <svg viewBox="0 0 64 40" class="pixel-art w-full h-11 drop-shadow-md">
        <rect x="6" y="14" width="44" height="20" rx="8" :fill="isFemale ? '#F472B6' : '#38BDF8'" stroke="#1E1B2E" stroke-width="3" />
        <rect x="12" y="18" width="32" height="6" rx="3" :fill="isFemale ? '#FBCFE8' : '#BAE6FD'" />
        <rect x="44" y="12" width="14" height="20" rx="5" fill="#FFFBEB" stroke="#1E1B2E" stroke-width="3" />
        <circle cx="50" cy="22" r="7" fill="#FCD5B5" stroke="#1E1B2E" stroke-width="2.5" />
        <path d="M47 22 Q49 24 51 22" fill="none" stroke="#1E1B2E" stroke-width="1.8" stroke-linecap="round" />
        <path d="M44 18 Q50 13 56 18 L56 16 Q50 11 44 16 Z" :fill="isFemale ? '#6B4226' : '#1E293B'" />
      </svg>
      <span class="absolute -top-2 right-1 text-[11px] font-black text-sky-200 animate-pulse drop-shadow">Zzz</span>
    </div>

    <!-- 2. 벤치 앉기 2프레임 모션 (스마트팜 3D 기본 + 라봉이 마법사 3D 세트) -->
    <template v-else-if="sitting && (!hasCustomEquipped || isWizard3D)">
      <img
        :src="sitSrc"
        :alt="isFemale ? '여학생 벤치 앉기' : '남학생 벤치 앉기'"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10 drop-shadow-md"
      />
    </template>

    <!-- 3. 스마트팜 표준 8프레임 아이소메트릭 걷기 스프라이트 (기본 + 라봉이 마법사 3D 세트) -->
    <img
      v-else-if="walking && (!hasCustomEquipped || isWizard3D)"
      :src="walk8Src"
      :alt="isFemale ? '여학생 걷기' : '남학생 걷기'"
      class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10 drop-shadow-md"
    />

    <!-- 4. 라봉이 마법사 3D 정지 포즈 (도시 내 걷기·앉기와 100% 동일 3D 화풍 유지) -->
    <img
      v-else-if="isWizard3D"
      src="/avatar/sit/wizard_idle.png"
      alt="마법사 로브 아바타"
      class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10 drop-shadow-md"
    />

    <!-- 5. 기타 커스텀 아이템 착용 및 드레스룸 4단 레이어 -->
    <div v-else :class="['relative w-full h-full transition-transform duration-75', customMotionClass]">
      <img
        :src="baseSrc"
        :alt="isFemale ? '여학생 아바타' : '남학생 아바타'"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-0 drop-shadow-md"
      />
      <img
        :src="outfitSrc"
        :alt="equipped?.outfit?.item_name || '기본 의상'"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10"
      />
      <img
        :src="hairSrc"
        :alt="equipped?.hair?.item_name || '기본 헤어'"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-20"
      />
      <img
        v-if="accSrc"
        :src="accSrc"
        :alt="equipped?.acc?.item_name || '악세사리'"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-30"
      />
    </div>
  </div>
</template>

<style scoped>
.pixel-art {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
</style>
