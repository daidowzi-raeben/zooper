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

// 변경된 컨셉 B 스마트팜 규격 Blender 5.3 건물·소품 에셋 100% 매핑
const BUILDING_ART_MAP = {
  bank: '/city_b/bank_tower.png',
  store: '/city_b/store_24h.png',
  school: '/city_b/school_campus.png',
  plaza: '/city_b/fountain_grand.png',
  hall: '/city_b/kmart_hall.png',
  luxury_mansion: '/city_b/luxury_mansion.png',
  clinic: '/city_b/clinic_modern.png',
  library: '/city_b/library_modern.png',
  bakery: '/city_b/bakery_street.png',
  cafe: '/city_b/cafe_street.png',
  stationery: '/city_b/stationery_shop.png',
  house_1: '/city_b/dorm_apt.png',
  house_2: '/city_b/office_tall.png',
  house_3: '/city_b/apt_modern.png',
  craft_shop: '/city_b/bakery_street.png',
  greenhouse: '/city_b/greenhouse_sf.png',
  police: '/city_b/police_station.png',
  fire: '/city_b/fire_station.png',
  cinema: '/city_b/cinema_hall.png',
  restaurant: '/city_b/restaurant_k.png',
  post: '/city_b/post_office.png',
  gym: '/city_b/gym_arena.png',
}

const LANDMARK_ART_MAP = {
  lm_arch: '/city_b/police_station.png',
  lm_bike: '/city_b/post_office.png',
  lm_starlamp: '/city_b/street_lamp.png',
  lm_weather: '/city_b/fire_station.png',
  lm_photozone: '/city_b/restaurant_k.png',
  lm_stage: '/city_b/cinema_hall.png',
  lm_statue: '/city_b/luxury_mansion.png',
  lm_rainbow: '/city_b/gym_arena.png',
  lm_balloon: '/city_b/fountain_grand.png',
  lm_halloffame: '/city_b/luxury_mansion.png',
}

const UPDATED_NAME_PREFIX = {
  house_1: '우리반 기숙사',
  house_2: '스카이 오피스',
  house_3: '브릭 도시 아파트',
  greenhouse: '스마트 유리 온실',
  school: '우리반 스마트 학교',
  bank: '젤리 중앙 은행 타워',
  hall: 'K-MART 학급회관',
  plaza: '중앙 대형 분수 공원',
}

const UPDATED_LANDMARK_NAME = {
  lm_arch: '우리반 경찰서 랜드마크',
  lm_bike: '우리반 우체국 랜드마크',
  lm_weather: '119 소방서 랜드마크',
  lm_photozone: '젤리 맛집 타운 랜드마크',
  lm_stage: '젤리 시네마 랜드마크',
  lm_statue: '로열 한옥 대저택 [황금 기와]',
  lm_rainbow: '스마트 실내 체육관 랜드마크',
  lm_halloffame: '로열 한옥 대저택 [대문 완공]',
}

const getCardArtwork = (card) => {
  if (card.building_code && BUILDING_ART_MAP[card.building_code]) {
    return BUILDING_ART_MAP[card.building_code]
  }
  if (card.slot_code && LANDMARK_ART_MAP[card.slot_code]) {
    return LANDMARK_ART_MAP[card.slot_code]
  }
  if (card.category === 'road') {
    if (String(card.slot_code || '').startsWith('crosswalk')) return '/city_b/road_cross_x.png'
    if (String(card.slot_code || '').startsWith('plaza')) return '/city_b/sidewalk_tile.png'
    return '/city_b/road_x.png'
  }
  if (card.category === 'nature') {
    const n = String(card.card_name || '')
    if (n.includes('벤치')) return '/city_b/park_bench.png'
    if (n.includes('벚꽃')) return '/city_b/tree_cherry.png'
    if (n.includes('가로등')) return '/city_b/street_lamp.png'
    if (n.includes('소나무')) return '/city_b/tree_pine.png'
    if (n.includes('울타리')) return '/city_b/bush_hedge.png'
    if (n.includes('가로수')) return '/city_b/tree_autumn.png'
    if (n.includes('참나무')) return '/city_b/tree_green.png'
    if (n.includes('꽃길') || n.includes('별꽃')) return '/city_b/flower_patch.png'
    return '/city_b/flower_bed.png'
  }
  return resolveImg(card.image_url) || '/city_b/bank_tower.png'
}

const getCardTitle = (card) => {
  if (card.slot_code && UPDATED_LANDMARK_NAME[card.slot_code]) {
    return UPDATED_LANDMARK_NAME[card.slot_code]
  }
  const raw = String(card.card_name || '')
  if (card.building_code && UPDATED_NAME_PREFIX[card.building_code] && raw.includes('[')) {
    const stagePart = raw.slice(raw.indexOf('['))
    return `${UPDATED_NAME_PREFIX[card.building_code]} ${stagePart}`
  }
  return raw
}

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

