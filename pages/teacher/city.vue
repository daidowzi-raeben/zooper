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

// 3배 넓은 아이소메트릭 월드 (22x22 그리드, 4800x2700 월드)
const GRID_SIZE = 22
const WORLD_W = 4800
const WORLD_H = 2700
const ORIGIN_X = WORLD_W / 2
const ORIGIN_Y = 340
const TILE_W = 180
const TILE_H = 90

const isoToScreen = (col, row) => ({
  x: ORIGIN_X + (col - row) * (TILE_W / 2),
  y: ORIGIN_Y + (col + row) * (TILE_H / 2),
})

// Camera (Zoom + Pan + Student Follow)
const viewportEl = ref(null)
const camX = ref(ORIGIN_X)
const camY = ref(ORIGIN_Y + 10.5 * TILE_H)
const zoom = ref(0.58) // 0.38 (전체 조감) ~ 2.2 (학생 클로즈업)
const targetZoom = ref(0.58)
const followStudentIdx = ref(null)
const isDragging = ref(false)
let dragStartX = 0
let dragStartY = 0
let dragCamStartX = 0
let dragCamStartY = 0

// View & Time Controls
const viewMode = ref('completed') // 'completed' | 'live' | 'empty'
const dormOverride = ref(true)
const showHud = ref(true)
const showStudentPanel = ref(true)
const isFullscreen = ref(false)
const gameMinutes = ref(10 * 60) // 10:00 시작
const isTimePaused = ref(false)

// Modals
const isBuildingModalOpen = ref(false)
const selectedBuilding = ref(null)
const isScanModalOpen = ref(false)
const scanQrCode = ref('')
const scanStudentIdx = ref(null)
const isScanningSubmit = ref(false)

// Activity Feed & Photo Flashes
const activityFeed = ref([])
const photoFlashes = ref([])

