<template>
  <div class="app-shell">
    <div class="tracker">
      <div class="tracker-header">
        <p class="eyebrow">Passerelles Numeriques Cambodia</p>
        <h1>Student Grade Tracker</h1>
      </div>

      <form class="score-form" @submit.prevent="addScore">
        <label for="score">Enter score (0-100)</label>
        <div class="input-row">
          <input id="score" v-model="newScore" type="number" min="0" max="100"  step="0.1" placeholder="Enter score"/>
          <button type="submit" :disabled="!isScoreInputValid">+ Add Score</button>
        </div>
        <p v-if="errorMessage" class="error-message">{{ errorMessage }}</p>
      </form>

      <div class="summary">
        <h2 id="summary-title">Summary</h2>
        <dl>
          <div>
            <dt>Total Assignments</dt>
            <dd>{{ totalAssignments }}</dd>
          </div>
          <div>
            <dt>Average Score</dt>
            <dd>{{ averageScore.toFixed(1) }}</dd>
          </div>
          <div>
            <dt>Letter Grade</dt>
            <dd>{{ letterGrade }}</dd>
          </div>
          <div>
            <dt>Status</dt>
            <dd :class="['status', passFailStatus.toLowerCase()]">{{ passFailStatus }}</dd>
          </div>
          <div>
            <dt>Highest Score</dt>
            <dd>{{ highestScore }}</dd>
          </div>
          <div>
            <dt>Lowest Score</dt>
            <dd>{{ lowestScore }}</dd>
          </div>
        </dl>
      </div>

      <div class="messages">
        <p v-if="warningMessage" class="warning-message">{{ warningMessage }}</p>
        <p v-if="congratsMessage" class="congrats-message">{{ congratsMessage }}</p>
      </div>

      <div class="scores">
        <div class="section-heading">
          <h2 id="scores-title">Scores</h2>
          <button type="button" class="reset-button" @click="resetAll" :disabled="scores.length === 0">
            Reset All
          </button>
        </div>

        <p v-if="scores.length === 0" class="empty-state">No scores yet. Add one above!</p>

        <ol v-else class="score-list">
          <li v-for="(score, index) in scores" :key="index" :class="{ failing: score < 60 }">
            <span>#{{ index + 1 }}</span>
            <strong>{{ score }}</strong> 
            <button class="" type="button" @click="removeScore(index)">Remove</button>
          </li>
        </ol>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, watch } from 'vue'

const scores = ref([30, 89, 90, 40, 50, 60])
const newScore = ref('')
const errorMessage = ref('')
const warningMessage = ref('')
const congratsMessage = ref('')

const totalAssignments = computed(() => scores.value.length)

const averageScore = computed(() => {
  if (scores.value.length === 0) {
    return 0
  }

  const total = scores.value.reduce((sum, score) => sum + score, 0)
  return Math.round((total / scores.value.length) * 10) / 10
})

const letterGrade = computed(() => {
  if (averageScore.value >= 90) {
    return 'A'
  }

  if (averageScore.value >= 80) {
    return 'B'
  }

  if (averageScore.value >= 70) {
    return 'C'
  }

  if (averageScore.value >= 60) {
    return 'D'
  }

  return 'F'
})

const passFailStatus = computed(() => (averageScore.value >= 60 ? 'Pass' : 'Fail'))

const highestScore = computed(() => {
  if (scores.value.length === 0) {
    return 0
  }

  return Math.max(...scores.value)
})

const lowestScore = computed(() => {
  if (scores.value.length === 0) {
    return 0
  }

  return Math.min(...scores.value)
})

const isScoreInputValid = computed(() => {
  if (newScore.value === '') {
    return false
  }

  const score = Number(newScore.value)
  return Number.isFinite(score) && score >= 0 && score <= 100
})

function addScore() {
  const score = Number(newScore.value)

  if (newScore.value === '' || !Number.isFinite(score) || score < 0 || score > 100) {
    errorMessage.value = 'Please enter a valid score from 0 to 100.'
    return
  }

  scores.value.push(score)
  newScore.value = ''
  errorMessage.value = ''
}

function removeScore(index) {
  scores.value.splice(index, 1)
}

function resetAll() {
  scores.value = []
  errorMessage.value = ''
}

watch(
  averageScore,
  (newAverage) => {
    warningMessage.value =
      scores.value.length > 0 && newAverage < 60
        ? 'Warning: Average below 60. Student needs help!'
        : ''

    congratsMessage.value =
      scores.value.length > 0 && newAverage >= 90
        ? 'Congratulations! Excellent performance!'
        : ''
  },
  { immediate: true }
)

watch(totalAssignments, (newVal, oldVal) => {
  console.log(`Assignments changed: ${oldVal} -> ${newVal}`)
})
</script>
