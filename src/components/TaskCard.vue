<template>
  <div
    class="card border-0 shadow-sm task-card"
    @dblclick="$emit('edit')"
  >
    <div class="card-body p-3">
      <h6 class="fw-bold text-truncate">{{ task.title }}</h6>
      <p class="text-muted small mb-2">{{ task.description }}</p>
      <div class="d-flex justify-content-between align-items-center">
        <span :class="['badge', getBadgeClass(task.status), 'text-uppercase']">
          {{ getStatusLabel(task.status) }}
        </span>
        <div class="btn-group" role="group">
          <button
            class="btn btn-sm btn-outline-primary"
            @click.stop="$emit('edit')"
            title="Редактировать"
          >
            <i class="bi bi-pencil"></i>
          </button>
          <button
            class="btn btn-sm btn-outline-danger"
            @click.stop="$emit('delete')"
            title="Удалить"
          >
            <i class="bi bi-trash"></i>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TaskCard',
  props: {
    task: {
      type: Object,
      required: true
    }
  },
  emits: ['edit', 'delete'],
  methods: {
    getStatusLabel(status) {
      const map = {
        planned: 'Запланировано',
        'in-progress': 'В работе',
        done: 'Выполнено'
      }
      return map[status] || status
    },
    getBadgeClass(status) {
      const classMap = {
        planned: 'bg-primary',
        'in-progress': 'bg-warning',
        done: 'bg-success'
      }
      return classMap[status] || 'bg-secondary'
    }
  }
}
</script>

<style scoped>
.task-card {
  cursor: grab;
  transition: transform 0.2s, box-shadow 0.2s;
}

.task-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.task-card:active {
  cursor: grabbing;
}
</style>