<template>
  <div>
    <hijoboton @saludo="mostrarSaludo" />
    <p v-if="mensaje">{{ mensaje }}</p>

    <Contacto />
  </div>
</template>
<script>
import hijoboton from './hijoboton.vue'
import Contacto from './contacto.vue';

export default {
  components: { hijoboton, Contacto },
  data() {
    return { mensaje: '' }
  },
  methods: {
    mostrarSaludo() {
      this.mensaje = 'QUE PASA PRIMOOOO';
    }
  }
}
</script>