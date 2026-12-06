<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { apiPost, hostUrl } from '@/common/api'
import axios from 'axios'

const router = useRouter()
const toast = useToast()

const teacherInfo = ref(null)
const isLoading = ref(true)
const items = ref([])
const previewGender = ref('남')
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

const isAllowed = computed(() => teacherInfo.value?.mb_email === 'admin@korea.kr')

const previewEquipped = computed(() => {
  const base = { hair: null, outfit: null, acc: null }
  if (form.value.image_url && form.value.category) {
    base[form.value.category] = {
      item_name: form.value.item_name || '미리보기',
      image_url: form.value.image_url
    }
  }
  return base
})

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
      if (tRes.data.mb_email === 'admin@korea.kr') {
        const listRes = await apiPost('avatar.php', { mode: 'listItems', t_idnt_code: tCode })
        if (listRes.result === 'SUCCESS') {
          items.value = listRes.data || []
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

onMounted(fetchAll)
</script>

<template>
  <div class="max-w-6xl mx-auto py-8 px-4 space-y-8">
    <div v-if="isLoading" class="py-24 text-center text-gray-500 font-bold">
      불러오는 중...
    </div>

    <div v-else-if="!isAllowed" class="bg-white rounded-3xl p-10 text-center border border-gray-100 shadow-sm space-y-4">
      <p class="text-xl font-black text-gray-800">접근 권한이 없습니다</p>
      <p class="text-sm text-gray-500">아바타 관리 기능은 현재 지정된 교사 계정(admin@korea.kr)에서만 사용할 수 있습니다.</p>
      <UButton label="교사 대시보드로 돌아가기" to="/teacher" color="blue" />
    </div>

    <template v-else>
      <!-- 헤더 -->
      <div class="flex flex-wrap items-center justify-between gap-4 bg-white p-6 rounded-3xl border border-gray-100 shadow-sm">
        <div>
          <div class="flex items-center gap-2">
            <UButton icon="i-heroicons-arrow-left" color="gray" variant="ghost" to="/teacher" />
            <h1 class="text-2xl font-black text-gray-800">아바타 아이템 & QR 카드 관리</h1>
            <UBadge color="amber" variant="soft" label="admin@korea.kr 전용" />
          </div>
          <p class="text-sm text-gray-500 ml-10 mt-1">의상·헤어·악세사리를 등록하면 실물 포켓몬 카드 스타일의 QR 카드가 자동 생성됩니다.</p>
        </div>
        <UButton
          label="실물 QR 카드 인쇄"
          icon="i-heroicons-printer"
          color="purple"
          size="lg"
          class="rounded-2xl font-black"
          :disabled="items.length === 0"
          @click="openPrintCards"
        />
      </div>

      <!-- 등록 폼 + 아바타 프리뷰 -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <div class="lg:col-span-2 bg-white p-6 rounded-3xl border border-gray-100 shadow-sm space-y-4">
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

        <!-- 실시간 아바타 미리보기 -->
        <div class="bg-gradient-to-br from-indigo-50 to-blue-50 p-6 rounded-3xl border border-indigo-100 flex flex-col items-center justify-between">
          <div class="w-full flex items-center justify-between">
            <span class="text-xs font-black text-indigo-700 uppercase tracking-wider">Live Preview</span>
            <div class="flex gap-1 bg-white p-1 rounded-xl shadow-sm">
              <button
                @click="previewGender = '남'"
                :class="['px-3 py-1 rounded-lg text-xs font-black transition-all', previewGender === '남' ? 'bg-blue-600 text-white' : 'text-gray-500']"
              >남</button>
              <button
                @click="previewGender = '여'"
                :class="['px-3 py-1 rounded-lg text-xs font-black transition-all', previewGender === '여' ? 'bg-pink-500 text-white' : 'text-gray-500']"
              >여</button>
            </div>
          </div>

          <div class="my-4">
            <AvatarCanvas :gender="previewGender" :equipped="previewEquipped" size="lg" />
          </div>

          <p class="text-xs text-indigo-600/80 font-bold text-center">
            선택한 성별 아바타에 등록 중인 파츠가 어떻게 보이는지 확인하세요.
          </p>
        </div>
      </div>

      <!-- 등록된 아이템 목록 -->
      <div class="bg-white p-6 rounded-3xl border border-gray-100 shadow-sm space-y-4">
        <div class="flex items-center justify-between">
          <h2 class="text-lg font-black text-gray-800">등록된 아바타 아이템 ({{ items.length }}개)</h2>
        </div>

        <div v-if="items.length === 0" class="py-12 text-center text-gray-400 font-bold">
          아직 등록된 아바타 아이템이 없습니다. 위에서 첫 아이템을 등록해 보세요!
        </div>

        <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          <div v-for="item in items" :key="item.idx" class="border border-gray-100 rounded-2xl p-4 flex flex-col justify-between gap-4 hover:shadow-md transition-shadow">
            <div class="flex gap-4 items-start">
              <img :src="resolveImg(item.image_url)" :alt="item.item_name" class="w-16 h-16 rounded-xl object-contain bg-gray-50 border border-gray-100 p-1 shrink-0" />
              <div class="flex-1 min-w-0">
                <div class="flex flex-wrap gap-1 mb-1">
                  <UBadge :color="rarityBadgeColor(item.rarity)" size="xs" variant="soft">{{ item.rarity.toUpperCase() }}</UBadge>
                  <UBadge color="gray" size="xs" variant="soft">{{ categoryLabel(item.category) }}</UBadge>
                  <UBadge :color="item.gender === '여' ? 'pink' : item.gender === '남' ? 'blue' : 'emerald'" size="xs" variant="soft">
                    {{ item.gender === 'all' ? '공용' : item.gender }}
                  </UBadge>
                </div>
                <p class="font-black text-gray-800 truncate">{{ item.item_name }}</p>
                <p class="text-xs text-gray-400 truncate">{{ item.description || '설명 없음' }}</p>
              </div>
            </div>

            <div class="flex items-center justify-between bg-gray-50 rounded-xl p-2.5">
              <div class="flex items-center gap-2.5">
                <img
                  :src="`https://api.qrserver.com/v1/create-qr-code/?size=100x100&data=${encodeURIComponent(item.qr_code)}`"
                  class="w-12 h-12 rounded-lg bg-white p-1 border border-gray-200"
                  alt="Item QR"
                />
                <div>
                  <p class="text-[10px] font-bold text-gray-400">QR CODE</p>
                  <p class="text-xs font-mono font-bold text-gray-700">{{ item.qr_code }}</p>
                </div>
              </div>
              <div class="flex gap-1">
                <UButton icon="i-heroicons-pencil" size="xs" color="gray" variant="ghost" @click="editItem(item)" />
                <UButton icon="i-heroicons-trash" size="xs" color="red" variant="ghost" @click="deleteItem(item)" />
              </div>
            </div>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>
