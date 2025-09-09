<template>
  <div class="col">
    <div class="card shadow-sm h-100 bg-light">
      <div class="card-header bg-{{ column.color }} text-white d-flex justify-content-between align-items-center">
        <div class="d-flex align-items-center gap-2">
          <h5 class="mb-0 text-dark">{{ column.title }}</h5>
          <span class="badge bg-secondary">{{ tasks.length }}</span>
        </div>
        <button
          class="btn btn-sm btn-light"
          @click="$emit('add-task')"
        >
          <i class="bi bi-plus"></i> Добавить
        </button>
      </div>

      <div
        class="card-body p-3"
        @dragover.prevent
        @drop.prevent="onDrop"
        @dragenter.prevent
        @dragleave.prevent
      >
        <transition-group name="fade" tag="div" class="d-flex flex-column gap-2">
          <TaskCard
            v-for="task in tasks"
            :key="task.id"
            :task="task"
            @edit="$emit('update-task', task)"
            @delete="$emit('delete-task', task.id)"
            @dragstart="onDragStart($event, task.id)"
            draggable="true"
          />
        </transition-group>

        <div v-if="tasks.length === 0" class="text-center text-muted py-4">
          <em>Нет задач</em>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import TaskCard from './TaskCard.vue'

export default {
  name: 'KanbanColumn',
  components: { TaskCard },
  props: {
    column: {
      type: Object,
      required: true
    },
    tasks: {
      type: Array,
      required: true
    }
  },
  emits: ['add-task', 'update-task', 'delete-task', 'drop-task'],
  methods: {
    onDragStart(event, taskId) {
      event.dataTransfer.setData('taskId', taskId)
      event.dataTransfer.effectAllowed = 'move'
    },
    onDrop(event) {
      const taskId = event.dataTransfer.getData('taskId')
      if (taskId) {
        this.$emit('drop-task', parseInt(taskId), this.column.id)
      }
    }
  }
}
</script>