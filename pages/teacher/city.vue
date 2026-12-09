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

// 2배 더 넓은 초대형 컨셉 B 대도시 (36x36 격자, 7600x4100 월드)
const GRID_SIZE = 36
const WORLD_W = 7600
const WORLD_H = 4100
const ORIGIN_X = WORLD_W / 2
const ORIGIN_Y = 360
const TILE_W = 180
const TILE_H = 90

const isoToScreen = (col, row) => ({
  x: ORIGIN_X + (col - row) * (TILE_W / 2),
  y: ORIGIN_Y + (col + row) * (TILE_H / 2),
})

const screenToIso = (x, y) => {
  const a = (x - ORIGIN_X) / (TILE_W / 2)
  const b = (y - ORIGIN_Y) / (TILE_H / 2)
  return { col: (a + b) / 2, row: (b - a) / 2 }
}

// Camera (Zoom 0.22x ~ 2.2x + Drag Pan + Student Follow)
const viewportEl = ref(null)
const camX = ref(ORIGIN_X)
const camY = ref(ORIGIN_Y + 17.5 * TILE_H)
const zoom = ref(0.44)
const targetZoom = ref(0.44)
const followStudentIdx = ref(null)
const isDragging = ref(false)
let dragStartX = 0
let dragStartY = 0
let dragCamStartX = 0
let dragCamStartY = 0

// View & Time Controls
const viewMode = ref('completed') // 'completed' | 'live' | 'empty'
const showHud = ref(true)
const showStudentPanel = ref(true)
const showObjectPanel = ref(true)
const isFullscreen = ref(false)
const gameMinutes = ref(10 * 60)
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
  for (const p of cityData.value?.placements || []) m[p.slot_code] = p
  return m
})

// ---------------------------------------------------------------------------
// 36x36 컨셉 B K-스마트 대도시 정의 (은행 필수 + 초호화 대저택 1채 포함)
// ---------------------------------------------------------------------------
// 주요 대로: col in [7, 13, 22, 28], row in [7, 13, 22, 28]
// 중앙 대형 분수 공원: col 14..21, row 14..21
const BUILDINGS = [
  // 핵심 랜드마크 (컨셉 B 중앙 분수 공원 기준 정확 배치 · 출입구는 모두 보도블록 위!)
  { code: 'bank',           slot: 'bld_bank',       name: '젤리 중앙 은행 타워', col: 10, row: 10, maxStage: 5, img: '/city_b/bank_tower.png',      cardStart: 115, scale: 1.88, kind: 'bank',   entry: [12, 10] },
  { code: 'store',          slot: 'bld_store',      name: '24H 편의점',          col: 10, row: 15, maxStage: 4, img: '/city_b/store_24h.png',       cardStart: 94,  scale: 1.48, kind: 'eat',    entry: [12, 15] },
  { code: 'school',         slot: 'bld_school',     name: '우리반 스마트 학교',  col: 18, row: 10, maxStage: 5, img: '/city_b/school_campus.png',   cardStart: 110, scale: 1.88, kind: 'study',  entry: [18, 12] },
  { code: 'plaza',          slot: 'bld_plaza',      name: '중앙 대형 분수 공원', col: 17.5, row: 17.5, maxStage: 5, img: '/city_b/fountain_grand.png', cardStart: 125, scale: 1.48, kind: 'photo', entry: [17, 19] },
  { code: 'hall',           slot: 'bld_hall',       name: 'K-MART 학급회관',     col: 25, row: 18, maxStage: 5, img: '/city_b/kmart_hall.png',      cardStart: 120, scale: 1.72, kind: 'eat',    entry: [23, 18] },
  { code: 'luxury_mansion', slot: 'bld_luxury',     name: '로열 한옥 대저택',    col: 4,  row: 18, maxStage: 5, img: '/city_b/luxury_mansion.png',  cardStart: 120, scale: 1.92, kind: 'luxury', entry: [6, 18] },
  // 공원 주변 상권·공공시설 (컨셉 B 남서/남동/동측 상가 배치)
  { code: 'clinic',         slot: 'bld_clinic',     name: '튼튼 보건소',         col: 10, row: 25, maxStage: 4, img: '/city_b/clinic_modern.png',   cardStart: 106, scale: 1.54, kind: 'study',  entry: [12, 25] },
  { code: 'library',        slot: 'bld_library',    name: '지혜 도서관',         col: 18, row: 25, maxStage: 4, img: '/city_b/library_modern.png',  cardStart: 90,  scale: 1.58, kind: 'study',  entry: [18, 23] },
  { code: 'bakery',         slot: 'bld_bakery',     name: '젤리 빵집',           col: 25, row: 14, maxStage: 4, img: '/city_b/bakery_street.png',   cardStart: 86,  scale: 1.42, kind: 'eat',    entry: [23, 14] },
  { code: 'cafe',           slot: 'bld_cafe',       name: '달콤 카페',           col: 25, row: 25, maxStage: 4, img: '/city_b/cafe_street.png',     cardStart: 102, scale: 1.44, kind: 'eat',    entry: [23, 25] },
  { code: 'stationery',     slot: 'bld_stationery', name: '문구점',              col: 10, row: 19, maxStage: 4, img: '/city_b/stationery_shop.png', cardStart: 98,  scale: 1.40, kind: 'eat',    entry: [12, 19] },
  { code: 'house_1',        slot: 'bld_house_1',    name: '우리반 기숙사',       col: 25, row: 10, maxStage: 3, img: '/city_b/dorm_apt.png',        cardStart: 71,  scale: 1.58, kind: 'dorm',   entry: [23, 10] },
  // 공공·안전·문화·체육 시설
  { code: 'police',         slot: 'bld_police',     name: '우리반 경찰서',       col: 4,  row: 14, maxStage: 4, img: '/city_b/police_station.png',  cardStart: 130, scale: 1.52, kind: 'study',  entry: [6, 14] },
  { code: 'fire',           slot: 'bld_fire',       name: '119 소방서',          col: 31, row: 20, maxStage: 4, img: '/city_b/fire_station.png',    cardStart: 134, scale: 1.52, kind: 'study',  entry: [29, 20] },
  { code: 'cinema',         slot: 'bld_cinema',     name: '젤리 시네마',         col: 25, row: 21, maxStage: 4, img: '/city_b/cinema_hall.png',     cardStart: 138, scale: 1.56, kind: 'photo',  entry: [23, 22] },
  { code: 'restaurant',     slot: 'bld_restaurant', name: '젤리 맛집 타운',      col: 15, row: 25, maxStage: 4, img: '/city_b/restaurant_k.png',    cardStart: 142, scale: 1.42, kind: 'eat',    entry: [15, 23] },
  { code: 'post',           slot: 'bld_post',       name: '우리반 우체국',       col: 21, row: 25, maxStage: 4, img: '/city_b/post_office.png',     cardStart: 146, scale: 1.46, kind: 'bank',   entry: [21, 23] },
  { code: 'gym',            slot: 'bld_gym',        name: '스마트 실내 체육관',  col: 15, row: 31, maxStage: 4, img: '/city_b/gym_arena.png',       cardStart: 148, scale: 1.62, kind: 'photo',  entry: [15, 29] },
  // 주거·공방·온실
  { code: 'house_2',        slot: 'bld_house_2',    name: '스카이 오피스',       col: 4,  row: 10, maxStage: 3, img: '/city_b/office_tall.png',     cardStart: 74,  scale: 1.54, kind: 'home',   entry: [6, 10] },
  { code: 'house_3',        slot: 'bld_house_3',    name: '브릭 도시 아파트',    col: 4,  row: 25, maxStage: 3, img: '/city_b/apt_modern.png',      cardStart: 77,  scale: 1.46, kind: 'home',   entry: [6, 25] },
  { code: 'craft_shop',     slot: 'bld_craft_shop', name: '작은 공방',           col: 31, row: 16, maxStage: 3, img: '/city_b/bakery_street.png',   cardStart: 80,  scale: 1.40, kind: 'home',   entry: [29, 16] },
  { code: 'greenhouse',     slot: 'bld_greenhouse', name: '스마트 유리 온실',    col: 18, row: 31, maxStage: 3, img: '/city_b/greenhouse_sf.png',   cardStart: 83,  scale: 1.44, kind: 'photo',  entry: [18, 29] },
]

