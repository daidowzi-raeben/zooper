<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { apiPost, hostUrl } from '@/common/api'
import axios from 'axios'

const router = useRouter()
const toast = useToast()

const ALLOWED_EMAILS = ['admin@korea.kr', 'sunnyc11@korea.kr']

const teacherInfo = ref(null)
const isLoading = ref(true)
const items = ref([])
const classStudents = ref([])
const selectedStudentIdx = ref(0)

// 실시간 착용 & 모션 미리보기 스튜디오 상태
const previewGender = ref('여')
const tryOn = ref({
  hair: null,
  outfit: null,
  acc: null
})
const motionMode = ref('walk_se') // idle | walk_se | walk_sw | walk_ne | walk_nw | sit | sleep
const animFrame = ref(0)
const isApplyingStudent = ref(false)

const motionOptions = [
  { id: 'idle',    label: '정지 (SE)' },
  { id: 'walk_se', label: '걷기 우하 (SE)' },
  { id: 'walk_sw', label: '걷기 좌하 (SW)' },
  { id: 'walk_ne', label: '걷기 우상 (NE)' },
  { id: 'walk_nw', label: '걷기 좌상 (NW)' },
  { id: 'sit',     label: '벤치 앉기' },
  { id: 'sleep',   label: '침낭 취침' },
]

const isSaving = ref(false)
const isUploading = ref(false)

const form = ref({
  idx: 0,
  category: 'hair',
  gender: 'all',
  item_name: '',
  image_url: '',
  rarity: 'common',
  description: ''
})

const categoryOptions = [
  { label: '헤어', value: 'hair' },
  { label: '의상', value: 'outfit' },
  { label: '악세사리', value: 'acc' }
]

const genderOptions = [
  { label: '남/여 공용', value: 'all' },
  { label: '남학생 전용', value: '남' },
  { label: '여학생 전용', value: '여' }
]

const rarityOptions = [
  { label: '일반 (Common)', value: 'common' },
  { label: '레어 (Rare)', value: 'rare' },
  { label: '에픽 (Epic)', value: 'epic' },
  { label: '전설 (Legend)', value: 'legend' }
]

const isAllowed = computed(() =>
  ALLOWED_EMAILS.includes((teacherInfo.value?.mb_email || '').toLowerCase())
)

const hairItems = computed(() => items.value.filter(i => i.category === 'hair'))
const outfitItems = computed(() => items.value.filter(i => i.category === 'outfit'))
const accItems = computed(() => items.value.filter(i => i.category === 'acc'))

// 미리보기 최종 장착 객체 (등록/수정 폼에 입력 중인 이미지가 있으면 즉시 반영)
const previewEquipped = computed(() => {
  const res = {
    hair: tryOn.value.hair,
    outfit: tryOn.value.outfit,
    acc: tryOn.value.acc
  }
  if (form.value.image_url && form.value.category) {
    res[form.value.category] = {
      item_name: form.value.item_name || '미리보기',
      image_url: form.value.image_url
    }
  }
  return res
})

const previewWalking = computed(() => motionMode.value.startsWith('walk_'))
const previewSitting = computed(() => motionMode.value === 'sit')
const previewSleeping = computed(() => motionMode.value === 'sleep')
const previewDirection = computed(() => {
  if (motionMode.value === 'walk_ne') return 'NE'
  if (motionMode.value === 'walk_nw') return 'NW'
  if (motionMode.value === 'walk_sw') return 'SW'
  return 'SE'
})
const previewMirrorX = computed(() => motionMode.value === 'walk_sw' || motionMode.value === 'walk_nw')

const resolveImg = (url) => {
  if (!url) return ''
  return url.startsWith('http') || url.startsWith('data:') || url.startsWith('/')
    ? url
    : `${hostUrl}${url}`
}

const categoryLabel = (cat) => ({ hair: '헤어', outfit: '의상', acc: '악세사리' }[cat] || cat)
const rarityBadgeColor = (r) => ({
  common: 'gray',
  rare: 'blue',
  epic: 'purple',
  legend: 'amber'
}[r] || 'gray')

const selectTryOnItem = (cat, item) => {
  if (tryOn.value[cat]?.idx === item?.idx) {
    tryOn.value[cat] = null
  } else {
    tryOn.value[cat] = item
  }
}

