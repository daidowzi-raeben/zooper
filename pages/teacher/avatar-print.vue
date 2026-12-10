<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { apiPost, hostUrl } from '@/common/api'

const route = useRoute()
const idnt_code = route.query.idnt_code
const ALLOWED_EMAILS = ['admin@korea.kr', 'sunnyc11@korea.kr']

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
  if (rarity === 'legend') return 'from-amber-200 via-yellow-100 to-amber-300 border-amber-500 text-amber-950'
  if (rarity === 'epic') return 'from-purple-200 via-fuchsia-100 to-indigo-200 border-purple-500 text-purple-950'
  if (rarity === 'rare') return 'from-sky-200 via-cyan-100 to-blue-200 border-blue-500 text-blue-950'
  return 'from-slate-100 via-white to-slate-200 border-slate-400 text-slate-900'
}

onMounted(async () => {
  const tCode = idnt_code || sessionStorage.getItem('t_idnt_code')
  if (!tCode) {
    isLoading.value = false
    return
  }
  try {
    const tRes = await apiPost('teacher.php', { mode: 'teacherInfo', idnt_code: tCode })
    if (tRes.result === 'SUCCESS' && ALLOWED_EMAILS.includes((tRes.data.mb_email || '').toLowerCase())) {
      teacherInfo.value = tRes.data
      const listRes = await apiPost('avatar.php', { mode: 'listItems', t_idnt_code: tCode })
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

    <div v-else class="p-6 print:p-0">
      <!-- 상단 컨트롤 -->
      <div class="sticky top-4 z-[100000] print:hidden mb-6 mx-auto max-w-[184mm] flex items-center justify-between gap-3 bg-white/95 backdrop-blur p-4 rounded-3xl shadow-xl border">
        <div>
          <h1 class="text-sm font-black text-gray-800">{{ teacherInfo.class_name }} 아바타 QR 카드 (명함 규격 90×50mm)</h1>
          <p class="text-[11px] text-gray-500 font-bold">총 {{ items.length }}장 · A4 세로 2열×5행(페이지당 10장) · 배경 그래픽 켜고 배율 100% 인쇄</p>
        </div>
        <div class="flex items-center gap-2">
          <UButton label="닫기" color="gray" variant="ghost" @click="handleClose" />
          <UButton label="인쇄하기" color="blue" icon="i-heroicons-printer" class="rounded-2xl font-black px-5" @click="handlePrint" />
        </div>
      </div>

      <!-- 명함 규격 (90mm × 50mm) 2열 그리드 -->
      <div class="print-sheet mx-auto grid grid-cols-2 justify-center gap-[4mm]">
        <div
          v-for="item in items"
          :key="item.idx"
          :class="['biz-card rounded-[3mm] p-[2.4mm] bg-gradient-to-br border-[1.8px] flex items-center gap-[2.4mm] shadow-sm relative overflow-hidden', cardTheme(item.rarity)]"
        >
          <!-- 좌측: 아이템 이미지 -->
          <div class="w-[26mm] h-[43mm] bg-white/92 rounded-[2mm] border border-white shadow-inner flex flex-col items-center justify-between p-[1.5mm] shrink-0">
            <span class="text-[7px] font-black px-1.5 py-[1px] rounded bg-slate-900/80 text-white">
              {{ categoryLabel(item.category) }} · {{ item.gender === 'all' ? '공용' : item.gender }}
            </span>
            <img :src="resolveImg(item.image_url)" :alt="item.item_name" class="pixel-art w-[22mm] h-[27mm] object-contain" />
            <span class="text-[7px] font-black uppercase opacity-70">{{ item.rarity }}</span>
          </div>

          <!-- 중앙: 이름 · 설명 · 코드 -->
          <div class="flex-1 min-w-0 h-[43mm] flex flex-col justify-between py-[0.5mm]">
            <div>
              <span class="inline-block text-[7px] font-black px-1.5 py-[1px] rounded-full bg-white/85 border border-black/10 mb-[1mm]">
                아바타 아이템
              </span>
              <p class="text-[10px] font-black leading-tight line-clamp-2">{{ item.item_name }}</p>
              <p class="text-[7.2px] font-bold leading-snug opacity-80 line-clamp-3 mt-[1mm]">
                {{ item.description || '젤리 앱에서 QR 스캔 시 아바타에 즉시 장착!' }}
              </p>
            </div>
            <p class="text-[6.5px] font-mono opacity-65 truncate">{{ item.qr_code }}</p>
          </div>

          <!-- 우측: QR -->
          <div class="w-[23mm] h-[43mm] bg-white/92 rounded-[2mm] border border-white flex flex-col items-center justify-center p-[1.2mm] shrink-0">
            <img
              :src="`https://api.qrserver.com/v1/create-qr-code/?size=140x140&margin=1&data=${encodeURIComponent(item.qr_code)}`"
              class="w-[20mm] h-[20mm] bg-white rounded-[1mm]"
              alt="QR"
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
