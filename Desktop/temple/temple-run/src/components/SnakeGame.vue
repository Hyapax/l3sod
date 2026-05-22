<template>
  <div class="wrap">
    <div class="topbar">
      <div class="left">
        <span class="label">Score:</span>
        <span class="value">{{ score }}</span>
      </div>

      <div class="right">
        <span v-if="paused && !gameOver" class="pill">Paused</span>
        <button class="ghost" @click="exit">Menu</button>
      </div>
    </div>

    <div class="stage">
      <canvas ref="canvas" :width="canvasSize" :height="canvasSize" class="canvas"></canvas>

      <div v-if="gameOver" class="overlay">
        <div class="card">
          <h2>Game Over</h2>
          <p>Your score: <b>{{ score }}</b></p>
          <div class="actions">
            <button class="btn" @click="restart">Restart</button>
          </div>
          <p class="hint">Press <b>Enter</b> to restart.</p>
        </div>
      </div>

      <div v-else-if="paused" class="overlay">
        <div class="card">
          <h2>Paused</h2>
          <p class="hint">Press <b>Space</b> to continue.</p>
        </div>
      </div>
    </div>

    <div class="bottomhelp">
      <span>Space: Pause</span>
      <span>Esc: Exit</span>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SnakeGame',
  emits: ['exit', 'restart'],
  data() {
    return {
      gridSize: 24,
      tickMs: 80,
      canvasSize: 520,

      // Simple WebAudio SFX (no external files needed)
      // Note: browsers may require a user gesture to start audio.
      audio: {
        ctx: null,
        enabled: true,
        lastFoodAt: 0,
        lastMoveAt: 0,
        lastOverAt: 0
      },


      snake: [],
      dir: { x: 1, y: 0 },
      nextDir: { x: 1, y: 0 },
      food: { x: 10, y: 10 },

      score: 0,
      paused: false,
      gameOver: false,

      timerId: null,
      lastStepAt: 0,

      colors: {
        bg: '#0b1220',
        grid: 'rgba(255,255,255,0.05)',
        snake: '#37d67a',
        head: '#19b765',
        food: '#ff4d6d',
        text: '#e7f0ff'
      }
    }
  },
  mounted() {
    this.resetGame()
    window.addEventListener('keydown', this.onKeyDown)
    this.startLoop()
  },
    beforeUnmount() {
    window.removeEventListener('keydown', this.onKeyDown)
    this.stopLoop()
    this.audio.ctx = null
  },
  methods: {
    startLoop() {
      if (this.timerId) return
      this.lastStepAt = performance.now()
      this.timerId = window.setInterval(() => {
        if (!this.$refs.canvas) return
        if (!this.paused && !this.gameOver) {
          const now = performance.now()
          if (now - this.lastStepAt >= this.tickMs) {
            this.lastStepAt = now
            this.step()
          }
        }
        this.draw()
      }, 16)
    },
    stopLoop() {
      if (this.timerId) {
        clearInterval(this.timerId)
        this.timerId = null
      }
    },

    resetGame() {
      const mid = Math.floor(this.gridSize / 2)
      this.snake = [
        { x: mid - 2, y: mid },
        { x: mid - 1, y: mid },
        { x: mid, y: mid }
      ]
      this.dir = { x: 1, y: 0 }
      this.nextDir = { x: 1, y: 0 }
      this.score = 0
      this.paused = false
      this.gameOver = false
      this.spawnFood()
      this.draw()
    },

    restart() {
      this.$emit('restart')
      this.resetGame()
    },

    exit() {
      this.stopLoop()
      this.$emit('exit')
    },

    onKeyDown(e) {
      const key = e.key

      if (key === 'Escape') {
        e.preventDefault()
        this.exit()
        return
      }

      if (this.gameOver && (key === 'Enter' || key === 'NumpadEnter')) {
        e.preventDefault()
        this.restart()
        return
      }

      const map = {
        ArrowUp: { x: 0, y: -1 },
        ArrowDown: { x: 0, y: 1 },
        ArrowLeft: { x: -1, y: 0 },
        ArrowRight: { x: 1, y: 0 }
      }


      const nd = map[key]
      if (!nd) return
      if (nd.x === -this.dir.x && nd.y === -this.dir.y) return // no reverse
      this.nextDir = nd
    },

    spawnFood() {
      const occupied = new Set(this.snake.map(s => `${s.x},${s.y}`))
      for (let tries = 0; tries < 5000; tries++) {
        const x = Math.floor(Math.random() * this.gridSize)
        const y = Math.floor(Math.random() * this.gridSize)
        if (!occupied.has(`${x},${y}`)) {
          this.food = { x, y }
          return
        }
      }
      this.food = { x: 0, y: 0 }
    },

    step() {
      this.dir = this.nextDir

      // move sound (light tick)
      this.playSfx('move')

      const head = this.snake[this.snake.length - 1]
      const newHead = { x: head.x + this.dir.x, y: head.y + this.dir.y }


      // wall collision
      if (newHead.x < 0 || newHead.x >= this.gridSize || newHead.y < 0 || newHead.y >= this.gridSize) {
        this.gameOver = true
        this.playSfx('over')
        return
      }

      const willGrow = newHead.x === this.food.x && newHead.y === this.food.y
      const bodyToCheck = willGrow ? this.snake : this.snake.slice(1)
      if (bodyToCheck.some(s => s.x === newHead.x && s.y === newHead.y)) {
        this.gameOver = true
        return
      }

      this.snake.push(newHead)

      if (willGrow) {
        this.score += 10
        this.spawnFood()
        this.playSfx('food')
      } else {
        this.snake.shift()
      }
    },

    ensureAudio() {
      if (!this.audio.enabled) return false
      if (this.audio.ctx) return true
      const Ctx = window.AudioContext || window.webkitAudioContext
      if (!Ctx) return false
      this.audio.ctx = new Ctx()
      return true
    },

    playSfx(type) {
      // Simple tones via WebAudio; may require user gesture (button/first keypress).
      if (!this.ensureAudio()) return
      if (this.audio.ctx.state === 'suspended') {
        this.audio.ctx.resume().catch(() => {})
      }

      const ctx = this.audio.ctx
      const now = ctx.currentTime

      const osc = ctx.createOscillator()
      const gain = ctx.createGain()

      let freq = 220
      let dur = 0.06
      let vol = 0.06

      if (type === 'move') {
        freq = 220
        dur = 0.035
        vol = 0.03
      } else if (type === 'food') {
        freq = 660
        dur = 0.09
        vol = 0.07
      } else if (type === 'over') {
        freq = 140
        dur = 0.22
        vol = 0.08
      }

      osc.type = 'square'
      osc.frequency.setValueAtTime(freq, now)

      gain.gain.setValueAtTime(0.0001, now)
      gain.gain.exponentialRampToValueAtTime(vol, now + 0.01)
      gain.gain.exponentialRampToValueAtTime(0.0001, now + dur)

      osc.connect(gain)
      gain.connect(ctx.destination)

      osc.start(now)
      osc.stop(now + dur + 0.02)
    },

    draw() {
      const canvas = this.$refs.canvas
      if (!canvas) return
      const ctx = canvas.getContext('2d')

      const size = this.canvasSize
      const cell = size / this.gridSize

      // background
      ctx.fillStyle = this.colors.bg
      ctx.fillRect(0, 0, size, size)

      // grid
      ctx.strokeStyle = this.colors.grid
      ctx.lineWidth = 1
      for (let i = 0; i <= this.gridSize; i++) {
        const p = i * cell
        ctx.beginPath()
        ctx.moveTo(p, 0)
        ctx.lineTo(p, size)
        ctx.stroke()

        ctx.beginPath()
        ctx.moveTo(0, p)
        ctx.lineTo(size, p)
        ctx.stroke()
      }

      // food
      ctx.fillStyle = this.colors.food
      const fx = this.food.x * cell
      const fy = this.food.y * cell
      ctx.fillRect(fx + cell * 0.2, fy + cell * 0.2, cell * 0.6, cell * 0.6)

      // snake
      for (let i = 0; i < this.snake.length; i++) {
        const s = this.snake[i]
        const px = s.x * cell
        const py = s.y * cell
        const isHead = i === this.snake.length - 1
        ctx.fillStyle = isHead ? this.colors.head : this.colors.snake
        ctx.fillRect(px + cell * 0.08, py + cell * 0.08, cell * 0.84, cell * 0.84)
      }

      if (this.paused && !this.gameOver) {
        ctx.fillStyle = 'rgba(0,0,0,0.35)'
        ctx.fillRect(0, 0, size, size)
        ctx.fillStyle = this.colors.text
        ctx.font = `${Math.floor(size / 10)}px sans-serif`
        ctx.textAlign = 'center'
        ctx.fillText('Paused', size / 2, size / 2)
      }

      if (this.gameOver) {
        ctx.fillStyle = 'rgba(0,0,0,0.35)'
        ctx.fillRect(0, 0, size, size)
        ctx.fillStyle = this.colors.text
        ctx.font = `${Math.floor(size / 12)}px sans-serif`
        ctx.textAlign = 'center'
        ctx.fillText('Game Over', size / 2, size / 2)
      }
    }
  }
}
</script>

