<template>
    <div class="card">
        <DataTable :value="data" showGridlines :rows="10" paginator class="tabela !shadow-1 !bg-gray-100">
            <div v-if="data">
                <Column v-for="col in column" :key="col.field" :field="col.field" :header="col.header"
                class="bg-gray-100 text-black ">
                <template #body="SlotPorps">
                    <slot :data="SlotPorps.data" :name="col.field">
                        {{ SlotPorps.data[col.field] }}
                    </slot>
                </template>


                </Column>
            </div>
            <div v-else>
                <p>nada</p>
            </div>
            <Column class="bg-gray-100" header="Ações">
                <template #body="slotProps">
                    <Button icon="pi pi-trash" variant="outlined" rounded severity="danger"
                        @click="$emit('delete', slotProps.data.id)" />
                </template>
            </Column>
        </DataTable>
    </div>
</template>


<script setup lang="ts">
import DataTable from 'primevue/datatable';
import Column from 'primevue/column';
import Button from 'primevue/button';


interface Colum {
    field: string,
    header: string
}


interface clients {
    id: number,
    name: string,
    document: string,
    city: string,
    status: string
}


defineProps<{ data: clients[], column: Colum[] }>()

defineEmits(["delete"])

</script>


<style>
.tabela .p-datatable-thead>tr>th:first-child {
    border-top-left-radius: 12px;
}

.tabela .p-datatable-thead>tr>th:last-child {
    border-top-right-radius: 12px;
}


.tabela .p-paginator {
    background: #1b62fc;
    padding: 5px;
    color: white;
    height: 50px;
}

.tabela .p-paginator-page.p-paginator-page-selected {
    background-color: #2b7fff;
}

.tabela .p-datatable-header-cell {
    background: #2b7fff;
    padding-bottom: 10px;
}
</style>