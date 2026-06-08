<template>
    <InputText v-model="value" :placeholder="label" v-bind="$attrs" />
</template>

<script setup lang="ts">
import InputText from 'primevue/inputtext';
import { computed } from 'vue';

defineOptions({
    inheritAttrs: false
})

const props = defineProps({
    modelValue: { type: String, default: '' },
    label: { type: String, required: true }
})

const emit = defineEmits(["updateModelValue"])

const value = computed({
    get: () => props.modelValue,
    set: (novoValor: string) => emit('updateModelValue', novoValor)
})

</script>