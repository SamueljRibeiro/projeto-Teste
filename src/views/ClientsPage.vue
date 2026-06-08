<template>

  <div class="px-8 pt-10">
    <div class="flex flex-col gap-3">
      <h1 class="text-5xl text-blue-500 font-semibold">Clientes</h1>
      <p class="text-blue-400 text-2xl font-medium">Gerencie os clientes cadastrados</p>
    </div>


    <section class="mt-8 bg-gray-50 rounded-2xl p-6 shadow-1 ">
      <div class="flex gap-3 justify-end mb-8">
        <Button label="Novo Cliente" @click="handleCreateClient" class="!bg-blue-500 !border-0 !text-white" />
        <BaseInput v-model:modelValue="filtro" label="Pesquise pelo Cliente"
          class="w-62 !bg-white !border-blue-500 !text-black" />
      </div>
      <div>
        <BaseTable :data="novoValor" :column="column" @delete="deletar" />
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import BaseTable from '@/shared/BaseTable.vue';
import { computed, ref } from 'vue';
import Button from 'primevue/button';
import BaseInput from '@/shared/BaseInput.vue';


const filtro = ref()


const clientsMock = ref([
  {
    id: 1,
    name: 'João Silva',
    document: '123.456.789-00',
    city: 'Joinville',
    status: 'Ativo'
  },
  {
    id: 2,
    name: 'Maria Souza',
    document: '987.654.321-00',
    city: 'Curitiba',
    status: 'Ativo'
  },
  {
    id: 3,
    name: 'Carlos Santos',
    document: '456.789.123-00',
    city: 'São Paulo',
    status: 'Inativo'
  }

])

const column = ref([
  { field: 'id', header: "Controle" },
  { field: 'name', header: "Nome" },
  { field: 'document', header: "Documento" },
  { field: 'city', header: "Cidade" },
  { field: 'status', header: "Status" },
])


const novoValor = computed(() => {

  if (!filtro.value) {
    return clientsMock.value
  }

  const valor = filtro.value.toLowerCase()

  return clientsMock.value.filter((item) => {
    return item.name.toLowerCase().includes(valor)
  })

})

function handleCreateClient() {
  console.log('teste ')
}

function deletar(id: number) {

  clientsMock.value = clientsMock.value.filter(item => item.id !== id)

}



</script>