<style scoped>
.wrap {
  min-height: 100vh;
  background: radial-gradient(circle at top, #0f1b33, #070b16);
  padding: 18px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.topbar {
  width: min(760px, 100%);
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #e7f0ff;
  padding: 8px 6px;
}

.left {
  display: flex;
  align-items: baseline;
  gap: 8px;
}

.label {
  opacity: 0.9;
}

.value {
  font-weight: 700;
  font-size: 18px;
}

.pill {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.12);
  padding: 6px 10px;
  border-radius: 999px;
  font-size: 13px;
}

.right {
  display: flex;
  align-items: center;
  gap: 10px;
}

.ghost {
  cursor: pointer;
  border: 1px solid rgba(255, 255, 255, 0.18);
  background: transparent;
  color: #e7f0ff;
  padding: 8px 12px;
  border-radius: 10px;
}

.ghost:hover {
  background: rgba(255, 255, 255, 0.06);
}

.stage {
  position: relative;
  width: min(760px, 100%);
  display: flex;
  justify-content: center;
}

.canvas {
  width: 100%;
  height: auto;
  max-width: 520px;
  border-radius: 16px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
}

.overlay {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.card {
  width: min(360px, 85%);
  padding: 18px;
  border-radius: 16px;
  background: rgba(0, 0, 0, 0.45);
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #e7f0ff;
  text-align: center;
}

.btn {
  cursor: pointer;
  border: 0;
  margin-top: 10px;
  padding: 10px 18px;
  font-size: 16px;
  border-radius: 12px;
  background: #2d6cdf;
  color: #fff;
}

.btn:hover {
  background: #255cc0;
}

.actions {
  display: flex;
  justify-content: center;
}

.hint {
  margin-top: 10px;
  opacity: 0.9;
  font-size: 13px;
}

.bottomhelp {
  width: min(760px, 100%);
  display: flex;
  justify-content: space-between;
  color: rgba(231, 240, 255, 0.75);
  font-size: 13px;
  padding: 4px 6px;
}
</style>

