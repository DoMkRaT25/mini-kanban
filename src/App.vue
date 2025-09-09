<template>
  <div class="app-wrapper">
    <div class="kanban-container">
      <h1 class="text-center mb-5 display-5">Мини-Канбан доска</h1>

      <div class="row g-4 justify-content-center">
        <KanbanColumn
          v-for="column in columns"
          :key="column.id"
          :column="column"
          :tasks="tasks.filter(t => t.status === column.id)"
          @add-task="openModal(null, column.id)"
          @update-task="openModal"
          @delete-task="deleteTask"
          @drop-task="handleDrop"
        />
      </div>
    </div>

    <TaskModal
      :show="modal.show"
      :task="modal.task"
      @save="saveTask"
      @close="modal.show = false"
    />
  </div>
</template>

<script>
import KanbanColumn from './components/KanbanColumn.vue'
import TaskModal from './components/TaskModal.vue'

export default {
  name: 'App',
  components: {
    KanbanColumn,
    TaskModal
  },
  data() {
    return {
      columns: [
        { id: 'planned', title: 'Запланировано', color: 'primary' },
        { id: 'in-progress', title: 'В работе', color: 'warning' },
        { id: 'done', title: 'Выполнено', color: 'success' }
      ],
      tasks: [],
      modal: {
        show: false,
        task: null
      }
    }
  },
  mounted() {
    this.loadFromLocalStorage()
  },
  methods: {
    loadFromLocalStorage() {
      const saved = localStorage.getItem('kanban-tasks')
      if (saved) {
        this.tasks = JSON.parse(saved)
      }
    },

    saveToLocalStorage() {
      localStorage.setItem('kanban-tasks', JSON.stringify(this.tasks))
    },

    openModal(task, status = null) {
      if (task) {
        this.modal.task = { ...task }
      } else {
        this.modal.task = {
          id: 0,
          title: '',
          description: '',
          status: status
        }
      }
      this.modal.show = true
    },

    saveTask(task) {
      if (task.id === 0) {
        const newTask = {
          ...task,
          id: Date.now()
        }
        this.tasks.push(newTask)
      } else {
        const index = this.tasks.findIndex(t => t.id === task.id)
        if (index !== -1) {
          this.tasks.splice(index, 1, { ...task })
        }
      }
      this.saveToLocalStorage()
      this.modal.show = false
    },

    deleteTask(id) {
      this.tasks = this.tasks.filter(t => t.id !== id)
      this.saveToLocalStorage()
    },

    handleDrop(taskId, newStatus) {
      const task = this.tasks.find(t => t.id === taskId)
      if (task && task.status !== newStatus) {
        task.status = newStatus
        this.saveToLocalStorage()
      }
    }
  }
}
</script>

<style>
.app-wrapper {
  min-height: 100vh;
  width: 100vw;
  background-color: #f8f9fa;
  padding: 2rem 1rem;
}

.kanban-container {
  max-width: 1400px;
  margin: 0 auto;
}

.fade-move,
.fade-enter-active,
.fade-leave-active {
  transition: all 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(30px);
}

.fade-leave-active {
  position: absolute;
}
</style>