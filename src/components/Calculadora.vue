<script setup>
import { reactive, computed } from "vue";

const calc = reactive({
    n1: 0,
    n2: 0,
    operacao: "soma",
});

const operacoes = [
    { id: "soma", nome: "Somar (+)" },
    { id: "sub", nome: "Subtrair (-)" },
    { id: "mult", nome: "Multiplicar (×)" },
    { id: "div", nome: "Dividir (÷)" },
];

const resultado = computed(() => {
    const n1 = Number(calc.n1);
    const n2 = Number(calc.n2);

    switch (calc.operacao) {
        case "soma": return n1 + n2;
        case "sub": return n1 - n2;
        case "mult": return n1 * n2;
        case "div": return n2 !== 0 ? n1 / n2 : "Erro — divisão por zero";
    }
});
</script>

<template>
    <div class="box">
        <input type="number" v-model="calc.n1" placeholder="Digite o 1º número" />

        <select v-model="calc.operacao">
            <option v-for="op in operacoes" :key="op.id" :value="op.id">
                {{ op.nome }}
            </option>
        </select>

        <input type="number" v-model="calc.n2" placeholder="Digite o 2º número" />

        <div class="resultado" :class="{ erro: resultado === 'Erro — divisão por zero' }">
            <strong>Resultado:</strong>
            <span>{{ resultado }}</span>
        </div>
    </div>
</template>

<style scoped>
.box {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

input,
select {
    padding: 10px;
    font-size: 18px;
    border-radius: 6px;
}

.resultado {
    margin-top: 12px;
    font-size: 20px;
}

.erro {
    color: red;
    font-weight: bold;
}
</style>
