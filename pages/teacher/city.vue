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
const viewMode = ref('completed') // 'completed' (전체 완성도시) | 'live' (실제 QR 건설) | 'empty' (건물 전체 없음)
const dormOverride = ref(true) // 완성 도시에서 기숙사 완공/미완공(침낭 테스트) 토글
const showHud = ref(true)
const isFullscreen = ref(false)

// 낮/노을/밤 시간 흐름 (0 ~ 1440분, 10:00 시작, 현실 1초 = 게임 15분)
const gameMinutes = ref(10 * 60)
const isTimePaused = ref(false)

const formattedTime = computed(() => {
  const total = Math.floor(gameMinutes.value) % 1440
  const hh = String(Math.floor(total / 60)).padStart(2, '0')
  const mm = String(total % 60).padStart(2, '0')
  return `${hh}:${mm}`
})

const timePhase = computed(() => {
  const h = (gameMinutes.value % 1440) / 60
  if (h >= 19.5 || h < 5.5) return 'night'
  if (h >= 17.0 && h < 19.5) return 'sunset'
  if (h >= 5.5 && h < 7.5) return 'dawn'
  return 'day'
})

const isNight = computed(() => timePhase.value === 'night')

const timeBadgeLabel = computed(() => {
  if (timePhase.value === 'night') return `🌙 밤 ${formattedTime.value}`
  if (timePhase.value === 'sunset') return `🌅 노을 ${formattedTime.value}`
  if (timePhase.value === 'dawn') return `🌤️ 아침 ${formattedTime.value}`
  return `☀️ 낮 ${formattedTime.value}`
})

const isDormBuilt = computed(() => {
  if (viewMode.value === 'empty') return false
  if (viewMode.value === 'completed') return dormOverride.value
  // 실제 건설 현황에서는 햇살 주택(기숙사) 완공 여부로 판단
  const p = placementMap.value['bld_house_1']
  return p ? Number(p.current_stage) >= Number(p.max_stage) : false
})

const dormSleepingCount = computed(() => agents.value.filter(a => a.inDorm).length)

const jumpDayNight = () => {
  if (isNight.value) {
    gameMinutes.value = 10 * 60
    pushFeed('☀️ 아침이 밝았습니다! 친구들이 하루를 시작해요.')
  } else {
    gameMinutes.value = 21 * 60
    pushFeed(isDormBuilt.value
      ? '🌙 밤이 되었습니다! 친구들이 우리반 기숙사로 귀가합니다.'
      : '🌙 밤이 되었습니다! 기숙사가 없어 친구들이 침낭을 펴고 잠자리를 준비해요.')
  }
}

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
  { code: 'house_1',    slot: 'bld_house_1',    name: '우리반 기숙사',   x: 270,  y: 740, w: 200, h: 175, maxStage: 3, kind: 'dorm' },
  { code: 'house_2',    slot: 'bld_house_2',    name: '파란 지붕 집',     x: 105,  y: 890, w: 185, h: 165, maxStage: 3, kind: 'home' },
  { code: 'house_3',    slot: 'bld_house_3',    name: '꽃담 주택',       x: 690,  y: 910, w: 210, h: 175, maxStage: 3, kind: 'home' },
  { code: 'craft_shop', slot: 'bld_craft_shop', name: '작은 공방',       x: 1790, y: 120, w: 190, h: 160, maxStage: 3, kind: 'home' },
]