// 컨셉 B 고밀도 도심 블록군 (모든 건물 간 3칸 이상 정밀 이격 · 겹침 0%)
const SKYLINE_FILLERS = [
  // 북측 외곽 스카이라인 (row 4)
  { col: 4,  row: 4,  img: '/city_b/office_tall.png',     scale: 1.46 },
  { col: 10, row: 4,  img: '/city_b/office_tall.png',     scale: 1.50 },
  { col: 15, row: 4,  img: '/city_b/bakery_street.png',   scale: 1.36 },
  { col: 18, row: 4,  img: '/city_b/apt_modern.png',      scale: 1.42 },
  { col: 21, row: 4,  img: '/city_b/cafe_street.png',     scale: 1.36 },
  { col: 25, row: 4,  img: '/city_b/office_tall.png',     scale: 1.48 },
  { col: 31, row: 4,  img: '/city_b/office_tall.png',     scale: 1.44 },
  // 서측 상가·주거열 (col 4)
  { col: 4,  row: 21, img: '/city_b/cafe_street.png',     scale: 1.38 },
  { col: 4,  row: 28, img: '/city_b/restaurant_k.png',    scale: 1.36 },
  { col: 4,  row: 31, img: '/city_b/office_tall.png',     scale: 1.44 },
  // 내측 북부 상가 밀도 보강 (병원·은행·마트와 겹침 없는 위치만 유지)
  { col: 15, row: 10, img: '/city_b/stationery_shop.png', scale: 1.34 },
  { col: 21, row: 10, img: '/city_b/bakery_street.png',   scale: 1.34 },
  // 동측 외곽 스카이라인 (col 31)
  { col: 31, row: 10, img: '/city_b/office_tall.png',     scale: 1.48 },
  { col: 31, row: 13, img: '/city_b/stationery_shop.png', scale: 1.34 },
  { col: 31, row: 25, img: '/city_b/apt_modern.png',      scale: 1.42 },
  { col: 31, row: 31, img: '/city_b/office_tall.png',     scale: 1.44 },
  // 남측 외곽 상가·주거열 (row 31)
  { col: 10, row: 31, img: '/city_b/apt_modern.png',      scale: 1.40 },
  { col: 21, row: 31, img: '/city_b/dorm_apt.png',        scale: 1.42 },
  { col: 25, row: 31, img: '/city_b/bakery_street.png',   scale: 1.36 },
]

