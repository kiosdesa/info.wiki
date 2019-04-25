# Selamat Datang Di Dokumentasi API
Aplikasi kiosdesa.com menggunakan Rest APIs data untuk melakukan transaksi data antara pengguna dengan server, kami memiliki URL API tersendiri sesuai standarisasi API Endpoint untuk mendukung proses interaksi sistem dengan user.

Kami menggunakan domain khusus untuk Endpoint sebagai parameter XHTTPS dengan alamat:
<br/>[**www.bumdesapp.com**](https://bumdesapp.com)
### Jenis API Enpoint
Berikut ini adalah beberapa URL APIs untuk endpoint aplikasi kiosdesa.com yang akan sering digunakan untuk melakukan transaksi dan interaksi antara pengguna dengan sistem kami.
Salah satu contoh output API berupa JSON:
```json
{
"code":200, 
"result":"OK", 
"database":true
}
```
1. Buyer
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/account

// body parameter
init = 'buyer-login'
pack = {fieldForm:{username:XXXX, password:XXXX}}
```
2. Seller
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/account

// body parameter
init = 'seller-follow'
pack = {fieldForm:{seller_id:XXXX, following:[true/false]}}
```
3. Product
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/sensus

// body parameter
init = 'product-detail'
pack = {fieldForm:{id:XXXX}}
```
4. Order
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/transaction

// body parameter
init = 'order-list'
pack = {fieldForm:{id:XXXX}}
```
5. Payment
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/transaction

// body parameter
init = 'payment-list'
pack = {fieldForm:{type:XXXX}}
```
6. Shipping
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/transaction

// body parameter
init = 'shipping-calculate'
pack = {fieldForm:{from:XXX, to:XXX, weight:XXX, vendor:XXX, quantity:XXX}}
```
7. Mailling
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/cabinet

// body parameter
init = 'mail-order'
pack = {fieldForm:{from:XXX, message:XXX}}
```
8. SMS Notification
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/cabinet

// body parameter
init = 'sms-order'
pack = {fieldForm:{from:XXX, message:XXX}}
```
9. Push Notification
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/cabinet

// body parameter
init = 'push-order'
pack = {fieldForm:{from:XXX, message:XXX}}
```
10. Config
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/config

// body parameter
init = 'config-list'
pack = {fieldForm:{type:XXX}}
```