const clearTryOn = () => {
  tryOn.value = { hair: null, outfit: null, acc: null }
}

const loadStudentIntoPreview = (studentIdx) => {
  selectedStudentIdx.value = Number(studentIdx)
  const st = classStudents.value.find(s => Number(s.idx) === Number(studentIdx))
  if (!st) return
  previewGender.value = st.gender === '여' ? '여' : '남'
  tryOn.value = {
    hair: st.equipped?.hair?.image_url ? (items.value.find(i => i.image_url === st.equipped.hair.image_url) || st.equipped.hair) : null,
    outfit: st.equipped?.outfit?.image_url ? (items.value.find(i => i.image_url === st.equipped.outfit.image_url) || st.equipped.outfit) : null,
    acc: st.equipped?.acc?.image_url ? (items.value.find(i => i.image_url === st.equipped.acc.image_url) || st.equipped.acc) : null,
  }
}

const applyTryOnToStudent = async () => {
  if (!selectedStudentIdx.value) {
    toast.add({ title: '먼저 적용할 학생을 선택해 주세요.', color: 'amber' })
    return
  }
  isApplyingStudent.value = true
  try {
    const res = await apiPost('avatar.php', {
      mode: 'teacherEquipStudent',
      t_idnt_code: sessionStorage.getItem('t_idnt_code'),
      student_idx: selectedStudentIdx.value,
      gender: previewGender.value,
      hair_item_idx: tryOn.value.hair?.idx || 0,
      outfit_item_idx: tryOn.value.outfit?.idx || 0,
      acc_item_idx: tryOn.value.acc?.idx || 0,
    })
    if (res.result === 'SUCCESS') {
      toast.add({ title: res.message || '학생에게 아이템이 반영되었습니다!', color: 'green' })
      await fetchStudents()
    } else {
      toast.add({ title: res.message || '반영 실패', color: 'red' })
    }
  } finally {
    isApplyingStudent.value = false
  }
}

const fetchStudents = async () => {
  const tCode = sessionStorage.getItem('t_idnt_code')
  if (!tCode) return
  const cRes = await apiPost('city.php', { mode: 'getCityState', t_idnt_code: tCode })
  if (cRes.result === 'SUCCESS') {
    classStudents.value = cRes.data?.students || []
  }
}

const fetchAll = async () => {
  const tCode = sessionStorage.getItem('t_idnt_code')
  if (!tCode) {
    router.push('/teacher/login')
    return
  }
  try {
    const tRes = await apiPost('teacher.php', { mode: 'teacherInfo', idnt_code: tCode })
    if (tRes.result === 'SUCCESS') {
      teacherInfo.value = tRes.data
      if (ALLOWED_EMAILS.includes((tRes.data.mb_email || '').toLowerCase())) {
        const listRes = await apiPost('avatar.php', { mode: 'listItems', t_idnt_code: tCode })
        if (listRes.result === 'SUCCESS') {
          items.value = listRes.data || []
        }
        await fetchStudents()
        // 착용 중인 학생(예: 라봉이)이 있으면 자동으로 초기 미리보기에 불러오기
        const dressed = classStudents.value.find(s => s.equipped?.hair || s.equipped?.outfit || s.equipped?.acc)
        if (dressed) {
          loadStudentIntoPreview(dressed.idx)
        }
      }
    }
  } finally {
    isLoading.value = false
  }
}

const handleImageUpload = async (e) => {
  const file = e.target.files?.[0]
  if (!file) return
  isUploading.value = true
  try {
    const fd = new FormData()
    fd.append('mode', 'uploadAvatarImage')
    fd.append('t_idnt_code', sessionStorage.getItem('t_idnt_code'))
    fd.append('file', file)
    const res = await axios.post(`${hostUrl}avatar.php`, fd)
    if (res.data?.result === 'SUCCESS') {
      form.value.image_url = res.data.url
      toast.add({ title: '이미지 업로드 완료', color: 'green' })
    } else {
      toast.add({ title: res.data?.message || '업로드 실패', color: 'red' })
    }
  } catch (err) {
    toast.add({ title: '업로드 중 오류가 발생했습니다.', color: 'red' })
  } finally {
    isUploading.value = false
  }
}

const resetForm = () => {
  form.value = {
    idx: 0,
    category: 'hair',
    gender: 'all',
    item_name: '',
    image_url: '',
    rarity: 'common',
    description: ''
  }
}

