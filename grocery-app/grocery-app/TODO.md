# TODO List for Grocery App Enhancements

## 1. Persist Cart with localStorage
- [x] Add useEffect to load cart from localStorage on component mount
- [x] Modify setCart to save cart to localStorage whenever it changes

## 2. Fix Remove from Cart Functionality
- [x] Update removeFromCart function to decrease cartQuantity by 1 instead of removing the entire item
- [x] Only remove item if cartQuantity reaches 0

## 3. Add Wishlist Feature
- [x] Add wishlist state and persist with localStorage
- [x] Add "Add to Wishlist" button to each product
- [x] Add toggle to view wishlist (similar to cart)
- [x] Add remove from wishlist functionality
- [x] Update UI to include wishlist toggle button in header

## 4. Testing
- [ ] Test cart persistence on refresh
- [ ] Test remove from cart (quantity decrease)
- [ ] Test wishlist add/remove functionality
