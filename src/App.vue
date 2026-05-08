<template>
  <header class="column is-full has-text-centered mt-2 mb-5">
    <div class="logo">
      <img src="/enigma-mtl.png" alt="">
    </div>

    <div class="description">
      <p>
        本模拟器复现了德国二战期间使用的 <strong>国防军 I 型（Enigma I 型）（恩尼格玛 I）</strong>密码机——一种带有反射器和插线板的三转子机。转子和反射器均可互换。
      </p>
    </div>

  </header>

  <section class="columns settings mb-5 is-flex is-align-items-center">
    <section class="rotors column is-half has-text-centered">
      <RotorComponent/>
    </section>
    <section class="plugboard column is-half has-text-centered">
      <Plugboard/>
    </section>
  </section>

  <section class="output has-text-centered mb-5">
    <Output />
  </section>

  <section class="lampboard is-flex is-flex-direction-column is-align-items-center is-align-content-space-between is-justify-content-space-around has-text-centered">
    <Lampboard :switch-on="switchedOnLetter"/>
  </section>

  <section class="keyboard is-flex is-flex-direction-column is-align-items-center is-align-content-space-between is-justify-content-space-around has-text-centered mb-5">
    <h1>输入</h1>
    <KeyboardInput @keyboard-input="handleKeyPress"/>
    <Keyboard @key-pressed="handleKeyPress"/>
  </section>

  <section class="steps mb-5">
    <h1 class="has-text-centered steps-toggle">
      <a @click="showSteps = !showSteps">
        {{ showSteps ? '▼ 隐藏编码步骤' : '▶ 显示编码步骤' }}
      </a>
    </h1>
    <div v-show="showSteps" class="steps-container">
      <div v-if="state.steps.length === 0" class="empty-message">
        ✨ 尚无步骤，请在键盘上输入字母
      </div>
      <ul v-else class="step-list">
        <li v-for="(step, idx) in state.steps" :key="idx" :class="['step-item', { 'is-separator': step.startsWith('---') || step.startsWith('-------') }]">
          <span class="step-marker">{{ idx + 1 }}</span>
          <span class="step-text">{{ step }}</span>
        </li>
      </ul>
    </div>
  </section>

</template>

<script setup lang="ts">
import Keyboard from './components/Keyboard.vue'
import Lampboard from './components/Lampboard.vue'
import Plugboard from './components/Plugboard.vue'
import RotorComponent from './components/Rotors.vue'
import Output from './components/Output.vue'
import KeyboardInput from './fragments/KeyboardInput.vue'

import { reactive } from '@vue/reactivity'
import { AllowedAlphabet,  GlobalState } from './types'
import { Rotor, RotorPositions, Rotors } from './enigma/Rotor'
import { Reflector, Reflectors } from './enigma/Reflector'
import { provide, ref } from 'vue'
import { toChar } from './util'
import { version } from '../package.json'

const state = reactive<GlobalState>({
  rotors: {
    [RotorPositions.LEFT]: new Rotor(Rotors.III, 0, 0),
    [RotorPositions.MIDDLE]: new Rotor(Rotors.II, 0, 0),
    [RotorPositions.RIGHT]: new Rotor(Rotors.I, 0, 0)
  },
  // UKW-B 是二战德军最常用的反射器，更换反射器耗时较长。
  reflector: new Reflector(Reflectors.B),
  plugboard: {
    A: '', B: '', C: '', D: '', E: '', F: '', G: '', H: '', I: '', J: '', K: '', L: '', M: '',
    N: '', O: '', P: '', Q: '', R: '', S: '', T: '', U: '', V: '', W: '', X: '', Y: '', Z: ''
  },
  output: '',
  keyboardInput: '',
  steps: []
})

// 引用与变量
provide('state', state)
const showSteps = ref(false)
// 灯盘上当前点亮的字母
const switchedOnLetter = ref('')

// 核心逻辑
/**
 * 恩尼格玛机主逻辑
 * 实现机器工作机制以及所有特殊特性
 */
