# Implementation Plan

- [x] 1. Setup Redux Toolkit infrastructure


  - Install Redux Toolkit and React-Redux dependencies
  - Configure TypeScript for Redux with proper types
  - Create store configuration with Redux DevTools
  - _Requirements: 1.1, 1.2, 1.3_

- [x] 1.1 Install Redux dependencies


  - Add @reduxjs/toolkit and react-redux to package.json
  - Add TypeScript types for Redux if needed
  - _Requirements: 1.1_



- [ ] 1.2 Create Redux store configuration
  - Create store/index.ts with configureStore setup
  - Export RootState and AppDispatch types


  - Configure Redux DevTools integration
  - _Requirements: 1.2, 6.1_



- [ ] 1.3 Create typed Redux hooks
  - Create store/hooks.ts with useAppSelector and useAppDispatch
  - Export typed versions of useSelector and useDispatch
  - _Requirements: 6.5_

- [ ] 1.4 Setup Redux Provider in application
  - Wrap App component with Redux Provider in index.tsx
  - Import and configure the store
  - _Requirements: 1.3_

- [ ] 2. Implement Cart slice with Redux Toolkit
  - Create cart slice with state management for shopping cart
  - Implement add/remove cart actions with duplicate prevention
  - Add selectors for cart totals and item count
  - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ] 2.1 Create cart slice structure
  - Create store/slices/cartSlice.ts with initial state
  - Define CartState interface with items, totalItems, totalPrice
  - Setup createSlice with name and initial state
  - _Requirements: 2.1, 6.2_

- [ ] 2.2 Implement cart actions and reducers
  - Create addToCart reducer with duplicate prevention logic
  - Create removeFromCart reducer for item removal
  - Add clearCart action for resetting cart state
  - _Requirements: 2.1, 2.2, 2.3_

- [ ] 2.3 Add cart selectors and computed values
  - Create selectors for cart items, total count, and total price
  - Implement automatic calculation of totals in reducers
  - Export action creators and selectors
  - _Requirements: 2.4_

- [ ] 3. Implement Favorites slice with Redux Toolkit
  - Create favorites slice for managing favorite products
  - Implement toggle favorite functionality
  - Add selectors for favorites list and count
  - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 3.1 Create favorites slice structure
  - Create store/slices/favoritesSlice.ts with initial state
  - Define FavoritesState interface with items and count
  - Setup createSlice configuration
  - _Requirements: 3.1, 6.3_

- [ ] 3.2 Implement favorites toggle logic
  - Create toggleFavorite reducer with add/remove logic
  - Implement automatic count calculation
  - Add clearFavorites action
  - _Requirements: 3.2, 3.3_

- [ ] 3.3 Add favorites selectors
  - Create selectors for favorites items and count
  - Export action creators and selectors
  - _Requirements: 3.4_

- [ ] 4. Setup RTK Query for products API
  - Create RTK Query API slice for products endpoint
  - Configure caching and error handling
  - Replace useEffect with RTK Query hooks
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [ ] 4.1 Create products API slice
  - Create store/api/productsApi.ts with createApi
  - Configure base URL and endpoints
  - Define getProducts query endpoint
  - _Requirements: 4.1, 4.2, 6.4_

- [ ] 4.2 Configure RTK Query caching and error handling
  - Set cache duration and retry logic
  - Configure automatic refetching behavior
  - Add error handling for network failures
  - _Requirements: 4.3, 4.4_

- [ ] 4.3 Integrate products API with store
  - Add productsApi reducer to store configuration
  - Configure RTK Query middleware
  - Export generated hooks from API slice
  - _Requirements: 4.1_

- [ ] 5. Refactor App component to use Redux
  - Remove useState for cart, favorites, and products
  - Replace state management with Redux hooks
  - Update component logic to dispatch actions
  - _Requirements: 5.4, 4.5_

- [ ] 5.1 Replace products state with RTK Query
  - Remove products useState and useEffect
  - Implement useGetProductsQuery hook
  - Handle loading and error states from RTK Query
  - _Requirements: 4.5_

- [ ] 5.2 Replace cart state with Redux
  - Remove carrinho useState and adicionarAoCarrinho function
  - Use useAppDispatch to dispatch cart actions
  - Update cart logic to use Redux actions
  - _Requirements: 2.1, 5.4_

- [ ] 5.3 Replace favorites state with Redux
  - Remove favoritos useState and favoritar function
  - Use useAppDispatch for favorites actions
  - Update favorites logic to use Redux actions
  - _Requirements: 3.1, 5.4_

- [ ] 6. Update Header component to use Redux selectors
  - Replace props with useAppSelector hooks
  - Access cart and favorites state directly from Redux
  - Remove prop drilling from App to Header
  - _Requirements: 5.1, 5.4_

- [ ] 6.1 Implement Redux selectors in Header
  - Use useAppSelector to get cart items and total
  - Use useAppSelector to get favorites count
  - Remove itensNoCarrinho and favoritos props
  - _Requirements: 5.1_

- [ ] 6.2 Update Header component interface
  - Remove Props interface or make props optional
  - Update component to be self-contained with Redux
  - _Requirements: 5.4_

- [ ] 7. Update Produtos container to use Redux dispatch
  - Replace function props with useAppDispatch
  - Pass dispatch functions to Produto components
  - Remove prop drilling of functions
  - _Requirements: 5.2, 5.4_

- [ ] 7.1 Implement Redux dispatch in Produtos container
  - Use useAppDispatch to get dispatch function
  - Create wrapped functions for cart and favorites actions
  - Pass action dispatchers to Produto components
  - _Requirements: 5.2_

- [ ] 7.2 Update Produtos container props interface
  - Remove favoritar and adicionarAoCarrinho from props
  - Update component to use Redux for state management
  - _Requirements: 5.4_

- [ ] 7.3 Add favorites state access in Produtos container
  - Use useAppSelector to access favorites for checking product status
  - Pass estaNosFavoritos status to Produto components
  - _Requirements: 5.6_

- [ ] 8. Verify and test Redux integration
  - Test all cart operations (add, remove, totals)
  - Test favorites toggle functionality
  - Verify RTK Query data fetching and caching
  - _Requirements: 1.4, 2.4, 3.4, 4.4_

- [ ]* 8.1 Write unit tests for Redux slices
  - Test cart slice reducers and actions
  - Test favorites slice reducers and actions
  - Test RTK Query API slice functionality
  - _Requirements: 1.4, 2.4, 3.4, 4.4_

- [ ]* 8.2 Write integration tests for components
  - Test Header component with Redux selectors
  - Test Produtos container with Redux dispatch
  - Test complete user flow with Redux state
  - _Requirements: 5.1, 5.2, 5.4_