// 100% 스마트팜 규격 Blender 소품 (건물·소품·차도 겹침 0건 · 모든 보행로/횡단보도 개방!)
const PROPS = [
  // 중앙 분수 공원 4분면 벤치
  { col: 15, row: 15, img: '/city_b/park_bench.png', group: 'street', kind: 'bench', label: '중앙공원 북서 벤치', entry: [16, 15] },
  { col: 20, row: 15, img: '/city_b/park_bench.png', group: 'street', kind: 'bench', label: '중앙공원 북동 벤치', entry: [19, 15] },
  { col: 15, row: 20, img: '/city_b/park_bench.png', group: 'street', kind: 'bench', label: '중앙공원 남서 벤치', entry: [16, 20] },
  { col: 20, row: 20, img: '/city_b/park_bench.png', group: 'street', kind: 'bench', label: '중앙공원 남동 벤치', entry: [19, 20] },
  // 스마트 버스정류장 4곳 (건물·나무와 겹침 0건, 보도블록 포켓 배치)
  { col: 11, row: 17, img: '/city_b/bus_stop.png', group: 'street', kind: 'bus', entry: [12, 17] },
  { col: 24, row: 16, img: '/city_b/bus_stop.png', group: 'street', kind: 'bus', entry: [23, 16] },
  { col: 12, row: 27, img: '/city_b/bus_stop.png', group: 'street', kind: 'bus', entry: [12, 26] },
  { col: 12, row: 8,  img: '/city_b/bus_stop.png', group: 'street', kind: 'bus', entry: [12, 9] },
  // 모던 LED 가로등 (교차로·공원 코너)
  { col: 14, row: 14, img: '/city_b/street_lamp.png', group: 'street', kind: 'lamp' },
  { col: 21, row: 14, img: '/city_b/street_lamp.png', group: 'street', kind: 'lamp' },
  { col: 14, row: 21, img: '/city_b/street_lamp.png', group: 'street', kind: 'lamp' },
  { col: 21, row: 21, img: '/city_b/street_lamp.png', group: 'street', kind: 'lamp' },
  { col: 8,  row: 8,  img: '/city_b/street_lamp.png', group: 'street', kind: 'lamp' },
  { col: 27, row: 8,  img: '/city_b/street_lamp.png', group: 'street', kind: 'lamp' },
  { col: 8,  row: 27, img: '/city_b/street_lamp.png', group: 'street', kind: 'lamp' },
  { col: 27, row: 27, img: '/city_b/street_lamp.png', group: 'street', kind: 'lamp' },
  // 컨셉 B 시그니처 벚꽃나무 (건물 3x3 밖 녹지 포켓 배치)
  { col: 9,  row: 23, img: '/city_b/tree_cherry.png', group: 'nature', kind: 'tree' },
  { col: 11, row: 27, img: '/city_b/tree_cherry.png', group: 'nature', kind: 'tree' },
  { col: 26, row: 23, img: '/city_b/tree_cherry.png', group: 'nature', kind: 'tree' },
  { col: 9,  row: 17, img: '/city_b/tree_cherry.png', group: 'nature', kind: 'tree' },
  { col: 26, row: 8,  img: '/city_b/tree_cherry.png', group: 'nature', kind: 'tree' },
  { col: 5,  row: 16, img: '/city_b/tree_cherry.png', group: 'nature', kind: 'tree' },
  { col: 12, row: 21, img: '/city_b/tree_cherry.png', group: 'nature', kind: 'tree' },
  // 황금 은행나무 (대로변 녹지 포켓)
  { col: 9,  row: 8,  img: '/city_b/tree_autumn.png', group: 'nature', kind: 'tree' },
  { col: 9,  row: 27, img: '/city_b/tree_autumn.png', group: 'nature', kind: 'tree' },
  { col: 26, row: 27, img: '/city_b/tree_autumn.png', group: 'nature', kind: 'tree' },
  { col: 16, row: 8,  img: '/city_b/tree_autumn.png', group: 'nature', kind: 'tree' },
  { col: 20, row: 8,  img: '/city_b/tree_autumn.png', group: 'nature', kind: 'tree' },
  { col: 12, row: 30, img: '/city_b/tree_autumn.png', group: 'nature', kind: 'tree' },
  { col: 23, row: 30, img: '/city_b/tree_autumn.png', group: 'nature', kind: 'tree' },
  // 상록 소나무·측백나무
  { col: 14, row: 8,  img: '/city_b/tree_pine.png', group: 'nature', kind: 'pine' },
  { col: 21, row: 8,  img: '/city_b/tree_pine.png', group: 'nature', kind: 'pine' },
  { col: 5,  row: 8,  img: '/city_b/tree_pine.png', group: 'nature', kind: 'pine' },
  { col: 30, row: 8,  img: '/city_b/tree_pine.png', group: 'nature', kind: 'pine' },
  { col: 29, row: 26, img: '/city_b/tree_pine.png', group: 'nature', kind: 'pine' },
  { col: 6,  row: 29, img: '/city_b/tree_pine.png', group: 'nature', kind: 'pine' },
  // 중앙 공원 4분면 가로수 + 화단 + 튤립 꽃밭 (십자 산책로 & 횡단보도 출구 100% 개방!)
  { col: 15, row: 14, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 20, row: 14, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 14, row: 15, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 21, row: 15, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 15, row: 21, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 20, row: 21, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 14, row: 20, img: '/city_b/flower_bed.png', group: 'nature', kind: 'flower' },
  { col: 21, row: 20, img: '/city_b/flower_bed.png', group: 'nature', kind: 'flower' },
  { col: 15, row: 16, img: '/city_b/flower_patch.png', group: 'nature', kind: 'patch' },
  { col: 20, row: 16, img: '/city_b/flower_patch.png', group: 'nature', kind: 'patch' },
  { col: 15, row: 19, img: '/city_b/flower_patch.png', group: 'nature', kind: 'patch' },
  { col: 20, row: 19, img: '/city_b/flower_patch.png', group: 'nature', kind: 'patch' },
  // 도심 전역 포켓 잔디 화단 · 생울타리 · 꽃밭 (건물·보행로 겹침 0건)
  { col: 10, row: 17, img: '/city_b/bush_hedge.png', group: 'nature', kind: 'hedge' },
  { col: 11, row: 21, img: '/city_b/grass_tuft.png', group: 'nature', kind: 'grass' },
  { col: 26, row: 16, img: '/city_b/flower_patch.png', group: 'nature', kind: 'patch' },
  { col: 17, row: 8,  img: '/city_b/bush_hedge.png', group: 'nature', kind: 'hedge' },
  { col: 19, row: 8,  img: '/city_b/bush_hedge.png', group: 'nature', kind: 'hedge' },
  { col: 17, row: 27, img: '/city_b/flower_patch.png', group: 'nature', kind: 'patch' },
  { col: 20, row: 27, img: '/city_b/grass_tuft.png', group: 'nature', kind: 'grass' },
  { col: 5,  row: 12, img: '/city_b/flower_bed.png', group: 'nature', kind: 'flower' },
  { col: 5,  row: 23, img: '/city_b/grass_tuft.png', group: 'nature', kind: 'grass' },
  { col: 30, row: 23, img: '/city_b/flower_bed.png', group: 'nature', kind: 'flower' },
  { col: 11, row: 6,  img: '/city_b/flower_patch.png', group: 'nature', kind: 'patch' },
  { col: 17, row: 6,  img: '/city_b/grass_tuft.png', group: 'nature', kind: 'grass' },
  { col: 20, row: 6,  img: '/city_b/flower_patch.png', group: 'nature', kind: 'patch' },
  { col: 24, row: 6,  img: '/city_b/bush_hedge.png', group: 'nature', kind: 'hedge' },
  { col: 11, row: 29, img: '/city_b/grass_tuft.png', group: 'nature', kind: 'grass' },
  { col: 26, row: 29, img: '/city_b/grass_tuft.png', group: 'nature', kind: 'grass' },
  // 외곽 대로변 푸른 가로수 (건물·보행로·차도 겹침 0건)
  { col: 9,  row: 21, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 8,  row: 5,  img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 27, row: 5,  img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 8,  row: 30, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 27, row: 30, img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 23, row: 5,  img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
  { col: 12, row: 5,  img: '/city_b/tree_green.png', group: 'nature', kind: 'tree' },
]

// ---------------------------------------------------------------------------
// 우측 오브젝트 ON/OFF 테스트 토글 상태
// ---------------------------------------------------------------------------
const layerToggle = ref({
  roads: true,
  nature: true,
  street: true,
  skyline: true,
  vehicles: true,
})

const buildingToggle = ref(
  Object.fromEntries(BUILDINGS.map(b => [b.code, true]))
)

const setAllObjects = (val) => {
  layerToggle.value.roads = val
  layerToggle.value.nature = val
  layerToggle.value.street = val
  layerToggle.value.skyline = val
  layerToggle.value.vehicles = val
  for (const b of BUILDINGS) buildingToggle.value[b.code] = val
}

// ---------------------------------------------------------------------------
// 4줄 대로 순환 주행 차량 (파랑 간선버스 · 노란 스쿨버스 · 민트 전기차 · 택배 포터)
// ---------------------------------------------------------------------------
const INNER_CW  = [[13, 13], [22, 13], [22, 22], [13, 22]]
const INNER_CCW = [[13, 13], [13, 22], [22, 22], [22, 13]]
const OUTER_CW  = [[7, 7],   [28, 7],  [28, 28], [7, 28]]
const OUTER_CCW = [[7, 7],   [7, 28],  [28, 28], [28, 7]]

const vehicles = ref([
  { id: 'v1', prefix: 'veh_bus',    route: INNER_CW,  seg: 0, t: 0.15, speed: 1.55, size: 112, x: 0, y: 0, curC: 14, curR: 13, dir: 'SE', z: 100, stopped: false },
  { id: 'v2', prefix: 'veh_school', route: INNER_CCW, seg: 1, t: 0.45, speed: 1.45, size: 104, x: 0, y: 0, curC: 17, curR: 22, dir: 'SE', z: 100, stopped: false },
  { id: 'v3', prefix: 'veh_ev',     route: INNER_CW,  seg: 2, t: 0.55, speed: 2.10, size: 90,  x: 0, y: 0, curC: 17, curR: 22, dir: 'NW', z: 100, stopped: false },
  { id: 'v4', prefix: 'veh_truck',  route: INNER_CCW, seg: 3, t: 0.25, speed: 1.65, size: 100, x: 0, y: 0, curC: 20, curR: 13, dir: 'NW', z: 100, stopped: false },
  { id: 'v5', prefix: 'veh_bus',    route: OUTER_CW,  seg: 0, t: 0.35, speed: 1.75, size: 112, x: 0, y: 0, curC: 14, curR: 7,  dir: 'SE', z: 100, stopped: false },
  { id: 'v6', prefix: 'veh_ev',     route: OUTER_CCW, seg: 1, t: 0.65, speed: 2.25, size: 90,  x: 0, y: 0, curC: 20, curR: 28, dir: 'SE', z: 100, stopped: false },
  { id: 'v7', prefix: 'veh_school', route: OUTER_CW,  seg: 2, t: 0.20, speed: 1.55, size: 104, x: 0, y: 0, curC: 24, curR: 28, dir: 'NW', z: 100, stopped: false },
  { id: 'v8', prefix: 'veh_truck',  route: OUTER_CCW, seg: 3, t: 0.75, speed: 1.80, size: 100, x: 0, y: 0, curC: 12, curR: 7,  dir: 'NW', z: 100, stopped: false },
])

const updateVehicles = (dt) => {
  if (viewMode.value === 'empty' || !layerToggle.value.roads || !layerToggle.value.vehicles) return
  // 현재 도로/횡단보도 근처에 있는 학생 실시간 좌표 수집
  const activeStudents = agents.value
    .filter(a => !a.inDorm && !a.sleeping)
    .map(a => {
      const iso = screenToIso(a.x, a.y)
      return { col: iso.col, row: iso.row, nextCol: a.path?.[0]?.col ?? a.col, nextRow: a.path?.[0]?.row ?? a.row }
    })

  for (const v of vehicles.value) {
    const p0 = v.route[v.seg]
    const p1 = v.route[(v.seg + 1) % v.route.length]
    const dc = p1[0] - p0[0]
    const dr = p1[1] - p0[1]
    const segLen = Math.max(1, Math.hypot(dc, dr))
    const dirC = dc / segLen
    const dirR = dr / segLen

    // 우측통행 차선 오프셋 (+0.22 타일)
    let offC = 0, offR = 0
    if (dc > 0) { v.dir = 'SE'; offR = 0.22 }
    else if (dc < 0) { v.dir = 'NW'; offR = -0.22 }
    else if (dr > 0) { v.dir = 'SW'; offC = -0.22 }
    else { v.dir = 'NE'; offC = 0.22 }

    const curC = p0[0] + dc * v.t + offC
    const curR = p0[1] + dr * v.t + offR

    // 1) 횡단보도 학생 양보 정지 (학생이 전방 횡단보도를 건너거나 진입 중이면 즉시 정지!)
    let shouldStop = false
    for (const st of activeStudents) {
      const fwd = (st.col - curC) * dirC + (st.row - curR) * dirR
      const lat = Math.abs((st.col - curC) * dirR - (st.row - curR) * dirC)
      if (fwd > 0.15 && fwd < 2.25 && lat < 1.15) {
        shouldStop = true
        break
      }
      // 학생의 다음 칸이 바로 앞 횡단보도인 경우 미리 서행 정지
      const nfwd = (st.nextCol - curC) * dirC + (st.nextRow - curR) * dirR
      const nlat = Math.abs((st.nextCol - curC) * dirR - (st.nextRow - curR) * dirC)
      if (nfwd > 0.15 && nfwd < 1.85 && nlat < 0.85 && isCrosswalkTile(st.nextCol, st.nextRow)) {
        shouldStop = true
        break
      }
    }

    // 2) 차량 간 안전거리 유지 (앞차가 멈추거나 교차로 충돌 위험 시 함께 정지 · 차량끼리 겹침 0%!)
    if (!shouldStop) {
      for (const o of vehicles.value) {
        if (o === v) continue
        const fwd = (o.curC - curC) * dirC + (o.curR - curR) * dirR
        const lat = Math.abs((o.curC - curC) * dirR - (o.curR - curR) * dirC)
        if (fwd > 0.05 && fwd < 2.15 && lat < 0.72) {
          shouldStop = true
          break
        }
        // 교차로 직교 충돌 방지 (교차로 근접 시 ID 우선순위 양보)
        const dist = Math.hypot(o.curC - curC, o.curR - curR)
        if (dist < 1.55 && fwd > 0.0 && v.id > o.id) {
          shouldStop = true
          break
        }
      }
    }

    v.stopped = shouldStop
    if (!shouldStop) {
      v.t += (v.speed * dt) / segLen
      if (v.t >= 1) {
        v.t -= 1
        v.seg = (v.seg + 1) % v.route.length
      }
    }

    const a0 = v.route[v.seg]
    const a1 = v.route[(v.seg + 1) % v.route.length]
    const dCol = a1[0] - a0[0]
    const dRow = a1[1] - a0[1]
    let fOffC = 0, fOffR = 0
    if (dCol > 0) { v.dir = 'SE'; fOffR = 0.22 }
    else if (dCol < 0) { v.dir = 'NW'; fOffR = -0.22 }
    else if (dRow > 0) { v.dir = 'SW'; fOffC = -0.22 }
    else { v.dir = 'NE'; fOffC = 0.22 }
    v.curC = a0[0] + dCol * v.t + fOffC
    v.curR = a0[1] + dRow * v.t + fOffR
    const pos = isoToScreen(v.curC, v.curR)
    v.x = pos.x
    v.y = pos.y
    v.z = Math.floor(pos.y) + 2
  }
}

const isBuildingVisible = (b) => {
  if (viewMode.value === 'empty') return false
  if (!buildingToggle.value[b.code]) return false
  if (viewMode.value === 'completed') return true
  const p = placementMap.value[b.slot]
  return p ? Number(p.current_stage) > 0 : false
}

const isDormBuilt = computed(() => {
  const dorm = BUILDINGS.find(b => b.code === 'house_1')
  return dorm ? isBuildingVisible(dorm) : false
})

// 도로 & 횡단보도 & 광장 & 도심 포켓 녹지 판별 (4줄 가로/세로 대로)
const ROAD_LINES = [7, 13, 22, 28]
const CROSS_POS = [6, 8, 12, 16, 19, 23, 27, 29]
const isRoadTile = (c, r) => ROAD_LINES.includes(c) || ROAD_LINES.includes(r)
const isCrossY = (c, r) => ROAD_LINES.includes(c) && !ROAD_LINES.includes(r) && CROSS_POS.includes(r)
const isCrossX = (c, r) => ROAD_LINES.includes(r) && !ROAD_LINES.includes(c) && CROSS_POS.includes(c)
const isCrosswalkTile = (c, r) => isCrossY(c, r) || isCrossX(c, r)
const isPlazaTile = (c, r) => c >= 14 && c <= 21 && r >= 14 && r <= 21
const isPocketGreenTile = (c, r) => {
  if (isRoadTile(c, r) || isPlazaTile(c, r)) return false
  // 초호화 대저택 정원 벨트
  if (c >= 3 && c <= 6 && r >= 16 && r <= 20) return true
  // 남측 체육관·스마트온실 에코 가든
  if (c >= 14 && c <= 21 && r >= 29 && r <= 32) return true
  // 4개 외곽 포켓 공원 녹지대
  if ((c >= 8 && c <= 12) && (r === 6 || r === 29)) return true
  if ((c >= 23 && c <= 27) && (r === 6 || r === 29)) return true
  if ((r >= 14 && r <= 21) && (c === 6 || c === 29)) return true
  return false
}

// 실시간 활성 장애물 Set (건물 3x3 · 분수대 2x2 · 주변빌딩 3x3 · 소품 1x1 — 오브젝트 끄면 즉시 통과, 켜면 절대 회피!)
const activeBlockedSet = computed(() => {
  const set = new Set()
  if (viewMode.value === 'empty') return set
  for (const b of BUILDINGS) {
    if (!isBuildingVisible(b)) continue
    if (b.code === 'plaza') {
      // 중앙 분수대 (17.5, 17.5) 정수 4칸 차단
      for (const cc of [17, 18]) {
        for (const rr of [17, 18]) set.add(`${cc},${rr}`)
      }
      continue
    }
    const bc = Math.round(b.col)
    const br = Math.round(b.row)
    for (let dc = -1; dc <= 1; dc++) {
      for (let dr = -1; dr <= 1; dr++) {
        const cc = bc + dc
        const rr = br + dr
        if (!isRoadTile(cc, rr)) set.add(`${cc},${rr}`)
      }
    }
  }
  if (layerToggle.value.skyline) {
    for (const f of SKYLINE_FILLERS) {
      const fc = Math.round(f.col)
      const fr = Math.round(f.row)
      for (let dc = -1; dc <= 1; dc++) {
        for (let dr = -1; dr <= 1; dr++) {
          const cc = fc + dc
          const rr = fr + dr
          if (!isRoadTile(cc, rr)) set.add(`${cc},${rr}`)
        }
      }
    }
  }
  for (const p of PROPS) {
    if (!layerToggle.value[p.group]) continue
    set.add(`${Math.round(p.col)},${Math.round(p.row)}`)
  }
  return set
})

// 학생 보행 가능 타일 판별:
// 1) 차도(isRoadTile)는 절대 보행 금지 (단, 횡단보도 타일만 수직 횡단 허용!)
// 2) 건물·나무·화단·벤치·가로등·분수대 등 활성 오브젝트 절대 통과 금지!
const isWalkable = (c, r) => {
  if (c < 3 || c >= GRID_SIZE - 3 || r < 3 || r >= GRID_SIZE - 3) return false
  if (viewMode.value === 'empty') return true
  if (activeBlockedSet.value.has(`${c},${r}`)) return false
  if (layerToggle.value.roads && isRoadTile(c, r)) {
    return isCrosswalkTile(c, r)
  }
  return true
}

// 횡단보도 직교 횡단 전용 규칙: 차도 방향으로 절대 꺾지 않고 횡단보도만 직진 횡단!
const canStep = (c1, r1, c2, r2) => {
  if (!isWalkable(c2, r2)) return false
  if (viewMode.value === 'empty' || !layerToggle.value.roads) return true
  const dc = c2 - c1
  const dr = r2 - r1
  if (isCrossY(c2, r2) || isCrossY(c1, r1)) return dc !== 0 && dr === 0
  if (isCrossX(c2, r2) || isCrossX(c1, r1)) return dr !== 0 && dc === 0
  return true
}

// 지면 도로/광장/포켓녹지 타일 (Blender 2:1 아이소메트릭 아스팔트 + 4대로 횡단보도 + 중앙공원 + 도심 잔디 화단)
const groundTiles = computed(() => {
  if (viewMode.value === 'empty') return []
  const arr = []
  for (let r = 2; r < GRID_SIZE - 2; r++) {
    for (let c = 2; c < GRID_SIZE - 2; c++) {
      const road = isRoadTile(c, r) && layerToggle.value.roads
      const plaza = isPlazaTile(c, r) && layerToggle.value.roads
      const pocketGreen = isPocketGreenTile(c, r) && layerToggle.value.nature
      if (!road && !plaza && !pocketGreen) continue
      const pos = isoToScreen(c, r)
      let src = '/city_b/sidewalk_tile.png'
      if (road) {
        const isC = ROAD_LINES.includes(c)
        const isR = ROAD_LINES.includes(r)
        if (isC && isR) src = '/city_b/road_inter.png'
        else if (isCrossY(c, r)) src = '/city_b/road_cross_y.png'
        else if (isCrossX(c, r)) src = '/city_b/road_cross_x.png'
        else if (isC) src = '/city_b/road_y.png'
        else src = '/city_b/road_x.png'
      } else if (plaza) {
        // 컨셉 B 중앙 공원(14..21): 외곽 테두리 + 십자(+) 돌산책로 + 4분면 화사한 잔디광장
        const isParkPath = c === 14 || c === 21 || r === 14 || r === 21 || c === 17 || c === 18 || r === 17 || r === 18
        src = isParkPath ? '/city_b/sidewalk_tile.png' : '/city_b/park_grass.png'
      } else {
        src = '/city_b/park_grass.png'
      }
      arr.push({
        key: `${c}_${r}`,
        x: pos.x,
        y: pos.y,
        src,
        z: Math.floor(pos.y) - 800
      })
    }
  }
  return arr
})

// 안전한 보도블록/공원 보행 후보지 (차도 및 장애물 제외)
const getSafeSidewalkList = () => {
  const out = []
  for (let r = 5; r < GRID_SIZE - 5; r++) {
    for (let c = 5; c < GRID_SIZE - 5; c++) {
      if (!isRoadTile(c, r) && isWalkable(c, r)) out.push([c, r])
    }
  }
  return out.length > 0 ? out : [[17, 19]]
}

// 목표 지점이 장애물/차도라면 가장 가까운 보행 가능 보도 타일로 보정
const resolveNearestWalkable = (tc, tr) => {
  const rc = Math.round(tc)
  const rr = Math.round(tr)
  if (!isRoadTile(rc, rr) && isWalkable(rc, rr)) return [rc, rr]
  for (let rad = 1; rad <= 3; rad++) {
    for (let dc = -rad; dc <= rad; dc++) {
      for (let dr = -rad; dr <= rad; dr++) {
        if (Math.abs(dc) !== rad && Math.abs(dr) !== rad) continue
        const nc = rc + dc
        const nr = rr + dr
        if (!isRoadTile(nc, nr) && isWalkable(nc, nr)) return [nc, nr]
      }
    }
  }
  return null
}

// 100% 장애물·차도 회피 + 횡단보도 전용 BFS 경로탐색 (직선 관통 폴백 제거!)
const findGridPath = (sc, sr, ec, er) => {
  const target = resolveNearestWalkable(ec, er)
  if (!target) return []
  const [tc, tr] = target
  if (sc === tc && sr === tr) return [[tc, tr]]
  const startKey = `${sc},${sr}`
  const endKey = `${tc},${tr}`
  const q = [[sc, sr]]
  const parent = new Map([[startKey, null]])
  const dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]]
  let steps = 0

  while (q.length > 0 && steps < 3200) {
    steps++
    const [cc, cr] = q.shift()
    for (const [dc, dr] of dirs) {
      const nc = cc + dc
      const nr = cr + dr
      const nk = `${nc},${nr}`
      if (parent.has(nk)) continue
      if (!canStep(cc, cr, nc, nr)) continue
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
  return []
}

// ---------------------------------------------------------------------------
// 학생 아바타 AI (스마트팜 8프레임 걷기 + 6종 상호작용 + 기숙사/침낭)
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
    const safeList = getSafeSidewalkList()
    const [sc, sr] = safeList[(i * 7) % safeList.length]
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
      direction: 'SE',
      facingLeft: false,
      walkPhase: Math.random() * 8,
      walkFrame: 0,
      isMoving: false,
      sleeping: false,
      inDorm: false,
      sitBench: null,
      isSeated: false,
      sitPhase: Math.random() * 2,
      state: 'walk',
      stateTimer: 0.5 + Math.random() * 2.5,
      bubble: '',
      buddyIdx: null,
      speed: 95 + Math.random() * 28,
    })
  })
  agents.value = next
}

