<script setup>
import { ref } from 'vue';
import { computed } from 'vue';
import TaskItem from './components/TaskItem/TaskItem.vue';
import TaskList from './components/TaskList/TaskList.vue';

const tasks = ref([
  
]);

const categories = ref(['Work', 'Home', 'Sport'])

const addTaskInput = ref("");
const addTaskCategory = ref("Work");

const choosedCategory = ref("All");


function addTask(obj){
  tasks.value.push(obj);
}

// все категории для фильтра (All + уникальные)
const filterCategories = computed(() => ["All", ...categories.value]);

// фильтрованные задачи
const filteredTasks = computed(() => {
  if (choosedCategory.value === "All") return tasks.value;
  return tasks.value.filter((t) => t.category === choosedCategory.value);
});

</script>


<template>
  <main class=" max-w-5xl m-auto">
    <section>
      <section className="flex flex-col gap-2">
        <section>
          <input
          type="text"
          placeholder="Task title"
          className="border rounded p-2 mt-4 w-full"
          v-model="addTaskInput"
          />
          <select class="border rounded p-2 w-full">
            <option v-for="cat in categories" :key="cat"> {{ cat }} </option>
          </select>
        </section>
        <button
          class="mt-4 px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700"
          @click="() => {
            addTask({ title: addTaskInput, isDone: false, category: addTaskCategory })
          }"
        >
          Add Task
        </button>
      </section>
    </section>
    <section className="flex gap-25 mt-5">
      <h1 class=" text-4xl mt-2">Tasks</h1>
      <select name="mySelect" v-model="choosedCategory" id="mySelect" >
        <option v-for="cat in filterCategories" :key="cat" > {{ cat }} </option>
      </select>
    </section>
    <TaskList v-if="tasks.value">
      <TaskItem v-for="task in filteredTasks" :title="task.title" :isDone="task.isDone"/>
    </TaskList>
    <section v-else
      className="mt-5 text-3xl m-auto"
    >
      No tasks
    </section>
  </main>
</template>

