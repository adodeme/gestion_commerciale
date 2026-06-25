<script setup>
import { ref } from "vue"

const emit = defineEmits([
  "addClient"
])

const nom = ref("")
const email = ref("")
const telephone = ref("")

function ajouter(){

  if(
    !nom.value ||
    !email.value ||
    !telephone.value
  ){
    return
  }

  emit("addClient",{
    nom:nom.value,
    email:email.value,
    telephone:telephone.value
  })

  nom.value=""
  email.value=""
  telephone.value=""
}
</script>

<template>

  <div class="form">

    <input
      v-model="nom"
      placeholder="Nom du client"
    >

    <input
      v-model="email"
      placeholder="Email"
    >

    <input
      v-model="telephone"
      placeholder="Téléphone"
    >

    <button
      @click="ajouter"
    >
      Ajouter
    </button>

  </div>

</template>

<style scoped>
.form{
  display:grid;
  grid-template-columns:
  repeat(4,1fr);
  gap:15px;
  margin-bottom:30px;
}

button{
  border:none;
  background:#0f172a;
  color:white;
  border-radius:14px;
  min-height:55px;
}

@media(max-width:900px){
  .form{
    grid-template-columns:1fr;
  }
}
</style>