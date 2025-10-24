# Design Document - Redux Migration

## Overview

Este documento detalha o design da migração do gerenciamento de estado do EBAC Sports de useState para Redux Toolkit. A arquitetura será baseada em slices separados para diferentes domínios (carrinho, favoritos) e RTK Query para requisições de API.

## Architecture

### Store Structure
```
store/
├── index.ts          # Configuração do store
├── hooks.ts          # Hooks tipados (useAppSelector, useAppDispatch)
├── slices/
│   ├── cartSlice.ts  # Gerenciamento do carrinho
│   └── favoritesSlice.ts # Gerenciamento dos favoritos
└── api/
    └── productsApi.ts # RTK Query para produtos
```

### State Shape
```typescript
RootState = {
  cart: {
    items: Produto[]
    totalItems: number
    totalPrice: number
  }
  favorites: {
    items: Produto[]
    count: number
  }
  productsApi: {
    // Gerenciado automaticamente pelo RTK Query
    queries: {...}
  }
}
```

## Components and Interfaces

### Redux Store Configuration
- **Store**: Configurado com Redux Toolkit's `configureStore`
- **Middleware**: RTK Query middleware + Redux DevTools
- **TypeScript**: RootState e AppDispatch types exportados

### Cart Slice
```typescript
interface CartState {
  items: Produto[]
  totalItems: number
  totalPrice: number
}

// Actions:
- addToCart(produto: Produto)
- removeFromCart(id: number)
- clearCart()

// Selectors:
- selectCartItems: (state) => state.cart.items
- selectCartTotal: (state) => state.cart.totalPrice
- selectCartCount: (state) => state.cart.totalItems
```

**Business Logic:**
- Previne duplicatas no carrinho
- Calcula automaticamente totais via reducers
- Mantém imutabilidade com Immer (built-in RTK)

### Favorites Slice
```typescript
interface FavoritesState {
  items: Produto[]
  count: number
}

// Actions:
- toggleFavorite(produto: Produto)
- clearFavorites()

// Selectors:
- selectFavorites: (state) => state.favorites.items
- selectFavoritesCount: (state) => state.favorites.count
- selectIsFavorite: (state, productId) => boolean
```

**Business Logic:**
- Toggle: adiciona se não existe, remove se existe
- Atualiza contador automaticamente

### Products API (RTK Query)
```typescript
// Endpoints:
- getProducts: query para buscar todos os produtos
- Configuração de cache: 60 segundos
- Base URL: 'https://api-ebac.vercel.app/api/'
```

## Data Models

### Existing Product Interface
```typescript
export type Produto = {
  id: number
  nome: string
  preco: number
  imagem: string
}
```
*Mantém-se inalterada para compatibilidade*

### New Redux Types
```typescript
export interface RootState {
  cart: CartState
  favorites: FavoritesState
  productsApi: ReturnType<typeof productsApi.reducer>
}

export type AppDispatch = typeof store.dispatch
```

## Error Handling

### RTK Query Error Handling
- **Network Errors**: Retry automático (3 tentativas)
- **API Errors**: Exposição via `error` state no hook
- **Loading States**: Gerenciamento automático via `isLoading`

### Cart Operations
- **Duplicate Prevention**: Verificação no reducer antes de adicionar
- **Invalid Operations**: Validação de IDs existentes para remoção

### Favorites Operations
- **Toggle Safety**: Verificação de existência antes de toggle
- **State Consistency**: Sincronização automática do contador

## Testing Strategy

### Unit Tests (Optional)
- **Reducers**: Testar actions e state mutations
- **Selectors**: Verificar derivação correta do estado
- **API Slice**: Mock de responses e error handling

### Integration Tests (Optional)
- **Component Integration**: Testar useSelector/useDispatch
- **Store Integration**: Verificar fluxo completo de actions

## Migration Strategy

### Phase 1: Setup Redux Infrastructure
1. Instalar dependências (Redux Toolkit, React-Redux)
2. Configurar store e provider
3. Criar hooks tipados

### Phase 2: Migrate Cart State
1. Criar cartSlice
2. Refatorar App.tsx para usar Redux
3. Atualizar Header component

### Phase 3: Migrate Favorites State
1. Criar favoritesSlice
2. Refatorar lógica de favoritos
3. Atualizar componentes relacionados

### Phase 4: Implement RTK Query
1. Criar productsApi
2. Substituir useEffect por RTK Query hook
3. Remover estado local de produtos

### Phase 5: Component Refactoring
1. Remover prop drilling
2. Implementar useSelector nos componentes
3. Usar useDispatch para actions

## Performance Considerations

### RTK Query Benefits
- **Automatic Caching**: Evita requisições desnecessárias
- **Background Refetching**: Mantém dados atualizados
- **Optimistic Updates**: Possibilidade de updates otimistas

### Redux Benefits
- **Memoization**: useSelector com shallow equality
- **Selective Updates**: Componentes só re-renderizam quando estado relevante muda
- **DevTools**: Debugging avançado com time-travel

### Bundle Size
- **Tree Shaking**: RTK é otimizado para tree shaking
- **Code Splitting**: Slices podem ser carregados dinamicamente se necessário

## Backward Compatibility

Durante a migração:
- Interface de usuário permanece idêntica
- Comportamento funcional mantido
- TypeScript types preservados
- Nenhuma breaking change para usuário final