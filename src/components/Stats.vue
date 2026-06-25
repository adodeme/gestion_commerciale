<script setup>
defineProps({
  total:Number
})
</script>

<template>

  <div class="stats">

    <div class="card">
      <h2>{{ total }}</h2>
      <span>Clients</span>
    </div>

  </div>

</template>

<style scoped>
.card{
  width:250px;
  background:white;
  padding:25px;
  border-radius:18px;
  box-shadow:0 10px 25px rgba(0,0,0,.05);
  margin-bottom:25px;
}

.card h2{
  font-size:32px;
}

.card span{
  color:#64748b;
}
</style>