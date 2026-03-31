<script setup>
import { reactive, ref } from "vue";

const user = reactive({
    name: 'Victor',
    age: 25,
    languages: ['JavaScript', 'TypeScript']
})

const newLanguages = ref('')

function haveBirthday(){
    user.age++
}

function addLanguage(){
    const name = newLanguages.value.trim()
}
</script>
