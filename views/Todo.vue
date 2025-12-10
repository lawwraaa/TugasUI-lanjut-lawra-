<template>
  <section class="todo-section">
    <header class="section-header">
      <h3>To-Do</h3>
      <p class="section-subtitle">Kelola daftar kegiatanmu hari ini ✅</p>
    </header>

    <form class="todo-form" @submit.prevent="storeTodo(todo)">
      <input
        v-model="todo.text"
        type="text"
        name="text"
        placeholder="Tulis kegiatanmu di sini..."
      />
      <button :disabled="!todo.text" type="submit">Add</button>
    </form>

    <div class="todo-meta" v-if="pendingTodos.length">
      <span>{{ pendingTodos.length }} tugas belum selesai</span>
    </div>

    <ul class="todo-list">
      <li v-for="pendingTodo in pendingTodos" :key="pendingTodo.id" class="todo-item">
        <label class="todo-item-inner">
          <input
            type="checkbox"
            :checked="pendingTodo.isCompleted"
            @change="toggleTodo(pendingTodo.id)"
          />
          <span class="todo-text">{{ pendingTodo.text }}</span>
        </label>

        <button
          class="todo-delete"
          type="button"
          @click="destroyTodo(pendingTodo.id)"
          title="Hapus"
        >
          ✕
        </button>
      </li>

      <li v-if="!pendingTodos.length" class="empty-state">
        Belum ada tugas. Tambah dulu di atas 👆
      </li>
    </ul>
  </section>
</template>

<script>
import { useTodos } from "@/stores/todos";
import { mapActions, mapState } from "pinia";

export default {
  computed: {
    ...mapState(useTodos, ["pendingTodos"]),
  },
  data: () => ({
    todo: {
      text: null,
      isCompleted: false,
    },
  }),
  methods: {
    ...mapActions(useTodos, ["storeTodo", "updateTodo", "destroyTodo", "toggleTodo"]),
  },
};
</script>

<style scoped>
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

.todo-form {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 16px;
}

.todo-form input {
  flex: 1;
  max-width: 260px;
  padding: 8px 10px;
  border-radius: 6px;
  border: 1px solid #ccc;
  outline: none;
  font-size: 14px;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.todo-form input:focus {
  border-color: #1e88e5;
  box-shadow: 0 0 0 2px rgba(30, 136, 229, 0.2);
}

.todo-form button {
  padding: 8px 14px;
  border: none;
  border-radius: 6px;
  background: #1e88e5;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s, transform 0.1s, box-shadow 0.2s;
}

.todo-form button[disabled] {
  background: #b0bec5;
  cursor: not-allowed;
  box-shadow: none;
  transform: none;
}

.todo-form button:not([disabled]):hover {
  background: #1565c0;
  transform: translateY(-1px);
  box-shadow: 0 4px 10px rgba(21, 101, 192, 0.3);
}

.todo-meta {
  font-size: 12px;
  color: #555;
  margin-bottom: 8px;
  text-align: right;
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