const saveItem = async () => {
  if (!form.value.item_name.trim() || !form.value.image_url.trim()) {
    toast.add({ title: '아이템명과 이미지를 입력해 주세요.', color: 'amber' })
    return
  }
  isSaving.value = true
  try {
    const res = await apiPost('avatar.php', {
      mode: 'saveItem',
      t_idnt_code: sessionStorage.getItem('t_idnt_code'),
      ...form.value
    })
    if (res.result === 'SUCCESS') {
      toast.add({ title: form.value.idx ? '아이템이 수정되었습니다.' : '새 아바타 아이템과 QR이 등록되었습니다.', color: 'green' })
      resetForm()
      await fetchAll()
    } else {
      toast.add({ title: res.message || '저장 실패', color: 'red' })
    }
  } finally {
    isSaving.value = false
  }
}

const editItem = (item) => {
  form.value = {
    idx: Number(item.idx),
    category: item.category,
    gender: item.gender,
    item_name: item.item_name,
    image_url: item.image_url,
    rarity: item.rarity,
    description: item.description || ''
  }
  if (item.gender === '남' || item.gender === '여') {
    previewGender.value = item.gender
  }
}

const deleteItem = async (item) => {
  if (!confirm(`'${item.item_name}' 아이템을 삭제하시겠습니까?`)) return
  const res = await apiPost('avatar.php', {
    mode: 'deleteItem',
    t_idnt_code: sessionStorage.getItem('t_idnt_code'),
    idx: item.idx
  })
  if (res.result === 'SUCCESS') {
    toast.add({ title: '삭제되었습니다.', color: 'gray' })
    await fetchAll()
  }
}

const openPrintCards = () => {
  window.open('/teacher/avatar-print?idnt_code=' + sessionStorage.getItem('t_idnt_code'), '_blank')
}

let animTimer = null
onMounted(() => {
  fetchAll()
  animTimer = setInterval(() => {
    animFrame.value = (animFrame.value + 1) % 8
  }, 125)
})
onUnmounted(() => {
  if (animTimer) clearInterval(animTimer)
})
</script>

