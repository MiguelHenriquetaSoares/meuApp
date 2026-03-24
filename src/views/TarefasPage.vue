<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>

        <ion-buttons slot="start">
          <ion-back-button default-href="/"></ion-back-button>
        </ion-buttons>

        <ion-title>Tarefas</ion-title>

      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">

      <!-- Card adicionar -->
      <ion-card>
        <ion-card-header>
          <ion-card-title>Nova tarefa</ion-card-title>
        </ion-card-header>

        <ion-card-content>

          <ion-item>
            <ion-input
              v-model="novaTarefa"
              placeholder="Digite sua tarefa..."
              clear-input
            />

            <ion-button slot="end" @click="adicionarNova">
              Adicionar
            </ion-button>
          </ion-item>

        </ion-card-content>
      </ion-card>

      <!-- BUSCA -->
      <ion-input
        v-model="busca"
        placeholder="Buscar tarefa"
      />

      <!-- FILTROS -->
      <div style="display:flex; gap:8px; margin:10px 0;">
        <ion-button size="small" @click="filtroAtivo = 'todas'">Todas</ion-button>
        <ion-button size="small" @click="filtroAtivo = 'pendentes'">Pendentes</ion-button>
        <ion-button size="small" @click="filtroAtivo = 'feitas'">Feitas</ion-button>
      </div>

      <p>Pendentes: {{ totalPendentes }}</p>

      <!-- Lista -->
      <ion-card v-if="filtradas.length > 0">
        <ion-card-header>
          <ion-card-title>Minhas tarefas</ion-card-title>
        </ion-card-header>

        <!-- AGORA USA COMPONENTE -->
        <CardTarefa
          v-for="t in filtradas"
          :key="t.id"
          :tarefa="t"
          @remover="remover"
          @concluir="concluir"
        />
      </ion-card>

      <div v-else class="empty">
        <ion-text color="medium">
          <p>Nenhuma tarefa adicionada ainda.</p>
        </ion-text>
      </div>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonItem,
  IonInput,
  IonButton,
  IonText,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardContent,
  IonButtons,
  IonBackButton
} from '@ionic/vue'

// 👉 COLOCA AQUI
import { useTarefas } from '../composables/useTarefas'
import CardTarefa from '../components/CardTarefa.vue'

// ✅ composable substitui toda lógica antiga
const {
  busca,
  filtroAtivo,
  filtradas,
  totalPendentes,
  adicionar,
  remover,
  concluir
} = useTarefas()

const novaTarefa = ref('')

// substitui adicionarTarefa antigo
function adicionarNova() {
  adicionar(novaTarefa.value)
  novaTarefa.value = ''
}
</script>

<style scoped>
ion-card {
  margin-bottom: 20px;
}

.empty {
  text-align: center;
  margin-top: 40px;
  opacity: 0.7;
}
</style>