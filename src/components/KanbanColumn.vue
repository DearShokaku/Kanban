<template>
  <div 
    class="kanban-column"
    :class="{ 'drag-over': isDragOver }"
    @dragover="handleDragOver"
    @dragleave="handleDragLeave"
    @drop="handleDrop"
  >
    <div class="column-header">
      <div class="column-title">
        <span class="column-color-indicator" :style="{ backgroundColor: column.color }"></span>
        <h2>{{ column.title }}</h2>
        <span class="task-count">{{ tasks.length }}</span>
      </div>
    </div>

    <div class="column-content">
      <div 
        v-if="tasks.length === 0" 
        class="empty-state"
      >
        <p>暂无任务</p>
        <p class="empty-hint">拖拽任务到这里</p>
      </div>

      <div 
        v-for="(task, index) in tasks" 
        :key="task.id"
        class="task-wrapper"
        :class="{ 'drop-indicator': dropIndex === index && draggedTaskId }"
      >
        <div 
          v-if="dropIndex === index && draggedTaskId && isDragOver"
          class="drop-indicator-line"
        ></div>

        <TaskCard 
          :task="task"
          @drag-start="handleDragStart"
          @drag-end="handleDragEnd"
          @click="handleTaskClick"
          @delete="handleTaskDelete"
        />
      </div>

      <div 
        v-if="dropIndex === tasks.length && draggedTaskId && isDragOver"
        class="drop-indicator-line bottom-indicator"
      ></div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import TaskCard from './TaskCard.vue'

const props = defineProps({
  column: {
    type: Object,
    required: true
  },
  tasks: {
    type: Array,
    default: () => []
  },
  draggedTaskId: {
    type: [Number, String],
    default: null
  }
})

const emit = defineEmits(['task-drop', 'task-click', 'task-delete', 'drag-start', 'drag-end'])

const isDragOver = ref(false)
const dropIndex = ref(-1)

const handleDragStart = (taskId) => {
  emit('drag-start', taskId)
}

const handleDragEnd = () => {
  emit('drag-end')
  dropIndex.value = -1
}

const handleDragOver = (event) => {
  event.preventDefault()
  event.dataTransfer.dropEffect = 'move'
  isDragOver.value = true

  const rect = event.currentTarget.getBoundingClientRect()
  const y = event.clientY - rect.top
  const taskWrappers = event.currentTarget.querySelectorAll('.task-wrapper')
  
  let newDropIndex = 0
  
  for (let i = 0; i < taskWrappers.length; i++) {
    const wrapper = taskWrappers[i]
    const wrapperRect = wrapper.getBoundingClientRect()
    const wrapperY = wrapperRect.top - rect.top + wrapperRect.height / 2
    
    if (y > wrapperY) {
      newDropIndex = i + 1
    }
  }
  
  dropIndex.value = newDropIndex
}

const handleDragLeave = (event) => {
  const rect = event.currentTarget.getBoundingClientRect()
  const x = event.clientX
  const y = event.clientY
  
  if (x < rect.left || x > rect.right || y < rect.top || y > rect.bottom) {
    isDragOver.value = false
    dropIndex.value = -1
  }
}

const handleDrop = (event) => {
  event.preventDefault()
  isDragOver.value = false
  
  let taskId = event.dataTransfer.getData('text/plain')
  if (taskId && !isNaN(Number(taskId))) {
    taskId = Number(taskId)
  }
  
  if (!taskId && props.draggedTaskId !== null) {
    taskId = props.draggedTaskId
  }
  
  if (taskId !== null && taskId !== undefined && taskId !== '') {
    emit('task-drop', taskId, props.column.id, dropIndex.value)
  }
  
  dropIndex.value = -1
}

const handleTaskClick = (task) => {
  emit('task-click', task)
}

const handleTaskDelete = (taskId) => {
  emit('task-delete', taskId)
}
</script>

<style scoped>
.kanban-column {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 12px;
  min-height: 500px;
  display: flex;
  flex-direction: column;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  transition: all 0.2s ease;
}

.kanban-column.drag-over {
  background: rgba(255, 255, 255, 1);
  box-shadow: 0 8px 40px rgba(102, 126, 234, 0.3);
}

.column-header {
  padding: 20px;
  border-bottom: 1px solid #eee;
}

.column-title {
  display: flex;
  align-items: center;
  gap: 10px;
}

.column-color-indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.column-title h2 {
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.task-count {
  background: #f0f2f5;
  color: #666;
  font-size: 14px;
  padding: 2px 8px;
  border-radius: 12px;
  font-weight: 500;
}

.column-content {
  padding: 15px;
  flex: 1;
  overflow-y: auto;
  min-height: 400px;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  color: #999;
}

.empty-state p {
  margin: 5px 0;
  font-size: 14px;
}

.empty-hint {
  color: #bbb;
  font-size: 12px;
}

.task-wrapper {
  position: relative;
  margin-bottom: 12px;
}

.task-wrapper:last-child {
  margin-bottom: 0;
}

.drop-indicator-line {
  position: absolute;
  left: 0;
  right: 0;
  height: 3px;
  background: #667eea;
  border-radius: 2px;
  z-index: 10;
  top: -6px;
}

.bottom-indicator {
  position: relative;
  top: 0;
  margin-top: 12px;
}
</style>
