# Painel Restaurante - Solas Restaurante

Este projeto é uma interface de gerenciamento desenvolvida para a equipe interna (gerência, hostess, atendentes) de um restaurante, focada em visualização, organização e interação com o fluxo de mesas e pedidos (comandas).

O desenvolvimento utiliza o ecossistema React/Next.js com TypeScript e Redux Toolkit para um setup de produção robusto e tipagem forte.

---

## 🚀 Como Rodar o Projeto

### Pré-requisitos

- **Node.js** (versão LTS recomendada - 18.x ou superior)
- **npm** ou **yarn**
- **Git**

### Instalação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd painel-restaurante
```

2. Instale as dependências:
```bash
npm install
# ou
yarn install
```

3. Execute o servidor de desenvolvimento:
```bash
npm run dev
# ou
yarn dev
```

4. Acesse a aplicação:
   - O painel estará acessível em `http://localhost:3000`

### Build para Produção

Para gerar uma build de produção:

```bash
npm run build
npm run start
# ou
yarn build
yarn start
```

---

## 🏗️ Decisões Arquiteturais

### 1. Gerenciamento de Estado - Redux Toolkit

**Escolha:** Redux Toolkit (`@reduxjs/toolkit`)

**Motivos da escolha:**

- **Predictabilidade e Escalabilidade:** O Redux oferece um fluxo de dados unidirecional e previsível, ideal para aplicações que precisam gerenciar estado complexo compartilhado entre múltiplos componentes
- **DevTools:** Excelente integração com Redux DevTools para debugging e monitoramento do estado da aplicação
- **Normalização de Dados:** Utilização de `createEntityAdapter` para normalizar dados de entidades (Checkpads, OrderSheets), facilitando updates e queries eficientes
- **Reducers Imutáveis:** Garantia de imutabilidade através do Immer (integrado no Redux Toolkit), simplificando a lógica de atualização de estado
- **TypeScript:** Tipagem forte e inferência de tipos em todas as camadas do estado

**Estrutura do Store:**

```typescript
{
  checkpads: EntityState<Checkpad>,      // Mesas/locais
  orderSheets: EntityState<OrderSheet>, // Comandas
  areas: Area[],                         // Áreas do restaurante
  filters: FiltersState,                 // Filtros de busca
  createOrderSheet: CreateOrderSheetState, // Wizard de criação
  ui: UiState                            // Estado da UI (modais, toasts, etc)
}
```

### 2. Estrutura de Pastas

O projeto utiliza a **estrutura de pastas do Next.js App Router** (Next.js 13+):

```
src/app/
├── components/              # Componentes reutilizáveis
│   ├── CreateOrderSheetModal.tsx
│   ├── ComandaDetailsModal.tsx
│   └── ToastContainer.tsx
├── layout.tsx               # Layout raiz da aplicação
├── page.tsx                 # Página principal (home)
├── store.ts                 # Configuração do Redux store
├── StoreProvider.tsx        # Provider do Redux para client components
├── hooks.ts                 # Hooks tipados do Redux
├── interfaces.ts            # Interfaces TypeScript compartilhadas
├── data.ts                  # Dados mockados
├── filterUtils.ts           # Utilitários de filtragem
├── checkpadsSlice.ts        # Slice Redux para Checkpads
├── orderSheetsSlice.ts      # Slice Redux para OrderSheets
├── areasSlice.ts            # Slice Redux para Areas
├── filtersSlice.ts          # Slice Redux para Filtros
├── createOrderSheetSlice.ts # Slice Redux para wizard de criação
└── uiSlice.ts               # Slice Redux para estado da UI
```

**Princípios da estrutura:**

- **Colocação por funcionalidade:** Cada slice Redux está na raiz de `app/` por simplicidade e fácil acesso
- **Componentes isolados:** Componentes complexos (modais) em pasta dedicada
- **Separação de concerns:** Lógica de negócio (slices), apresentação (components), e utilitários separados
- **TypeScript-first:** Interfaces e tipos compartilhados em `interfaces.ts`

### 3. Modelo de Roteamento do Next.js

O projeto utiliza o **App Router** do Next.js 16, que introduz:

- **File-based routing:** Rotas baseadas na estrutura de pastas
- **Server Components por padrão:** Componentes renderizados no servidor quando possível
- **Client Components explícitos:** Uso da diretiva `'use client'` quando necessário (interatividade, hooks, Redux)

**Estrutura de Roteamento:**

```
src/app/
└── page.tsx          → Rota "/" (página principal)
└── layout.tsx        → Layout compartilhado (envolve todas as rotas)
```

**Características:**

- **Single Page Application (SPA):** Atualmente, a aplicação possui apenas uma rota (`/`), funcionando como um dashboard único
- **Client-Side Rendering:** A página principal é um Client Component devido ao uso de Redux e interatividade
- **Layout Aninhado:** O `layout.tsx` fornece o `StoreProvider` para todas as rotas, garantindo acesso ao Redux em toda a aplicação

---

## 🔄 Fluxo de Dados

### Visão Geral

O fluxo de dados segue o padrão **Flux/Redux** unidirecional:

```
API/Eventos → Actions → Reducers → Store → Components → UI
     ↑                                                   ↓
     └─────────────────── User Interactions ────────────┘
```

### 1. Inicialização do Estado

**Store Setup (`store.ts`):**

```typescript
configureStore({
  reducer: {
    checkpads: checkpadsReducer,
    orderSheets: orderSheetsReducer,
    // ... outros reducers
  }
})
```

**Provider Setup (`StoreProvider.tsx` + `layout.tsx`):**

O `StoreProvider` envolve a aplicação no `layout.tsx`, disponibilizando o store via React Context para todos os componentes client:

