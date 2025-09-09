<template>
  <div class="kanban-container">
    <header class="header">
      <h1 class="logo">Kanban Board</h1>
      <nav>
        <button class="nav-btn" @click="resetBoard">Сбросить</button>
      </nav>
    </header>
    <div class="kanban-board">
      <div class="column" v-for="(column, index) in columns" :key="index">
        <h2>{{ column.title }}</h2>
        <button class="add-task-btn" @click="openModal(column.status)">Добавить задачу</button>
        <div
          class="task-list"
          @dragover.prevent
          @drop="onDrop(column.status)"
        >
          <TaskCard
            v-for="task in filteredTasks(column.status)"
            :key="task.id"
            :task="task"
            @edit-task="editTask"
            @delete-task="deleteTask"
            @dragstart="onDragStart(task.id)"
            draggable="true"
          />
        </div>
      </div>
    </div>

    <!-- Popup Modal -->
    <div v-if="isModalOpen" class="modal-overlay" ref="modalOverlay" @click.self="closeModal">
      <div class="modal-content" ref="modalContent">
        <h2>Создать задачу</h2>
        <b-form-input v-model="newTask.title" placeholder="Заголовок задачи"></b-form-input>
        <input v-model="newTask.title" type="text" placeholder="Заголовок задачи" />
        <textarea v-model="newTask.description" placeholder="Описание задачи"></textarea>
        <button @click="addNewTask">Сохранить задачу</button>
        <button @click="closeModal">Закрыть</button>
      </div>
    </div>
  </div>
</template>

<script>
import TaskCard from './TaskCard.vue';

export default {
  components: {
    TaskCard,
  },
  data() {
    return {
      columns: [
        { title: 'Запланировано', status: 'planned' },
        { title: 'В работе', status: 'in-progress' },
        { title: 'Выполнено', status: 'completed' },
      ],
      tasks: JSON.parse(localStorage.getItem('tasks')) || [],
      draggedTaskId: null,
      isModalOpen: false,
      newTask: {
        title: '',
        description: '',
        status: ''
      }
    };
  },
  methods: {
    filteredTasks(status) {
      return this.tasks.filter(task => task.status === status);
    },
    openModal(status) {
      this.newTask.status = status;
      this.isModalOpen = true;
      this.$nextTick(() => {
        const overlay = this.$refs.modalOverlay;
        const content = this.$refs.modalContent;

        if (overlay && content) {
          overlay.classList.add('active');
          content.classList.add('active');
        }
      });
    },
    closeModal() {
      const overlay = this.$refs.modalOverlay;
      const content = this.$refs.modalContent;

      if (overlay && content) {
        overlay.classList.remove('active');
        content.classList.remove('active');

        setTimeout(() => {
          this.isModalOpen = false; // Скрываем попап после завершения анимации
          this.newTask.title = '';
          this.newTask.description = '';
        }, 300); // Время анимации
      } else {
        this.isModalOpen = false; // Если элементы не найдены, просто скрываем попап
      }
    },
    addNewTask() {
      if (this.newTask.title && this.newTask.description) {
        const newTask = {
          id: Date.now(),
          title: this.newTask.title,
          description: this.newTask.description,
          status: this.newTask.status,
        };
        this.tasks.push(newTask);
        this.saveTasks();
        this.closeModal();
      }
    },
    editTask(updatedTask) {
      const taskIndex = this.tasks.findIndex(task => task.id === updatedTask.id);
      if (taskIndex !== -1) {
        this.tasks.splice(taskIndex, 1, updatedTask);
        this.saveTasks();
      }
    },
    deleteTask(taskId) {
      this.tasks = this.tasks.filter(task => task.id !== taskId);
      this.saveTasks();
    },
    onDragStart(taskId) {
      this.draggedTaskId = taskId;
    },
    onDrop(status) {
      const task = this.tasks.find(task => task.id === this.draggedTaskId);
      if (task) {
        task.status = status;
        this.saveTasks();
      }
    },
    saveTasks() {
      localStorage.setItem('tasks', JSON.stringify(this.tasks));
    },
    resetBoard() {
      if (confirm('Вы уверены, что хотите сбросить доску?')) {
        this.tasks = [];
        this.saveTasks();
      }
    },
  },
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

html, body {
  height: 100%;
  font-family: 'Roboto', sans-serif; /* Используем кастомный шрифт */
}

.kanban-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  width: 99vw;
}

.header {
  background: linear-gradient(to right, #048504, #05cf05);
  color: white;
  padding: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  height: 7vh;
  font-family: 'Roboto', sans-serif; /* Используем кастомный шрифт */
}

.logo {
  margin: 0;
}

.nav-btn {
  background-color: #ffffff;
  color: #4caf50;
  border: none;
  border-radius: 5px;
  padding: 10px;
}

.nav-btn:hover {
  background-color: #e0e0e0;
}

.kanban-board {
  display: flex;
  /* justify-content: space-between; */
  padding: 20px;
}

.column {
  background-color: #ffffff;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  margin: 0 10px;
  padding: 15px;
}

.column h2 {
  font-size: 1.5em;
}

.add-task-btn {
  background-color: #4caf50;
  color: white;
  border: none;
  border-radius: 5px;
  padding: 10px;
}

.add-task-btn:hover {
  background-color: #45a049;
}

.task-list {
  min-height: calc(100vh - 150px);
}

/* Стиль для попапа */
/* Стиль для попапа */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  opacity: 0; /* Начальная непрозрачность */
  transition: opacity 0.3s ease; /* Плавный переход для фона */
}

.modal-content {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0px 4px 15px rgba(0, 0, 0, 0.2);
  transform: translateY(-20px); /* Начальное смещение */
  transition: transform 0.3s ease; /* Плавный переход для попапа */
}

/* Класс для отображения попапа */
.modal-overlay.active {
  opacity: 1; /* Полная непрозрачность */
}

.modal-content.active {
  transform: translateY(0); /* Возвращаем на место */
}
</style>
