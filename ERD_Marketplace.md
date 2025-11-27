# ERD (Entity Relationship Diagram) - Database Marketplace

## Diagram Relasi Tabel

```
┌─────────────────┐         ┌─────────────────┐
│     USERS       │         │   CATEGORIES    │
├─────────────────┤         ├─────────────────┤
│ user_id (PK)    │         │ category_id(PK) │
│ username        │         │ category_name   │
│ email           │         │ description     │
│ password        │         │ is_active       │
│ full_name       │         │ created_at      │
│ phone           │         └─────────────────┘
│ address         │                   │
│ user_type       │                   │ 1
│ is_active       │                   │
│ created_at      │                   │
│ updated_at      │                   │ N
│ last_login      │         ┌─────────────────┐
└─────────────────┘         │    PRODUCTS     │
         │                  ├─────────────────┤
         │ 1                │ product_id (PK) │
         │                  │ seller_id (FK)  │◄──┐
         │                  │ category_id(FK) │◄──┘
         │ N                │ product_name    │
         ▼                  │ description     │
┌─────────────────┐         │ price           │
│     ORDERS      │         │ stock_quantity  │
├─────────────────┤         │ image_url       │
│ order_id (PK)   │         │ weight          │
│ buyer_id (FK)   │◄────────│ is_active       │
│ order_date      │         │ created_at      │
│ total_amount    │         │ updated_at      │
│ status          │         └─────────────────┘
│ shipping_address│                   │
│ payment_method  │                   │ 1
│ notes           │                   │
└─────────────────┘                   │
         │                            │
         │ 1                          │ N
         │                            ▼
         │                  ┌─────────────────┐
         │ N                │  ORDER_ITEMS    │
         ▼                  ├─────────────────┤
┌─────────────────┐         │ item_id (PK)    │
│  ORDER_ITEMS    │         │ order_id (FK)   │◄──┘
├─────────────────┤         │ product_id (FK) │◄──┐
│ item_id (PK)    │         │ quantity        │   │
│ order_id (FK)   │◄────────│ unit_price      │   │
│ product_id (FK) │         │ subtotal        │   │
│ quantity        │         └─────────────────┘   │
│ unit_price      │                               │
│ subtotal        │                               │
└─────────────────┘                               │
                                                  │
                            ┌─────────────────────┘
                            │
                  ┌─────────────────┐
                  │  PRODUCT_LOGS   │
                  ├─────────────────┤
                  │ log_id (PK)     │
                  │ product_id      │
                  │ action          │
                  │ log_date        │
                  │ user_info       │
                  └─────────────────┘
```

## Penjelasan Relasi

### 1. Users → Products (1:N)
- Satu user (seller) dapat memiliki banyak produk
- Foreign Key: `products.seller_id` → `users.user_id`

### 2. Users → Orders (1:N)
- Satu user (buyer) dapat memiliki banyak pesanan
- Foreign Key: `orders.buyer_id` → `users.user_id`

### 3. Categories → Products (1:N)
- Satu kategori dapat memiliki banyak produk
- Foreign Key: `products.category_id` → `categories.category_id`

### 4. Orders → Order_Items (1:N)
- Satu pesanan dapat memiliki banyak item
- Foreign Key: `order_items.order_id` → `orders.order_id`

### 5. Products → Order_Items (1:N)
- Satu produk dapat muncul di banyak item pesanan
- Foreign Key: `order_items.product_id` → `products.product_id`

## Tipe Data dan Constraints

### Primary Keys (PK)
- `users.user_id` - INT AUTO_INCREMENT
- `categories.category_id` - INT AUTO_INCREMENT
- `products.product_id` - INT AUTO_INCREMENT
- `orders.order_id` - INT AUTO_INCREMENT
- `order_items.item_id` - INT AUTO_INCREMENT

### Foreign Keys (FK)
- `products.seller_id` → `users.user_id` (CASCADE DELETE)
- `products.category_id` → `categories.category_id` (RESTRICT DELETE)
- `orders.buyer_id` → `users.user_id` (CASCADE DELETE)
- `order_items.order_id` → `orders.order_id` (CASCADE DELETE)
- `order_items.product_id` → `products.product_id` (RESTRICT DELETE)

### Unique Constraints
- `users.username` - UNIQUE
- `users.email` - UNIQUE

### Enum Fields
- `users.user_type` - ('buyer', 'seller', 'admin')
- `orders.status` - ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled')
- `orders.payment_method` - ('transfer', 'cod', 'ewallet')

## Business Rules

1. **User Management:**
   - Username dan email harus unik
   - User type menentukan peran (buyer/seller/admin)
   - Seller dapat mengelola produk, buyer dapat berbelanja

2. **Product Management:**
   - Setiap produk harus memiliki seller dan kategori
   - Harga dan stok tidak boleh negatif
   - Produk dapat dinonaktifkan tanpa menghapus data

3. **Order Management:**
   - Setiap pesanan harus memiliki buyer
   - Status pesanan mengikuti alur: pending → confirmed → shipped → delivered
   - Total amount dihitung dari sum subtotal order_items

4. **Inventory Control:**
   - Stok produk berkurang saat ada pesanan confirmed
   - Trigger log mencatat setiap perubahan produk
   - Soft delete untuk menjaga integritas data historis