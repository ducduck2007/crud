<script setup>
import { reactive, watch } from "vue";

const props = defineProps({ student: Object });
const emit = defineEmits(["update"]);

const form = reactive({});

watch(
  () => props.student,
  (s) => Object.assign(form, s),
  { immediate: true },
);

const submit = () => emit("update", { ...form });
</script>

<template>
  <div class="card mt-3">
    <div class="card-header">Edit Student</div>
    <div class="card-body">
      <input v-model="form.id" class="form-control mb-2" readonly />
      <input v-model="form.name" class="form-control mb-2" />
      <input v-model="form.email" class="form-control mb-2" />
      <input v-model="form.phone" class="form-control mb-2" />
      <button @click="submit">Update</button>
    </div>
  </div>
</template>
