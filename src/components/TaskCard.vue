<template>
  <div 
    class="task-card"
    :class="{ 'dragging': isDragging }"
    :draggable="true"
    @dragstart="handleDragStart"
    @dragend="handleDragEnd"
    @click="handleClick"
  >
    <div class="task-header">
      <div class="priority-tag" :style="{ backgroundColor: priorityColor }">
        {{ getPriorityText(task.priority) }}
      </div>
      <button 
        class="delete-btn"
        @click.stop="handleDelete"
        title="删除任务"
      >
        ✕
      </button>
    </div>

    <div class="task-content">
      <h3 class="task-title">{{ task.title }}</h3>
      <p v-if="task.description" class="task-description">
        {{ task.description }}
      </p>
    </div>

    <div v-if="task.createdAt" class="task-footer">
      <span class="created-time">
        {{ formatTime(task.createdAt) }}
      </span>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  task: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['drag-start', 'drag-end', 'click', 'delete'])

const isDragging = ref(false)

const priorityConfig = {
  low: { color: '#27ae60', text: '低' },
  medium: { color: '#f39c12', text: '中' },
  high: { color: '#e74c3c', text: '高' }
}

const priorityColor = computed(() => {
  return priorityConfig[props.task.priority]?.color || priorityConfig.medium.color
})

const getPriorityText = (priority) => {
  return priorityConfig[priority]?.text || priorityConfig.medium.text
}

const formatTime = (isoString) => {
  const date = new Date(isoString)
  const now = new Date()
  const diff = now - date
  const minutes = Math.floor(diff / 60000)
  const hours = Math.floor(diff / 3600000)
  const days = Math.floor(diff / 86400000)

  if (minutes < 60) {
    return `${minutes}分钟前`
  } else if (hours < 24) {
    return `${hours}小时前`
  } else if (days < 7) {
    return `${days}天前`
  } else {
    return date.toLocaleDateString('zh-CN')
  }
}

const handleDragStart = (event) => {
  isDragging.value = true
  event.dataTransfer.effectAllowed = 'move'
  event.dataTransfer.setData('text/plain', props.task.id)
  emit('drag-start', props.task.id)
}

const handleDragEnd = () => {
  isDragging.value = false
  emit('drag-end', props.task.id)
}

const handleClick = () => {
  emit('click', props.task)
}

const handleDelete = () => {
  if (confirm('确定要删除这个任务吗？')) {
    emit('delete', props.task.id)
  }
}
</script>

<style scoped>
.task-card {
  background: white;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  cursor: grab;
  transition: all 0.2s ease;
  border: 1px solid #eee;
}

.task-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  transform: translateY(-2px);
}

.task-card:active {
  cursor: grabbing;
}

.task-card.dragging {
  opacity: 0.5;
  transform: scale(1.02);
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.priority-tag {
  font-size: 12px;
  font-weight: 600;
  color: white;
  padding: 4px 10px;
  border-radius: 4px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.delete-btn {
  width: 24px;
  height: 24px;
  background: transparent;
  color: #999;
  border-radius: 4px;
  font-size: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.delete-btn:hover {
  background: #ffebee;
  color: #e74c3c;
}

.task-content {
  margin-bottom: 12px;
}

.task-title {
  font-size: 15px;
  font-weight: 600;
  color: #333;
  margin-bottom: 8px;
  line-height: 1.4;
}

.task-description {
  font-size: 13px;
  color: #666;
  line-height: 1.5;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.task-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 8px;
  border-top: 1px solid #f0f0f0;
}

.created-time {
  font-size: 12px;
  color: #999;
}
</style>
