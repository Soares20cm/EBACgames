# Requirements Document

## Introduction

Este documento especifica os requisitos para migrar o gerenciamento de estado do projeto EBAC Sports de useState para Redux Toolkit. O objetivo é centralizar o estado da aplicação, melhorar a escalabilidade e implementar requisições otimizadas com Redux Toolkit Query.

## Glossary

- **Redux Store**: Armazenamento centralizado do estado da aplicação
- **Redux Slice**: Parte do estado Redux que contém reducers e actions relacionados
- **RTK Query**: Redux Toolkit Query - biblioteca para gerenciamento de requisições e cache
- **useSelector**: Hook do React-Redux para acessar o estado do store
- **useDispatch**: Hook do React-Redux para disparar actions
- **Cart Slice**: Slice específico para gerenciar o estado do carrinho de compras
- **Favorites Slice**: Slice específico para gerenciar o estado dos favoritos
- **Products API**: Endpoint da API para buscar produtos
- **EBAC Sports App**: Aplicação React de e-commerce esportivo

## Requirements

### Requirement 1

**User Story:** Como desenvolvedor, eu quero configurar o Redux Toolkit no projeto, para que eu possa centralizar o gerenciamento de estado da aplicação

#### Acceptance Criteria

1. THE EBAC Sports App SHALL install Redux Toolkit and React-Redux dependencies
2. THE EBAC Sports App SHALL configure a Redux store with proper TypeScript support
3. THE EBAC Sports App SHALL wrap the application with Redux Provider
4. THE EBAC Sports App SHALL maintain existing functionality during migration

### Requirement 2

**User Story:** Como usuário, eu quero que o carrinho de compras seja gerenciado pelo Redux, para que o estado seja consistente em toda a aplicação

#### Acceptance Criteria

1. THE Cart Slice SHALL manage cart items state with add and remove actions
2. WHEN a product is added to cart, THE Cart Slice SHALL prevent duplicate items
3. WHEN a product is already in cart, THE EBAC Sports App SHALL display appropriate feedback
4. THE Cart Slice SHALL calculate total items count and total price
5. THE EBAC Sports App SHALL use useSelector to access cart state in components

### Requirement 3

**User Story:** Como usuário, eu quero que os favoritos sejam gerenciados pelo Redux, para que eu possa adicionar e remover produtos dos favoritos de forma consistente

#### Acceptance Criteria

1. THE Favorites Slice SHALL manage favorites list with toggle action
2. WHEN a product is favorited, THE Favorites Slice SHALL add it to favorites list
3. WHEN a favorited product is clicked again, THE Favorites Slice SHALL remove it from favorites
4. THE Favorites Slice SHALL track favorites count
5. THE EBAC Sports App SHALL use useSelector to access favorites state in components

### Requirement 4

**User Story:** Como desenvolvedor, eu quero usar RTK Query para as requisições de produtos, para que eu tenha cache automático e melhor gerenciamento de loading states

#### Acceptance Criteria

1. THE Products API SHALL be configured using RTK Query
2. THE Products API SHALL fetch products from 'https://api-ebac.vercel.app/api/ebac_sports'
3. THE Products API SHALL provide loading and error states
4. THE Products API SHALL cache responses automatically
5. THE EBAC Sports App SHALL use RTK Query hooks instead of useEffect for data fetching

### Requirement 5

**User Story:** Como desenvolvedor, eu quero refatorar os componentes para usar Redux hooks, para que eles acessem o estado centralizado ao invés de props

#### Acceptance Criteria

1. THE Header component SHALL use useSelector to access cart and favorites state
2. THE Produtos container SHALL use useDispatch to dispatch cart and favorites actions
3. THE Produto component SHALL receive dispatch functions via props or use hooks directly
4. THE EBAC Sports App SHALL remove prop drilling of state and functions
5. THE EBAC Sports App SHALL maintain the same user interface and behavior
6. THE Produtos container SHALL access favorites state via useSelector for product status

### Requirement 6

**User Story:** Como desenvolvedor, eu quero manter a tipagem TypeScript, para que o código continue type-safe após a migração

#### Acceptance Criteria

1. THE Redux Store SHALL have proper TypeScript configuration with RootState type
2. THE Cart Slice SHALL define typed state and action interfaces
3. THE Favorites Slice SHALL define typed state and action interfaces
4. THE RTK Query API SHALL have typed responses for Product interface
5. THE EBAC Sports App SHALL use typed hooks (useAppSelector, useAppDispatch)