<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { apiPost } from '@/common/api'

const router = useRouter()
const route = useRoute()
const toast = useToast()

// Auth & Data
const isLoading = ref(true)
const authError = ref('')
const cityData = ref(null)

// View Controls (1920x1080 responsive scaling)
const stageScale = ref(1)
const viewMode = ref('completed') // 'completed' (전체 완성도시 기본) | 'live' (실제 QR 건설 현황)
const showHud = ref(true)
const isFullscreen = ref(false)

// Modals
const isBuildingModalOpen = ref(false)
const selectedBuilding = ref(null)
const isScanModalOpen = ref(false)
const scanQrCode = ref('')
const scanStudentIdx = ref(null)
const isScanningSubmit = ref(false)

// Live activity feed & photo flashes
const activityFeed = ref([])
const photoFlashes = ref([])

// 1920x1080 좌표계 위 주요 건물/명소 앵커 (이미지 레이아웃과 정합)
const CITY_LANDMARKS = [
  { code: 'school',     slot: 'bld_school',     name: '우리반 학교 본관', x: 430,  y: 330, w: 300, h: 240, maxStage: 5, kind: 'study' },
  { code: 'bakery',     slot: 'bld_bakery',     name: '젤리 빵집',       x: 785,  y: 175, w: 210, h: 170, maxStage: 4, kind: 'eat' },
  { code: 'library',    slot: 'bld_library',    name: '지혜 도서관',     x: 1295, y: 215, w: 220, h: 185, maxStage: 4, kind: 'study' },
  { code: 'bank',       slot: 'bld_bank',       name: '젤리 중앙 은행',   x: 1555, y: 345, w: 220, h: 185, maxStage: 5, kind: 'bank' },
  { code: 'store',      slot: 'bld_store',      name: '24시 편의점',     x: 1815, y: 505, w: 180, h: 170, maxStage: 4, kind: 'eat' },
  { code: 'plaza',      slot: 'bld_plaza',      name: '중앙 분수 광장',   x: 960,  y: 535, w: 340, h: 250, maxStage: 5, kind: 'photo' },
  { code: 'hall',       slot: 'bld_hall',       name: '학급 회관 (건설중)', x: 1650, y: 745, w: 240, h: 200, maxStage: 5, kind: 'build' },
  { code: 'cafe',       slot: 'bld_cafe',       name: '달콤 카페',       x: 1320, y: 880, w: 220, h: 185, maxStage: 4, kind: 'eat' },
  { code: 'house_1',    slot: 'bld_house_1',    name: '햇살 주택',       x: 270,  y: 740, w: 185, h: 165, maxStage: 3, kind: 'home' },
  { code: 'house_2',    slot: 'bld_house_2',    name: '파란 지붕 집',     x: 105,  y: 890, w: 185, h: 165, maxStage: 3, kind: 'home' },
  { code: 'house_3',    slot: 'bld_house_3',    name: '꽃담 주택',       x: 690,  y: 910, w: 210, h: 175, maxStage: 3, kind: 'home' },
  { code: 'craft_shop', slot: 'bld_craft_shop', name: '작은 공방',       x: 1790, y: 120, w: 190, h: 160, maxStage: 3, kind: 'home' },
]

