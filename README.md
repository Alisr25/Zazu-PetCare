# 🦜 Zazu — Gerenciamento Inteligente & Cuidado de Pets

O **Zazu** é um ecossistema mobile nativo para Android projetado para revolucionar o gerenciamento da rotina, histórico clínico e bem-estar de animais de estimação. Unindo uma interface altamente intuitiva e adaptativa a recursos avançados de Engenharia de Software, o aplicativo integra Inteligência Artificial Generativa contextualizada e geolocalização em tempo real.

---

## 🛠️ Stack Tecnológica

- **Linguagem:** Kotlin 1.9+
- **Interface Gráfica:** Jetpack Compose (Design Declarativo e Reativo)
- **Arquitetura:** MVVM (Model-View-ViewModel) alinhado aos princípios de Clean Architecture
- **Banco de Dados Local:** Room Database (SQLite) com Coroutines & Flow
- **IA Generativa:** Google GenAI SDK Client (Integração Direta com API do Gemini)
- **Geolocalização:** Google Places SDK for Android (Autocomplete & Maps Integration)
- **Asynchronous Flow:** Kotlin Coroutines & StateFlow (Gerenciamento Reativo de Estado)

---

## 🚀 Funcionalidades e Engenharia do Produto

### 1. Formulários Dinâmicos por Espécie (UI Inteligente)
A interface se adapta dinamicamente com base nas entidades armazenadas. Ao registrar uma atividade ou informação específica, o Jetpack Compose renderiza blocos de campos clínicos condicionalmente:
* **Aves:** Estado de plumagem (Muda/Estresse), nível de vocalização e janelas de voo livre.
* **Gatos:** Tipo de granulado higiênico, perfil de ambiente (Indoor/Outdoor) e hábitos de arranhadura.
* **Cães:** Nível de gasto energético, fator de socialização e controle preventivo de ectoparasitas.

### 2. Linha do Tempo e Análise Histórica (Data Visualization)
A aba de **Históricos** centraliza diários estruturados por metadados e exibe dados estatísticos gerados de forma performática locais através de componentes gráficos com gradientes dinâmicos para o acompanhamento preciso do peso e da evolução física dos animais.

### 3. Central de IA Contextualizada e Restrita (Prompt Engineering)
O Zazu IA gerencia as conversas dividindo estritamente os contextos de atendimento:
* **Chats por Pet:** Enviam em segundo plano um prompt oculto (*System Instructions*) contendo a espécie, peso e histórico clínico recente daquele animal específico, tornando a resposta altamente preditiva e personalizada.
* **Chat Assistente Geral:** Blindado via Engenharia de Prompt para atuar como um agente restrito ao domínio veterinário, recusando perguntas de outros assuntos para otimização de custos e escopo.

### 4. Busca Dinâmica com Places SDK
O input de estabelecimentos em rotinas de Saúde (Consultas, Vacinas) e Higiene (Pet Shop) consome a API do Google Places assincronamente, oferecendo recursos de preenchimento automático (*Autocomplete*) e salvando os endereços diretamente no banco local.

### 5. UX de Acolhimento e Memorial Estendido
Arquitetura empática projetada para guiar o usuário em momentos de perda: o aplicativo atualiza o estado da entidade no banco de dados, interrompe agendamentos ativos na Home para evitar gatilhos emocionais e direciona o histórico histórico para um espaço especial de memórias (Memorial), apresentando uma interface exclusiva com telas de transição e mensagens solidárias.

---

## 🏗️ Arquitetura do Projeto

O código-fonte é estruturado separando estritamente as camadas para maximizar a testabilidade unitária e independência de frameworks externos:

```text
📂 app
 📂 src/main/java/com/projeto/zazu
   📂 data          # Repositórios, Mapeamentos de Entidades, Room DAOs e APIs externas
   📂 domain        # Entidades de Domínio puras e Casos de Uso (UseCases) de Negócio
   📂 presentation  # ViewModels, States, Components e UIs declarativas em Jetpack Compose
   📂 di            # Injeção de Dependências (Hilt / Koin)
