## 1. Create a car with fields: manufacturer, color, price.
* Request Type: POST
* URL: https://suzuki.com.ua/cars
* Parameters: None
* Body (JSON):
{
"manufacturer": "suzukiVitara",
"color": "gold",
"price": 650000
}
* Response (JSON):
{
"id": b4ed93fd-e2f5-443e-863b-1ec50c16f058,
"manufacturer": "suzukiVitara",
"color": "gold",
"price": 650000
}
* Response Code: 201 (Created)

## 2. View information about the specific car in the specific store.
* Request Type: GET
* URL: https://suzuki.com.ua/stores/{storeId}/cars/{carId}
* Parameters:  
storeId: bbfdbe2e-e85a-4a1d-9b26-c047dfaa70a1 (ID of the store where the car is located)  
carId: b4ed93fd-e2f5-443e-863b-1ec50c16f058 (ID of the car to retrieve information about)  
* Body: None
* Response (JSON):  
{
"id": b4ed93fd-e2f5-443e-863b-1ec50c16f058,
"manufacturer": "suzukiVitara",
"color": "gold",
"price": 650000,
"storeId": bbfdbe2e-e85a-4a1d-9b26-c047dfaa70a1
}
* Response Code: 200 (OK)

## 3. Update user profile information.
* Request Type: PUT
* URL: https://wine.com.ua/users/{userId}
* Parameters:  
userId: d02b9ef0-c60e-4e17-ad4b-d20f62abd0ce (ID of the user to update)  
* Body (JSON):
{
"name": "Laska Vesela",
"email": "laska@gmail.com",
"address": "13 Zabolotnogo St",
"phone": "097-666-66-66"
}
* Response: None
* Response Code: 204 (No Content)