// 아이소메트릭 도로/광장/명소 인터랙션 포인트 (1920x1080 기준)
const SPOTS = {
  benches: [
    { x: 875, y: 455, label: '광장 북서 벤치' },
    { x: 1065, y: 455, label: '광장 북동 벤치' },
    { x: 765, y: 615, label: '광장 남서 벤치' },
    { x: 1175, y: 615, label: '광장 남동 벤치' },
  ],
  eat: [
    { x: 865, y: 295, label: '젤리 빵집 앞', lines: ['🥐 크루아상 냠냠!', '🍞 갓 구운 빵 최고!', '🧁 달콤해!'] },
    { x: 1755, y: 615, label: '24시 편의점 앞', lines: ['🍦 아이스크림 시원해!', '🍙 삼각김밥 냠냠!', '🧃 주스 한 잔!'] },
    { x: 1265, y: 925, label: '달콤 카페 앞', lines: ['🍰 케이크 맛있다!', '🧋 버블티 꿀맛!'] },
  ],
  photo: [
    { x: 960, y: 585, label: '중앙 분수대', lines: ['📸 찰칵! 분수대 인생샷!', '✨ 하나 둘 셋 김치!'] },
    { x: 685, y: 325, label: '벚꽃길 포토존', lines: ['🌸 벚꽃이랑 찰칵!', '📸 꽃비 예쁘다!'] },
    { x: 525, y: 465, label: '우리반 학교 정문', lines: ['🏫 우리반 최고! 찰칵!', '✌️ 브이!'] },
  ],
  study: [
    { x: 1235, y: 345, label: '지혜 도서관 앞', lines: ['📖 재밌는 책 발견!', '📚 오늘 독서왕!'] },
    { x: 1480, y: 465, label: '젤리 중앙 은행 앞', lines: ['💰 젤리 저축 완료!', '🏦 부자 될 거야!'] },
  ],
  walkNodes: [
    { x: 600, y: 470 }, { x: 840, y: 350 }, { x: 1080, y: 250 },
    { x: 1240, y: 380 }, { x: 1470, y: 495 }, { x: 1620, y: 600 },
    { x: 1380, y: 740 }, { x: 1120, y: 820 }, { x: 850, y: 760 },
    { x: 580, y: 680 }, { x: 420, y: 580 }, { x: 960, y: 540 },
    { x: 890, y: 590 }, { x: 1040, y: 590 }, { x: 740, y: 520 },
    { x: 1180, y: 520 }, { x: 960, y: 690 }, { x: 1510, y: 820 },
  ]
}

// 21명 학생 아바타 AI 에이전트 상태
const agents = ref([])
let rafId = null
let lastTs = 0
let pollTimer = null