// 1920x1080 실제 도로·횡단보도·광장 보행로 네트워크 그래프 (건물/분수대/나무 100% 회피)
const ROAD_NODES = {
  // 중앙 광장 외곽 4개 교차로 (아스팔트 도로 교차점)
  R_N:    { x: 960,  y: 230 },  // 빵집~도서관 사이 북쪽 교차로
  R_W:    { x: 470,  y: 540 },  // 학교~주택 사이 서쪽 교차로
  R_E:    { x: 1450, y: 540 },  // 은행~건설현장 사이 동쪽 교차로
  R_S:    { x: 960,  y: 855 },  // 광장 남쪽 교차로

  // 4개 도로 중간 지점 (아스팔트/횡단보도 직선 구간)
  R_NW:   { x: 715,  y: 385 },  // 빵집 앞 도로
  R_NE:   { x: 1205, y: 385 },  // 도서관 앞 도로
  R_SW:   { x: 715,  y: 695 },  // 광장 남서 도로
  R_SE:   { x: 1205, y: 695 },  // 광장 남동 도로

  // 외곽 도로 연장선 (학교 앞 / 은행·편의점 앞 / 주택가 / 카페 앞)
  OUT_NW1: { x: 260,  y: 410 }, // 학교 왼쪽 도로
  OUT_NW2: { x: 95,   y: 315 }, // 북서 끝 도로
  OUT_NE1: { x: 1230, y: 105 }, // 북동 상단 도로
  OUT_NE2: { x: 1455, y: 105 }, // 도서관 뒤쪽 도로
  OUT_E1:  { x: 1690, y: 680 }, // 편의점~건설현장 도로
  OUT_E2:  { x: 1825, y: 760 }, // 동남 끝 도로
  OUT_SW1: { x: 255,  y: 670 }, // 서남 주택가 도로
  OUT_SW2: { x: 525,  y: 845 }, // 남쪽 주택 앞 도로
  OUT_SE1: { x: 1220, y: 985 }, // 카페 앞 도로
  OUT_SE2: { x: 730,  y: 985 }, // 남서 하단 도로

  // 중앙 광장 내부 링 (분수대(960,525)를 감싸고 도는 안전한 보행로)
  P_N:    { x: 960,  y: 390 },
  P_NW:   { x: 825,  y: 455 },
  P_W:    { x: 745,  y: 535 },
  P_SW:   { x: 825,  y: 615 },
  P_S:    { x: 960,  y: 670 },
  P_SE:   { x: 1095, y: 615 },
  P_E:    { x: 1175, y: 535 },
  P_NE:   { x: 1095, y: 455 },
}

const ROAD_EDGES = [
  // 외곽 아스팔트 링
  ['R_N', 'R_NW'], ['R_NW', 'R_W'],
  ['R_N', 'R_NE'], ['R_NE', 'R_E'],
  ['R_W', 'R_SW'], ['R_SW', 'R_S'],
  ['R_E', 'R_SE'], ['R_SE', 'R_S'],
  // 외곽 도로 가지
  ['R_W', 'OUT_NW1'], ['OUT_NW1', 'OUT_NW2'],
  ['R_N', 'OUT_NE1'], ['OUT_NE1', 'OUT_NE2'],
  ['R_E', 'OUT_E1'], ['OUT_E1', 'OUT_E2'],
  ['R_W', 'OUT_SW1'], ['R_SW', 'OUT_SW2'],
  ['R_S', 'OUT_SE1'], ['R_S', 'OUT_SE2'],
  // 횡단보도 -> 중앙 광장 진입로
  ['R_NW', 'P_NW'], ['R_NE', 'P_NE'],
  ['R_SW', 'P_SW'], ['R_SE', 'P_SE'],
  // 중앙 광장 내부 보행 링 (분수대 회피)
  ['P_N', 'P_NW'], ['P_NW', 'P_W'], ['P_W', 'P_SW'], ['P_SW', 'P_S'],
  ['P_S', 'P_SE'], ['P_SE', 'P_E'], ['P_E', 'P_NE'], ['P_NE', 'P_N'],
]

// 인접 리스트 구축
const ADJ = {}
Object.keys(ROAD_NODES).forEach(k => { ADJ[k] = [] })
for (const [u, v] of ROAD_EDGES) {
  ADJ[u].push(v)
  ADJ[v].push(u)
}

// BFS 최단 경로 탐색 (항상 도로/횡단보도/광장 보행로만 이용)
const findPath = (startId, endId) => {
  if (startId === endId) return [endId]
  const queue = [[startId]]
  const visited = new Set([startId])
  while (queue.length > 0) {
    const path = queue.shift()
    const cur = path[path.length - 1]
    for (const nxt of (ADJ[cur] || [])) {
      if (nxt === endId) return [...path, nxt]
      if (!visited.has(nxt)) {
        visited.add(nxt)
        queue.push([...path, nxt])
      }
    }
  }
  return [endId]
}