const handleKeyPress = (keyChar: AllowedAlphabet) => {
  const {rotors:{LEFT: leftRotor, MIDDLE: middleRotor, RIGHT: rightRotor}, reflector} = state

  addStep(`-------- 按键 ${keyChar} 的转子转动 --------`)
  addStep(`转动前转子位置：${toChar(leftRotor.position)} ${toChar(middleRotor.position)} ${toChar(rightRotor.position)}`)
  addStep(`当前输入框内容：${state.keyboardInput}`)
  addStep(`当前输出框内容：${state.output}`)

  // 前端管理输入显示
  state.keyboardInput += keyChar

  // 执行所有适用转子的转动
  rotateRotors()

  // 第一次插线板替换
  let entryToPlugboard = plugboardEncode(keyChar)

  // 恩尼格玛正向通路
  const rightRotorToMiddle = state.rotors.RIGHT.encodeForward(entryToPlugboard)
  addStep(`右转子（${toChar(rightRotor.position)}）：${entryToPlugboard} -> ${toChar(rightRotorToMiddle)}`)

  const middleRotorToLeft = middleRotor.encodeForward(rightRotorToMiddle)
  addStep(`中转子的位置（${toChar(middleRotor.position)}）：${toChar(rightRotorToMiddle)} -> ${toChar(middleRotorToLeft)}`)

  const leftRotorToReflector = leftRotor.encodeForward(middleRotorToLeft)
  addStep(`左转子（${toChar(leftRotor.position)}）：${toChar(middleRotorToLeft)} -> ${toChar(leftRotorToReflector)}`)

  // 反射器
  const reflectorToLeft = reflector.reflect(leftRotorToReflector)
  addStep(`反射器：${toChar(leftRotorToReflector)} -> ${toChar(reflectorToLeft)}`)

  // 恩尼格玛反向通路
  const leftRotorToMiddle = leftRotor.encodeReturn(reflectorToLeft)
  addStep(`左转子（${toChar(leftRotor.position)}）：${toChar(reflectorToLeft)} -> ${toChar(leftRotorToMiddle)}`)

  const middleRotorToRight = middleRotor.encodeReturn(leftRotorToMiddle)
  addStep(`中转子的位置（${toChar(middleRotor.position)}）：${toChar(leftRotorToMiddle)} -> ${toChar(middleRotorToRight)}`)

  // 第二次插线板替换
  const rightRotorToPlugboard = rightRotor.encodeReturn(middleRotorToRight)
  addStep(`右转子（${toChar(rightRotor.position)}）：${toChar(middleRotorToRight)} -> ${toChar(rightRotorToPlugboard)}`)

  // 最终输出
  const plugboardToOutput = plugboardEncode(toChar(rightRotorToPlugboard) as AllowedAlphabet)

  // 前端管理输出显示
  state.output += plugboardToOutput

  // 点亮灯盘
  turnOnLampboard(plugboardToOutput)

  addStep(`灯盘点亮字母：${plugboardToOutput}`)
  addStep(`转动后转子位置：${toChar(leftRotor.position)} ${toChar(middleRotor.position)} ${toChar(rightRotor.position)}`)
  addStep(`新的输入框内容：${state.keyboardInput}`)
  addStep(`新的输出框内容：${state.output}`)
  addStep(`------- 按键 ${keyChar} 处理结束 --------`)
}

/**
 * 插线板替换逻辑
 */
const plugboardEncode = (keyChar: AllowedAlphabet) => {
  const {plugboard, steps} = state

  if (plugboard[keyChar] !== '') {
    steps.push(`插线板：${keyChar} -> ${plugboard[keyChar]}`)
    return plugboard[keyChar] as AllowedAlphabet
  } else {
    steps.push(`插线板：${keyChar} -> ${keyChar}`)
    return keyChar
  }
}

const rotateRotors = () => {
  const { rotors: {LEFT: leftRotor, MIDDLE: middleRotor, RIGHT: rightRotor} } = state
  // 如果中转子的位置处于槽口位置，则存在“双步进”机制，使得中转子的位置转动两次
  // 详见：https://www.cryptomuseum.com/crypto/enigma/working.htm#double
  if (middleRotor.isAtNotch()) {
    middleRotor.turn()
    leftRotor.turn()
  } else if (rightRotor.isAtNotch()) {
    middleRotor.turn()
  }

  rightRotor.turn()
}

