# Database Marketplace - Tugas Minggu 6

## Deskripsi Database
Database marketplace ini dirancang untuk mendukung website marketplace online yang mengelola penjual, pembeli, produk, dan transaksi.

## Struktur Database

### Entitas Utama:
1. **users** - Menyimpan data pengguna (penjual, pembeli, admin)
2. **categories** - Kategori produk
3. **products** - Data produk yang dijual
4. **orders** - Data pesanan/transaksi
5. **order_items** - Detail item dalam setiap pesanan

### Relasi Antar Tabel:
```
users (1) -----> (N) products (seller_id)
users (1) -----> (N) orders (buyer_id)
categories (1) -> (N) products (category_id)
orders (1) -----> (N) order_items (order_id)
products (1) ---> (N) order_items (product_id)
```

## Fitur Database

### 1. DDL (Data Definition Language)
- ✅ CREATE DATABASE dan CREATE TABLE
- ✅ Primary Key dan Foreign Key
- ✅ ALTER TABLE untuk modifikasi struktur
- ✅ DROP, TRUNCATE, dan RENAME table

### 2. DML (Data Manipulation Language)
- ✅ INSERT data contoh ke semua tabel
- ✅ UPDATE data produk dan user
- ✅ DELETE data tertentu
- ✅ SELECT dengan WHERE, ORDER BY, LIMIT

### 3. DCL (Data Control Language)
- ✅ Membuat user baru untuk website
- ✅ GRANT hak akses berbeda untuk user
- ✅ REVOKE hak akses tertentu

### 4. Advanced SQL Features
- ✅ **JOIN Query** - Menampilkan detail pesanan lengkap
- ✅ **Stored Procedure** - `GetProductsByCategory()`
- ✅ **Stored Function** - `GetSellerTotalSales()`
- ✅ **View** - `product_summary` untuk ringkasan produk
- ✅ **Trigger** - Log otomatis saat produk baru ditambahkan

## Contoh Query Penting

### Menampilkan Produk dengan Informasi Seller
```sql
SELECT * FROM product_summary WHERE category_name = 'Elektronik';
```

### Melihat Total Penjualan Seller
```sql
SELECT 
    u.full_name AS seller_name,
    GetSellerTotalSales(u.user_id) AS total_sales
FROM users u 
WHERE u.user_type = 'seller';
```

### Top 5 Produk Terlaris
```sql
SELECT 
    p.product_name,
    SUM(oi.quantity) AS total_sold,
    SUM(oi.subtotal) AS total_revenue
FROM products p
JOIN order_items oi ON p.product_id = oi.product_id
JOIN orders o ON oi.order_id = o.order_id
WHERE o.status IN ('confirmed', 'shipped', 'delivered')
GROUP BY p.product_id, p.product_name
ORDER BY total_sold DESC
LIMIT 5;
```

## Cara Menggunakan

1. **Import Database:**
   ```sql
   mysql -u root -p < database_marketplace.sql
   ```

2. **Login dengan User Website:**
   ```sql
   mysql -u marketplace_web -p marketplace_db
   ```

3. **Test Stored Procedure:**
   ```sql
   CALL GetProductsByCategory('Elektronik');
   ```

## Data Sample
Database sudah terisi dengan data contoh:
- 5 kategori produk
- 5 user (1 admin, 2 seller, 2 buyer)
- 6 produk dari berbagai kategori
- 2 pesanan dengan detail items

## Persiapan untuk Laravel
Database ini siap untuk diintegrasikan dengan Laravel menggunakan:
- **Host:** localhost
- **Database:** marketplace_db
- **Username:** marketplace_web
- **Password:** web_password123

## Struktur File
```
market place data base dan dll/
├── database_marketplace.sql    # Script SQL lengkap
└── README.md                  # Dokumentasi ini
```

---
**Dibuat untuk:** Tugas Minggu 6 - Scripting MySQL  
**Objek:** Sistem Marketplace Online  
**Tanggal:** 2024