```tsx
<StoreProvider>
  {children}
</StoreProvider>
```

### 2. Conexão de Dados (Mock Data → Redux)

Atualmente, o projeto utiliza **dados mockados** que são carregados diretamente nos slices:

**Exemplo - Checkpads (`checkpadsSlice.ts`):**

```typescript
const initialState = checkpadsAdapter.setAll(
  checkpadsAdapter.getInitialState(),
  mockCheckpads  // Dados mockados
);
```

**Como conectar uma API real:**

Quando a integração com API for necessária, o fluxo seguiria este padrão:

1. **Criar Thunks (Redux Toolkit):**

```typescript
// checkpadsSlice.ts
import { createAsyncThunk } from '@reduxjs/toolkit';

export const fetchCheckpads = createAsyncThunk(
  'checkpads/fetchAll',
  async () => {
    const response = await fetch('/api/checkpads');
    return response.json();
  }
);

// No slice:
extraReducers: (builder) => {
  builder
    .addCase(fetchCheckpads.pending, (state) => { /* loading */ })
    .addCase(fetchCheckpads.fulfilled, (state, action) => {
      checkpadsAdapter.setAll(state, action.payload);
    })
    .addCase(fetchCheckpads.rejected, (state, action) => { /* error */ })
}
```

2. **Disparar no Componente:**

```typescript
// Em um componente ou useEffect
const dispatch = useAppDispatch();

useEffect(() => {
  dispatch(fetchCheckpads());
}, [dispatch]);
```

3. **API Routes do Next.js (opcional):**

Para criar endpoints internos, usar a pasta `app/api/`:

```
app/api/
└── checkpads/
    └── route.ts  // GET /api/checkpads
```

### 3. Consumo de Estado nos Componentes

**Hooks Tipados (`hooks.ts`):**

```typescript
// Hooks customizados com tipagem
useAppDispatch()   // Para disparar actions
useAppSelector()   // Para acessar o estado
```

**Exemplo de Uso (`page.tsx`):**

```typescript
// Ler estado
const allCheckpads = useAppSelector(selectAllCheckpads);
const filters = useAppSelector(s => s.filters);

// Disparar actions
const dispatch = useAppDispatch();
dispatch(setSearchQuery('Mesa 5'));
dispatch(openCreateModal());
```

### 4. Fluxo Completo: Criação de Nova Comanda

Exemplo prático do fluxo de dados:

1. **Usuário clica em "Nova Comanda"**
   ```tsx
   <button onClick={() => dispatch(openCreateModal())}>
   ```

2. **Action disparada → Reducer atualiza UI state**
   ```typescript
   // createOrderSheetSlice.ts
   openCreateModal: (state) => {
     state.isOpen = true;
     state.step = 1;
   }
   ```

3. **Componente reage ao estado**
   ```tsx
   // CreateOrderSheetModal.tsx
   const isOpen = useAppSelector(s => s.createOrderSheet.isOpen);
   if (!isOpen) return null;
   ```

4. **Usuário preenche formulário → State local atualizado**
   ```typescript
   dispatch(setStep1Field({ field: 'customerName', value: 'João' }));
   ```

5. **Ao finalizar → Criar OrderSheet no store**
   ```typescript
   dispatch(addOrderSheet({
     id: newId,
     checkpadId: selectedCheckpad,
     // ... outros campos
   }));
   ```

6. **Checkpad atualizado automaticamente**
   ```typescript
   dispatch(addOrderSheetToCheckpad({
     checkpadId: selectedCheckpad,
     orderSheetId: newId
   }));
   ```

7. **UI atualiza automaticamente via selectors**
   - Os componentes que usam `selectAllCheckpads` ou `selectAllOrderSheets` re-renderizam automaticamente

### 5. Filtros e Seletores

**Selectors (`checkpadsSlice.ts`):**

```typescript
// Selectors gerados pelo EntityAdapter
selectAllCheckpads    // Todas as checkpads
selectCheckpadById   // Checkpad por ID
```

**Filtragem (`page.tsx` + `filterUtils.ts`):**

```typescript
// 1. Ler dados brutos do store
const allCheckpads = useAppSelector(selectAllCheckpads);
const filters = useAppSelector(s => s.filters);

// 2. Aplicar filtros (lógica separada)
const filtered = filterCheckpads(allCheckpads, ordersIndex, filters);

// 3. Renderizar
{filtered.map(checkpad => <CheckpadCard />)}
```

### 6. Estado da UI (Modais, Toasts)

**UI Slice (`uiSlice.ts`):**

Gerencia estado de UI que não é parte dos dados de negócio:

- **Toasts:** Notificações temporárias
- **Modais:** Estado de abertura/fechamento
- **Highlights:** Destacar elementos após ações
- **Overrides:** Sobrescrever dados temporariamente

**Fluxo:**

```typescript
// Abrir modal de detalhes
dispatch(openComandaDetails({ orderId: 123 }));

// Componente reage
const { isOpen, orderId } = useAppSelector(s => s.ui.comandaDetails);
```

---

## 📦 Dependências Principais

- **Next.js 16.0.0** - Framework React com SSR/SSG
- **React 19.2.0** - Biblioteca UI
- **TypeScript 5** - Tipagem estática
- **Redux Toolkit 2.9.2** - Gerenciamento de estado
- **React Redux 9.2.0** - Bindings React-Redux
- **Tailwind CSS 4** - Estilização
- **Lucide React** - Ícones
- **Framer Motion** - Animações

---

## 🛠️ Scripts Disponíveis

- `npm run dev` - Inicia servidor de desenvolvimento
- `npm run build` - Gera build de produção
- `npm run start` - Inicia servidor de produção
- `npm run lint` - Executa ESLint

---
