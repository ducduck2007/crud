<script setup>
import { ref } from "vue";
import Create from "@/components/student/Create.vue";
import Edit from "@/components/student/Edit.vue";
import List from "@/components/student/List.vue";

const students = ref([
  { id: 1, name: "A", email: "a@gmail.com", phone: "111111" },
  { id: 2, name: "B", email: "b@gmail.com", phone: "222222" },
]);

const current = ref(null);

const addStudent = (student) => {
  students.value.push({ ...student, id: Date.now() });
};

const editStudent = (student) => {
  current.value = { ...student };
};

const updateStudent = (student) => {
  const i = students.value.findIndex((s) => s.id === student.id);
  if (i !== -1) students.value[i] = student;
  current.value = null;
};

const deleteStudent = (id) => {
  students.value = students.value.filter((s) => s.id !== id);
};
</script>

<template>
  <Create @add="addStudent" />
  <List :students="students" @edit="editStudent" @delete="deleteStudent" />
  <Edit v-if="current" :student="current" @update="updateStudent" />
</template>
