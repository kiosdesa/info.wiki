
# Buyer
```typescript
// url endpoint
https://bumdesapp.com/api2/v3/account

// body parameter
init = 'buyer-login'
pack = {fieldForm:{username:XXXX, password:XXXX}}
```
JSON Result
```json
{
 "loginBuyer":
 {
  "status":
  {
   "name":"ok",
   "code":200,
   "copyright":"\u00a9 Kiosdesa.com | 2018-2019"},
   "items":
   {
    "data":
    {
     "avatar":"http:\/\/bumdesapp.com\/cdn\/data_user\/avatar-pink.svg",
     "user_name":"XXX",
     "real_name":"XXX",
     "token":"XXX",
     "level":5,
     "shortname":"Fuji N"
    },
    "token":"XXX",
    "message":"Berhasil memvalidasi, Anda sudah masuk"
   }
  }
}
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