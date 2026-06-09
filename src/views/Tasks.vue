<template>
  <div>
    <h2>Task List</h2>

    <!-- CREATE TASK -->
    <input v-model="newTask.title" placeholder="Title" />
    <input v-model="newTask.description" placeholder="Description" />
    <button @click="createTask">Add Task</button>

    <hr />

    <!-- TASK LIST -->
    <ul>
      <li v-for="task in tasks" :key="task.id">

        <div v-if="editingTask && editingTask.id === task.id">
          <input v-model="editingTask.title" />
          <input v-model="editingTask.description" />

          <button @click="updateTask">Save</button>
          <button @click="cancelEdit">Cancel</button>
        </div>

        <div v-else>
          {{ task.title }} - {{ task.description }}

          <button @click="startEdit(task)">Edit</button>
          <button @click="deleteTask(task.id)">Delete</button>
        </div>

      </li>
    </ul>
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      tasks: [],
      newTask: {
        title: "",
        description: ""
      },
      editingTask: null
    };
  },

  mounted() {
    this.fetchTasks(); // auto load tasks
  },

  methods: {

    fetchTasks() {
      axios.get("http://127.0.0.1:3000/api/v1/tasks")
        .then(res => {
          this.tasks = res.data;
        });
    },

    createTask() {
      axios.post("http://127.0.0.1:3000/api/v1/tasks", {
        task: this.newTask
      }).then(() => {
        this.newTask.title = "";
        this.newTask.description = "";
        this.fetchTasks(); // refresh list
      });
    },

    startEdit(task) {
      this.editingTask = { ...task };
    },

    updateTask() {
      axios.put(
        `http://127.0.0.1:3000/api/v1/tasks/${this.editingTask.id}`,
        { task: this.editingTask }
      ).then(() => {
        this.editingTask = null;
        this.fetchTasks();
      });
    },

    cancelEdit() {
      this.editingTask = null;
    },

    deleteTask(id) {
      axios.delete(`http://127.0.0.1:3000/api/v1/tasks/${id}`)
        .then(() => {
          this.fetchTasks();
        });
    }
  }
};
</script>