<template>
  <div class="max-w-6xl mx-auto py-8 px-4 space-y-8">
    <div v-if="isLoading" class="py-24 text-center text-gray-500 font-bold">
      불러오는 중...
    </div>

    <div v-else-if="!isAllowed" class="bg-white rounded-3xl p-10 text-center border border-gray-100 shadow-sm space-y-4">
      <p class="text-xl font-black text-gray-800">접근 권한이 없습니다</p>
      <p class="text-sm text-gray-500">아바타 관리 기능은 허용된 교사 계정에서만 사용할 수 있습니다.</p>
      <UButton label="교사 대시보드로 돌아가기" to="/teacher" color="blue" />
    </div>

    <template v-else>
      <!-- 헤더 -->
      <div class="flex flex-wrap items-center justify-between gap-4 bg-white p-6 rounded-3xl border border-gray-100 shadow-sm">
        <div>
          <div class="flex items-center gap-2">
            <UButton icon="i-heroicons-arrow-left" color="gray" variant="ghost" to="/teacher" />
            <h1 class="text-2xl font-black text-gray-800">아바타 아이템 & 실시간 착용 미리보기</h1>
            <UBadge color="purple" variant="soft" label="3D 모션 테스트 지원" />
          </div>
          <p class="text-sm text-gray-500 ml-10 mt-1">헤어·의상·악세사리를 조합해 4방향 걷기와 벤치 앉기 모션을 바로 미리보고 학생에게 적용할 수 있습니다.</p>
        </div>
        <div class="flex items-center gap-2">
          <UButton
            label="우리반 도시 보기"
            icon="i-heroicons-building-office-2"
            color="emerald"
            variant="soft"
            size="lg"
            class="rounded-2xl font-black"
            to="/teacher/city"
          />
          <UButton
            label="명함 QR 카드 인쇄"
            icon="i-heroicons-printer"
            color="purple"
            size="lg"
            class="rounded-2xl font-black"
            :disabled="items.length === 0"
            @click="openPrintCards"
          />
        </div>
      </div>

      <!-- 실시간 아바타 착용 & 모션 미리보기 스튜디오 -->
      <div class="bg-white rounded-3xl border border-purple-100 shadow-sm p-6">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
          <div>
            <h2 class="text-lg font-black text-gray-800">실시간 아바타 착용 & 3D 모션 미리보기 스튜디오</h2>
            <p class="text-xs text-gray-500 mt-0.5">아이템을 클릭해 조합하고 걷기(SE/SW/NE/NW)·벤치 앉기·취침 모션이 정상 동작하는지 바로 확인하세요.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <select
              :value="selectedStudentIdx"
              @change="loadStudentIntoPreview($event.target.value)"
              class="border border-gray-200 rounded-xl px-3 py-1.5 text-xs font-bold bg-gray-50"
            >
              <option :value="0">학생 선택 (불러오기/적용)</option>
              <option v-for="s in classStudents" :key="s.idx" :value="s.idx">
                {{ s.student_number }}번 {{ s.student_name }} ({{ s.gender }})
                {{ (s.equipped?.hair || s.equipped?.outfit || s.equipped?.acc) ? '✨' : '' }}
              </option>
            </select>
            <UButton
              label="선택 학생에게 착용 적용"
              color="purple"
              size="sm"
              class="rounded-xl font-black"
              :loading="isApplyingStudent"
              :disabled="!selectedStudentIdx"
              @click="applyTryOnToStudent"
            />
            <UButton label="착용 초기화" color="gray" variant="soft" size="sm" class="rounded-xl font-bold" @click="clearTryOn" />
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <!-- 좌측 스테이지: 라이브 3D 모션 캔버스 -->
          <div class="lg:col-span-4 bg-gradient-to-b from-sky-50 via-indigo-50 to-emerald-50 rounded-3xl p-5 border border-indigo-100 flex flex-col items-center">
            <div class="flex items-center justify-between w-full mb-3">
              <div class="flex gap-1.5">
                <UButton size="xs" :color="previewGender === '남' ? 'blue' : 'gray'" :variant="previewGender === '남' ? 'solid' : 'soft'" label="남학생" @click="previewGender = '남'" />
                <UButton size="xs" :color="previewGender === '여' ? 'pink' : 'gray'" :variant="previewGender === '여' ? 'solid' : 'soft'" label="여학생" @click="previewGender = '여'" />
              </div>
              <span class="text-[11px] font-black text-indigo-700 bg-white/80 px-2.5 py-0.5 rounded-full border border-indigo-100">
                {{ motionOptions.find(m => m.id === motionMode)?.label }}
              </span>
            </div>

            <!-- 실제 도시 배경 + 벤치(앉기 모드일 때 표시) -->
            <div class="relative w-56 h-56 rounded-2xl bg-white/75 border border-white shadow-inner flex items-center justify-center overflow-hidden">
              <img
                v-if="previewSitting"
                src="/city_b/park_bench.png"
                alt="벤치"
                class="pixel-art absolute w-36 h-36 object-contain translate-y-4 opacity-95 pointer-events-none"
              />
              <AvatarCanvas
                :gender="previewGender"
                :equipped="previewEquipped"
                :walking="previewWalking"
                :walk-frame="animFrame"
                :direction="previewDirection"
                :sitting="previewSitting"
                :sit-frame="Math.floor(animFrame / 4) % 2"
                :sleeping="previewSleeping"
                :mirror-x="previewMirrorX"
                size="lg"
                class="relative z-10"
              />
            </div>

            <!-- 모션 전환 버튼 -->
            <div class="flex flex-wrap justify-center gap-1.5 mt-4 w-full">
              <button
                v-for="m in motionOptions"
                :key="m.id"
                @click="motionMode = m.id"
                :class="[
                  'px-2.5 py-1 rounded-xl text-[11px] font-black border transition',
                  motionMode === m.id
                    ? 'bg-indigo-600 text-white border-indigo-600 shadow-sm'
                    : 'bg-white text-gray-600 border-gray-200 hover:bg-indigo-50'
                ]"
              >
                {{ m.label }}
              </button>
            </div>

            <!-- 현재 조합 요약 -->
            <div class="w-full mt-4 bg-white/85 rounded-2xl p-3 text-[11px] space-y-1 border border-white">
              <div class="flex justify-between"><span class="text-gray-400 font-bold">헤어</span><span class="font-black text-gray-800">{{ previewEquipped.hair?.item_name || '기본 헤어' }}</span></div>
              <div class="flex justify-between"><span class="text-gray-400 font-bold">의상</span><span class="font-black text-gray-800">{{ previewEquipped.outfit?.item_name || '기본 의상' }}</span></div>
              <div class="flex justify-between"><span class="text-gray-400 font-bold">악세사리</span><span class="font-black text-gray-800">{{ previewEquipped.acc?.item_name || '미착용' }}</span></div>
            </div>
          </div>

          <!-- 우측: 카테고리별 원클릭 착용 선택 패널 -->
          <div class="lg:col-span-8 space-y-4">
            <!-- 헤어 -->
            <div>
              <p class="text-xs font-black text-gray-600 mb-2">헤어 ({{ hairItems.length }}종)</p>
              <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <button
                  @click="tryOn.hair = null"
                  :class="['p-2.5 rounded-2xl border-2 text-center transition text-xs font-bold', !tryOn.hair ? 'border-purple-500 bg-purple-50 text-purple-900' : 'border-gray-100 bg-gray-50 text-gray-500 hover:border-gray-200']"
                >
                  기본 헤어
                </button>
                <button
                  v-for="it in hairItems"
                  :key="it.idx"
                  @click="selectTryOnItem('hair', it)"
                  :class="['p-2 rounded-2xl border-2 flex items-center gap-2 text-left transition', tryOn.hair?.idx === it.idx ? 'border-purple-500 bg-purple-50 shadow-sm' : 'border-gray-100 bg-white hover:border-purple-200']"
                >
                  <img :src="resolveImg(it.image_url)" class="pixel-art w-10 h-10 object-contain bg-gray-50 rounded-xl p-1 shrink-0" />
                  <div class="min-w-0">
                    <p class="text-xs font-black text-gray-800 truncate">{{ it.item_name }}</p>
                    <p class="text-[10px] text-gray-400 font-bold">{{ it.rarity }}</p>
                  </div>
                </button>
              </div>
            </div>

            <!-- 의상 -->
            <div>
              <p class="text-xs font-black text-gray-600 mb-2">의상 ({{ outfitItems.length }}종)</p>
              <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <button
                  @click="tryOn.outfit = null"
                  :class="['p-2.5 rounded-2xl border-2 text-center transition text-xs font-bold', !tryOn.outfit ? 'border-purple-500 bg-purple-50 text-purple-900' : 'border-gray-100 bg-gray-50 text-gray-500 hover:border-gray-200']"
                >
                  기본 의상
                </button>
                <button
                  v-for="it in outfitItems"
                  :key="it.idx"
                  @click="selectTryOnItem('outfit', it)"
                  :class="['p-2 rounded-2xl border-2 flex items-center gap-2 text-left transition', tryOn.outfit?.idx === it.idx ? 'border-purple-500 bg-purple-50 shadow-sm' : 'border-gray-100 bg-white hover:border-purple-200']"
                >
                  <img :src="resolveImg(it.image_url)" class="pixel-art w-10 h-10 object-contain bg-gray-50 rounded-xl p-1 shrink-0" />
                  <div class="min-w-0">
                    <p class="text-xs font-black text-gray-800 truncate">{{ it.item_name }}</p>
                    <p class="text-[10px] text-gray-400 font-bold">{{ it.rarity }}</p>
                  </div>
                </button>
              </div>
            </div>

            <!-- 악세사리 -->
            <div>
              <p class="text-xs font-black text-gray-600 mb-2">악세사리 ({{ accItems.length }}종)</p>
              <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <button
                  @click="tryOn.acc = null"
                  :class="['p-2.5 rounded-2xl border-2 text-center transition text-xs font-bold', !tryOn.acc ? 'border-purple-500 bg-purple-50 text-purple-900' : 'border-gray-100 bg-gray-50 text-gray-500 hover:border-gray-200']"
                >
                  미착용
                </button>
                <button
                  v-for="it in accItems"
                  :key="it.idx"
                  @click="selectTryOnItem('acc', it)"
                  :class="['p-2 rounded-2xl border-2 flex items-center gap-2 text-left transition', tryOn.acc?.idx === it.idx ? 'border-purple-500 bg-purple-50 shadow-sm' : 'border-gray-100 bg-white hover:border-purple-200']"
                >
                  <img :src="resolveImg(it.image_url)" class="pixel-art w-10 h-10 object-contain bg-gray-50 rounded-xl p-1 shrink-0" />
                  <div class="min-w-0">
                    <p class="text-xs font-black text-gray-800 truncate">{{ it.item_name }}</p>
                    <p class="text-[10px] text-gray-400 font-bold">{{ it.rarity }}</p>
                  </div>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 새 아이템 등록 / 수정 폼 -->
      <div class="bg-white p-6 rounded-3xl border border-gray-100 shadow-sm space-y-4">
        <h2 class="text-lg font-black text-gray-800">{{ form.idx ? '아이템 수정' : '새 아바타 아이템 등록' }}</h2>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <UFormGroup label="카테고리">
            <USelect v-model="form.category" :options="categoryOptions" />
          </UFormGroup>
          <UFormGroup label="착용 성별">
            <USelect v-model="form.gender" :options="genderOptions" />
          </UFormGroup>
          <UFormGroup label="카드 등급">
            <USelect v-model="form.rarity" :options="rarityOptions" />
          </UFormGroup>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <UFormGroup label="아이템 이름" required>
            <UInput v-model="form.item_name" placeholder="예: 황금 왕관, 스쿨 후드티" />
          </UFormGroup>
          <UFormGroup label="설명 (카드 하단 문구)">
            <UInput v-model="form.description" placeholder="예: 반짝이는 전설의 왕관" />
          </UFormGroup>
        </div>

        <UFormGroup label="아이템 이미지 (투명 배경 PNG 권장)" required>
          <div class="flex flex-col sm:flex-row gap-3 items-start sm:items-center">
            <input type="file" accept="image/*" @change="handleImageUpload" class="text-sm text-gray-600" />
            <span v-if="isUploading" class="text-xs font-bold text-blue-600">업로드 중...</span>
          </div>
          <UInput v-model="form.image_url" placeholder="업로드 시 자동 입력 또는 이미지 URL 직접 입력" class="mt-2" />
        </UFormGroup>

        <div class="flex justify-end gap-2 pt-2">
          <UButton v-if="form.idx" label="취소" color="gray" variant="soft" @click="resetForm" />
          <UButton :label="form.idx ? '수정 저장' : '아이템 & QR 등록'" color="blue" :loading="isSaving" class="font-black px-6 rounded-xl" @click="saveItem" />
        </div>
      </div>

      <!-- 등록된 아이템 목록 -->
      <div class="bg-white p-6 rounded-3xl border border-gray-100 shadow-sm">
        <div class="flex items-center justify-between mb-4">
          <h2 class="text-lg font-black text-gray-800">등록된 아바타 아이템 ({{ items.length }}개)</h2>
        </div>

        <div v-if="items.length === 0" class="py-12 text-center text-gray-400 font-bold">
          등록된 아이템이 없습니다.
        </div>

        <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
          <div
            v-for="item in items"
            :key="item.idx"
            class="border border-gray-100 rounded-2xl p-4 flex items-center gap-4 hover:shadow-md transition"
          >
            <img :src="resolveImg(item.image_url)" :alt="item.item_name" class="pixel-art w-16 h-16 object-contain bg-gray-50 rounded-xl p-1 shrink-0" />
            <div class="flex-1 min-w-0">
              <div class="flex items-center gap-1.5 mb-1">
                <UBadge :color="rarityBadgeColor(item.rarity)" size="xs" :label="item.rarity" />
                <span class="text-[11px] font-bold text-gray-400">{{ categoryLabel(item.category) }} · {{ item.gender === 'all' ? '공용' : item.gender }}</span>
              </div>
              <p class="font-black text-gray-800 truncate">{{ item.item_name }}</p>
              <p class="text-[11px] text-gray-400 truncate">{{ item.qr_code }}</p>
              <div class="flex gap-1.5 mt-2">
                <UButton size="2xs" color="purple" variant="soft" label="입어보기" @click="selectTryOnItem(item.category, item)" />
                <UButton size="2xs" color="gray" variant="soft" label="수정" @click="editItem(item)" />
                <UButton size="2xs" color="red" variant="soft" label="삭제" @click="deleteItem(item)" />
              </div>
            </div>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<style scoped>
.pixel-art {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
</style>
