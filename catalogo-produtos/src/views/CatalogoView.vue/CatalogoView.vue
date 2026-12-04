<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import ProductCard from '../components/ProductCard.vue'

const router = useRouter()
const usuario = ref({ nome: 'Visitante'})

onMounted(() => {
    const dados = localStorage.getItem('usuarioLogado')
    if (dados) usuario.value = JSON.parse(dados)
})

function sair(){
    localStorage.removeItem('usuarioLogado')
    router.push('/login')
}
</script>