<template>
    <div style="display: flex; justify-content: center;">
        <div class="game-container" @keydown="onKeyDown" @keyup="onKeyUp" tabindex="0" ref="gameRef">
            <div class="info-display">
                <div>歷史最高層數：{{ hisHighestLayer }}</div>
                <div>最高層數：{{ player.highestLayer }}</div>
                <div>當前層數：{{ currentLayer }}</div>
            </div>


            <div class="background" :style="{ backgroundPositionX: -cameraX + 'px' }" />

            <div v-for="(platform, index) in platformsToRender" :key="index" class="platform" :style="{
                left: platform.x - cameraX + 'px',
                bottom: platform.y - cameraY + 'px',
                width: platform.width + 'px',
                height: platform.height + 'px',
                backgroundColor: platform.canHitHead ? '#2f2f2f' : '#ff3d3d',
                border: platform.canStand ? 'none' : '10px dotted #ffffff'
            }"></div>


            <div class="player" :style="{
                left: player.x - cameraX + 'px',
                bottom: player.y - cameraY + 'px',
            }"></div>
        </div>
    </div>
</template>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'

interface Platform {
    x: number
    y: number
    width: number
    height: number
    canStand: boolean
    canHitHead: boolean
    canChange: boolean
    layer: number
}

interface Player {
    x: number
    y: number
    width: number
    height: number
    dx: number
    dy: number
    onGround: boolean
    highestLayer: number
}

const gameRef = ref<HTMLDivElement | null>(null)

const screenWidth = 4000
const gravity = 0.5
const jumpForce = 15
const moveSpeed = 5
const platMaxX = 250
const platMinX = 100
const platH = 20
const playerposX_vw = 25
const initialPlayerX = vwToPx(playerposX_vw)
const jumpH = simulateMaxJumpHeight(jumpForce, gravity)
const floorH = jumpH - 30
const updateFrequency = 1000 / 60
const randerCloseFloor = Math.ceil(vhToPx(100) / floorH)
const cookieHisHighestLayer = ref(0)

console.log(`將會渲染相鄰${randerCloseFloor}層`)

const player = ref<Player>({
    x: initialPlayerX,
    y: platH + 5,
    width: 50,
    height: 50,
    dx: 0,
    dy: 0,
    onGround: false,
    highestLayer: 0,
})

const keys = {
    left: false,
    right: false,
    up: false,
}

const layers: { y: number, count: number }[] = []
const layeredPlatforms = ref<{ [layer: number]: Platform[] }>({})

const cameraX = ref(0)
const cameraY = ref(0)
const createdLayer = ref<number[]>([])

const currentLayer = computed(() => {
    return Math.floor(player.value.y / floorH)
})
const platformsToRender = computed(() => {
    const range = randerCloseFloor
    const cl = currentLayer.value
    const result: Platform[] = []

    for (let l = cl - range; l <= cl + range; l++) {
        if (layeredPlatforms.value[l]) {
            result.push(...layeredPlatforms.value[l])
        }
    }
    return result
})
const hisHighestLayer = computed(() => {
    return Math.max(cookieHisHighestLayer.value, player.value.highestLayer)
})


function simulateMaxJumpHeight(jumpForce: number, gravity: number): number {
    let dy = jumpForce
    let y = 0

    while (dy > 0) {
        y += dy
        dy -= gravity
    }

    return y
}

const onKeyDown = (e: KeyboardEvent) => {
    // console.log(e.key, e.code)
    if (e.key == 'ArrowLeft' || e.key == 'a') keys.left = true
    if (e.key == 'ArrowRight' || e.key == 'd') keys.right = true
    if ((e.key == 'ArrowUp' || e.key == 'w' || e.code == "Space") && player.value.onGround) {
        player.value.dy = jumpForce
        player.value.onGround = false
    }
}

const onKeyUp = (e: KeyboardEvent) => {
    if (e.key == 'ArrowLeft' || e.key == 'a') keys.left = false
    if (e.key == 'ArrowRight' || e.key == 'd') keys.right = false
    if (e.key == "q") {
        console.log(JSON.parse(JSON.stringify(player.value)))
        console.log(cameraX.value)
        console.log(vwToPx(100))
        console.log(screenWidth)
        console.log(screenWidth - player.value.width - moveSpeed)
        console.log(player.value.x < screenWidth - player.value.width - moveSpeed)


    }
}

