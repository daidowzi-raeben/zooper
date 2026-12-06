<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { apiPost, hostUrl } from '@/common/api'

const route = useRoute()
const idnt_code = route.query.idnt_code

const teacherInfo = ref(null)
const items = ref([])
const isLoading = ref(true)

const resolveImg = (url) => {
  if (!url) return ''
  return url.startsWith('http') || url.startsWith('data:') || url.startsWith('/')
    ? url
    : `${hostUrl}${url}`
}

const categoryLabel = (cat) => ({ hair: '헤어', outfit: '의상', acc: '악세사리' }[cat] || cat)

const cardTheme = (rarity) => {
  if (rarity === 'legend') return 'from-amber-300 via-yellow-200 to-amber-400 border-amber-500 text-amber-950'
  if (rarity === 'epic') return 'from-purple-300 via-fuchsia-200 to-indigo-300 border-purple-500 text-purple-950'
  if (rarity === 'rare') return 'from-sky-300 via-cyan-200 to-blue-300 border-blue-500 text-blue-950'
  return 'from-slate-200 via-gray-100 to-slate-300 border-slate-400 text-slate-900'
}

onMounted(async () => {
  if (!idnt_code) {
    isLoading.value = false
    return
  }
  try {
    const tRes = await apiPost('teacher.php', { mode: 'teacherInfo', idnt_code })
    if (tRes.result === 'SUCCESS' && tRes.data.mb_email === 'admin@korea.kr') {
      teacherInfo.value = tRes.data
      const listRes = await apiPost('avatar.php', { mode: 'listItems', t_idnt_code: idnt_code })
      if (listRes.result === 'SUCCESS') {
        items.value = listRes.data || []
      }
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
      카드 인쇄 데이터를 불러오는 중...
    </div>

    <div v-else-if="!teacherInfo" class="flex items-center justify-center min-h-screen font-bold text-red-500 bg-white">
      허용되지 않은 접근입니다.
    </div>

    <div v-else class="p-8 print:p-2">
      <!-- 상단 컨트롤 -->
      <div class="fixed top-6 right-6 z-[100000] print:hidden flex items-center gap-3 bg-white/95 backdrop-blur p-4 rounded-3xl shadow-2xl border">
        <div class="mr-2">
          <h1 class="text-sm font-black text-gray-800">{{ teacherInfo.class_name }} 아바타 QR 카드</h1>
          <p class="text-[11px] text-gray-400 font-bold">총 {{ items.length }}장 / 배경 그래픽 켜고 인쇄 권장</p>
        </div>
        <UButton label="닫기" color="gray" variant="ghost" @click="handleClose" />
        <UButton label="인쇄하기" color="blue" icon="i-heroicons-printer" class="rounded-2xl font-black px-5" @click="handlePrint" />
      </div>

      <!-- 포켓몬 카드 스타일 그리드 -->
      <div class="mx-auto max-w-[210mm] grid grid-cols-3 gap-4 print:gap-[5mm]">
        <div
          v-for="item in items"
          :key="item.idx"
          :class="['poke-card rounded-2xl p-2.5 bg-gradient-to-br border-4 flex flex-col justify-between shadow-md', cardTheme(item.rarity)]"
        >
          <!-- 카드 헤더 -->
          <div class="flex items-center justify-between gap-1 px-1">
            <span class="text-xs font-black truncate">{{ item.item_name }}</span>
            <span class="text-[9px] font-black uppercase px-1.5 py-0.5 rounded-full bg-white/70 shrink-0">
              {{ item.rarity }}
            </span>
          </div>

          <!-- 아트워크 프레임 -->
          <div class="bg-white/90 rounded-xl border-2 border-white/80 shadow-inner h-28 flex items-center justify-center p-2 my-1.5 relative">
            <img :src="resolveImg(item.image_url)" :alt="item.item_name" class="max-h-full max-w-full object-contain" />
            <span class="absolute bottom-1 right-1.5 text-[9px] font-black px-1.5 py-0.5 rounded bg-black/70 text-white">
              {{ categoryLabel(item.category) }} · {{ item.gender === 'all' ? '공용' : item.gender }}
            </span>
          </div>

          <!-- 카드 하단 + QR -->
          <div class="bg-white/80 rounded-xl p-2 flex items-center justify-between gap-2">
            <div class="flex-1 min-w-0">
              <p class="text-[9px] font-bold leading-snug line-clamp-2 opacity-80">
                {{ item.description || '젤리 앱에서 QR 스캔 시 아바타에 즉시 장착!' }}
              </p>
              <p class="text-[7px] font-mono opacity-60 mt-1 truncate">{{ item.qr_code }}</p>
            </div>
            <img
              :src="`https://api.qrserver.com/v1/create-qr-code/?size=120x120&data=${encodeURIComponent(item.qr_code)}`"
              class="w-14 h-14 bg-white p-0.5 rounded-lg border border-gray-200 shrink-0"
              alt="QR"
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
</style>
