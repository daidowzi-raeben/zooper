<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { apiPost, hostUrl } from '@/common/api'

const route = useRoute()
const resolveImg = (url) => {
  if (!url) return ''
  return url.startsWith('http') || url.startsWith('/') ? url : `${hostUrl}${url}`
}
const cards = ref([])
const isLoading = ref(true)
const authError = ref('')
const filterRarity = ref('all')
const filterCategory = ref('all')

const filteredCards = computed(() => {
  return cards.value.filter(c => {
    if (filterRarity.value !== 'all' && c.rarity !== filterRarity.value) return false
    if (filterCategory.value !== 'all' && c.category !== filterCategory.value) return false
    return true
  })
})

const catLabel = (cat) => ({
  road: '길·광장',
  nature: '자연·조경',
  building_part: '협동 건물',
  landmark: '랜드마크'
}[cat] || cat)

const catEmoji = (cat) => ({
  road: '🛣️',
  nature: '🌸',
  building_part: '🏗️',
  landmark: '🏆'
}[cat] || '✨')

const cardTheme = (rarity) => {
  if (rarity === 'legend') return 'from-amber-300 via-yellow-200 to-amber-400 border-amber-500 text-amber-950'
  if (rarity === 'epic') return 'from-purple-300 via-fuchsia-200 to-indigo-300 border-purple-500 text-purple-950'
  if (rarity === 'rare') return 'from-sky-300 via-cyan-200 to-blue-300 border-blue-500 text-blue-950'
  return 'from-slate-200 via-gray-100 to-slate-300 border-slate-400 text-slate-900'
}

onMounted(async () => {
  const tCode = sessionStorage.getItem('t_idnt_code') || route.query.idnt_code
  if (!tCode) {
    authError.value = '선생님 로그인 토큰이 필요합니다.'
    isLoading.value = false
    return
  }
  try {
    const res = await apiPost('city.php', { mode: 'getCards', t_idnt_code: tCode })
    if (res.result === 'SUCCESS') {
      cards.value = res.data || []
    } else {
      authError.value = res.message || '접근 권한이 없습니다.'
    }
  } finally {
    isLoading.value = false
  }
})

const handlePrint = () => window.print()
const handleClose = () => window.close()
</script>

<template>
  <div class="fixed inset-0 z-[99999] bg-gray-100 overflow-y-auto print:static print:z-auto print:bg-white print:overflow-visible">
    <div v-if="isLoading" class="flex items-center justify-center min-h-screen font-bold text-gray-500">
      150장 도시 QR 카드를 불러오는 중...
    </div>

    <div v-else-if="authError" class="flex items-center justify-center min-h-screen font-bold text-red-500 bg-white">
      {{ authError }}
    </div>

    <div v-else class="p-8 print:p-2">
      <!-- 상단 컨트롤 -->
      <div class="sticky top-4 z-[100000] print:hidden mb-6 mx-auto max-w-[210mm] flex flex-wrap items-center justify-between gap-3 bg-white/95 backdrop-blur p-4 rounded-3xl shadow-xl border">
        <div>
          <h1 class="text-sm font-black text-gray-800">젤리 학급 도시 실물 QR 카드 (총 150장)</h1>
          <p class="text-[11px] text-gray-400 font-bold">표시 중: {{ filteredCards.length }}장 / 배경 그래픽 켜고 인쇄 권장</p>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <select v-model="filterRarity" class="border rounded-xl px-2.5 py-1.5 text-xs font-bold">
            <option value="all">전체 등급</option>
            <option value="common">Common (70)</option>
            <option value="rare">Rare (45)</option>
            <option value="epic">Epic (25)</option>
            <option value="legend">Legend (10)</option>
          </select>
          <select v-model="filterCategory" class="border rounded-xl px-2.5 py-1.5 text-xs font-bold">
            <option value="all">전체 분류</option>
            <option value="road">길·광장 (30)</option>
            <option value="nature">자연·조경 (40)</option>
            <option value="building_part">협동 건물 (70)</option>
            <option value="landmark">랜드마크 (10)</option>
          </select>
          <UButton label="닫기" color="gray" variant="ghost" @click="handleClose" />
          <UButton label="인쇄하기" color="blue" icon="i-heroicons-printer" class="rounded-2xl font-black px-5" @click="handlePrint" />
        </div>
      </div>

      <!-- 포켓몬 카드 규격 (63mm x 88mm) 3열 그리드 -->
      <div class="mx-auto max-w-[210mm] grid grid-cols-3 gap-4 print:gap-[5mm]">
        <div
          v-for="card in filteredCards"
          :key="card.card_no"
          :class="['poke-card rounded-2xl p-2.5 bg-gradient-to-br border-4 flex flex-col justify-between shadow-md', cardTheme(card.rarity)]"
        >
          <!-- 헤더 -->
          <div class="flex items-center justify-between gap-1 px-0.5">
            <span class="text-[10px] font-mono font-black opacity-70">#{{ String(card.card_no).padStart(3, '0') }}/150</span>
            <span class="text-[9px] font-black uppercase px-1.5 py-0.5 rounded-full bg-white/75">
              {{ card.rarity }} · +{{ card.contrib_point }}pt
            </span>
          </div>

          <!-- 타이틀 & 블렌더 픽셀 아트워크 -->
          <div class="bg-white/90 rounded-xl border-2 border-white/80 shadow-inner h-32 flex flex-col items-center justify-between p-1.5 my-1 text-center relative">
            <img
              v-if="card.image_url"
              :src="resolveImg(card.image_url)"
              :alt="card.card_name"
              class="pixel-art w-20 h-20 object-contain"
            />
            <div v-else class="text-3xl my-auto">{{ catEmoji(card.category) }}</div>
            <p class="text-[10.5px] font-black leading-tight line-clamp-1 w-full">{{ card.card_name }}</p>
            <span class="absolute top-1 right-1 text-[8px] font-black px-1.5 py-0.5 rounded bg-black/70 text-white">
              {{ catLabel(card.category) }}
            </span>
          </div>

          <!-- 설명 & QR -->
          <div class="bg-white/85 rounded-xl p-1.5 flex items-center justify-between gap-1.5">
            <div class="flex-1 min-w-0">
              <p class="text-[8.5px] font-bold leading-snug line-clamp-2 opacity-80">{{ card.description }}</p>
              <p class="text-[7px] font-mono opacity-60 mt-1 truncate">{{ card.qr_code }}</p>
              <p v-if="card.is_used === 'Y'" class="text-[8px] font-black text-emerald-700 mt-0.5">
                ✓ 사용됨 ({{ card.used_student_name }})
              </p>
            </div>
            <img
              :src="`https://api.qrserver.com/v1/create-qr-code/?size=110x110&data=${encodeURIComponent(card.qr_code)}`"
              class="w-14 h-14 bg-white p-0.5 rounded-lg border border-gray-200 shrink-0"
              alt="City Card QR"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.poke-card {
  width: 63mm;
  height: 88mm;
  break-inside: avoid;
  page-break-inside: avoid;
  -webkit-print-color-adjust: exact !important;
  print-color-adjust: exact !important;
}
.pixel-art {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
</style>
