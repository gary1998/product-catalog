# 🛍️ Product Catalog Service API Documentation

## Overview

The **Product Catalog Service** is a RESTful microservice that manages product inventory, categories, search, and recommendations for the e-commerce platform.

* **Base URL:** `https://api.ecommerce.example.com/catalog/v1`
* **Protocol:** HTTPS
* **Data Format:** JSON
* **Authentication:** JWT Bearer Token
* **Rate Limit:** 1000 requests/minute per API key

---

## Authentication

All endpoints require JWT authentication.

### Header Format

| Header Name     | Value Example          |
| --------------- | ---------------------- |
| `Authorization` | `Bearer <JWT_TOKEN>`   |
| `X-API-Key`     | `<API_KEY>`            |

---

## Common HTTP Status Codes

| Status Code | Meaning                      |
| ----------- | ---------------------------- |
| `200`       | Success                      |
| `201`       | Resource created             |
| `400`       | Bad request                  |
| `401`       | Unauthorized                 |
| `403`       | Forbidden                    |
| `404`       | Resource not found           |
| `409`       | Conflict (duplicate)         |
| `429`       | Rate limit exceeded          |
| `500`       | Internal server error        |
| `503`       | Service unavailable          |

---

# 📦 Product APIs

## 1. Create a Product

### Endpoint

```http
POST /products
```

### Description

Creates a new product in the catalog. Requires admin privileges.

### Request Body

| Field          | Type     | Required | Description                           |
| -------------- | -------- | -------- | ------------------------------------- |
| `sku`          | string   | Yes      | Unique product SKU                    |
| `name`         | string   | Yes      | Product name                          |
| `description`  | string   | Yes      | Product description                   |
| `price`        | decimal  | Yes      | Product price (USD)                   |
| `categoryId`   | integer  | Yes      | Category ID                           |
| `stock`        | integer  | Yes      | Available stock quantity              |
| `images`       | array    | No       | Array of image URLs                   |
| `tags`         | array    | No       | Array of searchable tags              |
| `attributes`   | object   | No       | Custom product attributes             |

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/catalog/v1/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -d '{
    "sku": "LAPTOP-XPS-15-2024",
    "name": "Dell XPS 15 Laptop",
    "description": "High-performance laptop with 15.6-inch 4K display",
    "price": 1899.99,
    "categoryId": 101,
    "stock": 45,
    "images": [
      "https://cdn.example.com/products/xps15-front.jpg",
      "https://cdn.example.com/products/xps15-side.jpg"
    ],
    "tags": ["laptop", "dell", "xps", "4k"],
    "attributes": {
      "processor": "Intel i7-13700H",
      "ram": "32GB",
      "storage": "1TB SSD"
    }
  }'
```

### Response Body

```json
{
  "id": "prod_7x8y9z",
  "sku": "LAPTOP-XPS-15-2024",
  "name": "Dell XPS 15 Laptop",
  "description": "High-performance laptop with 15.6-inch 4K display",
  "price": 1899.99,
  "categoryId": 101,
  "stock": 45,
  "images": [
    "https://cdn.example.com/products/xps15-front.jpg",
    "https://cdn.example.com/products/xps15-side.jpg"
  ],
  "tags": ["laptop", "dell", "xps", "4k"],
  "attributes": {
    "processor": "Intel i7-13700H",
    "ram": "32GB",
    "storage": "1TB SSD"
  },
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

---

## 2. Get Product by ID

### Endpoint

```http
GET /products/{productId}
```

### Description

Retrieves detailed information about a specific product.

### Path Parameters

| Parameter   | Type   | Required | Description      |
| ----------- | ------ | -------- | ---------------- |
| `productId` | string | Yes      | Product ID       |

### Query Parameters

| Parameter        | Type    | Required | Description                      |
| ---------------- | ------- | -------- | -------------------------------- |
| `includeReviews` | boolean | No       | Include product reviews          |
| `includeStock`   | boolean | No       | Include real-time stock info     |

### Example Request (cURL)

```bash
curl -X GET "https://api.ecommerce.example.com/catalog/v1/products/prod_7x8y9z?includeReviews=true" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Response Body

```json
{
  "id": "prod_7x8y9z",
  "sku": "LAPTOP-XPS-15-2024",
  "name": "Dell XPS 15 Laptop",
  "price": 1899.99,
  "stock": 45,
  "averageRating": 4.7,
  "reviewCount": 234,
  "reviews": [
    {
      "userId": "user_123",
      "rating": 5,
      "comment": "Excellent laptop!",
      "createdAt": "2024-01-10T14:20:00Z"
    }
  ]
}
```

---

## 3. Update Product

### Endpoint

```http
PUT /products/{productId}
```

### Description

Updates an existing product. Partial updates are supported.

### Request Body

| Field         | Type    | Required | Description              |
| ------------- | ------- | -------- | ------------------------ |
| `name`        | string  | No       | Updated product name     |
| `price`       | decimal | No       | Updated price            |
| `stock`       | integer | No       | Updated stock quantity   |
| `description` | string  | No       | Updated description      |

### Example Request (cURL)

```bash
curl -X PUT https://api.ecommerce.example.com/catalog/v1/products/prod_7x8y9z \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -d '{
    "price": 1799.99,
    "stock": 38
  }'
