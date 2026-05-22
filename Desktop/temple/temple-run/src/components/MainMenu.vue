<template>
  <div class="menu">
      <h1 class="title">Rudolf-Snake-Game</h1>


    <button class="btn" @click="$emit('play')">Play</button>

    <div class="help">
      <div><b>Controls</b></div>
      <div>Arrow Keys: Move</div>

      <div>Space: Pause</div>
      <div>Enter: Restart (on Game Over)</div>
      <div>Esc: Exit to Menu</div>
    </div>

    <div class="footer">
      <div class="smallBrand">KIYUMBA TSS</div>
      <div class="goodLuck">Good luck!</div>
    </div>

  </div>
</template>

<script>
export default {
  name: 'MainMenu'
}
</script>

<style scoped>
.menu {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 18px;
  padding: 24px;
  background: radial-gradient(circle at top, #d9f3ff, #bfe7ff);
}

.title {
  font-size: 56px;
  margin: 0;
  letter-spacing: 1px;
}

.btn {
  cursor: pointer;
  border: 0;
  padding: 12px 22px;
  font-size: 18px;
  border-radius: 12px;
  background: #2d6cdf;
  color: #fff;
  box-shadow: 0 8px 22px rgba(45, 108, 223, 0.25);
}

.btn:hover {
  background: #255cc0;
}

.help {
  text-align: center;
  line-height: 1.6;
  color: #42546b;
  font-size: 14px;
  max-width: 460px;
}

.footer {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.smallBrand {
  font-size: 12px;
  color: #6b7b8e;
  letter-spacing: 0.6px;
}

.goodLuck {
  font-size: 13px;
  color: #6b7b8e;
}

</style>

