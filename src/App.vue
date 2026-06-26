<script setup>
import { ref, computed, watch, onMounted } from "vue"

import ClientList from "./components/ClientList.vue"
import Swal from "sweetalert2"
import Header from "./components/Header.vue"
import Stats from "./components/Stats.vue"
import ClientForm from "./components/ClientForm.vue"

const clients = ref([])
onMounted(() => {

  const donnees =
    localStorage.getItem("clients")

  if(donnees){

    clients.value =
      JSON.parse(donnees)

  }

})
watch(

  clients,

  (nouvelleValeur)=>{

    localStorage.setItem(
      "clients",
      JSON.stringify(
        nouvelleValeur
      )
    )

  },

  { deep:true }

)
const recherche = ref("")
const tri = ref("A-Z") 
const pageActuelle = ref(1) 
const clientsParPage = 5

const totalPages = computed(() => {

  return Math.ceil(
    clientsFiltres.value.length /
    clientsParPage
  )

})

const clientsPagines = computed(() => {

  const debut =
    (pageActuelle.value - 1)
    * clientsParPage

  const fin =
    debut + clientsParPage

  return clientsFiltres.value.slice(
    debut,
    fin
  )

})

const clientsFiltres = computed(() => {

  let resultat = clients.value.filter(
    client =>
      client.nom
        .toLowerCase()
        .includes(
          recherche.value.toLowerCase()
        )
  )

  if(tri.value === "A-Z"){

    resultat.sort(
      (a,b) =>
        a.nom.localeCompare(b.nom)
    )

  }

  if(tri.value === "Z-A"){

    resultat.sort(
      (a,b) =>
        b.nom.localeCompare(a.nom)
    )

  }

  return resultat

})

function ajouterClient(client){

  clients.value.push({
    id:Date.now(),
    ...client,
    date:
      new Date()
      .toLocaleDateString("fr-FR")
  })
    Swal.fire({
    icon:"success",
    title:"Client ajouté"
  })

}

function supprimerClient(id){

  Swal.fire({
    title:"Supprimer ?",
    text:"Ce client sera supprimé",
    icon:"warning",
    showCancelButton:true,
    confirmButtonText:"Oui",
    cancelButtonText:"Annuler"
  }).then((result)=>{

    if(result.isConfirmed){

      clients.value =
        clients.value.filter(
          c => c.id !== id
        )

      Swal.fire({
        icon:"success",
        title:"Client supprimé"
      })

    }

  })

}

const total = computed(
  () => clients.value.length
)

async function modifierClient(id){

  const client =
    clients.value.find(
      c => c.id === id
    )

  if(!client) return

  const { value: formValues } =
    await Swal.fire({

      title:"Modifier le client",

      html:`
        <input
          id="swal-nom"
          class="swal2-input"
          value="${client.nom}"
          placeholder="Nom"
        >

        <input
          id="swal-email"
          class="swal2-input"
          value="${client.email}"
          placeholder="Email"
        >

        <input
          id="swal-tel"
          class="swal2-input"
          value="${client.telephone}"
          placeholder="Téléphone"
        >
      `,

      focusConfirm:false,

      preConfirm:()=>{

        return{
          nom:
            document.getElementById(
              "swal-nom"
            ).value,

          email:
            document.getElementById(
              "swal-email"
            ).value,

          telephone:
            document.getElementById(
              "swal-tel"
            ).value
        }

      }

    })

  if(formValues){

    client.nom =
      formValues.nom

    client.email =
      formValues.email

    client.telephone =
      formValues.telephone

    Swal.fire({
      icon:"success",
      title:"Client modifié"
    })

  }

}

function exporterCSV() {

  if(clients.value.length === 0){

    Swal.fire({
      icon:"info",
      title:"Aucun client à exporter"
    })

    return
  }

  const entete =
    "Nom,Email,Téléphone,Date\n"

  const lignes =
    clients.value.map(client =>

      `${client.nom},${client.email},${client.telephone},${client.date}`

    ).join("\n")

  const contenu =
    entete + lignes

  const blob =
    new Blob(
      [contenu],
      {
        type:"text/csv;charset=utf-8;"
      }
    )

  const url =
    URL.createObjectURL(blob)

  const lien =
    document.createElement("a")

  lien.href = url

  lien.download = "clients.csv"

  lien.click()

  URL.revokeObjectURL(url)

}

</script>

<template>

  <div class="container">

    <Header />

    <Stats
      :total="total"
    />

    <div class="search-box">

      <input
        v-model="recherche"
        placeholder="Rechercher un client..."
      />

    </div>

    <div class="filter-box">

      <select v-model="tri">

        <option value="A-Z">
          Trier A → Z
        </option>

        <option value="Z-A">
          Trier Z → A
        </option>

      </select>

    </div>

    <ClientForm
      @addClient="ajouterClient"
    />

    <div class="actions">

      <button
        class="export-btn"
        @click="exporterCSV"
      >
        📄 Exporter CSV
      </button>

    </div>

    <ClientList
      :clients="clientsPagines"
      @deleteClient="supprimerClient"
      @editClient="modifierClient"
    />

    <div class="pagination">

      <button
        @click="pageActuelle--"
        :disabled="pageActuelle === 1"
      >
        ← Précédent
      </button>

      <span>
        Page {{ pageActuelle }}
        / {{ totalPages }}
      </span>

      <button
        @click="pageActuelle++"
        :disabled="
          pageActuelle === totalPages
        "
      >
        Suivant →
      </button>

    </div>

  </div>

</template>