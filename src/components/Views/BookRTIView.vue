<script setup>
import { ref, onMounted } from 'vue'
import TimePicker from '../RealTimeInterface/TimePicker.vue'
import { useProposalStore } from '../../stores/proposalManagement.js'

const proposalStore = useProposalStore()
const loading = ref(true)

onMounted(async () => {
  await proposalStore.fetchProposals()
  loading.value = false
})
</script>

<template>
    <section>
        <div class="container">
            <v-progress-circular v-if="loading" indeterminate color="white" />
            <TimePicker v-else />
        </div>
    </section>
</template>