function vwToPx(vw: number): number {
    return (window.innerWidth * vw) / 100
}

function vhToPx(vh: number): number {
    return (window.innerHeight * vh) / 100
}

function findNonOverlapX(
    width: number,
    layerWidth: number,
    usedRanges: [number, number][],
    prevLayer: Platform[]
): number {
    for (let tryI = 0; tryI < 100; tryI++) {
        let candidateX = 0
        if (prevLayer.length == 0) {
            candidateX = Math.floor(Math.random() * (layerWidth - width))
        } else {
            const support = prevLayer[Math.floor(Math.random() * prevLayer.length)]
            const supportStart = support.x
            const supportEnd = support.x + support.width

            const minX = supportStart - width - moveSpeed * (jumpForce / (gravity * updateFrequency)) - 10
            const maxX = supportEnd + width + moveSpeed * (jumpForce / (gravity * updateFrequency)) - 10

            if (minX > maxX) continue
            candidateX = Math.floor(Math.random() * (maxX - minX)) + minX
            if (candidateX > screenWidth - width) continue
        }

        const candidateRange: [number, number] = [candidateX, candidateX + width]
        const overlap = usedRanges.some(([s, e]) => !(candidateRange[1] <= s || candidateRange[0] >= e))

        if (!overlap) return candidateX
    }
    return 0
}


function generatePlatforms(fromLayer: number = 1, layerCount: number = 5) {
    for (let index = 0; index < layerCount; index++) {
        const layer = index + fromLayer
        const y = floorH * layer - 20
        const count = Math.floor(Math.random() * 5 + 5)
        layers.push({ y, count })

        const prevLayer = layeredPlatforms.value[layer - 1] || []
        const usedRanges: [number, number][] = []
        const newPlatforms: Platform[] = []

        for (let i = 0; i < count; i++) {
            const width = Math.floor(Math.random() * (platMaxX - platMinX)) + platMinX
            const x = findNonOverlapX(width, screenWidth, usedRanges, prevLayer)
            if (x == 0) {
                continue
            }

            usedRanges.push([x, x + width])

            newPlatforms.push({
                x,
                y,
                width,
                height: platH,
                canStand: Math.random() > 0.3,
                canHitHead: Math.random() > 0.5,
                canChange: true,
                layer,
            })
        }

        layeredPlatforms.value[layer] = newPlatforms
    }
}



// 平台每秒隨機變動屬性
function randomPlatformMutation() {
    for (const plat of platformsToRender.value) {
        if (plat.canChange) {
            const changeProbability = plat.canStand ? 0.05 : 0.7
            if (Math.random() < changeProbability) {
                if ((plat.canStand && Math.random() < 0.5) || !plat.canStand) {
                    plat.canStand = !plat.canStand
                }
            }
            if (Math.random() < 0.25) {
                plat.canHitHead = !plat.canHitHead
            }
        }
    }
}

function checkCollisions() {
    player.value.onGround = false
    const px = player.value.x
    const py = player.value.y
    const pw = player.value.width
    const ph = player.value.height

    for (const plat of platformsToRender.value) {
        const isOnPlatform =
            plat.canStand &&
            px + pw > plat.x &&
            px < plat.x + plat.width &&
            py <= plat.y + plat.height &&
            py - player.value.dy >= plat.y + plat.height &&
            player.value.dy <= 0

        if (isOnPlatform) {
            player.value.y = plat.y + plat.height
            player.value.dy = 0
            player.value.onGround = true
            // console.log("HH")
        }

        const isHittingHead =
            plat.canHitHead &&
            px + pw > plat.x &&
            px < plat.x + plat.width &&
            py + ph >= plat.y &&
            py < plat.y &&
            player.value.dy > 0

        if (isHittingHead) {
            player.value.y = plat.y - ph
            player.value.dy = 0
        }

        if (player.value.onGround) {
            if (plat.layer > player.value.highestLayer) {
                player.value.highestLayer = plat.layer

                if (player.value.highestLayer > cookieHisHighestLayer.value) {
                    localStorage.setItem('highestLayer', String(player.value.highestLayer))
                }
            }
            break
        }
    }
}

