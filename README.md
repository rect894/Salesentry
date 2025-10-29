# Salesentry
Sale entry
# SalesEntry (Personal Dev Notes)

## Overview
This is my private Android app project for handling shop sales entries.  
It allows me to:
- Add shops and products  
- Enter prices and quantities  
- Save orders locally using Room DB  
- View, edit, and delete old orders  

## Current Status
- ✅ MainActivity → working base for new orders  
- ✅ Popup focus handling mostly stable  
- ⚠️ Sometimes popup doesn’t close automatically after selection  
- 🧩 Next: streamline field focus transitions and DB updates

## Technical Notes
- Language: Kotlin  
- DB: Room (OrderHeader + OrderItems)  
- UI: RecyclerView with dynamic row generation  
- Uses ViewBinding for cleaner layout access  
- Navigation between fields: Enter key → next field  
- Adds new row automatically after last quantity field

## Files to remember
- `MainActivity.kt` → Sales entry logic  
- `ViewOrdersActivity.kt` → Displays saved orders  
- `OrderDao.kt`, `OrderEntity.kt` → DB layer  
- `Database.kt` → Room database instance  
- `Utils.kt` → Common helper methods

## To-Do / Future Fixes
- [ ] Fix popup closing after selection (shop/product)  
- [ ] Add delete confirmation before removing an order  
- [ ] Add total calculation at bottom of screen  
- [ ] Implement basic search in view orders  
- [ ] Add backup/export option for DB

## Notes
This repo is just for my own dev use.  
No public sharing or publishing planned right now.

