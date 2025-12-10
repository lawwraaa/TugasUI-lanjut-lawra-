<template>
  <section class="todo-section">
    <header class="section-header">
      <h3>Completed ✅</h3>
      <p class="section-subtitle">Daftar tugas yang sudah kamu selesaikan 🎉</p>
    </header>

    <ul class="todo-list">
      <li
        v-for="completedTodo in completedTodos"
        :key="completedTodo.id"
        class="todo-item"
      >
        <label class="todo-item-inner">
          <input
            type="checkbox"
            :checked="completedTodo.isCompleted"
            @change="toggleTodo(completedTodo.id)"
          />
          <span class="todo-text completed-text">
            {{ completedTodo.text }}
          </span>
        </label>

        <button
          class="todo-delete"
          type="button"
          @click="destroyTodo(completedTodo.id)"
          title="Hapus"
        >
          ✕
        </button>
      </li>

      <li v-if="!completedTodos.length" class="empty-state">
        Belum ada tugas yang selesai. Semangat sayaanggggg! 💪
      </li>
    </ul>
  </section>
</template>

<script>
import { useTodos } from "@/stores/todos";
import { mapState, mapActions } from "pinia";

export default {
  computed: {
    ...mapState(useTodos, ["completedTodos"]),
  },
  methods: {
    ...mapActions(useTodos, ["toggleTodo", "destroyTodo"]),
  },
};
</script>

<style scoped>
/* pakai styling yang sama seperti di Todo.vue */
.todo-section {
  max-width: 480px;
  margin: 32px auto;
  padding: 24px 28px;
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}

.section-header {
  text-align: center;
  margin-bottom: 16px;
}

.section-header h3 {
  font-size: 24px;
  margin-bottom: 4px;
}

.section-subtitle {
  font-size: 13px;
  color: #555;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.todo-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 6px 10px;
  border-radius: 8px;
  background: #f7f7f7;
  transition: background 0.2s, transform 0.1s, box-shadow 0.2s;
}

.todo-item:hover {
  background: #eef5ff;
  transform: translateY(-1px);
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.05);
}

.todo-item-inner {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.todo-item-inner input[type="checkbox"] {
  cursor: pointer;
}

.todo-text {
  font-size: 14px;
}

.completed-text {
  text-decoration: line-through;
  color: #777;
}

.todo-delete {
  border: none;
  background: transparent;
  font-size: 14px;
  cursor: pointer;
  padding: 4px;
  border-radius: 50%;
  transition: background 0.2s, transform 0.1s, color 0.2s;
}

.todo-delete:hover {
  background: rgba(244, 67, 54, 0.12);
  color: #c62828;
  transform: scale(1.05);
}

.empty-state {
  text-align: center;
  padding: 12px;
  font-size: 13px;
  color: #777;
  background: #fafafa;
  border-radius: 8px;
  margin-top: 8px;
}
</style>