```

### Response Body

```json
{
  "id": "prod_7x8y9z",
  "sku": "LAPTOP-XPS-15-2024",
  "name": "Dell XPS 15 Laptop",
  "price": 1799.99,
  "stock": 38,
  "updatedAt": "2024-01-16T09:15:00Z"
}
```

---

## 4. Delete Product

### Endpoint

```http
DELETE /products/{productId}
```

### Description

Soft deletes a product from the catalog. Product is marked as inactive but not permanently removed.

### Example Request (cURL)

```bash
curl -X DELETE https://api.ecommerce.example.com/catalog/v1/products/prod_7x8y9z \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Response Body

```json
{
  "message": "Product deleted successfully",
  "productId": "prod_7x8y9z",
  "deletedAt": "2024-01-16T11:00:00Z"
}
```

---

## 5. Search Products

### Endpoint

```http
GET /products/search
```

### Description

Full-text search across products with advanced filtering and sorting.

### Query Parameters

| Parameter    | Type    | Required | Description                          |
| ------------ | ------- | -------- | ------------------------------------ |
| `q`          | string  | Yes      | Search query                         |
| `categoryId` | integer | No       | Filter by category                   |
| `minPrice`   | decimal | No       | Minimum price filter                 |
| `maxPrice`   | decimal | No       | Maximum price filter                 |
| `inStock`    | boolean | No       | Only show in-stock items             |
| `sortBy`     | string  | No       | Sort field (price, name, rating)     |
| `order`      | string  | No       | Sort order (asc, desc)               |
| `page`       | integer | No       | Page number (default: 1)             |
| `limit`      | integer | No       | Results per page (default: 20)       |

### Example Request (cURL)

```bash
curl -X GET "https://api.ecommerce.example.com/catalog/v1/products/search?q=laptop&minPrice=1000&maxPrice=2000&sortBy=price&order=asc&page=1&limit=10" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Response Body

```json
{
  "results": [
    {
      "id": "prod_7x8y9z",
      "name": "Dell XPS 15 Laptop",
      "price": 1799.99,
      "stock": 38,
      "averageRating": 4.7
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "totalResults": 47,
    "totalPages": 5
  }
}
```

---

## 6. List Products by Category

### Endpoint

```http
GET /categories/{categoryId}/products
```

### Description

Retrieves all products in a specific category.

### Path Parameters

| Parameter    | Type    | Required | Description |
| ------------ | ------- | -------- | ----------- |
| `categoryId` | integer | Yes      | Category ID |

### Query Parameters

| Parameter | Type    | Required | Description                    |
| --------- | ------- | -------- | ------------------------------ |
| `page`    | integer | No       | Page number (default: 1)       |
| `limit`   | integer | No       | Results per page (default: 20) |

### Example Request (cURL)

```bash
curl -X GET "https://api.ecommerce.example.com/catalog/v1/categories/101/products?page=1&limit=20" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Response Body

```json
{
  "categoryId": 101,
  "categoryName": "Laptops",
  "products": [
    {
      "id": "prod_7x8y9z",
      "name": "Dell XPS 15 Laptop",
      "price": 1799.99,
      "stock": 38
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalResults": 156
  }
}
```

---

# 🏷️ Category APIs

## 7. Create Category

### Endpoint

```http
POST /categories
```

### Description

Creates a new product category.

### Request Body

| Field          | Type    | Required | Description              |
| -------------- | ------- | -------- | ------------------------ |
| `name`         | string  | Yes      | Category name            |
| `description`  | string  | No       | Category description     |
| `parentId`     | integer | No       | Parent category ID       |
| `imageUrl`     | string  | No       | Category image URL       |

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/catalog/v1/categories \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -d '{
    "name": "Gaming Laptops",
    "description": "High-performance gaming laptops",
    "parentId": 101,
    "imageUrl": "https://cdn.example.com/categories/gaming-laptops.jpg"
  }'
```

### Response Body

```json
{
  "id": 102,
  "name": "Gaming Laptops",
  "description": "High-performance gaming laptops",
  "parentId": 101,
  "imageUrl": "https://cdn.example.com/categories/gaming-laptops.jpg",
  "createdAt": "2024-01-15T12:00:00Z"
}
```

---

## 8. Get Category Tree

### Endpoint

```http
GET /categories/tree
```

### Description

Retrieves the complete category hierarchy as a tree structure.

### Example Request (cURL)

```bash
curl -X GET https://api.ecommerce.example.com/catalog/v1/categories/tree \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Response Body

```json
{
  "categories": [
    {
      "id": 100,
      "name": "Electronics",
      "children": [
        {
          "id": 101,
          "name": "Laptops",
          "children": [
            {
              "id": 102,
              "name": "Gaming Laptops",
              "children": []
            }
          ]
        }
      ]
    }
  ]
}
```