const cardTheme = (rarity) => {
  if (rarity === 'legend') return 'from-amber-200 via-yellow-100 to-amber-300 border-amber-500 text-amber-950'
  if (rarity === 'epic') return 'from-purple-200 via-fuchsia-100 to-indigo-200 border-purple-500 text-purple-950'
  if (rarity === 'rare') return 'from-sky-200 via-cyan-100 to-blue-200 border-blue-500 text-blue-950'
  return 'from-slate-100 via-white to-slate-200 border-slate-400 text-slate-900'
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

    <div v-else class="p-6 print:p-0">
      <!-- 상단 컨트롤 -->
      <div class="sticky top-4 z-[100000] print:hidden mb-6 mx-auto max-w-[192mm] flex flex-wrap items-center justify-between gap-3 bg-white/95 backdrop-blur p-4 rounded-3xl shadow-xl border">
        <div>
          <h1 class="text-sm font-black text-gray-800">젤리 학급 대도시 실물 QR 카드 (명함 규격 90×50mm)</h1>
          <p class="text-[11px] text-gray-500 font-bold">표시 중: {{ filteredCards.length }}장 · A4 세로 2열×5행(페이지당 10장) · 배경 그래픽 켜고 배율 100% 인쇄</p>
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

      <!-- 한국 표준 명함 규격 (90mm × 50mm) 2열 그리드 (A4 1페이지당 10장) -->
      <div class="print-sheet mx-auto grid grid-cols-2 justify-center gap-[4mm]">
        <div
          v-for="card in filteredCards"
          :key="card.card_no"
          :class="['biz-card rounded-[3mm] p-[2.4mm] bg-gradient-to-br border-[1.8px] flex items-center gap-[2.4mm] shadow-sm relative overflow-hidden', cardTheme(card.rarity)]"
        >
          <!-- 좌측: 신규 3D 블렌더 건물·소품 픽셀 아트워크 -->
          <div class="w-[26mm] h-[43mm] bg-white/92 rounded-[2mm] border border-white shadow-inner flex flex-col items-center justify-between p-[1.5mm] shrink-0">
            <span class="text-[7px] font-black px-1.5 py-[1px] rounded bg-slate-900/80 text-white leading-tight">
              {{ catLabel(card.category) }}
            </span>
            <img
              :src="getCardArtwork(card)"
              :alt="getCardTitle(card)"
              class="pixel-art w-[22mm] h-[27mm] object-contain"
            />
            <span class="text-[7px] font-mono font-black opacity-70">#{{ String(card.card_no).padStart(3, '0') }}/150</span>
          </div>

          <!-- 중앙: 건물명 · 등급 · 설명 · 코드 -->
          <div class="flex-1 min-w-0 h-[43mm] flex flex-col justify-between py-[0.5mm]">
            <div>
              <div class="flex items-center gap-1 mb-[1mm]">
                <span class="text-[7.5px] font-black uppercase px-1.5 py-[1px] rounded-full bg-white/85 border border-black/10">
                  {{ card.rarity }} · +{{ card.contrib_point }}pt
                </span>
              </div>
              <p class="text-[9.5px] font-black leading-tight line-clamp-2 tracking-tight">
                {{ getCardTitle(card) }}
              </p>
              <p class="text-[7.2px] font-bold leading-snug opacity-80 line-clamp-2 mt-[1mm]">
                {{ card.description }}
              </p>
            </div>
            <div class="space-y-[0.5mm]">
              <p class="text-[6.5px] font-mono opacity-65 truncate">{{ card.qr_code }}</p>
              <p v-if="card.is_used === 'Y'" class="text-[7px] font-black text-emerald-700 truncate">
                ✓ 사용됨 ({{ card.used_student_name }})
              </p>
            </div>
          </div>

          <!-- 우측: 고대비 스캔용 QR 코드 -->
          <div class="w-[23mm] h-[43mm] bg-white/92 rounded-[2mm] border border-white flex flex-col items-center justify-center p-[1.2mm] shrink-0">
            <img
              :src="`https://api.qrserver.com/v1/create-qr-code/?size=140x140&margin=1&data=${encodeURIComponent(card.qr_code)}`"
              class="w-[20mm] h-[20mm] bg-white rounded-[1mm]"
              alt="City Card QR"
            />
            <span class="text-[6.5px] font-black text-slate-600 mt-[1.5mm] text-center leading-tight">젤리 앱<br />QR 스캔</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
@page {
  size: A4 portrait;
  margin: 10mm;
}
.print-sheet {
  width: 184mm;
}
.biz-card {
  width: 90mm;
  height: 50mm;
  box-sizing: border-box;
  break-inside: avoid;
  page-break-inside: avoid;
  -webkit-print-color-adjust: exact !important;
  print-color-adjust: exact !important;
}
.pixel-art {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
@media print {
  .biz-card {
    box-shadow: none !important;
    outline: 0.25mm dashed rgba(100, 116, 139, 0.45);
    outline-offset: 0.5mm;
  }
}
</style>
