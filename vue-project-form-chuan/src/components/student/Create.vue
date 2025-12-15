<script setup>
import { ref } from "vue";

const emit = defineEmits(["add"]);

const student = ref({
  name: "",
  email: "",
  phone: "",
});

const save = () => {
  emit("add", student.value);
  student.value = { name: "", email: "", phone: "" };
};
</script>

<template>
  <div class="card mt-3">
    <div class="card-header">Add Student</div>
    <div class="card-body">
      <input v-model="student.name" class="form-control mb-2" placeholder="Name" />
      <input v-model="student.email" class="form-control mb-2" placeholder="Email" />
      <input v-model="student.phone" class="form-control mb-2" placeholder="Phone" />
      <button @click="save">Save</button>
    </div>
  </div>
</template>
