<template>
  <transition name="modal-fade">
    <div v-if="show" class="modal-wrapper">
      <div class="modal-backdrop" @click.self="onClose"></div>
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content">
          <div class="modal-header bg-primary text-white">
            <h5 class="modal-title">
              {{ task.id ? 'Редактировать задачу' : 'Новая задача' }}
            </h5>
            <button type="button" class="btn-close btn-close-white" @click="onClose"></button>
          </div>
          <div class="modal-body py-3 px-4">
            <div class="mb-3">
              <label class="form-label">Заголовок</label>
              <input
                v-model="localTask.title"
                type="text"
                class="form-control"
                placeholder="Введите заголовок"
                required
              />
            </div>
            <div class="mb-3">
              <label class="form-label">Описание</label>
              <textarea
                v-model="localTask.description"
                class="form-control"
                rows="3"
                placeholder="Описание задачи"
              ></textarea>
            </div>
            <div class="mb-3">
              <label class="form-label">Статус</label>
              <select v-model="localTask.status" class="form-select">
                <option value="planned">Запланировано</option>
                <option value="in-progress">В работе</option>
                <option value="done">Выполнено</option>
              </select>
            </div>
          </div>

          <div class="modal-footer">
            <button type="button" class="btn btn-secondary" @click="onClose">Отмена</button>
            <button type="button" class="btn btn-primary" @click="onSave">Сохранить</button>
          </div>
        </div>
      </div>
    </div>
  </transition>
</template>

<script>
export default {
  name: 'TaskModal',
  props: {
    show: {
      type: Boolean,
      required: true
    },
    task: {
      type: Object,
      required: true
    }
  },
  emits: ['save', 'close'],
  data() {
    return {
      localTask: { ...this.task }
    }
  },
  watch: {
    task: {
      handler(newVal) {
        this.localTask = { ...newVal }
      },
      deep: true,
      immediate: true
    }
  },
  methods: {
    onSave() {
      if (!this.localTask.title.trim()) return
      this.$emit('save', { ...this.localTask })
    },
    onClose() {
      this.$emit('close')
    }
  }
}
</script>

<style scoped>
.modal-wrapper {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: 1050;
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-backdrop {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 1;
}

.modal-dialog {
  position: relative;
  margin: 0;
  pointer-events: auto;
  background-color: #fff;
  border-radius: 0.5rem;
  box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15);
  max-width: 500px;
  width: 100%;
  z-index: 2;
  transform: translateY(0);
}

.modal-content {
  border-radius: 0.5rem;
}

.modal-header {
  padding: 1rem 1rem;
  border-bottom: 1px solid #dee2e6;
  border-top-left-radius: 0.5rem;
  border-top-right-radius: 0.5rem;
}

.modal-body {
}

.modal-footer {
  padding: 0.75rem 1rem;
  border-top: 1px solid #dee2e6;
  border-bottom-right-radius: 0.5rem;
  border-bottom-left-radius: 0.5rem;
  display: flex;
  justify-content: flex-end;
  gap: 0.5rem;
}

.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: all 0.3s ease;
}

.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
  transform: translateY(-30px);
}

.modal-fade-enter-from .modal-backdrop,
.modal-fade-leave-to .modal-backdrop {
  opacity: 0;
}
</style>