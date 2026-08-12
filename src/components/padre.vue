<template>
    <div>
        <hijo mensaje= "Hola desde el padre" />
    </div>
</template>
<script>
import hijo from './hijo.vue'
export default {
    components: {
        hijo
    }
}
</script>