// Time Computeds
const formattedTime = computed(() => {
  const total = Math.floor(gameMinutes.value) % 1440
  return `${String(Math.floor(total / 60)).padStart(2, '0')}:${String(total % 60).padStart(2, '0')}`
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

const placementMap = computed(() => {
  const m = {}
  for (const p of cityData.value?.placements || []) {
    m[p.slot_code] = p
  }
  return m
})

const isDormBuilt = computed(() => {
  if (viewMode.value === 'empty') return false
  if (viewMode.value === 'completed') return dormOverride.value
  const p = placementMap.value['bld_house_1']
  return p ? Number(p.current_stage) >= Number(p.max_stage) : false
})

// ---------------------------------------------------------------------------
// 22x22 아이소메트릭 도시 맵 생성 (고정 아바타 0명! 100% 블렌더 픽셀 타일)
// ---------------------------------------------------------------------------
// 도로: col === 6 || col === 15 || row === 6 || row === 15
// 광장: col 7..14 && row 7..14 (중앙 10..11, 10..11은 분수대 장애물)
const BUILDINGS = [
  // 대형 랜드마크 (5단계)
  { code: 'school',     slot: 'bld_school',     name: '우리반 학교 본관', col: 3,  row: 3,  maxStage: 5, cardStart: 110, scale: 1.55, kind: 'study', entry: [6, 3] },
  { code: 'bank',       slot: 'bld_bank',       name: '젤리 중앙 은행',   col: 18, row: 4,  maxStage: 5, cardStart: 115, scale: 1.50, kind: 'bank',  entry: [15, 4] },
  { code: 'hall',       slot: 'bld_hall',       name: '학급 회관',       col: 18, row: 17, maxStage: 5, cardStart: 120, scale: 1.50, kind: 'study', entry: [15, 17] },
  { code: 'plaza',      slot: 'bld_plaza',      name: '중앙 분수 광장',   col: 10, row: 10, maxStage: 5, cardStart: 125, scale: 1.45, kind: 'photo', entry: [10, 12] },
  // 중형 시설 (4단계)
  { code: 'bakery',     slot: 'bld_bakery',     name: '젤리 빵집',       col: 3,  row: 9,  maxStage: 4, cardStart: 86,  scale: 1.32, kind: 'eat',   entry: [6, 9] },
  { code: 'library',    slot: 'bld_library',    name: '지혜 도서관',     col: 9,  row: 3,  maxStage: 4, cardStart: 90,  scale: 1.32, kind: 'study', entry: [9, 6] },
  { code: 'store',      slot: 'bld_store',      name: '24시 편의점',     col: 18, row: 10, maxStage: 4, cardStart: 94,  scale: 1.30, kind: 'eat',   entry: [15, 10] },
  { code: 'stationery', slot: 'bld_stationery', name: '문구점',          col: 18, row: 13, maxStage: 4, cardStart: 98,  scale: 1.25, kind: 'eat',   entry: [15, 13] },
  { code: 'cafe',       slot: 'bld_cafe',       name: '달콤 카페',       col: 13, row: 18, maxStage: 4, cardStart: 102, scale: 1.30, kind: 'eat',   entry: [13, 15] },
  { code: 'clinic',     slot: 'bld_clinic',     name: '튼튼 보건소',     col: 13, row: 3,  maxStage: 4, cardStart: 106, scale: 1.28, kind: 'study', entry: [13, 6] },
  // 소형 건물 & 기숙사 (3단계)
  { code: 'house_1',    slot: 'bld_house_1',    name: '우리반 기숙사',   col: 3,  row: 18, maxStage: 3, cardStart: 71,  scale: 1.42, kind: 'dorm',  entry: [6, 18] },
  { code: 'house_2',    slot: 'bld_house_2',    name: '파란 지붕 집',     col: 8,  row: 18, maxStage: 3, cardStart: 74,  scale: 1.22, kind: 'home',  entry: [8, 15] },
  { code: 'house_3',    slot: 'bld_house_3',    name: '꽃담 주택',       col: 3,  row: 13, maxStage: 3, cardStart: 77,  scale: 1.22, kind: 'home',  entry: [6, 13] },
  { code: 'craft_shop', slot: 'bld_craft_shop', name: '작은 공방',       col: 18, row: 7,  maxStage: 3, cardStart: 80,  scale: 1.22, kind: 'home',  entry: [15, 7] },
  { code: 'greenhouse', slot: 'bld_greenhouse', name: '유리 온실',       col: 10, row: 18, maxStage: 3, cardStart: 83,  scale: 1.24, kind: 'photo', entry: [10, 15] },
]

// 조경 & 특수 랜드마크 소품 (블렌더 픽셀 카드 직접 배치)
const PROPS = [
  // 광장 벤치 4곳 (앉기 상호작용 대상)
  { col: 8,  row: 8,  card: 57, kind: 'bench', label: '광장 북서 벤치', entry: [8, 9] },
  { col: 13, row: 8,  card: 57, kind: 'bench', label: '광장 북동 벤치', entry: [13, 9] },
  { col: 8,  row: 13, card: 57, kind: 'bench', label: '광장 남서 벤치', entry: [8, 12] },
  { col: 13, row: 13, card: 57, kind: 'bench', label: '광장 남동 벤치', entry: [13, 12] },
  // 광장 가로등 4곳 (밤 불빛!)
  { col: 7,  row: 7,  card: 56, kind: 'lamp' },
  { col: 14, row: 7,  card: 56, kind: 'lamp' },
  { col: 7,  row: 14, card: 56, kind: 'lamp' },
  { col: 14, row: 14, card: 56, kind: 'lamp' },
  // 광장 벚꽃 & 황금 정원
  { col: 10, row: 7,  card: 67, kind: 'garden' },
  { col: 10, row: 14, card: 68, kind: 'garden' },
  { col: 7,  row: 10, card: 55, kind: 'tree' },
  { col: 14, row: 10, card: 55, kind: 'tree' },
  // 특수 랜드마크
  { col: 11, row: 10, card: 147, kind: 'landmark' }, // 황금 동상
  { col: 10, row: 11, card: 145, kind: 'photo', label: '하트 포토존', entry: [9, 11] },
  { col: 11, row: 13, card: 149, kind: 'landmark' }, // 하늘 풍선
  { col: 5,  row: 3,  card: 55, kind: 'tree' },      // 학교 옆 벚꽃
  { col: 5,  row: 8,  card: 31, kind: 'flower' },    // 빵집 꽃밭
  { col: 5,  row: 17, card: 33, kind: 'flower' },    // 기숙사 해바라기
  { col: 16, row: 3,  card: 55, kind: 'tree' },      // 은행 옆 벚꽃
  { col: 16, row: 16, card: 32, kind: 'flower' },    // 회관 장미 화단
  { col: 1,  row: 5,  card: 35, kind: 'tree' },
  { col: 1,  row: 11, card: 36, kind: 'tree' },
  { col: 1,  row: 16, card: 55, kind: 'tree' },
  { col: 20, row: 5,  card: 36, kind: 'tree' },
  { col: 20, row: 12, card: 55, kind: 'tree' },
  { col: 20, row: 18, card: 35, kind: 'tree' },
  { col: 7,  row: 1,  card: 35, kind: 'tree' },
  { col: 15, row: 1,  card: 55, kind: 'tree' },
  { col: 7,  row: 20, card: 32, kind: 'flower' },
  { col: 16, row: 20, card: 31, kind: 'flower' },
]

// 지면 타일 + 보행 가능 격자 계산
const blockedSet = new Set()
for (const b of BUILDINGS) {
  for (let dc = -1; dc <= 1; dc++) {
    for (let dr = -1; dr <= 1; dr++) {
      // 도로(6, 15)는 절대 막지 않음
      const cc = b.col + dc
      const rr = b.row + dr
      if (cc !== 6 && cc !== 15 && rr !== 6 && rr !== 15) {
        blockedSet.add(`${cc},${rr}`)
      }
    }
  }
}
for (const p of PROPS) {
  blockedSet.add(`${p.col},${p.row}`)
}

const isRoadTile = (c, r) => c === 6 || c === 15 || r === 6 || r === 15
const isPlazaTile = (c, r) => c >= 7 && c <= 14 && r >= 7 && r <= 14
const isWalkable = (c, r) => {
  if (c < 1 || c >= GRID_SIZE - 1 || r < 1 || r >= GRID_SIZE - 1) return false
  if (viewMode.value === 'empty') return true
  if (blockedSet.has(`${c},${r}`)) return false
  return isRoadTile(c, r) || isPlazaTile(c, r)
}

// 지면 타일 배열 (도로 + 광장만 블렌더 타일 이미지 렌더링, 나머지 초록 잔디 배경으로 60fps 최적화!)
const groundTiles = computed(() => {
  if (viewMode.value === 'empty') return []
  const arr = []
  for (let r = 1; r < GRID_SIZE - 1; r++) {
    for (let c = 1; c < GRID_SIZE - 1; c++) {
      const road = isRoadTile(c, r)
      const plaza = isPlazaTile(c, r)
      if (!road && !plaza) continue
      const pos = isoToScreen(c, r)
      let card = 29
      if (road) {
        const isInter = (c === 6 || c === 15) && (r === 6 || r === 15)
        const isCross = ((c === 6 || c === 15) && (r === 10 || r === 11)) || ((r === 6 || r === 15) && (c === 10 || c === 11))
        if (isInter) card = 4
        else if (isCross) card = 23
        else if (c === 6 || c === 15) card = 1
        else card = 2
      } else {
        card = (c + r) % 2 === 0 ? 29 : 30
      }
      arr.push({
        key: `${c}_${r}`,
        x: pos.x,
        y: pos.y,
        src: `/city_cards/card_${String(card).padStart(3, '0')}.png`,
        z: Math.floor(pos.y) - 500
      })
    }
  }
  return arr
})

// 보행 가능 타일 목록
const walkableList = []
for (let r = 2; r < GRID_SIZE - 2; r++) {
  for (let c = 2; c < GRID_SIZE - 2; c++) {
    if (!blockedSet.has(`${c},${r}`) && (isRoadTile(c, r) || isPlazaTile(c, r))) {
      walkableList.push([c, r])
    }
  }
}

// 격자 BFS 최단경로 (오브젝트 100% 회피!)
const findGridPath = (sc, sr, ec, er) => {
  if (sc === ec && sr === er) return [[ec, er]]
  const startKey = `${sc},${sr}`
  const endKey = `${ec},${er}`
  const q = [[sc, sr]]
  const parent = new Map([[startKey, null]])
  const dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]]

  while (q.length > 0) {
    const [cc, cr] = q.shift()
    for (const [dc, dr] of dirs) {
      const nc = cc + dc
      const nr = cr + dr
      const nk = `${nc},${nr}`
      if (parent.has(nk)) continue
      if (!isWalkable(nc, nr) && nk !== endKey) continue
      parent.set(nk, [cc, cr])
      if (nk === endKey) {
        const path = []
        let cur = [nc, nr]
        while (cur) {
          path.push(cur)
          cur = parent.get(`${cur[0]},${cur[1]}`)
        }
        return path.reverse()
      }
      q.push([nc, nr])
    }
  }
  return [[ec, er]]
}

