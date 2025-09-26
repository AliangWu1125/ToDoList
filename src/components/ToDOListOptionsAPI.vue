<script>
export default {
  data() {
    return {
      text: '',
      todos: [],
      editTodo: null,
    }
  },
  methods: {
    //新增
    addItem() {
      if (this.text.trim() !== '') {
        this.todos.push({
          id: Date.now(),
          text: this.text,
          done: false,
        })
        this.text = ''
      }
    },
    //編輯
    editItem(todo) {
      this.editTodo = { ...todo }
    },
    //儲存編輯
    doneEdit(editTodo) {
      const index = this.todos.findIndex((todo) => todo.id === editTodo.id)
      if (index !== -1) {
        this.todos[index].text = editTodo.text
        this.editTodo = null
      }
    },
    //取消編輯
    cancelEdit() {
      this.editTodo = null
    },
    //刪除
    removeItem(id) {
      this.todos = this.todos.filter((todo) => todo.id !== id)
    },
  },
  mounted() {
    const savedTodos = localStorage.getItem('todos')
    if (savedTodos) {
      this.todos = JSON.parse(savedTodos)
    }
  },
  watch: {
    todos: {
      handler(newTodos) {
        localStorage.setItem('todos', JSON.stringify(newTodos))
      },
      deep: true,
    },
  },
}
</script>
<template>
  <div>
    <div class="flex mb-10">
      <input
        type="text"
        v-model="text"
        @keyup.enter="addItem"
        placeholder="新增待辦事項..."
        class="flex-1 p-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 mb-4"
      />
      <button
        @click="addItem"
        class="ml-2 py-2 px-4 bg-blue-500 text-white rounded-md font-semibold hover:bg-blue-600 transition-colors"
      >
        新增
      </button>
    </div>

    <ul>
      <li
        v-for="todo in todos"
        :key="todo.id"
        class="flex items-center justify-between py-2 px-4 mb-2 bg-gray-50 rounded-md shadow-sm"
      >
        <div class="flex items-center">
          <input type="checkbox" v-model="todo.done" class="form-checkbox h-4 w-4 text-blue-600" />
          <span :class="{ 'line-through text-gray-400': todo.done }" class="ml-2">
            {{ todo.text }}
          </span>
        </div>
        <button
          type="button"
          class="px-4 py-2 bg-red-500 text-white rounded-md font-semibold hover:bg-red-600 transition-colors"
          @click="editItem(todo)"
        >
          編輯
        </button>
        <button
          class="px-4 py-2 bg-red-500 text-white rounded-md font-semibold hover:bg-red-600 transition-colors"
          @click="removeItem(todo.id)"
        >
          刪除
        </button>
      </li>
    </ul>
    <hr />
    <div v-if="editTodo" class="mt-8 p-4 border rounded-md shoadow-sm">
      <h2 class="font-semibold mb-2">編輯代辦事項</h2>
      <input
        type="text"
        v-model="editTodo.text"
        class="w-full p-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
      />
      <div class="flex mt-2">
        <button
          type="button"
          @click="doneEdit(editTodo)"
          class="flex-1 px-4 py-2 bg-green-500 text-white rounded-md font-semibold hover:bg-green-600 transition-colors"
        >
          儲存
        </button>
        <button
          type="button"
          @click="cancelEdit"
          class="flex-1 ml-2 px-4 py-2 bg-gray-500 text-white rounded-md font-semibold hover:bg-gray-600 transition-colors"
        >
          取消
        </button>
      </div>
    </div>
  </div>
</template>