// 장애물 타원 목록 (분수대 + 주요 건물 + 광장 나무 — 이중 관통 차단)
const OBSTACLES = [
  { x: 960,  y: 525, rx: 108, ry: 72 },  // 중앙 분수대
  { x: 425,  y: 280, rx: 165, ry: 120 }, // 학교 본관
  { x: 785,  y: 170, rx: 125, ry: 95 },  // 빵집
  { x: 1300, y: 205, rx: 125, ry: 100 }, // 도서관
  { x: 1560, y: 340, rx: 125, ry: 100 }, // 은행
  { x: 1835, y: 495, rx: 115, ry: 95 },  // 편의점
  { x: 1665, y: 745, rx: 130, ry: 105 }, // 건설중 학급회관
  { x: 1345, y: 885, rx: 125, ry: 100 }, // 카페
  { x: 685,  y: 915, rx: 120, ry: 95 },  // 꽃담 주택
  { x: 265,  y: 745, rx: 110, ry: 90 },  // 햇살 주택
  { x: 100,  y: 890, rx: 110, ry: 90 },  // 파란 지붕 집
  { x: 960,  y: 340, rx: 45,  ry: 35 },  // 광장 북쪽 나무
  { x: 960,  y: 725, rx: 45,  ry: 35 },  // 광장 남쪽 나무
  { x: 655,  y: 525, rx: 45,  ry: 35 },  // 광장 서쪽 나무
  { x: 1265, y: 525, rx: 45,  ry: 35 },  // 광장 동쪽 나무
]

const pushOutOfObstacles = (x, y) => {
  let nx = x
  let ny = y
  for (const ob of OBSTACLES) {
    const dx = nx - ob.x
    const dy = ny - ob.y
    const norm = (dx * dx) / (ob.rx * ob.rx) + (dy * dy) / (ob.ry * ob.ry)
    if (norm < 1.0) {
      const ang = Math.atan2(dy || 0.01, dx || 0.01)
      nx = ob.x + Math.cos(ang) * (ob.rx + 4)
      ny = ob.y + Math.sin(ang) * (ob.ry + 4)
    }
  }
  return { x: nx, y: ny }
}

// 모든 명소 스팟을 안전 도로/광장 노드와 1:1 매핑
const SPOTS = {
  benches: [
    { node: 'P_NW', dx: 18,  dy: -10, label: '광장 북서 벤치' },
    { node: 'P_NE', dx: -18, dy: -10, label: '광장 북동 벤치' },
    { node: 'P_SW', dx: 18,  dy: 10,  label: '광장 남서 벤치' },
    { node: 'P_SE', dx: -18, dy: 10,  label: '광장 남동 벤치' },
  ],
  eat: [
    { node: 'R_NW',    dx: 10,  dy: -12, label: '젤리 빵집 앞', lines: ['🥐 크루아상 냠냠!', '🍞 갓 구운 빵 최고!', '🧁 달콤해!'] },
    { node: 'OUT_E1',  dx: 12,  dy: -10, label: '24시 편의점 앞', lines: ['🍦 아이스크림 시원해!', '🍙 삼각김밥 냠냠!', '🧃 주스 한 잔!'] },
    { node: 'OUT_SE1', dx: 0,   dy: -8,  label: '달콤 카페 앞', lines: ['🍰 케이크 맛있다!', '🧋 버블티 꿀맛!'] },
  ],
  photo: [
    { node: 'P_S',  dx: 0,  dy: -18, label: '중앙 분수대', lines: ['📸 찰칵! 분수대 인생샷!', '✨ 하나 둘 셋 김치!'] },
    { node: 'R_N',  dx: -15, dy: 0,  label: '벚꽃길 포토존', lines: ['🌸 벚꽃이랑 찰칵!', '📸 꽃비 예쁘다!'] },
    { node: 'R_W',  dx: 0,  dy: -15, label: '우리반 학교 정문', lines: ['🏫 우리반 최고! 찰칵!', '✌️ 브이!'] },
  ],
  study: [
    { node: 'R_NE', dx: 0, dy: -12, label: '지혜 도서관 앞', lines: ['📖 재밌는 책 발견!', '📚 오늘 독서왕!'] },
    { node: 'R_E',  dx: 0, dy: -15, label: '젤리 중앙 은행 앞', lines: ['💰 젤리 저축 완료!', '🏦 부자 될 거야!'] },
  ],
  walkNodeIds: Object.keys(ROAD_NODES)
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

  const nodeIds = SPOTS.walkNodeIds
  students.forEach((s, i) => {
    const prev = existingMap.get(s.idx)
    if (prev) {
      prev.gender = s.gender
      prev.equipped = s.equipped
      prev.student_name = s.student_name
      next.push(prev)
      return
    }
    const startId = nodeIds[i % nodeIds.length]
    const start = ROAD_NODES[startId]
    const safePt = pushOutOfObstacles(start.x + (Math.random() - 0.5) * 18, start.y + (Math.random() - 0.5) * 14)
    next.push({
      idx: s.idx,
      student_name: s.student_name,
      student_number: s.student_number,
      gender: s.gender,
      equipped: s.equipped,
      currentNode: startId,
      path: [],
      x: safePt.x,
      y: safePt.y,
      targetX: safePt.x,
      targetY: safePt.y,
      facingLeft: false,
      direction: 'S',
      state: 'walk',
      stateTimer: 0.8 + Math.random() * 2.5,
      walkPhase: Math.random() * Math.PI * 2,
      walkFrame: 0,
      isMoving: false,
      sleeping: false,
      inDorm: false,
      bubble: '',
      buddyIdx: null,
      speed: 56 + Math.random() * 18,
    })
  })
  agents.value = next
}

