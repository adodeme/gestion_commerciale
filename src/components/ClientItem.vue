<script setup>
const { client } = defineProps({
  client: Object
})

const emit = defineEmits([
  "deleteClient",
  "editClient"
])

function supprimer(){
  emit("deleteClient", client.id)
}

function modifier(){
  emit("editClient", client.id)
}
</script>

<template>

  <div class="client-card">

    <div class="infos">

      <h3>
        {{ client.nom }}
      </h3>

      <p>
        📧 {{ client.email }}
      </p>

      <p>
        📞 {{ client.telephone }}
      </p>

      <p class="date">
        Client depuis le
        {{ client.date }}
      </p>

    </div>

    <div class="actions">

      <button
        class="edit-btn"
        @click="modifier"
      >
        Modifier
      </button>

      <button
        class="delete-btn"
        @click="supprimer"
      >
        Supprimer
      </button>

    </div>

  </div>

</template>

<style scoped>
.client-card{
  background:white;
  padding:20px;
  border-radius:18px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  box-shadow:0 10px 25px rgba(0,0,0,.05);
}

.date{
  margin-top:10px;
  color:#94a3b8;
  font-size:13px;
}

.actions{
  display:flex;
  gap:10px;
}

.edit-btn{
  border:none;
  background:#2563eb;
  color:white;
  padding:10px 15px;
  border-radius:10px;
}

.delete-btn{
  border:none;
  background:#ef4444;
  color:white;
  padding:10px 15px;
  border-radius:10px;
}
</style>