const update = () => {
    //#region 角色移動

    const playerx = player.value.x
    const playery = player.value.y

    player.value.dx = 0
    if ((playerx > 0 + moveSpeed || keys.right) && (playerx < screenWidth - player.value.width - moveSpeed || keys.left)) {
        if (keys.left) player.value.dx = -moveSpeed
        else if (keys.right) player.value.dx = moveSpeed
    }

    player.value.x += player.value.dx
    if (playery >= platH && !player.value.onGround) {
        player.value.dy -= gravity
        player.value.y += player.value.dy
    }

    if (player.value.y < platH) {
        player.value.y = platH
        player.value.dy = 0
        player.value.onGround = true
    }
    //#endregion

    checkCollisions()

    //#region 每5層的第3層生成下5層
    const playerHighestLayer = player.value.highestLayer
    if (playerHighestLayer % 5 == 3 && createdLayer.value.indexOf(playerHighestLayer) < 0) {
        generatePlatforms(layers.length + 1)
        createdLayer.value.push(playerHighestLayer)
    }
    //#endregion


    //#region 鏡頭跟隨
    if (playery > vhToPx(30)) {

        const targetCameraY = (playery - vhToPx(30))
        cameraY.value += targetCameraY - cameraY.value
    }
    //鏡頭右移
    if (playerx - cameraX.value > (vwToPx(75) - 2 * player.value.width)) {
        const targetCameraX = playerx - (vwToPx(75) - 2 * player.value.width)
        //鏡頭向右盡頭
        if (cameraX.value < screenWidth - vwToPx(100) || targetCameraX - cameraX.value < 0) {
            cameraX.value += targetCameraX - cameraX.value
        }
    }

    //鏡頭左移
    if (playerx - cameraX.value < vwToPx(25)) {
        const targetCameraX = playerx - vwToPx(25)

        cameraX.value += targetCameraX - cameraX.value
    }
    //鏡頭向左盡頭
    if (cameraX.value < 0) cameraX.value = 0
    //#endregion
}

let gameLoop: number | null = null
let randomPlat: number | null = null

onMounted(() => {
    gameRef.value?.focus()
    gameLoop = window.setInterval(update, updateFrequency)
    generatePlatforms()
    layeredPlatforms.value[0] = [{
        x: 0,
        y: 0,
        width: screenWidth,
        height: platH,
        canStand: true,
        canHitHead: true,
        canChange: false,
        layer: 0
    }]
    randomPlat = window.setInterval(randomPlatformMutation, 1000)

    try {
        const savedHighest = localStorage.getItem('highestLayer')
        const parsed = savedHighest ? parseInt(savedHighest) : 0

        if (isNaN(parsed)) throw new Error()
        cookieHisHighestLayer.value = parsed
    } catch (err) {
        cookieHisHighestLayer.value = 0
    }
})

onUnmounted(() => {
    if (gameLoop !== null) {
        clearInterval(gameLoop)
    }
    if (randomPlat !== null) {
        clearInterval(randomPlat)
    }
})
</script>

<style scoped>
.game-container {
    width: 100vw;
    height: 100vh;
    background-color: #a3d3f5;
    position: relative;
    overflow: hidden;
    outline: none;
}

/* .background {
    position: absolute;
    width: 4000px;
    height: 100%;
    background-image: url('/src/assets/background.png');
    background-repeat: repeat-x;
    background-size: cover;
    z-index: 0;
} */

.player {
    width: 50px;
    height: 50px;
    background-color: red;
    position: absolute;
    z-index: 2;
}

.platform {
    position: absolute;
    z-index: 1;
    box-sizing: border-box;
}

.info-display {
    position: absolute;
    top: 10px;
    left: 50%;
    transform: translateX(-50%);
    text-align: center;
    font-size: 20px;
    font-weight: bold;
    color: #333;
    background-color: rgba(255, 255, 255, 0.7);
    padding: 10px 20px;
    border-radius: 10px;
    z-index: 10;
}
</style>
