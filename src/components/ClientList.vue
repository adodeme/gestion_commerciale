<script setup>
import ClientItem from "./ClientItem.vue"

defineProps({
  clients:Array
})

const emit = defineEmits([
  "deleteClient",
  "editClient"
])
</script>

<template>

  <div class="list">

    <ClientItem
      v-for="client in clients"
      :key="client.id"
      :client="client"
      @deleteClient="emit('deleteClient',$event)"
      @editClient="emit('editClient',$event)"
    />

  </div>

</template>

<style scoped>
.list{
  display:flex;
  flex-direction:column;
  gap:15px;
}
</style>