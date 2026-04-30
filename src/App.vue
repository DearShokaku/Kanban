<template>
  <div class="kanban-app">
    <header class="app-header">
      <h1>📋 离线看板</h1>
      <button class="add-task-btn" @click="showAddModal = true">
        + 新建任务
      </button>
    </header>

    <main class="kanban-container">
      <KanbanColumn
        v-for="column in columns"
        :key="column.id"
        :column="column"
        :tasks="getTasksByColumn(column.id)"
        @task-drop="handleTaskDrop"
        @task-click="handleTaskClick"
        @task-delete="handleTaskDelete"
      />
    </main>

    <TaskModal
      v-if="showAddModal"
      :mode="'add'"
      @save="handleAddTask"
      @close="showAddModal = false"
    />

    <TaskModal
      v-if="showEditModal && currentTask"
      :mode="'edit'"
      :task="currentTask"
      @save="handleEditTask"
      @close="showEditModal = false"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import KanbanColumn from './components/KanbanColumn.vue'
import TaskModal from './components/TaskModal.vue'
import { db } from './utils/db.js'

const columns = [
  { id: 'todo', title: '待办', color: '#e74c3c' },
  { id: 'in-progress', title: '进行中', color: '#3498db' },
  { id: 'done', title: '已完成', color: '#2ecc71' }
]

const tasks = ref([])
const showAddModal = ref(false)
const showEditModal = ref(false)
const currentTask = ref(null)

const getTasksByColumn = (columnId) => {
  return computed(() => 
    tasks.value
      .filter(task => task.columnId === columnId)
      .sort((a, b) => a.order - b.order)
  ).value
}

const loadTasks = async () => {
  tasks.value = await db.getAllTasks()
}

const handleTaskDrop = async (taskId, targetColumnId, targetOrder) => {
  const task = tasks.value.find(t => t.id === taskId)
  if (!task) return

  const oldColumnId = task.columnId
  
  if (oldColumnId !== targetColumnId) {
    const sameColumnTasks = tasks.value
      .filter(t => t.columnId === targetColumnId)
      .sort((a, b) => a.order - b.order)
    
    sameColumnTasks.forEach((t, index) => {
      if (index >= targetOrder) {
        t.order += 1
        db.updateTask(t)
      }
    })

    const oldColumnTasks = tasks.value
      .filter(t => t.columnId === oldColumnId && t.id !== taskId)
      .sort((a, b) => a.order - b.order)
    
    oldColumnTasks.forEach((t, index) => {
      t.order = index
      db.updateTask(t)
    })

    task.columnId = targetColumnId
    task.order = targetOrder
  } else {
    const sameColumnTasks = tasks.value
      .filter(t => t.columnId === targetColumnId && t.id !== taskId)
      .sort((a, b) => a.order - b.order)

    if (task.order < targetOrder) {
      sameColumnTasks.forEach((t) => {
        if (t.order > task.order && t.order <= targetOrder) {
          t.order -= 1
          db.updateTask(t)
        }
      })
    } else {
      sameColumnTasks.forEach((t) => {
        if (t.order >= targetOrder && t.order < task.order) {
          t.order += 1
          db.updateTask(t)
        }
      })
    }

    task.order = targetOrder
  }

  await db.updateTask(task)
  await loadTasks()
}

const handleTaskClick = (task) => {
  currentTask.value = task
  showEditModal.value = true
}

const handleTaskDelete = async (taskId) => {
  const task = tasks.value.find(t => t.id === taskId)
  if (!task) return

  const sameColumnTasks = tasks.value
    .filter(t => t.columnId === task.columnId && t.id !== taskId)
    .sort((a, b) => a.order - b.order)

  sameColumnTasks.forEach((t, index) => {
    t.order = index
    db.updateTask(t)
  })

  await db.deleteTask(taskId)
  await loadTasks()
}

const handleAddTask = async (taskData) => {
  const columnTasks = tasks.value
    .filter(t => t.columnId === taskData.columnId)
    .sort((a, b) => a.order - b.order)
  
  const newTask = {
    ...taskData,
    order: columnTasks.length,
    createdAt: new Date().toISOString()
  }

  await db.addTask(newTask)
  await loadTasks()
  showAddModal.value = false
}

const handleEditTask = async (taskData) => {
  await db.updateTask(taskData)
  await loadTasks()
  showEditModal.value = false
  currentTask.value = null
}

onMounted(() => {
  loadTasks()
})
</script>

<style scoped>
.kanban-app {
  width: 100%;
  min-height: 100vh;
  padding: 20px;
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding: 0 10px;
}

.app-header h1 {
  color: white;
  font-size: 28px;
  font-weight: 600;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.add-task-btn {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  padding: 12px 24px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.add-task-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}

.kanban-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 20px;
  padding: 10px;
}

@media (max-width: 1200px) {
  .kanban-container {
    grid-template-columns: 1fr;
  }
}
</style>