---

# 📊 Inventory APIs

## 9. Update Stock Level

### Endpoint

```http
PATCH /products/{productId}/stock
```

### Description

Updates the stock level for a product. Supports both absolute and relative updates.

### Request Body

| Field      | Type    | Required | Description                              |
| ---------- | ------- | -------- | ---------------------------------------- |
| `quantity` | integer | Yes      | New stock quantity                       |
| `mode`     | string  | Yes      | Update mode: `set` or `adjust`           |
| `reason`   | string  | No       | Reason for stock change                  |

### Example Request (cURL)

```bash
curl -X PATCH https://api.ecommerce.example.com/catalog/v1/products/prod_7x8y9z/stock \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -d '{
    "quantity": -5,
    "mode": "adjust",
    "reason": "Order fulfillment"
  }'
```

### Response Body

```json
{
  "productId": "prod_7x8y9z",
  "previousStock": 38,
  "currentStock": 33,
  "updatedAt": "2024-01-16T14:30:00Z"
}
```

---

## 10. Get Low Stock Products

### Endpoint

```http
GET /products/low-stock
```

### Description

Retrieves products with stock levels below the specified threshold.

### Query Parameters

| Parameter   | Type    | Required | Description                      |
| ----------- | ------- | -------- | -------------------------------- |
| `threshold` | integer | No       | Stock threshold (default: 10)    |
| `page`      | integer | No       | Page number (default: 1)         |
| `limit`     | integer | No       | Results per page (default: 50)   |

### Example Request (cURL)

```bash
curl -X GET "https://api.ecommerce.example.com/catalog/v1/products/low-stock?threshold=20" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Response Body

```json
{
  "lowStockProducts": [
    {
      "id": "prod_abc123",
      "name": "Wireless Mouse",
      "sku": "MOUSE-WL-001",
      "stock": 8,
      "reorderLevel": 20
    }
  ],
  "totalCount": 23
}
```

---

# 🔍 Recommendation APIs

## 11. Get Product Recommendations

### Endpoint

```http
GET /products/{productId}/recommendations
```

### Description

Returns personalized product recommendations based on the specified product.

### Path Parameters

| Parameter   | Type   | Required | Description |
| ----------- | ------ | -------- | ----------- |
| `productId` | string | Yes      | Product ID  |

### Query Parameters

| Parameter | Type    | Required | Description                         |
| --------- | ------- | -------- | ----------------------------------- |
| `limit`   | integer | No       | Number of recommendations (max: 20) |
| `type`    | string  | No       | Recommendation type: similar, related, trending |

### Example Request (cURL)

```bash
curl -X GET "https://api.ecommerce.example.com/catalog/v1/products/prod_7x8y9z/recommendations?limit=5&type=similar" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Response Body

```json
{
  "productId": "prod_7x8y9z",
  "recommendations": [
    {
      "id": "prod_xyz789",
      "name": "HP Spectre x360",
      "price": 1699.99,
      "similarityScore": 0.92
    }
  ]
}
```

---

## 12. Bulk Import Products

### Endpoint

```http
POST /products/bulk-import
```

### Description

Imports multiple products in a single request. Maximum 100 products per request.

### Request Body

| Field      | Type  | Required | Description           |
| ---------- | ----- | -------- | --------------------- |
| `products` | array | Yes      | Array of product objects |

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/catalog/v1/products/bulk-import \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -d '{
    "products": [
      {
        "sku": "MOUSE-001",
        "name": "Wireless Mouse",
        "price": 29.99,
        "categoryId": 105,
        "stock": 100
      },
      {
        "sku": "KEYBOARD-001",
        "name": "Mechanical Keyboard",
        "price": 89.99,
        "categoryId": 105,
        "stock": 50
      }
    ]
  }'
```

### Response Body

```json
{
  "imported": 2,
  "failed": 0,
  "results": [
    {
      "sku": "MOUSE-001",
      "status": "success",
      "productId": "prod_m001"
    },
    {
      "sku": "KEYBOARD-001",
      "status": "success",
      "productId": "prod_k001"
    }
  ]
}
```

---

## Error Response Format

All error responses follow this structure:

```json
{
  "errorCode": "PRODUCT_NOT_FOUND",
  "message": "Product with given ID does not exist",
  "timestamp": "2024-01-16T15:00:00Z",
  "requestId": "req_abc123xyz"
}
```

### Common Error Codes

| Error Code              | Description                        |
| ----------------------- | ---------------------------------- |
| `PRODUCT_NOT_FOUND`     | Product does not exist             |
| `INVALID_SKU`           | SKU format is invalid              |
| `DUPLICATE_SKU`         | SKU already exists                 |
| `CATEGORY_NOT_FOUND`    | Category does not exist            |
| `INSUFFICIENT_STOCK`    | Not enough stock available         |
| `INVALID_PRICE`         | Price must be greater than 0       |
| `RATE_LIMIT_EXCEEDED`   | Too many requests                  |

---