// ---------------------------------------------------------------------------
// 학생 아바타 AI (4방향 걷기 + 벤치 + 간식 + 친구 동행 + 사진 + 기숙사/침낭)
// ---------------------------------------------------------------------------
const agents = ref([])
const dormSleepingCount = computed(() => agents.value.filter(a => a.inDorm).length)
const followedAgent = computed(() => agents.value.find(a => a.idx === followStudentIdx.value) || null)

let rafId = null
let lastTs = 0
let pollTimer = null

const pickRandom = (arr) => arr[Math.floor(Math.random() * arr.length)]
const pushFeed = (text) => {
  const now = new Date()
  const hhmm = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`
  activityFeed.value.unshift({ id: Date.now() + Math.random(), time: hhmm, text })
  if (activityFeed.value.length > 8) activityFeed.value.pop()
}
const triggerFlash = (x, y) => {
  const id = Date.now() + Math.random()
  photoFlashes.value.push({ id, x, y })
  setTimeout(() => { photoFlashes.value = photoFlashes.value.filter(f => f.id !== id) }, 550)
}

const initAgents = (students) => {
  if (!students || students.length === 0) return
  const existing = new Map(agents.value.map(a => [a.idx, a]))
  const next = []
  students.forEach((s, i) => {
    const prev = existing.get(s.idx)
    if (prev) {
      prev.gender = s.gender
      prev.equipped = s.equipped
      prev.student_name = s.student_name
      next.push(prev)
      return
    }
    const [sc, sr] = walkableList[i % walkableList.length]
    const pt = isoToScreen(sc, sr)
    next.push({
      idx: s.idx,
      student_name: s.student_name,
      student_number: s.student_number,
      gender: s.gender,
      equipped: s.equipped,
      col: sc,
      row: sr,
      x: pt.x,
      y: pt.y,
      targetX: pt.x,
      targetY: pt.y,
      path: [],
      direction: 'S',
      facingLeft: false,
      walkPhase: Math.random() * Math.PI * 2,
      walkFrame: 0,
      isMoving: false,
      sleeping: false,
      inDorm: false,
      state: 'walk',
      stateTimer: 0.6 + Math.random() * 2.5,
      bubble: '',
      buddyIdx: null,
      speed: 82 + Math.random() * 24,
    })
  })
  agents.value = next
}

const routeToTile = (agent, tc, tr) => {
  const gridPath = findGridPath(agent.col, agent.row, tc, tr)
  const wps = gridPath.slice(1).map(([c, r]) => {
    const p = isoToScreen(c, r)
    return { col: c, row: r, x: p.x, y: p.y }
  })
  if (wps.length === 0) {
    const p = isoToScreen(tc, tr)
    wps.push({ col: tc, row: tr, x: p.x, y: p.y })
  }
  agent.path = wps
  agent.targetX = wps[0].x
  agent.targetY = wps[0].y
}

const assignNextBehavior = (agent, allAgents) => {
  if (agent.buddyIdx) {
    const old = allAgents.find(a => a.idx === agent.buddyIdx)
    if (old && old.buddyIdx === agent.idx) old.buddyIdx = null
    agent.buddyIdx = null
  }

  const r = Math.random()
  if (r < 0.20) {
    const bench = pickRandom(PROPS.filter(p => p.kind === 'bench'))
    agent.state = 'sit'
    routeToTile(agent, bench.entry[0], bench.entry[1])
    agent.stateTimer = 5 + Math.random() * 4
    agent.bubble = pickRandom(['🪑 벤치에서 휴식~', '☁️ 날씨 좋다!', '🎵 잠깐 쉬자'])
    return
  }
  if (r < 0.40) {
    const eatBld = pickRandom(BUILDINGS.filter(b => b.kind === 'eat'))
    agent.state = 'eat'
    routeToTile(agent, eatBld.entry[0], eatBld.entry[1])
    agent.stateTimer = 4.5 + Math.random() * 3.5
    agent.bubble = pickRandom(['🥐 갓 구운 빵 냠냠!', '🍦 아이스크림 시원해!', '🧋 달콤해!'])
    if (Math.random() < 0.35) pushFeed(`${agent.student_name} 친구가 ${eatBld.name}에서 간식을 먹고 있어요!`)
    return
  }
  if (r < 0.58) {
    const photoTarget = pickRandom([
      { entry: [10, 12], label: '중앙 분수대' },
      { entry: [9, 11], label: '하트 포토존' },
      { entry: [6, 3], label: '우리반 학교 앞' },
    ])
    agent.state = 'photo'
    routeToTile(agent, photoTarget.entry[0], photoTarget.entry[1])
    agent.stateTimer = 4 + Math.random() * 3
    agent.bubble = pickRandom(['📸 찰칵! 인생샷!', '✨ 하나 둘 셋 김치!', '✌️ 브이!'])
    agent._flashed = false
    return
  }
  if (r < 0.75) {
    const cands = allAgents.filter(a => a.idx !== agent.idx && !a.buddyIdx && a.state === 'walk' && !a.inDorm && !a.sleeping)
    if (cands.length > 0) {
      const buddy = pickRandom(cands)
      const [dc, dr] = pickRandom(walkableList)
      agent.state = 'buddy'
      buddy.state = 'buddy'
      agent.buddyIdx = buddy.idx
      buddy.buddyIdx = agent.idx
      routeToTile(agent, dc, dr)
      routeToTile(buddy, dc, dr)
      agent.stateTimer = 5.5 + Math.random() * 3.5
      buddy.stateTimer = agent.stateTimer
      agent.bubble = `💬 ${buddy.student_name}야 같이 가자!`
      buddy.bubble = '😊 응! 재밌겠다!'
      if (Math.random() < 0.4) pushFeed(`${agent.student_name}·${buddy.student_name} 친구가 함께 도시를 산책 중이에요!`)
      return
    }
  }
  if (r < 0.87) {
    const sb = pickRandom(BUILDINGS.filter(b => b.kind === 'study' || b.kind === 'bank'))
    agent.state = 'study'
    routeToTile(agent, sb.entry[0], sb.entry[1])
    agent.stateTimer = 4.5 + Math.random() * 3.5
    agent.bubble = sb.kind === 'bank' ? '💰 젤리 저축 완료!' : '📖 오늘의 독서왕!'
    return
  }
  const [dc, dr] = pickRandom(walkableList)
  agent.state = 'walk'
  routeToTile(agent, dc, dr)
  agent.stateTimer = 3 + Math.random() * 3
  agent.bubble = Math.random() < 0.22 ? pickRandom(['🚶 우리반 대도시 최고!', '✨ 신난다!', '🌿 산책 중~']) : ''
}

const tick = (ts) => {
  if (!lastTs) lastTs = ts
  const dt = Math.min((ts - lastTs) / 1000, 0.08)
  lastTs = ts

  if (!isTimePaused.value) {
    gameMinutes.value = (gameMinutes.value + dt * 14) % 1440
  }

  const nightNow = isNight.value
  const dormReady = isDormBuilt.value
  const list = agents.value

  for (let i = 0; i < list.length; i++) {
    const a = list[i]
    if (nightNow) {
      if (dormReady) {
        a.sleeping = false
        if (!a.inDorm && a.state !== 'go_dorm') {
          a.state = 'go_dorm'
          a.bubble = '🌙 기숙사로 가자~'
          routeToTile(a, 6, 18)
        }
      } else {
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
    } else if (a.inDorm || a.sleeping || a.state === 'go_dorm' || a.state === 'sleep_bag') {
      a.inDorm = false
      a.sleeping = false
      a.state = 'walk'
      a.stateTimer = 0.2 + Math.random() * 1.2
      a.bubble = '☀️ 좋은 아침!'
    }

    if (a.inDorm) continue

    const dx = a.targetX - a.x
    const dy = a.targetY - a.y
    const dist = Math.hypot(dx, dy)

    if (dist > 4) {
      const step = Math.min(dist, a.speed * dt)
      a.x += (dx / dist) * step
      a.y += (dy / dist) * step

      // 스마트팜 표준 아이소메트릭 4대각선(SE/SW/NE/NW) + 8프레임 부드러운 걷기 사이클
      if (dy < 0) {
        a.direction = dx >= 0 ? 'NE' : 'NW'
        a.facingLeft = dx < 0
      } else {
        a.direction = dx >= 0 ? 'SE' : 'SW'
        a.facingLeft = dx < 0
      }

      a.walkPhase += dt * 11.5
      a.walkFrame = Math.floor(a.walkPhase) % 8
      a.isMoving = true
    } else if (a.path && a.path.length > 0) {
      const reached = a.path.shift()
      if (reached) {
        a.col = reached.col
        a.row = reached.row
      }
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
        triggerFlash(a.x, a.y - 38)
        if (Math.random() < 0.5) pushFeed(`📸 ${a.student_name} 친구가 명소에서 기념사진을 찍었어요!`)
      }
      a.stateTimer -= dt
      if (a.stateTimer <= 0) {
        assignNextBehavior(a, list)
      }
    }
  }

  // 부드러운 카메라 줌 & 학생 포커싱 팔로우
  zoom.value += (targetZoom.value - zoom.value) * Math.min(1, dt * 8)
  if (followStudentIdx.value) {
    const target = list.find(a => a.idx === followStudentIdx.value)
    if (target) {
      const fx = target.inDorm ? isoToScreen(3, 18).x : target.x
      const fy = target.inDorm ? isoToScreen(3, 18).y : target.y - 25
      camX.value += (fx - camX.value) * Math.min(1, dt * 6)
      camY.value += (fy - camY.value) * Math.min(1, dt * 6)
    }
  }

  rafId = requestAnimationFrame(tick)
}

// ---------------------------------------------------------------------------
// Camera Controls (Wheel Zoom, Drag Pan, Follow Student)
// ---------------------------------------------------------------------------
const worldTransformStyle = computed(() => {
  const vw = typeof window !== 'undefined' ? window.innerWidth : 1920
  const vh = typeof window !== 'undefined' ? window.innerHeight : 1080
  const tx = vw / 2 - camX.value * zoom.value
  const ty = vh / 2 - camY.value * zoom.value
  return {
    width: `${WORLD_W}px`,
    height: `${WORLD_H}px`,
    transform: `translate(${tx}px, ${ty}px) scale(${zoom.value})`,
    transformOrigin: '0 0',
  }
})

const onWheel = (e) => {
  e.preventDefault()
  const factor = e.deltaY < 0 ? 1.12 : 0.89
  targetZoom.value = Math.max(0.35, Math.min(2.2, targetZoom.value * factor))
}

const onPointerDown = (e) => {
  if (e.button !== 0) return
  isDragging.value = true
  dragStartX = e.clientX
  dragStartY = e.clientY
  dragCamStartX = camX.value
  dragCamStartY = camY.value
}

const onPointerMove = (e) => {
  if (!isDragging.value) return
  const dx = e.clientX - dragStartX
  const dy = e.clientY - dragStartY
  if (Math.hypot(dx, dy) > 6 && followStudentIdx.value) {
    followStudentIdx.value = null // 드래그하면 추적 자동 해제
  }
  camX.value = Math.max(400, Math.min(WORLD_W - 400, dragCamStartX - dx / zoom.value))
  camY.value = Math.max(200, Math.min(WORLD_H - 200, dragCamStartY - dy / zoom.value))
}

const onPointerUp = () => {
  isDragging.value = false
}

const focusStudent = (idx) => {
  if (followStudentIdx.value === idx) {
    followStudentIdx.value = null
    return
  }
  followStudentIdx.value = idx
  targetZoom.value = 1.55
}

const resetCameraOverview = () => {
  followStudentIdx.value = null
  camX.value = ORIGIN_X
  camY.value = ORIGIN_Y + 10.5 * TILE_H
  targetZoom.value = 0.52
}

const zoomBy = (delta) => {
  targetZoom.value = Math.max(0.35, Math.min(2.2, targetZoom.value + delta))
}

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

// Building helpers
const getBuildingStage = (b) => {
  if (viewMode.value === 'empty') return 0
  if (b.kind === 'dorm' && !isDormBuilt.value) return 0
  if (viewMode.value === 'completed') return b.maxStage
  const p = placementMap.value[b.slot]
  return p ? Number(p.current_stage) : 0
}

const getBuildingImg = (b) => {
  const st = getBuildingStage(b)
  if (st <= 0) return ''
  const cardNo = b.cardStart + Math.min(st, b.maxStage) - 1
  return `/city_cards/card_${String(cardNo).padStart(3, '0')}.png`
}

const openBuildingModal = (b) => {
  const p = placementMap.value[b.slot]
  const realContribs = cityData.value?.contributors_by_slot?.[b.slot] || []
  selectedBuilding.value = {
    ...b,
    currentStage: getBuildingStage(b),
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
  await fetchCityState()
  if (!authError.value) {
    pushFeed('🎉 3배 확장 젤리 대도시가 열렸습니다! (휠: 줌 · 드래그: 이동 · 학생 클릭: 추적)')
    rafId = requestAnimationFrame(tick)
    pollTimer = setInterval(fetchCityState, 15000)
  }
})

onUnmounted(() => {
  if (rafId) cancelAnimationFrame(rafId)
  if (pollTimer) clearInterval(pollTimer)
})
</script>

<template>
  <div
    ref="viewportEl"
    class="fixed inset-0 z-[9999] bg-[#5cb64b] overflow-hidden select-none"
    :class="isDragging ? 'cursor-grabbing' : 'cursor-grab'"
    @wheel.prevent="onWheel"
    @pointerdown="onPointerDown"
    @pointermove="onPointerMove"
    @pointerup="onPointerUp"
    @pointerleave="onPointerUp"
  >
    <!-- 로딩 -->
    <div v-if="isLoading" class="w-full h-full flex flex-col items-center justify-center bg-slate-950 text-white space-y-3">
      <div class="animate-spin w-12 h-12 border-4 border-sky-400 border-t-transparent rounded-full"></div>
      <p class="font-black text-lg">우리 반 대도시를 불러오는 중...</p>
    </div>

    <!-- 선생님 토큰 미인증 차단 -->
    <div v-else-if="authError" class="w-full h-full flex items-center justify-center bg-slate-950 p-4">
      <div class="bg-white rounded-3xl p-10 max-w-md text-center space-y-5 shadow-2xl">
        <div class="text-5xl">🔒</div>
        <h1 class="text-2xl font-black text-gray-800">선생님 전용 페이지</h1>
        <p class="text-sm text-gray-500 font-medium">{{ authError }}</p>
        <div class="flex justify-center gap-3">
          <UButton label="교사 로그인" color="blue" to="/teacher/login" class="font-black px-6 rounded-xl" />
          <UButton label="교사 대시보드" color="gray" variant="soft" to="/teacher" class="font-bold rounded-xl" />
        </div>
      </div>
    </div>

    <!-- 3배 확장 아이소메트릭 월드 캔버스 -->
    <template v-else>
      <div class="absolute top-0 left-0 will-change-transform" :style="worldTransformStyle">
        <!-- 초록 대지 배경 (고정 아바타 0명!) -->
        <div
          class="absolute inset-0 pointer-events-none"
          style="background: radial-gradient(circle at 50% 48%, #8be06e 0%, #5eb94c 58%, #428f39 100%);"
        >
          <div
            class="absolute inset-0 opacity-15"
            style="background-image: linear-gradient(26.5deg, #ffffff 1px, transparent 1px), linear-gradient(153.5deg, #ffffff 1px, transparent 1px); background-size: 90px 45px;"
          ></div>
        </div>

        <!-- 1. 도로·횡단보도·중앙광장 블렌더 픽셀 타일 레이어 -->
        <img
          v-for="t in groundTiles"
          :key="t.key"
          :src="t.src"
          alt=""
          class="pixel-art absolute pointer-events-none"
          :style="{
            left: (t.x - 104) + 'px',
            top: (t.y - 104) + 'px',
            width: '208px',
            height: '208px',
            zIndex: t.z
          }"
        />

        <!-- 2. 조경·벤치·가로등·벚꽃·꽃밭·특수 랜드마크 소품 레이어 -->
        <template v-if="viewMode !== 'empty'">
          <div
            v-for="(p, pi) in PROPS"
            :key="pi"
            class="absolute pointer-events-none"
            :style="{
              left: isoToScreen(p.col, p.row).x + 'px',
              top: isoToScreen(p.col, p.row).y + 'px',
              transform: 'translate(-50%, -62%)',
              zIndex: Math.floor(isoToScreen(p.col, p.row).y)
            }"
          >
            <img
              :src="`/city_cards/card_${String(p.card).padStart(3, '0')}.png`"
              alt=""
              class="pixel-art w-[176px] h-[176px] object-contain"
            />
            <!-- 야간 가로등 불빛 -->
            <div
              v-if="p.kind === 'lamp' && isNight"
              class="absolute left-1/2 top-4 -translate-x-1/2 w-36 h-36 rounded-full bg-amber-300/45 blur-2xl"
            ></div>
          </div>
        </template>

        <!-- 3. 15개 협동 건설 건물 & 우리반 기숙사 레이어 -->
        <div
          v-for="b in BUILDINGS"
          :key="b.code"
          @click.stop="openBuildingModal(b)"
          class="absolute cursor-pointer group"
          :style="{
            left: isoToScreen(b.col, b.row).x + 'px',
            top: isoToScreen(b.col, b.row).y + 'px',
            transform: 'translate(-50%, -62%)',
            zIndex: Math.floor(isoToScreen(b.col, b.row).y) + 5
          }"
        >
          <!-- 완공 또는 건설 중 블렌더 픽셀 건물 -->
          <div v-if="getBuildingStage(b) > 0" class="relative flex flex-col items-center">
            <img
              :src="getBuildingImg(b)"
              :alt="b.name"
              class="pixel-art object-contain drop-shadow-xl transition-transform group-hover:scale-105"
              :style="{ width: (230 * b.scale) + 'px', height: (230 * b.scale) + 'px' }"
            />
            <!-- 야간 건물 창문 따뜻한 불빛 -->
            <div
              v-if="isNight"
              class="absolute inset-0 m-auto w-36 h-24 rounded-full bg-amber-300/30 blur-2xl pointer-events-none"
            ></div>
            <!-- 건물 상시 이름표 -->
            <div
              class="absolute -top-3 whitespace-nowrap px-3 py-1 rounded-full text-xs font-black shadow-lg border"
              :class="b.kind === 'dorm'
                ? (isNight ? 'bg-indigo-900/95 text-amber-200 border-amber-300/70 animate-pulse' : 'bg-emerald-700/95 text-white border-emerald-200')
                : 'bg-slate-900/85 text-white border-white/25'"
            >
              {{ b.kind === 'dorm' && isNight ? `🏠 ${b.name} · 💤 ${dormSleepingCount}명 취침 중` : b.name }}
            </div>
          </div>

          <!-- 미건설 / 빈 땅 부지 표시 -->
          <div
            v-else
            class="w-44 h-24 rounded-3xl border-4 border-dashed border-white/60 bg-black/25 backdrop-blur-[1px] flex flex-col items-center justify-center text-white text-center p-2"
          >
            <span class="text-xl">{{ b.kind === 'dorm' ? '⛺' : '🚧' }}</span>
            <p class="text-xs font-black">{{ b.name }} 부지</p>
            <p class="text-[10px] font-bold text-amber-200">
              {{ b.kind === 'dorm' ? '미완공 (밤에 침낭 취침)' : `0 / ${b.maxStage} 단계` }}
            </p>
          </div>
        </div>

        <!-- 4. 살아 움직이는 실제 학생 픽셀 아바타들 (클릭 시 카메라 포커싱!) -->
        <div
          v-for="agent in agents"
          :key="agent.idx"
          v-show="!agent.inDorm"
          @click.stop="focusStudent(agent.idx)"
          class="absolute cursor-pointer"
          :style="{
            left: agent.x + 'px',
            top: agent.y + 'px',
            transform: 'translate(-50%, -88%)',
            zIndex: Math.floor(agent.y) + 20
          }"
        >
          <!-- 포커싱 타겟 링 -->
          <div
            v-if="followStudentIdx === agent.idx"
            class="absolute left-1/2 bottom-0 -translate-x-1/2 w-24 h-12 rounded-full border-4 border-amber-300 bg-amber-300/20 animate-pulse pointer-events-none"
          ></div>

          <!-- 말풍선 -->
          <div
            v-if="agent.bubble"
            class="absolute -top-14 left-1/2 -translate-x-1/2 whitespace-nowrap bg-white/95 text-slate-900 text-[13px] font-black px-3 py-1 rounded-2xl shadow-lg border-2 border-slate-800/15 animate-bounce-soft pointer-events-none"
          >
            {{ agent.bubble }}
          </div>

          <!-- 머리 위 이름표 -->
          <div
            class="absolute -top-6 left-1/2 -translate-x-1/2 whitespace-nowrap px-2.5 py-0.5 rounded-full text-[12px] font-black shadow-md border pointer-events-none"
            :class="followStudentIdx === agent.idx
              ? 'bg-amber-400 text-amber-950 border-white scale-110'
              : (agent.gender === '여' ? 'bg-pink-600/90 text-white border-pink-200/70' : 'bg-blue-700/90 text-white border-blue-200/70')"
          >
            {{ agent.student_name }}
          </div>

          <!-- 스마트팜 표준 8프레임 아이소메트릭 걷기 / 침낭 픽셀 아바타 -->
          <div
            class="relative"
            :style="{
              transform: agent.sleeping
                ? 'translateY(14px)'
                : `translateY(${agent.state === 'sit' && !agent.isMoving ? 6 : 0}px) scaleX(${agent.isMoving && agent.facingLeft ? -1 : 1})`
            }"
          >
            <div class="w-[82px] h-[82px] relative">
              <AvatarCanvas
                :gender="agent.gender"
                :equipped="agent.equipped"
                :walking="agent.isMoving"
                :walk-frame="agent.walkFrame"
                :direction="agent.direction"
                :sleeping="agent.sleeping"
                size="sm"
                class="!w-full !h-full"
              />
            </div>
            <div
              v-if="!agent.sleeping"
              class="h-2.5 bg-black/30 rounded-full blur-[2px] mx-auto -mt-2"
              :style="{ width: agent.isMoving ? '36px' : '44px' }"
            ></div>
          </div>
        </div>

        <!-- 5. 사진 찍기 카메라 플래시 -->
        <div
          v-for="fl in photoFlashes"
          :key="fl.id"
          class="absolute pointer-events-none z-[4000]"
          :style="{ left: fl.x + 'px', top: fl.y + 'px', transform: 'translate(-50%, -50%)' }"
        >
          <div class="w-32 h-32 rounded-full bg-white/95 blur-md animate-ping"></div>
        </div>
      </div>

      <!-- 낮/노을/밤 전체 화면 분위기 오버레이 -->
      <div
        class="fixed inset-0 pointer-events-none transition-colors duration-1000 z-[100]"
        :style="{
          backgroundColor:
            timePhase === 'night' ? 'rgba(8, 16, 48, 0.50)' :
            timePhase === 'sunset' ? 'rgba(255, 118, 46, 0.22)' :
            timePhase === 'dawn' ? 'rgba(255, 195, 130, 0.12)' : 'rgba(0,0,0,0)'
        }"
      ></div>

      <!-- 상단 좌측 HUD -->
      <div v-if="showHud" class="fixed top-5 left-5 z-[200] flex items-center gap-3">
        <div class="bg-slate-900/85 backdrop-blur-md text-white px-5 py-3.5 rounded-3xl border border-white/15 shadow-2xl flex items-center gap-4">
          <div>
            <p class="text-[10px] font-black tracking-[0.22em] text-amber-300 uppercase">
              {{ cityData?.teacher?.mb_school }} · {{ cityData?.teacher?.class_name }}
            </p>
            <h1 class="text-xl font-black flex items-center gap-2 mt-0.5">
              <span>우리반 젤리 대도시</span>
              <span class="text-xs font-black px-2.5 py-0.5 rounded-full bg-white/15 text-amber-200 border border-white/20">
                {{ timeBadgeLabel }}
              </span>
            </h1>
          </div>
          <div class="h-9 w-px bg-white/15"></div>
          <div class="text-center">
            <p class="text-[10px] font-bold text-white/60">카드</p>
            <p class="text-xl font-black text-amber-300 tabular-nums">
              {{ viewMode === 'completed' ? 150 : (viewMode === 'empty' ? 0 : (cityData?.stats?.used_cards || 0)) }}
              <span class="text-xs text-white/50">/150</span>
            </p>
          </div>
        </div>

        <!-- 추적 중 학생 배지 -->
        <div
          v-if="followedAgent"
          class="bg-amber-400 text-amber-950 px-4 py-2.5 rounded-2xl shadow-2xl font-black text-xs flex items-center gap-2 border-2 border-white"
        >
          <span>🎯 추적 중: {{ followedAgent.student_name }}</span>
          <button @click="followStudentIdx = null" class="px-2 py-0.5 rounded-lg bg-amber-950/15 hover:bg-amber-950/25">해제</button>
        </div>
      </div>

      <!-- 상단 우측 컨트롤 바 -->
      <div class="fixed top-5 right-5 z-[200] flex items-center gap-2">
        <div v-if="showHud" class="flex flex-wrap items-center gap-1.5 bg-slate-900/85 backdrop-blur-md p-2 rounded-2xl border border-white/15 shadow-2xl">
          <!-- 도시 버전 3단 선택 -->
          <div class="flex bg-white/10 p-0.5 rounded-xl">
            <button @click="viewMode = 'completed'" class="px-3 py-1.5 rounded-lg text-xs font-black" :class="viewMode === 'completed' ? 'bg-amber-400 text-amber-950' : 'text-white/75'">🏙️ 완성</button>
            <button @click="viewMode = 'live'" class="px-3 py-1.5 rounded-lg text-xs font-black" :class="viewMode === 'live' ? 'bg-sky-500 text-white' : 'text-white/75'">🏗️ QR건설</button>
            <button @click="viewMode = 'empty'" class="px-3 py-1.5 rounded-lg text-xs font-black" :class="viewMode === 'empty' ? 'bg-emerald-500 text-white' : 'text-white/75'">🌱 건물없음</button>
          </div>

          <button
            v-if="viewMode === 'completed'"
            @click="dormOverride = !dormOverride"
            class="px-3 py-1.5 rounded-xl text-xs font-black"
            :class="dormOverride ? 'bg-emerald-600/85 text-white' : 'bg-rose-500/90 text-white'"
          >
            {{ dormOverride ? '🏠 기숙사 ON' : '⛺ 침낭 모드' }}
          </button>

          <button @click="jumpDayNight" class="px-3 py-1.5 rounded-xl text-xs font-black bg-indigo-500 hover:bg-indigo-400 text-white">
            {{ isNight ? '☀️ 낮으로' : '🌙 밤으로' }}
          </button>

          <!-- 확대 / 축소 / 전체보기 -->
          <div class="flex items-center bg-white/10 rounded-xl p-0.5">
            <button @click="zoomBy(-0.2)" class="px-2.5 py-1 text-xs font-black text-white hover:bg-white/15 rounded-lg">－</button>
            <span class="px-1.5 text-[11px] font-mono font-bold text-white/80">{{ Math.round(zoom * 100) }}%</span>
            <button @click="zoomBy(0.2)" class="px-2.5 py-1 text-xs font-black text-white hover:bg-white/15 rounded-lg">＋</button>
            <button @click="resetCameraOverview" class="px-2.5 py-1 text-xs font-black text-amber-300 hover:bg-white/15 rounded-lg">전체</button>
          </div>

          <button @click="isScanModalOpen = true" class="px-3 py-1.5 rounded-xl text-xs font-black bg-emerald-500 text-white">+ QR</button>
          <button @click="openPrint150" class="px-3 py-1.5 rounded-xl text-xs font-black bg-purple-500 text-white">🖨️ 150장</button>
          <button @click="toggleFullscreen" class="px-3 py-1.5 rounded-xl text-xs font-black bg-white/10 text-white">{{ isFullscreen ? '창모드' : '전체화면' }}</button>
        </div>

        <button @click="showHud = !showHud" class="px-3 py-2 rounded-2xl text-xs font-black bg-slate-900/85 text-white border border-white/20 shadow-xl">
          {{ showHud ? 'HUD 숨김' : 'HUD 표시' }}
        </button>
      </div>

      <!-- 좌측 하단: 학생 카메라 포커싱 패널 (클릭 시 해당 학생 추적!) -->
      <div v-if="showHud" class="fixed bottom-5 left-5 z-[200] w-[260px]">
        <div class="bg-slate-900/85 backdrop-blur-md text-white p-3.5 rounded-3xl border border-white/15 shadow-2xl">
          <div class="flex items-center justify-between mb-2">
            <span class="text-[11px] font-black text-amber-300 uppercase tracking-wider">🎯 학생 포커싱 ({{ agents.length }}명)</span>
            <button @click="showStudentPanel = !showStudentPanel" class="text-[10px] font-bold text-white/60 hover:text-white">
              {{ showStudentPanel ? '접기' : '열기' }}
            </button>
          </div>
          <div v-if="showStudentPanel" class="grid grid-cols-3 gap-1.5 max-h-[180px] overflow-y-auto pr-1">
            <button
              v-for="a in agents"
              :key="a.idx"
              @click="focusStudent(a.idx)"
              class="px-2 py-1.5 rounded-xl text-[11px] font-black truncate transition-all border"
              :class="followStudentIdx === a.idx
                ? 'bg-amber-400 text-amber-950 border-white shadow'
                : 'bg-white/10 text-white/90 border-white/10 hover:bg-white/20'"
            >
              {{ a.student_name }}
            </button>
          </div>
        </div>
      </div>

      <!-- 우측 하단: 실시간 활동 피드 + 기여도 TOP 5 -->
      <div v-if="showHud" class="fixed bottom-5 right-5 z-[200] w-[340px] space-y-2.5">
        <div class="bg-slate-900/85 backdrop-blur-md text-white p-3.5 rounded-3xl border border-white/15 shadow-2xl">
          <p class="text-[10px] font-black text-sky-300 uppercase tracking-widest mb-1.5">Live Town Activity</p>
          <div class="space-y-1 max-h-[115px] overflow-hidden">
            <div v-for="item in activityFeed.slice(0, 4)" :key="item.id" class="text-xs font-bold text-white/90 flex gap-2">
              <span class="text-white/40 font-mono shrink-0">{{ item.time }}</span>
              <span class="truncate">{{ item.text }}</span>
            </div>
          </div>
        </div>

        <div class="bg-slate-900/85 backdrop-blur-md text-white p-3.5 rounded-3xl border border-white/15 shadow-2xl">
          <p class="text-[10px] font-black text-amber-300 uppercase tracking-widest mb-1.5">건설 기여도 TOP 5</p>
          <div class="space-y-1">
            <div
              v-for="(st, idx) in (cityData?.leaderboard || []).slice(0, 5)"
              :key="st.student_idx"
              class="flex items-center justify-between text-xs font-bold bg-white/5 px-2.5 py-1 rounded-xl"
            >
              <span class="flex items-center gap-2">
                <span class="w-4 h-4 rounded-full bg-amber-400/20 text-amber-300 flex items-center justify-center text-[10px] font-black">{{ idx + 1 }}</span>
                <span>{{ st.student_name }}</span>
              </span>
              <span class="text-amber-300 font-black tabular-nums">{{ Number(st.total_points).toLocaleString() }} pt</span>
            </div>
          </div>
        </div>
      </div>
    </template>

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
            아직 실제 QR 카드로 기록된 기여자가 없습니다.
          </div>
          <div v-else class="space-y-2">
            <div v-for="(c, i) in selectedBuilding.contributors" :key="i" class="flex items-center justify-between bg-white px-3 py-2 rounded-xl border text-sm">
              <span class="font-black text-gray-800">{{ c.stage_no }}단계 · {{ c.student_name }}</span>
              <span class="text-xs font-bold text-amber-600">+{{ c.contrib_point }}pt ({{ c.card_name }})</span>
            </div>
          </div>
        </div>
      </div>
    </UModal>

    <!-- 교사용 QR 카드 건설 모달 -->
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
