<script setup>
import { ref } from 'vue'
import { userRouter } from 'vue-router'

const router = userRouter()
const email = ref('')
const senha = ref('')
const erro = ref('')
const carregando = ref(false)

const usuarioValido = {
    email: 'admin@teste.com',
    senha: '123456'
}
</script>