const routeToTile = (agent, tc, tr) => {
  const gridPath = findGridPath(agent.col, agent.row, tc, tr)
  if (!gridPath || gridPath.length <= 1) {
    agent.path = []
    agent.targetX = agent.x
    agent.targetY = agent.y
    return false
  }
  const wps = gridPath.slice(1).map(([c, r]) => {
    const p = isoToScreen(c, r)
    return { col: c, row: r, x: p.x, y: p.y }
  })
  agent.path = wps
  agent.targetX = wps[0].x
  agent.targetY = wps[0].y
  return true
}

const releaseBench = (agent) => {
  if (agent.isSeated) {
    const exitPt = isoToScreen(agent.col, agent.row)
    agent.x = exitPt.x
    agent.y = exitPt.y
    agent.targetX = exitPt.x
    agent.targetY = exitPt.y
  }
  agent.sitBench = null
  agent.isSeated = false
}

const assignNextBehavior = (agent, allAgents) => {
  releaseBench(agent)
  if (agent.buddyIdx) {
    const old = allAgents.find(a => a.idx === agent.buddyIdx)
    if (old && old.buddyIdx === agent.idx) old.buddyIdx = null
    agent.buddyIdx = null
  }
  const r = Math.random()
  if (r < 0.18 && layerToggle.street) {
    const occupiedKeys = new Set(allAgents.filter(a => a.sitBench).map(a => a.sitBench.key))
    const freeBenches = PROPS.filter(p => p.kind === 'bench' && !occupiedKeys.has(`${p.col},${p.row}`))
    if (freeBenches.length > 0) {
      const bench = pickRandom(freeBenches)
      agent.state = 'sit'
      agent.sitBench = { col: bench.col, row: bench.row, key: `${bench.col},${bench.row}` }
      agent.isSeated = false
      routeToTile(agent, bench.entry[0], bench.entry[1])
      agent.stateTimer = 6 + Math.random() * 5
      agent.bubble = pickRandom(['🪑 벤치에서 휴식~', '☁️ 바람 시원해!', '🎵 잠깐 쉬자'])
      return
    }
  }
  if (r < 0.38) {
    const eatBld = pickRandom(BUILDINGS.filter(b => b.kind === 'eat'))
    agent.state = 'eat'
    routeToTile(agent, eatBld.entry[0], eatBld.entry[1])
    agent.stateTimer = 4.5 + Math.random() * 3.5
    agent.bubble = pickRandom(['🥐 크루아상 냠냠!', '🍦 아이스크림 최고!', '🧋 달콤해!'])
    if (Math.random() < 0.3) pushFeed(`${agent.student_name} 친구가 ${eatBld.name}에서 간식을 먹고 있어요!`)
    return
  }
  if (r < 0.56) {
    const spot = pickRandom([
      { entry: [17, 19], label: '중앙 분수대' },
      { entry: [18, 19], label: '중앙 공원 산책로' },
      { entry: [6, 18],  label: '로열 한옥 대저택 앞' },
    ])
    agent.state = 'photo'
    routeToTile(agent, spot.entry[0], spot.entry[1])
    agent.stateTimer = 4 + Math.random() * 3
    agent.bubble = pickRandom(['📸 찰칵! 인생샷!', '✨ 하나 둘 셋 김치!', '🏯 한옥 대저택 멋지다!'])
    agent._flashed = false
    return
  }
  if (r < 0.74) {
    const cands = allAgents.filter(a => a.idx !== agent.idx && !a.buddyIdx && a.state === 'walk' && !a.inDorm && !a.sleeping)
    if (cands.length > 0) {
      const buddy = pickRandom(cands)
      const [dc, dr] = pickRandom(getSafeSidewalkList())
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
      return
    }
  }
  if (r < 0.87) {
    const sb = pickRandom(BUILDINGS.filter(b => b.kind === 'study' || b.kind === 'bank'))
    agent.state = 'study'
    routeToTile(agent, sb.entry[0], sb.entry[1])
    agent.stateTimer = 4.5 + Math.random() * 3.5
    agent.bubble = sb.kind === 'bank' ? '💰 젤리 은행 저축 완료!' : '📖 오늘의 독서왕!'
    return
  }
  const [dc, dr] = pickRandom(getSafeSidewalkList())
  agent.state = 'walk'
  routeToTile(agent, dc, dr)
  agent.stateTimer = 3 + Math.random() * 3
  agent.bubble = Math.random() < 0.2 ? pickRandom(['🚶 우리반 대도시 넓다!', '✨ 신난다!', '🌿 산책 중~']) : ''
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
      if (a.sitBench || a.isSeated) releaseBench(a)
      if (dormReady) {
        a.sleeping = false
        if (!a.inDorm && a.state !== 'go_dorm') {
          a.state = 'go_dorm'
          a.bubble = '🌙 기숙사로 가자~'
          const dormBld = BUILDINGS.find(b => b.code === 'house_1')
          routeToTile(a, dormBld ? dormBld.entry[0] : 23, dormBld ? dormBld.entry[1] : 10)
        }
      } else {
        a.inDorm = false
        if (!a.sleeping) {
          a.sleeping = true
          a.isMoving = false
          a.walkFrame = 0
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

    // 실시간 장애물·차도 재검사: 오브젝트 ON으로 앞길이 막히면 즉시 우회!
    if (a.path && a.path.length > 0 && !canStep(a.col, a.row, a.path[0].col, a.path[0].row)) {
      a.path = []
      a.targetX = a.x
      a.targetY = a.y
      a.isMoving = false
      a.walkFrame = 0
      a.stateTimer = 0.1
    }

    const dx = a.targetX - a.x
    const dy = a.targetY - a.y
    const dist = Math.hypot(dx, dy)

    if (dist > 4) {
      const step = Math.min(dist, a.speed * dt)
      a.x += (dx / dist) * step
      a.y += (dy / dist) * step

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
      if (reached) { a.col = reached.col; a.row = reached.row }
      if (a.path.length > 0) {
        a.targetX = a.path[0].x
        a.targetY = a.path[0].y
      } else {
        a.isMoving = false
        a.walkFrame = 0
        if (a.state === 'go_dorm') { a.inDorm = true; a.bubble = '' }
      }
    } else {
      a.isMoving = false
      a.walkFrame = 0
      if (a.state === 'go_dorm') { a.inDorm = true; a.bubble = ''; continue }
      if (a.state === 'sit' && a.sitBench) {
        if (!layerToggle.street) {
          releaseBench(a)
          assignNextBehavior(a, list)
          continue
        }
        const bp = isoToScreen(a.sitBench.col, a.sitBench.row)
        a.x = bp.x - 3
        a.y = bp.y + 6
        a.targetX = a.x
        a.targetY = a.y
        a.isSeated = true
        a.direction = 'SW'
        a.facingLeft = false
        a.sitPhase = (a.sitPhase || 0) + dt * 2.2
      }
      if (a.state === 'photo' && !a._flashed) {
        a._flashed = true
        triggerFlash(a.x, a.y - 38)
        if (Math.random() < 0.5) pushFeed(`📸 ${a.student_name} 친구가 명소에서 기념사진을 찍었어요!`)
      }
      a.stateTimer -= dt
      if (a.stateTimer <= 0) assignNextBehavior(a, list)
    }
  }

  updateVehicles(dt)

  zoom.value += (targetZoom.value - zoom.value) * Math.min(1, dt * 8)
  if (followStudentIdx.value) {
    const target = list.find(a => a.idx === followStudentIdx.value)
    if (target) {
      const dormBld = BUILDINGS.find(b => b.code === 'house_1') || { col: 25, row: 10 }
      const fx = target.inDorm ? isoToScreen(dormBld.col, dormBld.row).x : target.x
      const fy = target.inDorm ? isoToScreen(dormBld.col, dormBld.row).y : target.y - 25
      camX.value += (fx - camX.value) * Math.min(1, dt * 6)
      camY.value += (fy - camY.value) * Math.min(1, dt * 6)
    }
  }

  rafId = requestAnimationFrame(tick)
}

// Camera Controls
const worldTransformStyle = computed(() => {
  const vw = typeof window !== 'undefined' ? window.innerWidth : 1920
  const vh = typeof window !== 'undefined' ? window.innerHeight : 1080
  return {
    width: `${WORLD_W}px`,
    height: `${WORLD_H}px`,
    transform: `translate(${vw / 2 - camX.value * zoom.value}px, ${vh / 2 - camY.value * zoom.value}px) scale(${zoom.value})`,
    transformOrigin: '0 0',
  }
})

const onWheel = (e) => {
  e.preventDefault()
  const factor = e.deltaY < 0 ? 1.12 : 0.89
  targetZoom.value = Math.max(0.22, Math.min(2.2, targetZoom.value * factor))
}
const onPointerDown = (e) => {
  if (e.button !== 0) return
  isDragging.value = true
  dragStartX = e.clientX; dragStartY = e.clientY
  dragCamStartX = camX.value; dragCamStartY = camY.value
}
const onPointerMove = (e) => {
  if (!isDragging.value) return
  const dx = e.clientX - dragStartX
  const dy = e.clientY - dragStartY
  if (Math.hypot(dx, dy) > 6 && followStudentIdx.value) followStudentIdx.value = null
  camX.value = Math.max(300, Math.min(WORLD_W - 300, dragCamStartX - dx / zoom.value))
  camY.value = Math.max(200, Math.min(WORLD_H - 200, dragCamStartY - dy / zoom.value))
}
const onPointerUp = () => { isDragging.value = false }

const focusStudent = (idx) => {
  if (followStudentIdx.value === idx) { followStudentIdx.value = null; return }
  followStudentIdx.value = idx
  targetZoom.value = 1.45
}

const focusBuilding = (b) => {
  followStudentIdx.value = null
  const p = isoToScreen(b.col, b.row)
  camX.value = p.x
  camY.value = p.y - 40
  targetZoom.value = 0.95
}

const resetCameraOverview = () => {
  followStudentIdx.value = null
  camX.value = ORIGIN_X
  camY.value = ORIGIN_Y + 17.5 * TILE_H
  targetZoom.value = 0.34
}
const zoomBy = (delta) => { targetZoom.value = Math.max(0.22, Math.min(2.2, targetZoom.value + delta)) }

const jumpDayNight = () => {
  if (isNight.value) {
    gameMinutes.value = 10 * 60
    pushFeed('☀️ 아침이 밝았습니다! 친구들이 하루를 시작해요.')
  } else {
    gameMinutes.value = 21 * 60
    pushFeed(isDormBuilt.value
      ? '🌙 밤이 되었습니다! 친구들이 우리반 기숙사로 귀가합니다.'
      : '🌙 밤이 되었습니다! 기숙사가 없어 친구들이 침낭을 펴고 잡니다.')
  }
}

const getBuildingStage = (b) => {
  if (!isBuildingVisible(b)) return 0
  if (viewMode.value === 'completed') return b.maxStage
  const p = placementMap.value[b.slot]
  return p ? Number(p.current_stage) : 0
}

const getBuildingImg = (b) => {
  const st = getBuildingStage(b)
  if (st <= 0) return ''
  if (st >= b.maxStage) return b.img
  const cardNo = b.cardStart + st - 1
  return `/city_cards/card_${String(cardNo).padStart(3, '0')}.png`
}

const openBuildingModal = (b) => {
  const p = placementMap.value[b.slot]
  selectedBuilding.value = {
    ...b,
    currentStage: getBuildingStage(b),
    realStage: p ? Number(p.current_stage) : 0,
    contributors: cityData.value?.contributors_by_slot?.[b.slot] || []
  }
  isBuildingModalOpen.value = true
}

const fetchCityState = async () => {
  const queryCode = typeof route.query.idnt_code === 'string' ? route.query.idnt_code : ''
  if (queryCode && !sessionStorage.getItem('t_idnt_code')) sessionStorage.setItem('t_idnt_code', queryCode)
  const tCode = sessionStorage.getItem('t_idnt_code') || queryCode
  if (!tCode) { authError.value = '선생님 로그인 토큰이 필요합니다.'; isLoading.value = false; return }
  try {
    const res = await apiPost('city.php', { mode: 'getCityState', t_idnt_code: tCode })
    if (res.result === 'SUCCESS') {
      cityData.value = res.data
      authError.value = ''
      initAgents(res.data.students || [])
      if (!scanStudentIdx.value && res.data.students?.length > 0) scanStudentIdx.value = res.data.students[0].idx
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
  if (!scanQrCode.value.trim() || !scanStudentIdx.value) return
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
  if (!document.fullscreenElement) { document.documentElement.requestFullscreen?.(); isFullscreen.value = true }
  else { document.exitFullscreen?.(); isFullscreen.value = false }
}
const openPrint150 = () => window.open('/teacher/city-print?idnt_code=' + sessionStorage.getItem('t_idnt_code'), '_blank')

onMounted(async () => {
  await fetchCityState()
  if (!authError.value) {
    pushFeed('🎉 컨셉 B K-스마트 대도시(2배 확장)가 열렸습니다!')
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
    class="fixed inset-0 z-[9999] overflow-hidden select-none"
    :class="[isDragging ? 'cursor-grabbing' : 'cursor-grab', viewMode === 'empty' ? 'bg-[#5ab44a]' : 'bg-gradient-to-b from-sky-400 via-sky-200 to-[#cfd8e3]']"
    @wheel.prevent="onWheel"
    @pointerdown="onPointerDown"
    @pointermove="onPointerMove"
    @pointerup="onPointerUp"
    @pointerleave="onPointerUp"
  >
    <div v-if="isLoading" class="w-full h-full flex flex-col items-center justify-center bg-slate-950 text-white space-y-3">
      <div class="animate-spin w-12 h-12 border-4 border-sky-400 border-t-transparent rounded-full"></div>
      <p class="font-black text-lg">K-스마트 젤리 대도시를 불러오는 중...</p>
    </div>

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

    <template v-else>
      <!-- 36x36 초대형 아이소메트릭 대도시 월드 -->
      <div class="absolute top-0 left-0 will-change-transform" :style="worldTransformStyle">
        <!-- 도심 보도블록 대지 (건물없음 모드에서만 초록 초원) -->
        <div
          v-if="viewMode !== 'empty'"
          class="absolute inset-0 pointer-events-none"
          style="background: radial-gradient(circle at 50% 48%, #d8e0ea 0%, #c6cfd9 60%, #b0bcc9 100%);"
        >
          <div
            class="absolute inset-0 opacity-30"
            style="background-image: linear-gradient(26.5deg, #94a3b8 1px, transparent 1px), linear-gradient(153.5deg, #94a3b8 1px, transparent 1px); background-size: 90px 45px;"
          ></div>
        </div>
        <div
          v-else
          class="absolute inset-0 pointer-events-none"
          style="background: radial-gradient(circle at 50% 48%, #8be06e 0%, #5eb94c 58%, #428f39 100%);"
        >
          <div
            class="absolute inset-0 opacity-15"
            style="background-image: linear-gradient(26.5deg, #ffffff 1px, transparent 1px), linear-gradient(153.5deg, #ffffff 1px, transparent 1px); background-size: 90px 45px;"
          ></div>
        </div>

        <!-- 1. 도로·횡단보도·중앙공원 타일 (TILE_W=180 2:1 아이소메트릭 정밀 밀착) -->
        <img
          v-for="t in groundTiles"
          :key="t.key"
          :src="t.src"
          alt=""
          class="pixel-art absolute pointer-events-none"
          :style="{ left: (t.x - 91) + 'px', top: (t.y - 91) + 'px', width: '182px', height: '182px', zIndex: t.z }"
        />

        <!-- 2. 도심 스카이라인 주변 빌딩군 -->
        <template v-if="viewMode !== 'empty' && layerToggle.skyline">
          <img
            v-for="(f, fi) in SKYLINE_FILLERS"
            :key="'sky_' + fi"
            :src="f.img"
            alt=""
            class="pixel-art object-contain absolute pointer-events-none drop-shadow-lg"
            :style="{
              left: isoToScreen(f.col, f.row).x + 'px',
              top: isoToScreen(f.col, f.row).y + 'px',
              width: (260 * f.scale) + 'px',
              height: (260 * f.scale) + 'px',
              transform: 'translate(-50%, -74%)',
              zIndex: Math.floor(isoToScreen(f.col, f.row).y)
            }"
          />
        </template>

        <!-- 3. 조경·버스정류장·벤치·가로등 -->
        <template v-if="viewMode !== 'empty'">
          <div
            v-for="(p, pi) in PROPS"
            :key="'prop_' + pi"
            v-show="layerToggle[p.group]"
            class="absolute pointer-events-none"
            :style="{
              left: isoToScreen(p.col, p.row).x + 'px',
              top: isoToScreen(p.col, p.row).y + 'px',
              transform: 'translate(-50%, -68%)',
              zIndex: Math.floor(isoToScreen(p.col, p.row).y)
            }"
          >
            <img
              :src="p.img"
              alt=""
              class="pixel-art object-contain"
              :class="p.kind === 'bus' ? 'w-[120px] h-[120px]'
                : p.kind === 'lamp' ? 'w-[92px] h-[116px]'
                : p.kind === 'flower' ? 'w-[96px] h-[72px]'
                : p.kind === 'patch' ? 'w-[116px] h-[76px]'
                : p.kind === 'hedge' ? 'w-[108px] h-[86px]'
                : p.kind === 'grass' ? 'w-[118px] h-[78px]'
                : p.kind === 'pine' ? 'w-[106px] h-[150px]'
                : p.kind === 'bench' ? 'w-[86px] h-[86px]'
                : 'w-[126px] h-[138px]'"
            />
            <div v-if="p.kind === 'lamp' && isNight" class="absolute left-1/2 top-4 -translate-x-1/2 w-40 h-40 rounded-full bg-amber-300/45 blur-2xl"></div>
          </div>
        </template>

        <!-- 4. 16개 주요 건물 (은행 타워 + 초호화 대저택 1채 + 학교 + 기숙사 등) -->
        <div
          v-for="b in BUILDINGS"
          :key="b.code"
          @click.stop="openBuildingModal(b)"
          class="absolute cursor-pointer group"
          :style="{
            left: isoToScreen(b.col, b.row).x + 'px',
            top: isoToScreen(b.col, b.row).y + 'px',
            transform: 'translate(-50%, -74%)',
            zIndex: Math.floor(isoToScreen(b.col, b.row).y) + 5
          }"
        >
          <div v-if="getBuildingStage(b) > 0" class="relative flex flex-col items-center">
            <img
              :src="getBuildingImg(b)"
              :alt="b.name"
              class="pixel-art object-contain drop-shadow-2xl transition-transform group-hover:scale-105"
              :style="{ width: (268 * b.scale) + 'px', height: (268 * b.scale) + 'px' }"
            />
            <div v-if="isNight" class="absolute inset-0 m-auto w-40 h-28 rounded-full bg-amber-300/30 blur-2xl pointer-events-none"></div>
            <div
              class="absolute -top-3 whitespace-nowrap px-3.5 py-1 rounded-full text-xs font-black shadow-lg border"
              :class="b.kind === 'luxury'
                ? 'bg-gradient-to-r from-amber-400 to-yellow-300 text-amber-950 border-white'
                : b.kind === 'bank'
                  ? 'bg-sky-600/95 text-white border-amber-300'
                  : b.kind === 'dorm'
                    ? (isNight ? 'bg-indigo-900/95 text-amber-200 border-amber-300 animate-pulse' : 'bg-emerald-700/95 text-white border-emerald-200')
                    : 'bg-slate-900/85 text-white border-white/25'"
            >
              {{ b.kind === 'dorm' && isNight ? `🏠 ${b.name} · 💤 ${dormSleepingCount}명 취침` : b.name }}
            </div>
          </div>

          <div
            v-else
            class="w-44 h-24 rounded-3xl border-4 border-dashed border-white/55 bg-black/20 flex flex-col items-center justify-center text-white text-center p-2"
          >
            <span class="text-xl">{{ b.kind === 'dorm' ? '⛺' : '🚧' }}</span>
            <p class="text-xs font-black">{{ b.name }} 부지</p>
          </div>
        </div>

        <!-- 4.5. 도심 대로 순환 차량 (버스·스쿨버스·전기차·택배차) -->
        <template v-if="viewMode !== 'empty' && layerToggle.roads && layerToggle.vehicles">
          <img
            v-for="v in vehicles"
            :key="v.id"
            :src="`/city_b/${v.prefix}_${v.dir}.png`"
            alt=""
            class="pixel-art object-contain absolute pointer-events-none drop-shadow-md"
            :style="{
              left: v.x + 'px',
              top: v.y + 'px',
              width: v.size + 'px',
              height: v.size + 'px',
              transform: 'translate(-50%, -68%)',
              zIndex: v.z
            }"
          />
        </template>

        <!-- 5. 실제 학생 픽셀 아바타들 (스마트팜 8프레임 걷기 + 침낭 + 클릭 포커싱) -->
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
            zIndex: agent.isSeated && agent.sitBench
              ? Math.floor(isoToScreen(agent.sitBench.col, agent.sitBench.row).y) + 4
              : Math.floor(agent.y) + 25
          }"
        >
          <div
            v-if="followStudentIdx === agent.idx"
            class="absolute left-1/2 bottom-0 -translate-x-1/2 w-24 h-12 rounded-full border-4 border-amber-300 bg-amber-300/20 animate-pulse pointer-events-none"
          ></div>
          <div
            v-if="agent.bubble"
            class="absolute -top-14 left-1/2 -translate-x-1/2 whitespace-nowrap bg-white/95 text-slate-900 text-[13px] font-black px-3 py-1 rounded-2xl shadow-lg border-2 border-slate-800/15 animate-bounce-soft pointer-events-none"
          >
            {{ agent.bubble }}
          </div>
          <div
            class="absolute -top-6 left-1/2 -translate-x-1/2 whitespace-nowrap px-2.5 py-0.5 rounded-full text-[12px] font-black shadow-md border pointer-events-none"
            :class="followStudentIdx === agent.idx
              ? 'bg-amber-400 text-amber-950 border-white scale-110'
              : (agent.gender === '여' ? 'bg-pink-600/90 text-white border-pink-200/70' : 'bg-blue-700/90 text-white border-blue-200/70')"
          >
            {{ agent.student_name }}
          </div>
          <div
            class="relative"
            :style="{
              transform: agent.sleeping
                ? 'translateY(14px)'
                : agent.isSeated
                  ? 'translateY(0px)'
                  : `scaleX(${agent.isMoving && agent.facingLeft ? -1 : 1})`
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
                :sitting="agent.isSeated"
                :sit-frame="Math.floor(agent.sitPhase || 0) % 2"
                size="sm"
                class="!w-full !h-full"
              />
            </div>
            <div v-if="!agent.sleeping && !agent.isSeated" class="h-2.5 bg-black/30 rounded-full blur-[2px] mx-auto -mt-2" :style="{ width: agent.isMoving ? '36px' : '44px' }"></div>
          </div>
        </div>

        <!-- 사진 플래시 -->
        <div
          v-for="fl in photoFlashes"
          :key="fl.id"
          class="absolute pointer-events-none z-[6000]"
          :style="{ left: fl.x + 'px', top: fl.y + 'px', transform: 'translate(-50%, -50%)' }"
        >
          <div class="w-32 h-32 rounded-full bg-white/95 blur-md animate-ping"></div>
        </div>
      </div>

      <!-- 낮/노을/밤 오버레이 -->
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
      <div v-if="showHud" class="fixed top-4 left-4 z-[200] flex items-center gap-3">
        <div class="bg-slate-900/85 backdrop-blur-md text-white px-5 py-3 rounded-3xl border border-white/15 shadow-2xl flex items-center gap-4">
          <div>
            <p class="text-[10px] font-black tracking-[0.22em] text-sky-300 uppercase">
              K-SMART METROPOLIS · {{ cityData?.teacher?.class_name }}
            </p>
            <h1 class="text-xl font-black flex items-center gap-2 mt-0.5">
              <span>우리반 젤리 대도시</span>
              <span class="text-xs font-black px-2.5 py-0.5 rounded-full bg-white/15 text-amber-200 border border-white/20">
                {{ timeBadgeLabel }}
              </span>
            </h1>
          </div>
        </div>

        <div v-if="followedAgent" class="bg-amber-400 text-amber-950 px-4 py-2.5 rounded-2xl shadow-2xl font-black text-xs flex items-center gap-2 border-2 border-white">
          <span>🎯 추적 중: {{ followedAgent.student_name }}</span>
          <button @click="followStudentIdx = null" class="px-2 py-0.5 rounded-lg bg-amber-950/15 hover:bg-amber-950/25">해제</button>
        </div>
      </div>

      <!-- 상단 우측 컨트롤 바 -->
      <div class="fixed top-4 right-4 z-[200] flex items-center gap-2">
        <div v-if="showHud" class="flex flex-wrap items-center gap-1.5 bg-slate-900/85 backdrop-blur-md p-2 rounded-2xl border border-white/15 shadow-2xl">
          <div class="flex bg-white/10 p-0.5 rounded-xl">
            <button @click="viewMode = 'completed'" class="px-2.5 py-1.5 rounded-lg text-xs font-black" :class="viewMode === 'completed' ? 'bg-amber-400 text-amber-950' : 'text-white/75'">🏙️ 완성</button>
            <button @click="viewMode = 'live'" class="px-2.5 py-1.5 rounded-lg text-xs font-black" :class="viewMode === 'live' ? 'bg-sky-500 text-white' : 'text-white/75'">🏗️ QR건설</button>
            <button @click="viewMode = 'empty'" class="px-2.5 py-1.5 rounded-lg text-xs font-black" :class="viewMode === 'empty' ? 'bg-emerald-500 text-white' : 'text-white/75'">🌱 건물없음</button>
          </div>
          <button @click="jumpDayNight" class="px-2.5 py-1.5 rounded-xl text-xs font-black bg-indigo-500 text-white">
            {{ isNight ? '☀️ 낮' : '🌙 밤' }}
          </button>
          <div class="flex items-center bg-white/10 rounded-xl p-0.5">
            <button @click="zoomBy(-0.18)" class="px-2 py-1 text-xs font-black text-white hover:bg-white/15 rounded-lg">－</button>
            <span class="px-1 text-[11px] font-mono font-bold text-white/80">{{ Math.round(zoom * 100) }}%</span>
            <button @click="zoomBy(0.18)" class="px-2 py-1 text-xs font-black text-white hover:bg-white/15 rounded-lg">＋</button>
            <button @click="resetCameraOverview" class="px-2 py-1 text-xs font-black text-amber-300 hover:bg-white/15 rounded-lg">전체</button>
          </div>
          <button @click="isScanModalOpen = true" class="px-2.5 py-1.5 rounded-xl text-xs font-black bg-emerald-500 text-white">+ QR</button>
          <button @click="openPrint150" class="px-2.5 py-1.5 rounded-xl text-xs font-black bg-purple-500 text-white">🖨️ 150장</button>
          <button @click="toggleFullscreen" class="px-2.5 py-1.5 rounded-xl text-xs font-black bg-white/10 text-white">{{ isFullscreen ? '창모드' : '전체화면' }}</button>
        </div>
        <button @click="showHud = !showHud" class="px-3 py-2 rounded-2xl text-xs font-black bg-slate-900/85 text-white border border-white/20 shadow-xl">
          {{ showHud ? 'HUD 숨김' : 'HUD 표시' }}
        </button>
      </div>

      <!-- 우측: 오브젝트 ON/OFF 테스트 리스트 패널 -->
      <div v-if="showHud" class="fixed top-20 right-4 z-[200] w-[290px]" @wheel.stop @pointerdown.stop>
        <div class="bg-slate-900/90 backdrop-blur-md text-white p-3.5 rounded-3xl border border-white/15 shadow-2xl space-y-2.5">
          <div class="flex items-center justify-between">
            <span class="text-xs font-black text-sky-300 uppercase tracking-wider">🧩 오브젝트 ON/OFF 테스트</span>
            <div class="flex items-center gap-1">
              <button @click="setAllObjects(true)" class="px-2 py-0.5 rounded-lg bg-emerald-500/80 text-[10px] font-black">전체ON</button>
              <button @click="setAllObjects(false)" class="px-2 py-0.5 rounded-lg bg-rose-500/80 text-[10px] font-black">전체OFF</button>
              <button @click="showObjectPanel = !showObjectPanel" class="px-1.5 text-[10px] font-bold text-white/70">
                {{ showObjectPanel ? '접기' : '열기' }}
              </button>
            </div>
          </div>

          <div v-if="showObjectPanel" class="space-y-2 max-h-[60vh] overflow-y-auto pr-1">
            <!-- 레이어 그룹 토글 -->
            <div class="grid grid-cols-2 gap-1.5 pb-2 border-b border-white/10">
              <label class="flex items-center gap-1.5 bg-white/5 px-2.5 py-1.5 rounded-xl text-[11px] font-bold cursor-pointer">
                <input type="checkbox" v-model="layerToggle.roads" class="accent-sky-400" />
                <span>🛣️ 도로·광장</span>
              </label>
              <label class="flex items-center gap-1.5 bg-white/5 px-2.5 py-1.5 rounded-xl text-[11px] font-bold cursor-pointer">
                <input type="checkbox" v-model="layerToggle.nature" class="accent-emerald-400" />
                <span>🌳 나무·꽃밭</span>
              </label>
              <label class="flex items-center gap-1.5 bg-white/5 px-2.5 py-1.5 rounded-xl text-[11px] font-bold cursor-pointer">
                <input type="checkbox" v-model="layerToggle.street" class="accent-amber-400" />
                <span>🚏 벤치·가로등</span>
              </label>
              <label class="flex items-center gap-1.5 bg-white/5 px-2.5 py-1.5 rounded-xl text-[11px] font-bold cursor-pointer">
                <input type="checkbox" v-model="layerToggle.skyline" class="accent-purple-400" />
                <span>🏢 주변 빌딩군</span>
              </label>
              <label class="flex items-center gap-1.5 bg-white/5 px-2.5 py-1.5 rounded-xl text-[11px] font-bold cursor-pointer col-span-2">
                <input type="checkbox" v-model="layerToggle.vehicles" class="accent-cyan-400" />
                <span>🚌 대로 주행 차량 (버스·전기차·택배)</span>
              </label>
            </div>

            <!-- 개별 주요 건물 16채 ON/OFF + 위치 이동 -->
            <div class="space-y-1">
              <div
                v-for="b in BUILDINGS"
                :key="b.code"
                class="flex items-center justify-between gap-2 px-2.5 py-1.5 rounded-xl transition-colors"
                :class="buildingToggle[b.code] ? 'bg-white/10' : 'bg-white/5 opacity-55'"
              >
                <label class="flex items-center gap-2 cursor-pointer flex-1 min-w-0">
                  <input type="checkbox" v-model="buildingToggle[b.code]" class="accent-amber-400 shrink-0" />
                  <span class="text-xs font-bold truncate">{{ b.name }}</span>
                </label>
                <button
                  @click="focusBuilding(b)"
                  class="px-2 py-0.5 rounded-lg bg-white/10 hover:bg-amber-400 hover:text-amber-950 text-[10px] font-black shrink-0"
                >이동</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 좌측 하단: 학생 카메라 포커싱 패널 -->
      <div v-if="showHud" class="fixed bottom-4 left-4 z-[200] w-[265px]" @wheel.stop @pointerdown.stop>
        <div class="bg-slate-900/85 backdrop-blur-md text-white p-3.5 rounded-3xl border border-white/15 shadow-2xl">
          <div class="flex items-center justify-between mb-2">
            <span class="text-[11px] font-black text-amber-300 uppercase">🎯 학생 포커싱 ({{ agents.length }}명)</span>
            <button @click="showStudentPanel = !showStudentPanel" class="text-[10px] font-bold text-white/60 hover:text-white">
              {{ showStudentPanel ? '접기' : '열기' }}
            </button>
          </div>
          <div v-if="showStudentPanel" class="grid grid-cols-3 gap-1.5 max-h-[160px] overflow-y-auto pr-1">
            <button
              v-for="a in agents"
              :key="a.idx"
              @click="focusStudent(a.idx)"
              class="px-2 py-1.5 rounded-xl text-[11px] font-black truncate transition-all border"
              :class="followStudentIdx === a.idx ? 'bg-amber-400 text-amber-950 border-white shadow' : 'bg-white/10 text-white/90 border-white/10 hover:bg-white/20'"
            >
              {{ a.student_name }}
            </button>
          </div>
        </div>
      </div>
    </template>

    <!-- 건물 상세 모달 -->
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
              <span class="text-xs font-bold text-amber-600">+{{ c.contrib_point }}pt</span>
            </div>
          </div>
        </div>
      </div>
    </UModal>

    <!-- 교사용 QR 건설 모달 -->
    <UModal v-model="isScanModalOpen">
      <div class="p-6 space-y-4">
        <h3 class="text-lg font-black text-gray-800">실물 QR 카드 도시 건설 (1회성 · 순차 배치)</h3>
        <UFormGroup label="기여 학생 선택">
          <select v-model="scanStudentIdx" class="w-full border rounded-xl px-3 py-2 text-sm font-bold">
            <option v-for="s in (cityData?.students || [])" :key="s.idx" :value="s.idx">{{ s.student_number }}번 {{ s.student_name }}</option>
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
