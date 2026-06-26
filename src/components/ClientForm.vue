<script setup>
import { ref, computed } from "vue"

const emit = defineEmits([
  "addClient"
])

const nom = ref("")
const email = ref("")
const telephone = ref("")
const erreurNom = ref("")
const erreurEmail = ref("")
const erreurTelephone = ref("")
const formulaireValide = computed(() => {

  const emailRegex =
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  const telephoneRegex =
    /^[0-9]{8,15}$/

  return (

    nom.value.trim() !== "" &&

    emailRegex.test(email.value) &&

    telephoneRegex.test(telephone.value)

  )

})

function ajouter() {

  erreurNom.value = ""
  erreurEmail.value = ""
  erreurTelephone.value = ""

  let formulaireValide = true

  if (!nom.value.trim()) {
    erreurNom.value = "Le nom est obligatoire."
    formulaireValide = false
  }

  const emailRegex =
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!email.value.trim()) {

    erreurEmail.value = "L'email est obligatoire."
    formulaireValide = false

  } else if (!emailRegex.test(email.value)) {

    erreurEmail.value = "Adresse email invalide."
    formulaireValide = false

  }

  const telephoneRegex =
    /^[0-9]{8,15}$/

  if (!telephone.value.trim()) {

    erreurTelephone.value = "Le téléphone est obligatoire."
    formulaireValide = false

  } else if (!telephoneRegex.test(telephone.value)) {

    erreurTelephone.value =
      "Le téléphone doit contenir entre 8 et 15 chiffres."
    formulaireValide = false

  }

  if (!formulaireValide) return

  emit("addClient", {
    nom: nom.value,
    email: email.value,
    telephone: telephone.value
  })

  nom.value = ""
  email.value = ""
  telephone.value = ""

}
</script>

<template>

  <div class="form">

    <div>

        <input
            v-model="nom"
            placeholder="Nom du client"
            :class="{ erreur: erreurNom }"
        >

        <small
            v-if="erreurNom"
            class="message-erreur"
        >
            {{ erreurNom }}
        </small>

    </div>

    <div>

        <input
            v-model="email"
            placeholder="Email"
            :class="{ erreur: erreurEmail }"
        >

        <small
            v-if="erreurEmail"
            class="message-erreur"
        >
            {{ erreurEmail }}
        </small>

    </div>

    <div>

        <input
            v-model="telephone"
            placeholder="Téléphone"
            :class="{ erreur: erreurTelephone }"
        >

        <small
            v-if="erreurTelephone"
            class="message-erreur"
        >
            {{ erreurTelephone }}
        </small>

    </div>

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

input{
  width:100%;
  padding:14px;
  border:1px solid #d1d5db;
  border-radius:12px;
  outline:none;
  box-sizing:border-box;
}

input:focus{
  border-color:#2563eb;
}

.erreur{
  border:2px solid #ef4444;
}

.message-erreur{
  display:block;
  color:#ef4444;
  font-size:13px;
  margin-top:6px;
}

@media(max-width:900px){
  .form{
    grid-template-columns:1fr;
  }
}
</style>