const routeAgentTo = (agent, destNodeId, offsetX = 0, offsetY = 0) => {
  const nodePath = findPath(agent.currentNode || 'P_S', destNodeId)
  const waypoints = nodePath.slice(1).map((nid, idx, arr) => {
    const base = ROAD_NODES[nid]
    const isLast = idx === arr.length - 1
    const pt = pushOutOfObstacles(
      base.x + (isLast ? offsetX : (Math.random() - 0.5) * 12),
      base.y + (isLast ? offsetY : (Math.random() - 0.5) * 10)
    )
    return { nodeId: nid, x: pt.x, y: pt.y }
  })
  if (waypoints.length === 0) {
    const base = ROAD_NODES[destNodeId]
    const pt = pushOutOfObstacles(base.x + offsetX, base.y + offsetY)
    waypoints.push({ nodeId: destNodeId, x: pt.x, y: pt.y })
  }
  agent.path = waypoints
  agent.targetX = waypoints[0].x
  agent.targetY = waypoints[0].y
}

const assignNextBehavior = (agent, allAgents) => {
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
    routeAgentTo(agent, bench.node, bench.dx + (Math.random() - 0.5) * 12, bench.dy)
    agent.stateTimer = 5.5 + Math.random() * 4.5
    agent.bubble = pickRandom(['🪑 벤치에서 휴식~', '☁️ 날씨 좋다!', '🎵 잠깐 쉬자'])
    return
  }
  // 2) 20% 음식 먹기
  if (r < 0.40) {
    const spot = pickRandom(SPOTS.eat)
    agent.state = 'eat'
    routeAgentTo(agent, spot.node, spot.dx + (Math.random() - 0.5) * 16, spot.dy)
    agent.stateTimer = 4.5 + Math.random() * 3.5
    agent.bubble = pickRandom(spot.lines)
    if (Math.random() < 0.35) pushFeed(`${agent.student_name} 친구가 ${spot.label}에서 간식을 먹고 있어요!`)
    return
  }
  // 3) 18% 사진 찍기 (분수대/벚꽃/학교)
  if (r < 0.58) {
    const spot = pickRandom(SPOTS.photo)
    agent.state = 'photo'
    routeAgentTo(agent, spot.node, spot.dx + (Math.random() - 0.5) * 20, spot.dy)
    agent.stateTimer = 4 + Math.random() * 3
    agent.bubble = pickRandom(spot.lines)
    agent._flashed = false
    return
  }
  // 4) 17% 친구끼리 같이 다니기 (같은 도로 경로로 나란히 이동!)
  if (r < 0.75) {
    const candidates = allAgents.filter(a => a.idx !== agent.idx && !a.buddyIdx && a.state === 'walk')
    if (candidates.length > 0) {
      const buddy = pickRandom(candidates)
      const destId = pickRandom(SPOTS.walkNodeIds)
      agent.state = 'buddy'
      buddy.state = 'buddy'
      agent.buddyIdx = buddy.idx
      buddy.buddyIdx = agent.idx
      routeAgentTo(agent, destId, -22, 0)
      routeAgentTo(buddy, destId, 22, 6)
      agent.stateTimer = 6 + Math.random() * 4
      buddy.stateTimer = agent.stateTimer
      agent.bubble = `💬 ${buddy.student_name}야 같이 가자!`
      buddy.bubble = '😊 응! 재밌겠다!'
      if (Math.random() < 0.4) pushFeed(`${agent.student_name}·${buddy.student_name} 친구가 함께 도로를 산책 중이에요!`)
      return
    }
  }
  // 5) 12% 도서관 독서 / 은행 저축
  if (r < 0.87) {
    const spot = pickRandom(SPOTS.study)
    agent.state = 'study'
    routeAgentTo(agent, spot.node, spot.dx + (Math.random() - 0.5) * 16, spot.dy)
    agent.stateTimer = 4.5 + Math.random() * 3.5
    agent.bubble = pickRandom(spot.lines)
    return
  }
  // 6) 일반 도로/광장 산책
  const destId = pickRandom(SPOTS.walkNodeIds)
  agent.state = 'walk'
  routeAgentTo(agent, destId, (Math.random() - 0.5) * 22, (Math.random() - 0.5) * 14)
  agent.stateTimer = 3.5 + Math.random() * 3.5
  agent.bubble = Math.random() < 0.25 ? pickRandom(['🚶 우리반 도시 최고!', '✨ 반짝반짝!', '🌿 산책 중~']) : ''
}

