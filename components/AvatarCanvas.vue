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
  if (props.size === 'sm') return 'w-20 h-24'
  if (props.size === 'lg') return 'w-44 h-52'
  return 'w-32 h-40'
})

const resolveImg = (url) => {
  if (!url) return ''
  return url.startsWith('http') || url.startsWith('data:') || url.startsWith('/')
    ? url
    : `${hostUrl}${url}`
}
</script>

<template>
  <div :class="['relative select-none flex items-center justify-center', sizeClass]">
    <!-- 베이스 남/여 아바타 SVG -->
    <svg viewBox="0 0 160 200" class="w-full h-full drop-shadow-md">
      <!-- 바닥 그림자 -->
      <ellipse cx="80" cy="188" rx="38" ry="8" fill="rgba(15, 23, 42, 0.16)" />

      <!-- 여학생 뒷머리 -->
      <g v-if="isFemale && !equipped?.hair">
        <path d="M40 70 C34 108, 42 132, 54 136 L106 136 C118 132, 126 108, 120 70 Z" fill="#4A2E2B" />
      </g>

      <!-- 다리 & 신발 -->
      <rect x="61" y="144" width="14" height="34" rx="7" fill="#FCD5B5" />
      <rect x="85" y="144" width="14" height="34" rx="7" fill="#FCD5B5" />
      <ellipse cx="68" cy="180" rx="11" ry="6" :fill="isFemale ? '#EC4899' : '#1E293B'" />
      <ellipse cx="92" cy="180" rx="11" ry="6" :fill="isFemale ? '#EC4899' : '#1E293B'" />

      <!-- 팔 -->
      <rect x="38" y="102" width="14" height="38" rx="7" fill="#FCD5B5" />
      <rect x="108" y="102" width="14" height="38" rx="7" fill="#FCD5B5" />

      <!-- 기본 의상 (의상 아이템 미장착 시) -->
      <g v-if="!equipped?.outfit">
        <template v-if="isFemale">
          <!-- 여학생 블라우스 & 스커트 -->
          <path d="M50 100 Q80 94 110 100 L112 130 L48 130 Z" fill="#FB7185" />
          <path d="M48 128 L112 128 L120 156 L40 156 Z" fill="#F43F5E" />
          <path d="M72 99 L80 110 L88 99 Z" fill="#FFF1F2" />
        </template>
        <template v-else>
          <!-- 남학생 티셔츠 & 반바지 -->
          <path d="M50 100 Q80 94 110 100 L112 136 L48 136 Z" fill="#3B82F6" />
          <path d="M50 134 L110 134 L112 158 L84 158 L80 144 L76 158 L48 158 Z" fill="#1E3A8A" />
          <circle cx="80" cy="116" r="6" fill="#93C5FD" opacity="0.7" />
        </template>
      </g>

      <!-- 목 & 머리 -->
      <rect x="72" y="86" width="16" height="16" rx="6" fill="#FCD5B5" />
      <circle cx="80" cy="64" r="32" fill="#FCD5B5" />

      <!-- 귀 -->
      <circle cx="48" cy="66" r="6" fill="#F6C39E" />
      <circle cx="112" cy="66" r="6" fill="#F6C39E" />

      <!-- 눈, 볼터치, 입 -->
      <g>
        <circle cx="68" cy="64" r="4.2" fill="#1E293B" />
        <circle cx="92" cy="64" r="4.2" fill="#1E293B" />
        <circle cx="69.5" cy="62.5" r="1.4" fill="#FFFFFF" />
        <circle cx="93.5" cy="62.5" r="1.4" fill="#FFFFFF" />
        <template v-if="isFemale">
          <path d="M62 60 L66 62" stroke="#1E293B" stroke-width="1.6" stroke-linecap="round" />
          <path d="M98 60 L94 62" stroke="#1E293B" stroke-width="1.6" stroke-linecap="round" />
        </template>
        <ellipse cx="60" cy="72" rx="5.5" ry="3" fill="#FDA4AF" opacity="0.6" />
        <ellipse cx="100" cy="72" rx="5.5" ry="3" fill="#FDA4AF" opacity="0.6" />
        <path d="M73 76 Q80 82 87 76" fill="none" stroke="#9F1239" stroke-width="2.4" stroke-linecap="round" />
      </g>

      <!-- 기본 앞머리 (헤어 아이템 미장착 시) -->
      <g v-if="!equipped?.hair">
        <template v-if="isFemale">
          <path d="M46 60 C46 32, 114 32, 114 60 C104 46, 90 48, 80 54 C70 48, 56 46, 46 60 Z" fill="#4A2E2B" />
          <circle cx="46" cy="54" r="5" fill="#F43F5E" />
          <circle cx="114" cy="54" r="5" fill="#F43F5E" />
        </template>
        <template v-else>
          <path d="M46 58 C46 28, 114 28, 114 58 C104 42, 92 40, 80 46 C68 40, 56 42, 46 58 Z" fill="#1E293B" />
          <path d="M68 34 L76 44 L84 32 L92 44" fill="none" stroke="#1E293B" stroke-width="4" stroke-linecap="round" stroke-linejoin="round" />
        </template>
      </g>
    </svg>

    <!-- 장착 레이어 1: 의상 -->
    <img
      v-if="equipped?.outfit?.image_url"
      :src="resolveImg(equipped.outfit.image_url)"
      :alt="equipped.outfit.item_name"
      class="absolute left-1/2 -translate-x-1/2 top-[46%] w-[56%] h-[38%] object-contain pointer-events-none z-10 drop-shadow"
    />

    <!-- 장착 레이어 2: 헤어 -->
    <img
      v-if="equipped?.hair?.image_url"
      :src="resolveImg(equipped.hair.image_url)"
      :alt="equipped.hair.item_name"
      class="absolute left-1/2 -translate-x-1/2 top-[4%] w-[62%] h-[42%] object-contain pointer-events-none z-20 drop-shadow"
    />

    <!-- 장착 레이어 3: 악세사리 -->
    <img
      v-if="equipped?.acc?.image_url"
      :src="resolveImg(equipped.acc.image_url)"
      :alt="equipped.acc.item_name"
      class="absolute left-1/2 -translate-x-1/2 top-[-2%] w-[46%] h-[32%] object-contain pointer-events-none z-30 drop-shadow"
    />
  </div>
</template>