const pushFeed = (text) => {
  const now = new Date()
  const hhmm = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`
  activityFeed.value.unshift({ id: Date.now() + Math.random(), time: hhmm, text })
  if (activityFeed.value.length > 8) activityFeed.value.pop()
}

const triggerFlash = (x, y) => {
  const id = Date.now() + Math.random()
  photoFlashes.value.push({ id, x, y })
  setTimeout(() => {
    photoFlashes.value = photoFlashes.value.filter(f => f.id !== id)
  }, 550)
}

const pickRandom = (arr) => arr[Math.floor(Math.random() * arr.length)]

const initAgents = (students) => {
  if (!students || students.length === 0) return
  const existingMap = new Map(agents.value.map(a => [a.idx, a]))
  const next = []

  students.forEach((s, i) => {
    const prev = existingMap.get(s.idx)
    if (prev) {
      // 아바타 의상/성별 최신화
      prev.gender = s.gender
      prev.equipped = s.equipped
      prev.student_name = s.student_name
      next.push(prev)
      return
    }
    const start = SPOTS.walkNodes[i % SPOTS.walkNodes.length]
    const jitterX = (Math.random() - 0.5) * 60
    const jitterY = (Math.random() - 0.5) * 40
    next.push({
      idx: s.idx,
      student_name: s.student_name,
      student_number: s.student_number,
      gender: s.gender,
      equipped: s.equipped,
      x: start.x + jitterX,
      y: start.y + jitterY,
      targetX: start.x + jitterX,
      targetY: start.y + jitterY,
      facingLeft: false,
      state: 'walk', // walk | sit | eat | photo | study | buddy
      stateTimer: 1.5 + Math.random() * 4,
      walkPhase: Math.random() * Math.PI * 2,
      bubble: '',
      buddyIdx: null,
      speed: 44 + Math.random() * 20,
    })
  })
  agents.value = next
}

const assignNextBehavior = (agent, allAgents) => {
  // 기존 동행 해제
  if (agent.buddyIdx) {
    const oldBuddy = allAgents.find(a => a.idx === agent.buddyIdx)
    if (oldBuddy && oldBuddy.buddyIdx === agent.idx) oldBuddy.buddyIdx = null
    agent.buddyIdx = null
  }

  const r = Math.random()
  // 1) 20% 벤치 앉기
  if (r < 0.20) {
    const bench = pickRandom(SPOTS.benches)
    agent.state = 'sit'
    agent.targetX = bench.x + (Math.random() - 0.5) * 24
    agent.targetY = bench.y
    agent.stateTimer = 6 + Math.random() * 5
    agent.bubble = pickRandom(['🪑 벤치에서 휴식~', '☁️ 날씨 좋다!', '🎵 잠깐 쉬자'])
    return
  }
  // 2) 20% 음식 먹기
  if (r < 0.40) {
    const spot = pickRandom(SPOTS.eat)
    agent.state = 'eat'
    agent.targetX = spot.x + (Math.random() - 0.5) * 36
    agent.targetY = spot.y + (Math.random() - 0.5) * 20
    agent.stateTimer = 5 + Math.random() * 4
    agent.bubble = pickRandom(spot.lines)
    if (Math.random() < 0.35) pushFeed(`${agent.student_name} 친구가 ${spot.label}에서 간식을 먹고 있어요!`)
    return
  }
  // 3) 18% 사진 찍기 (분수대/벚꽃/학교)
  if (r < 0.58) {
    const spot = pickRandom(SPOTS.photo)
    agent.state = 'photo'
    agent.targetX = spot.x + (Math.random() - 0.5) * 54
    agent.targetY = spot.y + (Math.random() - 0.5) * 26
    agent.stateTimer = 4.5 + Math.random() * 3
    agent.bubble = pickRandom(spot.lines)
    agent._flashed = false
    return
  }
  // 4) 17% 친구끼리 같이 다니기 (Buddy Walk)
  if (r < 0.75) {
    const candidates = allAgents.filter(a => a.idx !== agent.idx && !a.buddyIdx && a.state === 'walk')
    if (candidates.length > 0) {
      const buddy = pickRandom(candidates)
      const dest = pickRandom(SPOTS.walkNodes)
      agent.state = 'buddy'
      buddy.state = 'buddy'
      agent.buddyIdx = buddy.idx
      buddy.buddyIdx = agent.idx
      agent.targetX = dest.x - 26
      agent.targetY = dest.y
      buddy.targetX = dest.x + 26
      buddy.targetY = dest.y + 6
      agent.stateTimer = 7 + Math.random() * 4
      buddy.stateTimer = agent.stateTimer
      agent.bubble = `💬 ${buddy.student_name}야 같이 가자!`
      buddy.bubble = '😊 응! 재밌겠다!'
      if (Math.random() < 0.4) pushFeed(`${agent.student_name}·${buddy.student_name} 친구가 함께 도시를 산책 중이에요!`)
      return
    }
  }
  // 5) 12% 도서관 독서 / 은행 저축
  if (r < 0.87) {
    const spot = pickRandom(SPOTS.study)
    agent.state = 'study'
    agent.targetX = spot.x + (Math.random() - 0.5) * 35
    agent.targetY = spot.y + (Math.random() - 0.5) * 18
    agent.stateTimer = 5 + Math.random() * 4
    agent.bubble = pickRandom(spot.lines)
    return
  }
  // 6) 일반 산책
  const dest = pickRandom(SPOTS.walkNodes)
  agent.state = 'walk'
  agent.targetX = dest.x + (Math.random() - 0.5) * 50
  agent.targetY = dest.y + (Math.random() - 0.5) * 30
  agent.stateTimer = 4 + Math.random() * 4
  agent.bubble = Math.random() < 0.25 ? pickRandom(['🚶 우리반 도시 최고!', '✨ 반짝반짝!', '🌿 산책 중~']) : ''
}

const tick = (ts) => {
  if (!lastTs) lastTs = ts
  const dt = Math.min((ts - lastTs) / 1000, 0.08)
  lastTs = ts

  const list = agents.value
  for (let i = 0; i < list.length; i++) {
    const a = list[i]
    const dx = a.targetX - a.x
    const dy = a.targetY - a.y
    const dist = Math.hypot(dx, dy)

    if (dist > 4) {
      const step = Math.min(dist, a.speed * dt)
      a.x += (dx / dist) * step
      a.y += (dy / dist) * step
      a.facingLeft = dx < -1
      a.walkPhase += dt * 10
      a.isMoving = true
    } else {
      a.isMoving = false
      // 사진 찍기 도착 시 플래시 발동!
      if (a.state === 'photo' && !a._flashed) {
        a._flashed = true
        triggerFlash(a.x, a.y - 36)
        if (Math.random() < 0.5) pushFeed(`📸 ${a.student_name} 친구가 명소에서 기념사진을 찍었어요!`)
      }
      a.stateTimer -= dt
      if (a.stateTimer <= 0) {
        assignNextBehavior(a, list)
      }
    }
  }

  rafId = requestAnimationFrame(tick)
}

// 1920x1080 스케일 계산
const updateScale = () => {
  const sx = window.innerWidth / 1920
  const sy = window.innerHeight / 1080
  stageScale.value = Math.min(sx, sy)
}

const placementMap = computed(() => {
  const m = {}
  for (const p of cityData.value?.placements || []) {
    m[p.slot_code] = p
  }
  return m
})

const getBuildingStage = (lm) => {
  if (viewMode.value === 'completed') return lm.maxStage
  const p = placementMap.value[lm.slot]
  return p ? Number(p.current_stage) : 0
}

const openBuildingModal = (lm) => {
  const p = placementMap.value[lm.slot]
  const realContribs = cityData.value?.contributors_by_slot?.[lm.slot] || []
  selectedBuilding.value = {
    ...lm,
    currentStage: getBuildingStage(lm),
    realStage: p ? Number(p.current_stage) : 0,
    contributors: realContribs
  }
  isBuildingModalOpen.value = true
}

const fetchCityState = async () => {
  const queryCode = typeof route.query.idnt_code === 'string' ? route.query.idnt_code : ''
  if (queryCode && !sessionStorage.getItem('t_idnt_code')) {
    sessionStorage.setItem('t_idnt_code', queryCode)
  }
  const tCode = sessionStorage.getItem('t_idnt_code') || queryCode
  if (!tCode) {
    authError.value = '선생님 로그인 토큰이 필요합니다. 교사 페이지에서 로그인 후 접속해 주세요.'
    isLoading.value = false
    return
  }
  try {
    const res = await apiPost('city.php', { mode: 'getCityState', t_idnt_code: tCode })
    if (res.result === 'SUCCESS') {
      cityData.value = res.data
      authError.value = ''
      initAgents(res.data.students || [])
      if (!scanStudentIdx.value && res.data.students?.length > 0) {
        scanStudentIdx.value = res.data.students[0].idx
      }
    } else {
      authError.value = res.message || '접속 권한이 없습니다.'
    }
  } catch (e) {
    authError.value = '도시 데이터를 불러오지 못했습니다.'
  } finally {
    isLoading.value = false
  }
}

const submitTestScan = async () => {
  if (!scanQrCode.value.trim() || !scanStudentIdx.value) {
    toast.add({ title: '학생과 카드 QR 코드를 입력해 주세요.', color: 'amber' })
    return
  }
  isScanningSubmit.value = true
  try {
    const res = await apiPost('city.php', {
      mode: 'scanCard',
      t_idnt_code: sessionStorage.getItem('t_idnt_code'),
      student_idx: scanStudentIdx.value,
      qr_code: scanQrCode.value.trim()
    })
    if (res.result === 'SUCCESS') {
      toast.add({ title: res.message, color: 'green' })
      pushFeed(`🏗️ ${res.message}`)
      scanQrCode.value = ''
      isScanModalOpen.value = false
      await fetchCityState()
    } else {
      toast.add({ title: res.message || '건설 실패', color: 'red' })
    }
  } finally {
    isScanningSubmit.value = false
  }
}

const toggleFullscreen = () => {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen?.()
    isFullscreen.value = true
  } else {
    document.exitFullscreen?.()
    isFullscreen.value = false
  }
}

const openPrint150 = () => {
  window.open('/teacher/city-print?idnt_code=' + sessionStorage.getItem('t_idnt_code'), '_blank')
}

onMounted(async () => {
  updateScale()
  window.addEventListener('resize', updateScale)
  await fetchCityState()
  if (!authError.value) {
    pushFeed('🎉 우리 반 2.5D 픽셀 도시가 열렸습니다!')
    rafId = requestAnimationFrame(tick)
    pollTimer = setInterval(fetchCityState, 15000)
  }
})

onUnmounted(() => {
  window.removeEventListener('resize', updateScale)
  if (rafId) cancelAnimationFrame(rafId)
  if (pollTimer) clearInterval(pollTimer)
})
</script>

<template>
  <!-- 1920x1080 교실 대형 스크린 전용 풀스크린 컨테이너 -->
  <div class="fixed inset-0 z-[9999] bg-slate-950 flex items-center justify-center overflow-hidden select-none">
    <!-- 로딩 -->
    <div v-if="isLoading" class="text-white text-center space-y-3">
      <div class="animate-spin w-12 h-12 border-4 border-sky-400 border-t-transparent rounded-full mx-auto"></div>
      <p class="font-black text-lg">우리 반 도시를 불러오는 중...</p>
    </div>

    <!-- 선생님 토큰 미인증 차단 화면 -->
    <div v-else-if="authError" class="bg-white rounded-3xl p-10 max-w-md text-center space-y-5 shadow-2xl mx-4">
      <div class="text-5xl">🔒</div>
      <h1 class="text-2xl font-black text-gray-800">선생님 전용 페이지</h1>
      <p class="text-sm text-gray-500 font-medium">{{ authError }}</p>
      <div class="flex justify-center gap-3">
        <UButton label="교사 로그인" color="blue" to="/teacher/login" class="font-black px-6 rounded-xl" />
        <UButton label="교사 대시보드" color="gray" variant="soft" to="/teacher" class="font-bold rounded-xl" />
      </div>
    </div>

    <!-- 1920 x 1080 고정 비율 스테이지 -->
    <div
      v-else
      class="relative overflow-hidden shadow-2xl bg-[#6ec6ff]"
      :style="{
        width: '1920px',
        height: '1080px',
        transform: `scale(${stageScale})`,
        transformOrigin: 'center center',
        flexShrink: 0
      }"
    >
      <!-- 1. 2.5D 픽셀 도시 전체 완성본 배경 -->
      <img
        src="/city/jelly_city_full.jpg"
        alt="젤리 학급 도시"
        class="pixel-art absolute inset-0 w-full h-full object-cover pointer-events-none"
      />

      <!-- 2. 건물 인터랙션 핫스팟 & 진행 상태 오버레이 -->
      <div
        v-for="lm in CITY_LANDMARKS"
        :key="lm.code"
        @click="openBuildingModal(lm)"
        class="absolute cursor-pointer group transition-all"
        :style="{
          left: (lm.x - lm.w / 2) + 'px',
          top: (lm.y - lm.h / 2) + 'px',
          width: lm.w + 'px',
          height: lm.h + 'px',
          zIndex: 10
        }"
      >
        <!-- 실제 건설 현황 모드에서 미완공 건물 표시 -->
        <div
          v-if="viewMode === 'live' && getBuildingStage(lm) < lm.maxStage"
          class="w-full h-full rounded-3xl border-4 border-dashed border-amber-400/90 bg-slate-900/55 backdrop-blur-[2px] flex flex-col items-center justify-center text-white p-3 text-center"
        >
          <span class="text-2xl mb-1">{{ getBuildingStage(lm) === 0 ? '🚧' : '🏗️' }}</span>
          <p class="text-base font-black leading-tight">{{ lm.name }}</p>
          <p class="text-xs font-bold text-amber-300 mt-1">
            {{ getBuildingStage(lm) }} / {{ lm.maxStage }} 단계
          </p>
        </div>

        <!-- 호버 시 건물 이름표 -->
        <div
          class="opacity-0 group-hover:opacity-100 transition-opacity absolute -top-8 left-1/2 -translate-x-1/2 whitespace-nowrap bg-slate-900/90 text-white text-xs font-black px-3 py-1 rounded-full shadow-lg border border-white/20 pointer-events-none"
        >
          {{ lm.name }} ({{ getBuildingStage(lm) }}/{{ lm.maxStage }}단계 · 클릭해 기여자 보기)
        </div>
      </div>

      <!-- 3. 살아 움직이는 학생 픽셀 아바타들 (Y좌표 기반 깊이 정렬) -->
      <div
        v-for="agent in agents"
        :key="agent.idx"
        class="absolute pointer-events-none"
        :style="{
          left: agent.x + 'px',
          top: agent.y + 'px',
          transform: 'translate(-50%, -88%)',
          zIndex: Math.floor(agent.y)
        }"
      >
        <!-- 말풍선 (상호작용 시 표시) -->
        <div
          v-if="agent.bubble"
          class="absolute -top-12 left-1/2 -translate-x-1/2 whitespace-nowrap bg-white/95 text-slate-900 text-[13px] font-black px-3 py-1 rounded-2xl shadow-lg border-2 border-slate-800/15 animate-bounce-soft"
        >
          {{ agent.bubble }}
        </div>

        <!-- 머리 위 이름표 -->
        <div
          class="absolute -top-5 left-1/2 -translate-x-1/2 whitespace-nowrap px-2.5 py-0.5 rounded-full text-[12px] font-black tracking-tight shadow-md border"
          :class="agent.gender === '여'
            ? 'bg-pink-600/90 text-white border-pink-200/70'
            : 'bg-blue-700/90 text-white border-blue-200/70'"
        >
          {{ agent.student_name }}
        </div>

        <!-- 픽셀 아바타 본체 (걷기 바운스 / 앉기 / 좌우 반전) -->
        <div
          class="relative transition-transform duration-150"
          :style="{
            transform: `translateY(${agent.isMoving ? -Math.abs(Math.sin(agent.walkPhase)) * 7 : (agent.state === 'sit' ? 6 : 0)}px) scaleX(${agent.facingLeft ? -1 : 1})`
          }"
        >
          <div class="w-[74px] h-[74px] relative">
            <AvatarCanvas :gender="agent.gender" :equipped="agent.equipped" size="sm" class="!w-full !h-full" />
          </div>
          <!-- 발밑 그림자 -->
          <div class="w-10 h-2.5 bg-black/30 rounded-full blur-[2px] mx-auto -mt-2"></div>
        </div>
      </div>

      <!-- 4. 사진 찍기 카메라 플래시 이펙트 -->
      <div
        v-for="fl in photoFlashes"
        :key="fl.id"
        class="absolute pointer-events-none z-[1500]"
        :style="{ left: fl.x + 'px', top: fl.y + 'px', transform: 'translate(-50%, -50%)' }"
      >
        <div class="w-28 h-28 rounded-full bg-white/95 blur-md animate-ping"></div>
      </div>

      <!-- 5. 상단 좌측 HUD: 학급 도시 타이틀 & 완성률 -->
      <div v-if="showHud" class="absolute top-6 left-6 z-[2000] flex items-center gap-4">
        <div class="bg-slate-900/85 backdrop-blur-md text-white px-6 py-4 rounded-3xl border border-white/15 shadow-2xl flex items-center gap-5">
          <div>
            <p class="text-[11px] font-black tracking-[0.25em] text-amber-300 uppercase">
              {{ cityData?.teacher?.mb_school }} · {{ cityData?.teacher?.class_name }}
            </p>
            <h1 class="text-2xl font-black tracking-tight mt-0.5">
              우리반 젤리 시티
              <span class="ml-2 text-sm font-bold px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400/30">
                {{ viewMode === 'completed' ? '전체 완성 도시' : '실제 QR 건설 중' }}
              </span>
            </h1>
          </div>
          <div class="h-10 w-px bg-white/15"></div>
          <div class="text-center">
            <p class="text-[10px] font-bold text-white/60 uppercase">도시 카드</p>
            <p class="text-2xl font-black text-amber-300 tabular-nums">
              {{ viewMode === 'completed' ? 150 : (cityData?.stats?.used_cards || 0) }}
              <span class="text-sm text-white/50">/ 150</span>
            </p>
          </div>
          <div class="text-center">
            <p class="text-[10px] font-bold text-white/60 uppercase">활동 아바타</p>
            <p class="text-2xl font-black text-sky-300 tabular-nums">{{ agents.length }}명</p>
          </div>
        </div>
      </div>

      <!-- 6. 상단 우측 컨트롤 바 -->
      <div class="absolute top-6 right-6 z-[2000] flex items-center gap-2">
        <div v-if="showHud" class="flex items-center gap-2 bg-slate-900/85 backdrop-blur-md p-2 rounded-2xl border border-white/15 shadow-2xl">
          <button
            @click="viewMode = viewMode === 'completed' ? 'live' : 'completed'"
            class="px-4 py-2 rounded-xl text-xs font-black transition-all"
            :class="viewMode === 'completed' ? 'bg-amber-400 text-amber-950' : 'bg-sky-500 text-white'"
          >
            {{ viewMode === 'completed' ? '🏙️ 전체 완성 도시' : '🏗️ 실제 QR 건설 현황' }}
          </button>
          <button
            @click="isScanModalOpen = true"
            class="px-4 py-2 rounded-xl text-xs font-black bg-emerald-500 hover:bg-emerald-400 text-white transition-all"
          >
            + QR 카드 건설
          </button>
          <button
            @click="openPrint150"
            class="px-4 py-2 rounded-xl text-xs font-black bg-purple-500 hover:bg-purple-400 text-white transition-all"
          >
            🖨️ 150장 QR 인쇄
          </button>
          <button
            @click="toggleFullscreen"
            class="px-3.5 py-2 rounded-xl text-xs font-black bg-white/10 hover:bg-white/20 text-white transition-all"
          >
            {{ isFullscreen ? '창모드' : '전체화면' }}
          </button>
          <NuxtLink
            to="/teacher"
            class="px-3.5 py-2 rounded-xl text-xs font-black bg-white/10 hover:bg-white/20 text-white transition-all"
          >
            교사 홈
          </NuxtLink>
        </div>

        <button
          @click="showHud = !showHud"
          class="px-3.5 py-2.5 rounded-2xl text-xs font-black bg-slate-900/80 hover:bg-slate-900 text-white border border-white/20 shadow-xl"
        >
          {{ showHud ? 'HUD 숨김' : 'HUD 표시' }}
        </button>
      </div>

      <!-- 7. 우측 하단: 실시간 학생 상호작용 피드 + 기여도 TOP 5 -->
      <div v-if="showHud" class="absolute bottom-6 right-6 z-[2000] w-[360px] space-y-3">
        <!-- 실시간 상호작용 피드 -->
        <div class="bg-slate-900/80 backdrop-blur-md text-white p-4 rounded-3xl border border-white/15 shadow-2xl">
          <p class="text-[11px] font-black text-sky-300 uppercase tracking-widest mb-2">Live Town Activity</p>
          <div class="space-y-1.5 max-h-[140px] overflow-hidden">
            <div v-for="item in activityFeed.slice(0, 5)" :key="item.id" class="text-xs font-bold text-white/90 flex gap-2">
              <span class="text-white/40 font-mono shrink-0">{{ item.time }}</span>
              <span class="truncate">{{ item.text }}</span>
            </div>
          </div>
        </div>

        <!-- 기여도 TOP 5 -->
        <div class="bg-slate-900/80 backdrop-blur-md text-white p-4 rounded-3xl border border-white/15 shadow-2xl">
          <p class="text-[11px] font-black text-amber-300 uppercase tracking-widest mb-2">우리반 건설 기여도 TOP 5</p>
          <div class="space-y-1.5">
            <div
              v-for="(st, idx) in (cityData?.leaderboard || []).slice(0, 5)"
              :key="st.student_idx"
              class="flex items-center justify-between text-xs font-bold bg-white/5 px-3 py-1.5 rounded-xl"
            >
              <span class="flex items-center gap-2">
                <span class="w-5 h-5 rounded-full bg-amber-400/20 text-amber-300 flex items-center justify-center text-[10px] font-black">
                  {{ idx + 1 }}
                </span>
                <span>{{ st.student_name }}</span>
              </span>
              <span class="text-amber-300 font-black tabular-nums">{{ Number(st.total_points).toLocaleString() }} pt</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 건물 상세 & 공동 건축가 명패 모달 -->
    <UModal v-model="isBuildingModalOpen">
      <div v-if="selectedBuilding" class="p-6 space-y-4">
        <div class="flex items-center justify-between">
          <div>
            <UBadge color="amber" variant="soft" :label="`${selectedBuilding.currentStage} / ${selectedBuilding.maxStage} 단계`" />
            <h3 class="text-xl font-black text-gray-800 mt-1">{{ selectedBuilding.name }}</h3>
          </div>
          <UButton icon="i-heroicons-x-mark" color="gray" variant="ghost" @click="isBuildingModalOpen = false" />
        </div>

        <div class="bg-gray-50 rounded-2xl p-4 space-y-2">
          <p class="text-xs font-black text-gray-500 uppercase">협동 건설 기여자 명단</p>
          <div v-if="selectedBuilding.contributors.length === 0" class="text-sm text-gray-400 font-bold py-2">
            아직 실제 QR 카드로 기록된 기여자가 없습니다. (현재 완성 도시 프리뷰 표시 중)
          </div>
          <div v-else class="space-y-2">
            <div
              v-for="(c, i) in selectedBuilding.contributors"
              :key="i"
              class="flex items-center justify-between bg-white px-3 py-2 rounded-xl border border-gray-100 text-sm"
            >
              <span class="font-black text-gray-800">{{ c.stage_no }}단계 · {{ c.student_name }}</span>
              <span class="text-xs font-bold text-amber-600">+{{ c.contrib_point }}pt ({{ c.card_name }})</span>
            </div>
          </div>
        </div>
      </div>
    </UModal>

    <!-- 교사용 QR 카드 건설 입력 모달 -->
    <UModal v-model="isScanModalOpen">
      <div class="p-6 space-y-4">
        <h3 class="text-lg font-black text-gray-800">실물 QR 카드 도시 건설 (1회성 · 순차 배치)</h3>
        <UFormGroup label="기여 학생 선택">
          <select v-model="scanStudentIdx" class="w-full border rounded-xl px-3 py-2 text-sm font-bold">
            <option v-for="s in (cityData?.students || [])" :key="s.idx" :value="s.idx">
              {{ s.student_number }}번 {{ s.student_name }}
            </option>
          </select>
        </UFormGroup>
        <UFormGroup label="카드 QR 코드 (JLY_CITY_...)">
          <UInput v-model="scanQrCode" placeholder="150장 인쇄 카드의 QR 코드를 입력하세요" />
        </UFormGroup>
        <div class="flex justify-end gap-2 pt-2">
          <UButton label="취소" color="gray" variant="soft" @click="isScanModalOpen = false" />
          <UButton label="건설하기" color="emerald" :loading="isScanningSubmit" class="font-black" @click="submitTestScan" />
        </div>
      </div>
    </UModal>
  </div>
</template>

<style scoped>
.pixel-art {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
@keyframes bounceSoft {
  0%, 100% { transform: translate(-50%, 0); }
  50% { transform: translate(-50%, -4px); }
}
.animate-bounce-soft {
  animation: bounceSoft 2s ease-in-out infinite;
}
</style>