const tick = (ts) => {
  if (!lastTs) lastTs = ts
  const dt = Math.min((ts - lastTs) / 1000, 0.08)
  lastTs = ts

  // 낮/밤 시간 흐름 (현실 1초 = 게임 14분)
  if (!isTimePaused.value) {
    gameMinutes.value = (gameMinutes.value + dt * 14) % 1440
  }

  const nightNow = isNight.value
  const dormReady = isDormBuilt.value
  const isEmptyWorld = viewMode.value === 'empty'

  const list = agents.value
  for (let i = 0; i < list.length; i++) {
    const a = list[i]

    // 🌙 밤 시간대 행동 전환
    if (nightNow) {
      if (dormReady) {
        // 기숙사 완공 시: 기숙사 입구(OUT_SW1)로 귀가하여 취침
        a.sleeping = false
        if (!a.inDorm && a.state !== 'go_dorm') {
          a.state = 'go_dorm'
          a.bubble = '🌙 기숙사로 가자~'
          routeAgentTo(a, 'OUT_SW1', (Math.random() - 0.5) * 20, (Math.random() - 0.5) * 12)
        }
      } else {
        // 기숙사 미건설 시: 침낭 펼치고 야외 취침!
        a.inDorm = false
        if (!a.sleeping) {
          a.sleeping = true
          a.isMoving = false
          a.walkFrame = 0
          a.direction = 'S'
          a.path = []
          a.targetX = a.x
          a.targetY = a.y
          a.state = 'sleep_bag'
          a.bubble = '💤 침낭에서 꿀잠...'
        }
        continue
      }
    } else {
      // ☀️ 아침 기상!
      if (a.inDorm || a.sleeping || a.state === 'go_dorm' || a.state === 'sleep_bag') {
        a.inDorm = false
        a.sleeping = false
        a.state = 'walk'
        a.stateTimer = 0.2 + Math.random() * 1.2
        a.bubble = '☀️ 좋은 아침!'
      }
    }

    if (a.inDorm) continue

    const dx = a.targetX - a.x
    const dy = a.targetY - a.y
    const dist = Math.hypot(dx, dy)

    if (dist > 4) {
      const step = Math.min(dist, a.speed * dt)
      let nx = a.x + (dx / dist) * step
      let ny = a.y + (dy / dist) * step
      if (!isEmptyWorld) {
        const safe = pushOutOfObstacles(nx, ny)
        nx = safe.x
        ny = safe.y
      }
      a.x = nx
      a.y = ny

      // 이동 방향에 맞춰 4방향(S/N/E/W) 걷기 모션 자동 선택 (side 스프라이트는 기본 왼쪽 향함)
      if (Math.abs(dx) > Math.abs(dy) * 1.15) {
        a.direction = 'E'
        a.facingLeft = dx > 0
      } else if (dy < 0) {
        a.direction = 'N'
        a.facingLeft = false
      } else {
        a.direction = 'S'
        a.facingLeft = dx < 0
      }

      a.walkPhase += dt * 9.5
      const beat = Math.floor(a.walkPhase) % 4
      a.walkFrame = beat === 0 ? 1 : beat === 2 ? 2 : 0
      a.isMoving = true
    } else if (a.path && a.path.length > 0) {
      const reached = a.path.shift()
      if (reached?.nodeId) a.currentNode = reached.nodeId
      if (a.path.length > 0) {
        a.targetX = a.path[0].x
        a.targetY = a.path[0].y
      } else {
        a.isMoving = false
        a.walkFrame = 0
        a.direction = 'S'
        if (a.state === 'go_dorm') {
          a.inDorm = true
          a.bubble = ''
        }
      }
    } else {
      a.isMoving = false
      a.walkFrame = 0
      a.direction = 'S'
      if (a.state === 'go_dorm') {
        a.inDorm = true
        a.bubble = ''
        continue
      }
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
      <!-- 1. 배경: 전체 완성 도시 OR 건물 전체 없는 빈 초원 버전 -->
      <img
        v-if="viewMode !== 'empty'"
        src="/city/jelly_city_full.jpg"
        alt="젤리 학급 도시"
        class="pixel-art absolute inset-0 w-full h-full object-cover pointer-events-none"
      />
      <div
        v-else
        class="absolute inset-0 pointer-events-none"
        style="background: radial-gradient(circle at 50% 45%, #86d96a 0%, #5fb84e 65%, #46963c 100%);"
      >
        <!-- 빈 땅 아이소메트릭 잔디 격자 패턴 -->
        <div
          class="absolute inset-0 opacity-20"
          style="background-image: linear-gradient(30deg, #ffffff 1px, transparent 1px), linear-gradient(150deg, #ffffff 1px, transparent 1px); background-size: 64px 37px;"
        ></div>
        <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 text-center bg-black/25 backdrop-blur-sm px-8 py-4 rounded-3xl border-2 border-dashed border-white/50 text-white">
          <p class="text-2xl font-black">🌱 빈 땅 (건물 건설 전)</p>
          <p class="text-sm font-bold opacity-85 mt-1">실물 QR 카드를 스캔해 우리 반의 첫 도로와 기숙사·건물을 지어보세요!</p>
        </div>
      </div>

      <!-- 1-B. 낮/노을/밤 시간대 오버레이 + 야간 별빛 & 가로등 불빛 -->
      <div
        class="absolute inset-0 pointer-events-none transition-colors duration-1000 z-[1400]"
        :style="{
          backgroundColor:
            timePhase === 'night' ? 'rgba(10, 18, 54, 0.55)' :
            timePhase === 'sunset' ? 'rgba(255, 118, 46, 0.24)' :
            timePhase === 'dawn' ? 'rgba(255, 195, 130, 0.14)' : 'rgba(0,0,0,0)'
        }"
      >
        <!-- 야간 가로등 & 광장 따뜻한 불빛 글로우 -->
        <template v-if="isNight && viewMode !== 'empty'">
          <div
            v-for="(lp, li) in [
              { x: 755, y: 465 }, { x: 1165, y: 465 }, { x: 755, y: 635 }, { x: 1165, y: 635 },
              { x: 960, y: 525 }, { x: 430, y: 360 }, { x: 785, y: 210 }, { x: 1555, y: 380 },
              { x: 270, y: 740 }
            ]"
            :key="li"
            class="absolute w-36 h-36 rounded-full bg-amber-300/35 blur-2xl"
            :style="{ left: (lp.x - 72) + 'px', top: (lp.y - 72) + 'px' }"
          ></div>
        </template>
      </div>

      <!-- 2. 건물 인터랙션 핫스팟 & 기숙사/미완공 배지 -->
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
        <!-- 빈 땅 모드: 부지 점선 표시 -->
        <div
          v-if="viewMode === 'empty'"
          class="w-full h-full rounded-3xl border-2 border-dashed border-white/45 bg-black/15 flex flex-col items-center justify-center text-white/90 p-2 text-center"
        >
          <span class="text-xs font-black">{{ lm.name }} 부지</span>
        </div>

        <!-- 실제 건설 현황 모드 또는 기숙사 미완공 표시 -->
        <div
          v-else-if="(viewMode === 'live' && getBuildingStage(lm) < lm.maxStage) || (lm.kind === 'dorm' && !isDormBuilt)"
          class="w-full h-full rounded-3xl border-4 border-dashed border-amber-400/90 bg-slate-900/55 backdrop-blur-[2px] flex flex-col items-center justify-center text-white p-3 text-center"
        >
          <span class="text-2xl mb-1">{{ lm.kind === 'dorm' ? '⛺' : (getBuildingStage(lm) === 0 ? '🚧' : '🏗️') }}</span>
          <p class="text-base font-black leading-tight">{{ lm.name }}</p>
          <p class="text-xs font-bold text-amber-300 mt-1">
            {{ lm.kind === 'dorm' && !isDormBuilt ? '미완공 (밤에 침낭 취침)' : `${getBuildingStage(lm)} / ${lm.maxStage} 단계` }}
          </p>
        </div>

        <!-- 우리반 기숙사 상시 팻말 + 야간 취침 인원 표시 -->
        <div
          v-if="lm.kind === 'dorm' && isDormBuilt && viewMode !== 'empty'"
          class="absolute -top-6 left-1/2 -translate-x-1/2 whitespace-nowrap px-3 py-1 rounded-full text-xs font-black shadow-lg border"
          :class="isNight ? 'bg-indigo-900/95 text-amber-200 border-amber-300/60 animate-pulse' : 'bg-emerald-700/90 text-white border-emerald-200/60'"
        >
          {{ isNight ? `🏠 우리반 기숙사 · 💤 ${dormSleepingCount}명 취침 중` : '🏠 우리반 기숙사' }}
        </div>

        <!-- 호버 시 건물 이름표 -->
        <div
          class="opacity-0 group-hover:opacity-100 transition-opacity absolute -top-8 left-1/2 -translate-x-1/2 whitespace-nowrap bg-slate-900/90 text-white text-xs font-black px-3 py-1 rounded-full shadow-lg border border-white/20 pointer-events-none"
        >
          {{ lm.name }} ({{ viewMode === 'empty' ? 0 : getBuildingStage(lm) }}/{{ lm.maxStage }}단계 · 클릭해 기여자 보기)
        </div>
      </div>

      <!-- 3. 살아 움직이는 학생 픽셀 아바타들 (기숙사 취침 시 내부로 입장) -->
      <div
        v-for="agent in agents"
        :key="agent.idx"
        v-show="!agent.inDorm"
        class="absolute pointer-events-none"
        :style="{
          left: agent.x + 'px',
          top: agent.y + 'px',
          transform: 'translate(-50%, -88%)',
          zIndex: Math.floor(agent.y)
        }"
      >
        <!-- 말풍선 -->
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

        <!-- 픽셀 아바타 본체 (4방향 걷기 프레임 + 침낭 모션 + 좌우 반전) -->
        <div
          class="relative"
          :style="{
            transform: agent.sleeping
              ? 'translateY(14px)'
              : `translateY(${agent.isMoving ? -Math.abs(Math.sin(agent.walkPhase)) * 5 : (agent.state === 'sit' ? 6 : 0)}px) rotate(${agent.isMoving ? Math.sin(agent.walkPhase) * 3 : 0}deg) scaleX(${agent.facingLeft ? -1 : 1})`
          }"
        >
          <div class="w-[74px] h-[74px] relative">
            <AvatarCanvas
              :gender="agent.gender"
              :equipped="agent.equipped"
              :walk-frame="agent.walkFrame"
              :direction="agent.direction"
              :sleeping="agent.sleeping"
              size="sm"
              class="!w-full !h-full"
            />
          </div>
          <!-- 발밑 그림자 -->
          <div
            v-if="!agent.sleeping"
            class="h-2.5 bg-black/30 rounded-full blur-[2px] mx-auto -mt-2 transition-all"
            :style="{ width: agent.isMoving ? '34px' : '42px' }"
          ></div>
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
            <h1 class="text-2xl font-black tracking-tight mt-0.5 flex items-center gap-2">
              <span>우리반 젤리 시티</span>
              <span class="text-xs font-black px-2.5 py-0.5 rounded-full bg-white/15 text-amber-200 border border-white/20">
                {{ timeBadgeLabel }}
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

      <!-- 6. 상단 우측 컨트롤 바 (도시 버전 선택 + 낮/밤 + 기숙사 토글) -->
      <div class="absolute top-6 right-6 z-[2000] flex items-center gap-2">
        <div v-if="showHud" class="flex flex-wrap items-center gap-1.5 bg-slate-900/85 backdrop-blur-md p-2 rounded-2xl border border-white/15 shadow-2xl">
          <!-- 도시 버전 3단 선택 -->
          <div class="flex bg-white/10 p-0.5 rounded-xl">
            <button
              @click="viewMode = 'completed'"
              class="px-3 py-1.5 rounded-lg text-xs font-black transition-all"
              :class="viewMode === 'completed' ? 'bg-amber-400 text-amber-950' : 'text-white/75 hover:text-white'"
            >🏙️ 완성 도시</button>
            <button
              @click="viewMode = 'live'"
              class="px-3 py-1.5 rounded-lg text-xs font-black transition-all"
              :class="viewMode === 'live' ? 'bg-sky-500 text-white' : 'text-white/75 hover:text-white'"
            >🏗️ QR 건설중</button>
            <button
              @click="viewMode = 'empty'"
              class="px-3 py-1.5 rounded-lg text-xs font-black transition-all"
              :class="viewMode === 'empty' ? 'bg-emerald-500 text-white' : 'text-white/75 hover:text-white'"
            >🌱 건물 없음</button>
          </div>

          <!-- 기숙사 ON/OFF (침낭 시연용) -->
          <button
            v-if="viewMode === 'completed'"
            @click="dormOverride = !dormOverride"
            class="px-3 py-2 rounded-xl text-xs font-black transition-all"
            :class="dormOverride ? 'bg-emerald-600/80 text-white' : 'bg-rose-500/90 text-white'"
          >
            {{ dormOverride ? '🏠 기숙사 있음' : '⛺ 기숙사 없음' }}
          </button>

          <!-- 낮/밤 전환 -->
          <button
            @click="jumpDayNight"
            class="px-3 py-2 rounded-xl text-xs font-black bg-indigo-500 hover:bg-indigo-400 text-white transition-all"
          >
            {{ isNight ? '☀️ 낮으로' : '🌙 밤으로' }}
          </button>

          <button
            @click="isScanModalOpen = true"
            class="px-3 py-2 rounded-xl text-xs font-black bg-emerald-500 hover:bg-emerald-400 text-white transition-all"
          >
            + QR 건설
          </button>
          <button
            @click="openPrint150"
            class="px-3 py-2 rounded-xl text-xs font-black bg-purple-500 hover:bg-purple-400 text-white transition-all"
          >
            🖨️ 150장
          </button>
          <button
            @click="toggleFullscreen"
            class="px-3 py-2 rounded-xl text-xs font-black bg-white/10 hover:bg-white/20 text-white transition-all"
          >
            {{ isFullscreen ? '창모드' : '전체화면' }}
          </button>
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
