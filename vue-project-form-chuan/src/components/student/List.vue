<script setup>
defineProps({ students: Array });
defineEmits(["edit", "delete"]);
</script>

<template>
  <div class="card mt-3">
    <div class="card-header">Students</div>
    <table class="table table-bordered mb-0">
      <thead>
        <tr>
          <th>#</th>
          <th>Name</th>
          <th>Email</th>
          <th>Phone</th>
          <th></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(s, i) in students" :key="s.id">
          <td>{{ i + 1 }}</td>
          <td>{{ s.name }}</td>
          <td>{{ s.email }}</td>
          <td>{{ s.phone }}</td>
          <td>
            <button class="me-2" @click="$emit('edit', s)">Edit</button>
            <button @click="$emit('delete', s.id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
