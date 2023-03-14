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