// 对灯盘熄灭进行节流，使其看起来更逼真
let timeoutClock: number | null = null
const turnOnLampboard = (keyChar: AllowedAlphabet) => {
  switchedOnLetter.value = keyChar
  // 去抖函数避免灯闪重叠
  if (timeoutClock) clearTimeout(timeoutClock)
  timeoutClock = window.setTimeout(() => {
    switchedOnLetter.value = ''
  }, 1000)
}

// 工具函数
/**
 * 向步骤列表中添加一条步骤
 */
const addStep = (step: string) => {
  state.steps.push(step)
}
</script>

<style scoped>
.plugboard {
  border-left: 1px dashed #ededed;
}

.settings {
  border-bottom: 1px dashed #ededed;
  border-top: 1px dashed #ededed;
}

.lampboard {
  margin-bottom: 50px;
  border-bottom: 18px solid #ededed;
}

header .description {
  max-width: 50%;
  margin: 0 auto;
}

header p {
  margin-top: 5px;
  white-space: pre-wrap;
}

h1 {
  font-family: 'IBM Plex Mono', monospace;
  font-weight: bold;
  color: black;
  font-size: 1.5rem;
}

.keyboard-input {
  margin: 25px;
  width: 60%;
  text-align: center;
  font-family: 'IBM Plex Mono', monospace;
}

/* ========== 全新清晰好看的步骤样式 ========== */
.steps-toggle a {
  cursor: pointer;
  display: inline-block;
  padding: 6px 16px;
  border-radius: 40px;
  background: #f2f4f8;
  color: #1e466e;
  font-size: 1rem;
  font-weight: 500;
  transition: all 0.2s;
  text-decoration: none;
  font-family: system-ui, -apple-system, 'Segoe UI', sans-serif;
}
.steps-toggle a:hover {
  background: #e6e9f0;
  color: #0b2b44;
}

.steps-container {
  max-width: 880px;
  margin: 16px auto 0;
  background: #ffffff;
  border-radius: 28px;
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.08), 0 2px 4px rgba(0, 0, 0, 0.02);
  overflow: hidden;
}

.step-list {
  list-style: none;
  margin: 0;
  padding: 12px 0;
  max-height: 500px;
  overflow-y: auto;
}

.step-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', 'Courier New', monospace;
  font-size: 0.85rem;
  line-height: 1.45;
  padding: 10px 20px;
  border-bottom: 1px solid #edf2f7;
  transition: background 0.1s;
}

.step-item:hover {
  background-color: #fafcff;
}

.step-marker {
  flex-shrink: 0;
  width: 30px;
  font-size: 0.7rem;
  font-weight: 500;
  color: #7f8c8d;
  text-align: right;
  user-select: none;
}

.step-text {
  flex: 1;
  color: #1e2a3e;
  word-break: break-word;
}

/* 分隔符样式（按键边界） */
.step-item.is-separator {
  background-color: #f0f5fe;
  border-top: 1px solid #dbeafe;
  border-bottom: 1px solid #dbeafe;
  margin: 6px 0;
  padding: 8px 20px;
  font-weight: 600;
  color: #1e466e;
}

.step-item.is-separator .step-marker {
  color: #3b6cb0;
}

.step-item.is-separator .step-text {
  font-weight: 600;
  letter-spacing: 0.2px;
}

/* 空状态 */
.empty-message {
  padding: 48px 24px;
  text-align: center;
  color: #94a3b8;
  font-size: 0.95rem;
  background: #ffffff;
  border-radius: 28px;
  font-family: system-ui, -apple-system, 'Segoe UI', sans-serif;
}

/* 自定义滚动条 - 更精致 */
.step-list::-webkit-scrollbar {
  width: 6px;
}

.step-list::-webkit-scrollbar-track {
  background: #eef2f6;
  border-radius: 10px;
  margin: 8px 0;
}

.step-list::-webkit-scrollbar-thumb {
  background: #cbd5e6;
  border-radius: 10px;
}

.step-list::-webkit-scrollbar-thumb:hover {
  background: #9aaec9;
}
</style>