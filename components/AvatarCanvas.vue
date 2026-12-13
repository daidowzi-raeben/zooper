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
  },
  mirrorX: {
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

// 30종 전체 JE_AVATAR_ITEM 3D 스마트팜 모듈러 키 매핑
const OUTFIT_KEYS = [
  'hoodie_mint', 'wizard_robe', 'overall_denim',
  'soccer_kit', 'police_m', 'astronaut_m', 'varsity_m',
  'hanbok_f', 'sailor_f', 'strawberry_f', 'idol_f',
]
const HAIR_KEYS = [
  'spiky_gold', 'twintail_pink', 'bob_navy',
  'blue_sport', 'silver_wave', 'flame_spiky',
  'mint_long', 'lavender_bun', 'gold_princess',
]
const ACC_KEYS = [
  'crown_gold', 'glasses_round', 'cap_red', 'ribbon_pink',
  'headphones_m', 'sunglasses_m', 'explorer_hat',
  'tiara_f', 'beret_f', 'flower_crown',
]

const resolveOutfitKey = (url) => {
  const u = String(url || '')
  const matched = OUTFIT_KEYS.find(k => u.includes(k))
  return matched || (isFemale.value ? 'default_female' : 'default_male')
}

const resolveHairKey = (url) => {
  const u = String(url || '')
  const matched = HAIR_KEYS.find(k => u.includes(k))
  return matched || (isFemale.value ? 'default_female' : 'default_male')
}

const resolveAccKey = (url) => {
  const u = String(url || '')
  return ACC_KEYS.find(k => u.includes(k)) || ''
}

// 신규 사용자가 직접 업로드한 미등록 커스텀 PNG가 있는지 확인
const hasUnknownCustomUrl = computed(() => {
  const h = props.equipped?.hair?.image_url
  const o = props.equipped?.outfit?.image_url
  const a = props.equipped?.acc?.image_url
  if (h && !HAIR_KEYS.some(k => h.includes(k))) return true
  if (o && !OUTFIT_KEYS.some(k => o.includes(k))) return true
  if (a && !ACC_KEYS.some(k => a.includes(k))) return true
  return false
})

const angleTag = computed(() => {
  if (props.sitting) return 'sit'
  return (props.direction === 'NE' || props.direction === 'NW') ? 'ne' : 'se'
})

const modBodySrc = computed(() => {
  const bKey = resolveOutfitKey(props.equipped?.outfit?.image_url)
  if (props.sitting) {
    const f = ((Math.floor(props.sitFrame) % 2) + 2) % 2
    return `/avatar/mod/body_${bKey}_sit_${f}.png`
  }
  if (props.walking) {
    const f = ((Math.floor(props.walkFrame) % 8) + 8) % 8
    return `/avatar/mod/body_${bKey}_walk_${angleTag.value}_${f}.png`
  }
  if (angleTag.value === 'ne') {
    return `/avatar/mod/body_${bKey}_walk_ne_0.png`
  }
  return `/avatar/mod/body_${bKey}_idle.png`
})

const modHairSrc = computed(() => {
  const hKey = resolveHairKey(props.equipped?.hair?.image_url)
  return `/avatar/mod/hair_${hKey}_${angleTag.value}.png`
})

const modAccSrc = computed(() => {
  const aKey = resolveAccKey(props.equipped?.acc?.image_url)
  return aKey ? `/avatar/mod/acc_${aKey}_${angleTag.value}.png` : ''
})

// 3D 걷기/앉기 바운스에 맞춘 헤어·악세사리 레이어 정밀 수직 동기화
const headBobStyle = computed(() => {
  if (props.walking) {
    const f = ((Math.floor(props.walkFrame) % 8) + 8) % 8
    const bobMap = [0, -1, -2, -1, 0, -1, -2, -1]
    return { transform: `translateY(${bobMap[f]}%)` }
  }
  if (props.sitting) {
    const f = ((Math.floor(props.sitFrame) % 2) + 2) % 2
    return { transform: f === 1 ? 'translateY(-1%)' : 'translateY(0%)' }
  }
  return {}
})

// 미등록 커스텀 PNG 폴백용 2D 4단 레이어
const base2DSrc = computed(() => (isFemale.value ? '/avatar/base_female.png' : '/avatar/base_male.png'))
const outfit2DSrc = computed(() =>
  props.equipped?.outfit?.image_url
    ? resolveImg(props.equipped.outfit.image_url)
    : isFemale.value ? '/avatar/outfit_female_default.png' : '/avatar/outfit_male_default.png'
)
const hair2DSrc = computed(() =>
  props.equipped?.hair?.image_url
    ? resolveImg(props.equipped.hair.image_url)
    : isFemale.value ? '/avatar/hair_female_default.png' : '/avatar/hair_male_default.png'
)
const acc2DSrc = computed(() =>
  props.equipped?.acc?.image_url ? resolveImg(props.equipped.acc.image_url) : ''
)
</script>

<template>
  <div
    :class="['relative select-none flex items-center justify-center', sizeClass]"
    :style="mirrorX ? { transform: 'scaleX(-1)' } : undefined"
  >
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

    <!-- 2. 미등록 신규 업로드 PNG 폴백 (2D 4단 레이어) -->
    <template v-else-if="hasUnknownCustomUrl">
      <img :src="base2DSrc" alt="아바타 베이스" class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-0 drop-shadow-md" />
      <img :src="outfit2DSrc" alt="의상" class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10" />
      <img :src="hair2DSrc" alt="헤어" class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-20" />
      <img v-if="acc2DSrc" :src="acc2DSrc" alt="악세사리" class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-30" />
    </template>

    <!-- 3. 스마트팜 3D 모듈러 풀모션 (10종 전체 아이템 × SE/SW/NE/NW 8프레임 걷기 + 벤치 앉기 + 정지) -->
    <template v-else>
      <img
        :src="modBodySrc"
        :alt="isFemale ? '여학생 아바타' : '남학생 아바타'"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-0 drop-shadow-md"
      />
      <img
        :src="modHairSrc"
        :alt="equipped?.hair?.item_name || '헤어'"
        :style="headBobStyle"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-10"
      />
      <img
        v-if="modAccSrc"
        :src="modAccSrc"
        :alt="equipped?.acc?.item_name || '악세사리'"
        :style="headBobStyle"
        class="pixel-art absolute inset-0 w-full h-full object-contain pointer-events-none z-20"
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
