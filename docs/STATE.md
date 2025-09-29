### Client State (Redux Toolkit)

Redux Toolkit is used for predictable state management. Store is defined in `store.js` and slices live in `featurs/`.

#### Store
```startLine:endLine:/workspace/store.js
// see file for actual content; combines basket and restaurant reducers
```

#### `basketSlice`
File: `featurs/basketSlice.js`

- State shape:
  - `item: Array<{ id: string; price: number; ... }>`
- Reducers:
  - `addToBasket(payload)`: appends an item to the basket
  - `removefromBasket(payload)`: removes first occurrence by `id`
- Selectors:
  - `itemOfTheBasket(state)` → full basket array
  - `itemOfTheBasketWithID(state, id)` → items filtered by `id`
  - `itemOfTheBasketTotalPrice(state)` → sum of `price`

Usage example:
```js
import { useSelector, useDispatch } from 'react-redux';
import { addToBasket, itemOfTheBasketTotalPrice } from '../featurs/basketSlice';

const total = useSelector(itemOfTheBasketTotalPrice);
dispatch(addToBasket({ id: 'dish_1', price: 10 }));
```

#### `restaurantSlice`
File: `featurs/restaurantSlice.js`

- State shape:
  - `restaurant: { id, imageUrl, title, rate, genre, adress, describtion }`
- Reducers:
  - `setRestaurant(payload)`: replaces `restaurant` object
- Selectors:
  - `selectRestaurant(state)` → current restaurant object

#### Adding New Slices
1) Create a new file in `featurs/` using `createSlice`
2) Export the reducer and actions
3) Add the reducer to `store.js`
4) Use `useSelector`/`useDispatch` in components

