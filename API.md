# API Documentation

This document outlines the recommended API structure for the OneBite Pizza application. Currently, the app uses static data, but this guide will help integrate with a backend API.

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Endpoints](#endpoints)
4. [Data Models](#data-models)
5. [Error Handling](#error-handling)
6. [Implementation Guide](#implementation-guide)

---

## Overview

### Base URL

```
Development: http://localhost:8000/api
Production: https://api.onebitepizza.com
```

### API Version

Current version: `v1`

All endpoints are prefixed with `/api/v1`

### Content Type

All requests and responses use `application/json`

### Rate Limiting

- 100 requests per minute for unauthenticated users
- 1000 requests per minute for authenticated users

---

## Authentication

### JWT Token-Based Authentication

#### Register User

**POST** `/api/v1/auth/register`

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "name": "John Doe",
  "phone": "+1234567890"
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "name": "John Doe",
      "phone": "+1234567890"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

#### Login

**POST** `/api/v1/auth/login`

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "name": "John Doe"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "refresh_token_here"
  }
}
```

#### Logout

**POST** `/api/v1/auth/logout`

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

#### Refresh Token

**POST** `/api/v1/auth/refresh`

**Request Body**:
```json
{
  "refreshToken": "refresh_token_here"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "token": "new_access_token",
    "refreshToken": "new_refresh_token"
  }
}
```

---

## Endpoints

### Products (Pizzas)

#### Get All Pizzas

**GET** `/api/v1/products`

**Query Parameters**:
- `page` (number): Page number (default: 1)
- `limit` (number): Items per page (default: 10)
- `category` (string): Filter by category
- `size` (string): Filter by size (small, medium, large)
- `sortBy` (string): Sort field (price, name, rating)
- `order` (string): Sort order (asc, desc)

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "pizzas": [
      {
        "id": "pizza_001",
        "name": "Margherita",
        "description": "Classic pizza with fresh mozzarella",
        "price": 200,
        "size": "small",
        "category": "vegetarian",
        "image": "/images/margherita.png",
        "rating": 4.5,
        "reviewCount": 128,
        "ingredients": ["mozzarella", "tomato", "basil"],
        "available": true,
        "preparationTime": 15
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 5,
      "totalItems": 48,
      "itemsPerPage": 10
    }
  }
}
```

#### Get Single Pizza

**GET** `/api/v1/products/:id`

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "id": "pizza_001",
    "name": "Margherita",
    "description": "Classic pizza with fresh mozzarella, tomato sauce, and basil",
    "price": 200,
    "sizes": [
      { "size": "small", "price": 200 },
      { "size": "medium", "price": 400 },
      { "size": "large", "price": 600 }
    ],
    "category": "vegetarian",
    "image": "/images/margherita.png",
    "images": [
      "/images/margherita-1.png",
      "/images/margherita-2.png"
    ],
    "rating": 4.5,
    "reviewCount": 128,
    "ingredients": ["mozzarella", "tomato", "basil", "olive oil"],
    "nutritionalInfo": {
      "calories": 266,
      "protein": 11,
      "carbs": 33,
      "fat": 10
    },
    "available": true,
    "preparationTime": 15,
    "tags": ["classic", "vegetarian", "popular"]
  }
}
```

### Combos

#### Get All Combos

**GET** `/api/v1/combos`

**Response** (200 OK):
```json
{
  "success": true,
  "data": [
    {
      "id": "combo_001",
      "name": "Family Combo",
      "description": "Perfect for family gatherings",
      "size": "large",
      "originalPrice": 800,
      "discountPrice": 600,
      "discount": 25,
      "items": [
        {
          "type": "pizza",
          "id": "pizza_001",
          "name": "Margherita",
          "quantity": 2
        },
        {
          "type": "side",
          "id": "side_001",
          "name": "Garlic Bread",
          "quantity": 1
        },
        {
          "type": "drink",
          "id": "drink_001",
          "name": "Coke",
          "quantity": 2
        }
      ],
      "image": "/images/family-combo.png",
      "available": true,
      "validUntil": "2025-12-31"
    }
  ]
}
```

### Cart

#### Get Cart

**GET** `/api/v1/cart`

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "cart_item_001",
        "productId": "pizza_001",
        "productType": "pizza",
        "name": "Margherita",
        "size": "medium",
        "quantity": 2,
        "price": 400,
        "subtotal": 800,
        "image": "/images/margherita.png",
        "customizations": {
          "extraCheese": true,
          "removedIngredients": ["onions"]
        }
      }
    ],
    "subtotal": 800,
    "tax": 80,
    "deliveryFee": 50,
    "discount": 0,
    "total": 930
  }
}
```

#### Add to Cart

**POST** `/api/v1/cart/items`

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "productId": "pizza_001",
  "productType": "pizza",
  "size": "medium",
  "quantity": 2,
  "customizations": {
    "extraCheese": true,
    "removedIngredients": ["onions"]
  }
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "cartItem": {
      "id": "cart_item_001",
      "productId": "pizza_001",
      "quantity": 2,
      "subtotal": 800
    },
    "cart": {
      "total": 930,
      "itemCount": 3
    }
  }
}
```

#### Update Cart Item

**PATCH** `/api/v1/cart/items/:itemId`

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "quantity": 3
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "cartItem": {
      "id": "cart_item_001",
      "quantity": 3,
      "subtotal": 1200
    },
    "cart": {
      "total": 1330
    }
  }
}
```

#### Remove from Cart

**DELETE** `/api/v1/cart/items/:itemId`

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Item removed from cart",
  "data": {
    "cart": {
      "total": 530,
      "itemCount": 2
    }
  }
}
```

#### Clear Cart

**DELETE** `/api/v1/cart`

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Cart cleared successfully"
}
```

### Orders

#### Create Order

**POST** `/api/v1/orders`

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "deliveryAddress": {
    "street": "123 Main St",
    "city": "Mumbai",
    "state": "Maharashtra",
    "zipCode": "400001",
    "phone": "+1234567890"
  },
  "paymentMethod": "card",
  "specialInstructions": "Ring the doorbell twice"
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "order": {
      "id": "order_001",
      "orderNumber": "OB2025001",
      "status": "pending",
      "items": [...],
      "total": 930,
      "deliveryAddress": {...},
      "estimatedDelivery": "2025-01-15T19:30:00Z",
      "createdAt": "2025-01-15T18:45:00Z"
    }
  }
}
```

#### Get User Orders

**GET** `/api/v1/orders`

**Headers**: `Authorization: Bearer <token>`

**Query Parameters**:
- `status` (string): Filter by status
- `page` (number): Page number
- `limit` (number): Items per page

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "orders": [
      {
        "id": "order_001",
        "orderNumber": "OB2025001",
        "status": "delivered",
        "total": 930,
        "itemCount": 3,
        "createdAt": "2025-01-15T18:45:00Z",
        "deliveredAt": "2025-01-15T19:25:00Z"
      }
    ],
    "pagination": {...}
  }
}
```

#### Get Single Order

**GET** `/api/v1/orders/:orderId`

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "order": {
      "id": "order_001",
      "orderNumber": "OB2025001",
      "status": "delivered",
      "items": [...],
      "subtotal": 800,
      "tax": 80,
      "deliveryFee": 50,
      "discount": 0,
      "total": 930,
      "deliveryAddress": {...},
      "paymentMethod": "card",
      "paymentStatus": "paid",
      "tracking": {
        "status": "delivered",
        "history": [
          {
            "status": "pending",
            "timestamp": "2025-01-15T18:45:00Z"
          },
          {
            "status": "confirmed",
            "timestamp": "2025-01-15T18:50:00Z"
          },
          {
            "status": "preparing",
            "timestamp": "2025-01-15T18:55:00Z"
          },
          {
            "status": "out_for_delivery",
            "timestamp": "2025-01-15T19:10:00Z"
          },
          {
            "status": "delivered",
            "timestamp": "2025-01-15T19:25:00Z"
          }
        ]
      },
      "createdAt": "2025-01-15T18:45:00Z",
      "updatedAt": "2025-01-15T19:25:00Z"
    }
  }
}
```

#### Cancel Order

**POST** `/api/v1/orders/:orderId/cancel`

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "reason": "Changed mind"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Order cancelled successfully",
  "data": {
    "order": {
      "id": "order_001",
      "status": "cancelled",
      "refundAmount": 930
    }
  }
}
```

### Reviews

#### Get Product Reviews

**GET** `/api/v1/products/:productId/reviews`

**Query Parameters**:
- `page` (number): Page number
- `limit` (number): Items per page
- `rating` (number): Filter by rating

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "reviews": [
      {
        "id": "review_001",
        "userId": "user_123",
        "userName": "John Doe",
        "rating": 5,
        "comment": "Best pizza ever!",
        "verified": true,
        "helpful": 24,
        "createdAt": "2025-01-10T12:00:00Z"
      }
    ],
    "stats": {
      "averageRating": 4.5,
      "totalReviews": 128,
      "ratingDistribution": {
        "5": 80,
        "4": 30,
        "3": 10,
        "2": 5,
        "1": 3
      }
    },
    "pagination": {...}
  }
}
```

#### Add Review

**POST** `/api/v1/products/:productId/reviews`

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "rating": 5,
  "comment": "Absolutely delicious! Fresh ingredients and perfect crust."
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "review": {
      "id": "review_002",
      "rating": 5,
      "comment": "Absolutely delicious!",
      "createdAt": "2025-01-15T20:00:00Z"
    }
  }
}
```

### Offers & Coupons

#### Get All Offers

**GET** `/api/v1/offers`

**Response** (200 OK):
```json
{
  "success": true,
  "data": [
    {
      "id": "offer_001",
      "title": "New Year Special",
      "description": "Get 25% off on all orders",
      "code": "NEWYEAR25",
      "discountType": "percentage",
      "discountValue": 25,
      "minOrderValue": 500,
      "maxDiscount": 200,
      "validFrom": "2025-01-01T00:00:00Z",
      "validUntil": "2025-01-31T23:59:59Z",
      "usageLimit": 1000,
      "usedCount": 450,
      "active": true
    }
  ]
}
```

#### Apply Coupon

**POST** `/api/v1/cart/apply-coupon`

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "code": "NEWYEAR25"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "discount": 187.5,
    "cart": {
      "subtotal": 750,
      "discount": 187.5,
      "total": 612.5
    }
  }
}
```

### Restaurants/Locations

#### Get All Locations

**GET** `/api/v1/restaurants`

**Query Parameters**:
- `city` (string): Filter by city
- `lat` (number): Latitude for proximity search
- `lng` (number): Longitude for proximity search

**Response** (200 OK):
```json
{
  "success": true,
  "data": [
    {
      "id": "restaurant_001",
      "name": "OneBite Pizza - Downtown",
      "address": {
        "street": "456 Food Court",
        "city": "Mumbai",
        "state": "Maharashtra",
        "zipCode": "400002"
      },
      "phone": "+91-1234567890",
      "hours": {
        "monday": "10:00-23:00",
        "tuesday": "10:00-23:00",
        "wednesday": "10:00-23:00",
        "thursday": "10:00-23:00",
        "friday": "10:00-00:00",
        "saturday": "10:00-00:00",
        "sunday": "10:00-23:00"
      },
      "coordinates": {
        "lat": 19.0760,
        "lng": 72.8777
      },
      "rating": 4.6,
      "reviewCount": 342,
      "features": ["dine-in", "delivery", "pickup"],
      "images": ["/images/restaurant-1.png"]
    }
  ]
}
```

### Newsletter

#### Subscribe to Newsletter

**POST** `/api/v1/newsletter/subscribe`

**Request Body**:
```json
{
  "email": "user@example.com",
  "name": "John Doe"
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "message": "Successfully subscribed to newsletter"
}
```

---

## Data Models

### User Model

```typescript
interface User {
  id: string;
  email: string;
  name: string;
  phone?: string;
  avatar?: string;
  addresses: Address[];
  preferences: UserPreferences;
  createdAt: Date;
  updatedAt: Date;
}

interface Address {
  id: string;
  label: string; // "Home", "Office", etc.
  street: string;
  city: string;
  state: string;
  zipCode: string;
  isDefault: boolean;
}

interface UserPreferences {
  favoriteItems: string[];
  dietaryRestrictions: string[];
  notifications: {
    email: boolean;
    sms: boolean;
    push: boolean;
  };
}
```

### Product (Pizza) Model

```typescript
interface Product {
  id: string;
  name: string;
  description: string;
  category: string;
  basePrice: number;
  sizes: SizeOption[];
  image: string;
  images: string[];
  rating: number;
  reviewCount: number;
  ingredients: string[];
  allergens: string[];
  nutritionalInfo: NutritionalInfo;
  customizations: Customization[];
  available: boolean;
  preparationTime: number; // in minutes
  tags: string[];
  createdAt: Date;
  updatedAt: Date;
}

interface SizeOption {
  size: 'small' | 'medium' | 'large';
  price: number;
  serves: number;
}

interface NutritionalInfo {
  calories: number;
  protein: number;
  carbs: number;
  fat: number;
  fiber: number;
  sodium: number;
}

interface Customization {
  id: string;
  name: string;
  type: 'topping' | 'removal' | 'crust' | 'sauce';
  options: CustomizationOption[];
}

interface CustomizationOption {
  name: string;
  price: number;
}
```

### Order Model

```typescript
interface Order {
  id: string;
  orderNumber: string;
  userId: string;
  items: OrderItem[];
  subtotal: number;
  tax: number;
  deliveryFee: number;
  discount: number;
  total: number;
  status: OrderStatus;
  paymentMethod: PaymentMethod;
  paymentStatus: 'pending' | 'paid' | 'failed' | 'refunded';
  deliveryAddress: Address;
  specialInstructions?: string;
  tracking: OrderTracking;
  createdAt: Date;
  updatedAt: Date;
}

type OrderStatus = 
  | 'pending'
  | 'confirmed'
  | 'preparing'
  | 'ready'
  | 'out_for_delivery'
  | 'delivered'
  | 'cancelled';

type PaymentMethod = 'card' | 'cash' | 'upi' | 'wallet';

interface OrderItem {
  productId: string;
  productName: string;
  productType: 'pizza' | 'combo' | 'side' | 'drink';
  size?: string;
  quantity: number;
  price: number;
  subtotal: number;
  customizations: any;
}

interface OrderTracking {
  status: OrderStatus;
  estimatedDelivery: Date;
  actualDelivery?: Date;
  driverName?: string;
  driverPhone?: string;
  history: TrackingEvent[];
}

interface TrackingEvent {
  status: OrderStatus;
  timestamp: Date;
  note?: string;
}
```

---

## Error Handling

### Error Response Format

All errors follow this structure:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {}
  }
}
```

### Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `VALIDATION_ERROR` | 400 | Request validation failed |
| `UNAUTHORIZED` | 401 | Authentication required |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Resource conflict (e.g., duplicate email) |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `SERVER_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

### Example Error Responses

**Validation Error** (400):
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": {
      "email": "Invalid email format",
      "password": "Password must be at least 8 characters"
    }
  }
}
```

**Unauthorized** (401):
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required"
  }
}
```

**Not Found** (404):
```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Pizza with id 'pizza_999' not found"
  }
}
```

---

## Implementation Guide

### Setting Up API Client

#### Using Fetch (Built-in)

```javascript
// src/utils/api.js
const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000/api/v1';

class ApiClient {
  constructor() {
    this.baseURL = API_BASE_URL;
    this.token = localStorage.getItem('authToken');
  }

  setToken(token) {
    this.token = token;
    localStorage.setItem('authToken', token);
  }

  clearToken() {
    this.token = null;
    localStorage.removeItem('authToken');
  }

  async request(endpoint, options = {}) {
    const url = `${this.baseURL}${endpoint}`;
    const headers = {
      'Content-Type': 'application/json',
      ...options.headers,
    };

    if (this.token) {
      headers['Authorization'] = `Bearer ${this.token}`;
    }

    const config = {
      ...options,
      headers,
    };

    try {
      const response = await fetch(url, config);
      const data = await response.json();

      if (!response.ok) {
        throw new ApiError(data.error, response.status);
      }

      return data;
    } catch (error) {
      if (error instanceof ApiError) {
        throw error;
      }
      throw new ApiError({
        code: 'NETWORK_ERROR',
        message: 'Network request failed',
      });
    }
  }

  // Convenience methods
  get(endpoint) {
    return this.request(endpoint, { method: 'GET' });
  }

  post(endpoint, data) {
    return this.request(endpoint, {
      method: 'POST',
      body: JSON.stringify(data),
    });
  }

  patch(endpoint, data) {
    return this.request(endpoint, {
      method: 'PATCH',
      body: JSON.stringify(data),
    });
  }

  delete(endpoint) {
    return this.request(endpoint, { method: 'DELETE' });
  }
}

class ApiError extends Error {
  constructor(error, status) {
    super(error.message);
    this.code = error.code;
    this.status = status;
    this.details = error.details;
  }
}

export default new ApiClient();
```

#### Using Axios (Recommended)

```bash
npm install axios
```

```javascript
// src/utils/axios.js
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8000/api/v1',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor
axiosInstance.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('authToken');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor
axiosInstance.interceptors.response.use(
  (response) => response.data,
  (error) => {
    if (error.response) {
      // Server responded with error
      const { data, status } = error.response;
      
      if (status === 401) {
        // Unauthorized - clear token and redirect to login
        localStorage.removeItem('authToken');
        window.location.href = '/login';
      }
      
      return Promise.reject(data.error);
    } else if (error.request) {
      // Request made but no response
      return Promise.reject({
        code: 'NETWORK_ERROR',
        message: 'No response from server',
      });
    } else {
      // Something else happened
      return Promise.reject({
        code: 'UNKNOWN_ERROR',
        message: error.message,
      });
    }
  }
);

export default axiosInstance;
```

### API Service Layer

Create service files for different resources:

```javascript
// src/services/pizzaService.js
import api from '../utils/axios';

export const pizzaService = {
  getAllPizzas: (params = {}) => {
    return api.get('/products', { params });
  },

  getPizzaById: (id) => {
    return api.get(`/products/${id}`);
  },

  searchPizzas: (query) => {
    return api.get('/products/search', { params: { q: query } });
  },
};

// src/services/cartService.js
export const cartService = {
  getCart: () => {
    return api.get('/cart');
  },

  addToCart: (item) => {
    return api.post('/cart/items', item);
  },

  updateCartItem: (itemId, updates) => {
    return api.patch(`/cart/items/${itemId}`, updates);
  },

  removeFromCart: (itemId) => {
    return api.delete(`/cart/items/${itemId}`);
  },

  clearCart: () => {
    return api.delete('/cart');
  },

  applyCoupon: (code) => {
    return api.post('/cart/apply-coupon', { code });
  },
};

// src/services/authService.js
export const authService = {
  register: (userData) => {
    return api.post('/auth/register', userData);
  },

  login: async (credentials) => {
    const response = await api.post('/auth/login', credentials);
    if (response.data.token) {
      localStorage.setItem('authToken', response.data.token);
    }
    return response;
  },

  logout: () => {
    localStorage.removeItem('authToken');
    return api.post('/auth/logout');
  },

  refreshToken: (refreshToken) => {
    return api.post('/auth/refresh', { refreshToken });
  },
};
```

### React Hooks for API Calls

```javascript
// src/hooks/usePizzas.js
import { useState, useEffect } from 'react';
import { pizzaService } from '../services/pizzaService';

export const usePizzas = (params = {}) => {
  const [pizzas, setPizzas] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchPizzas = async () => {
      try {
        setLoading(true);
        const response = await pizzaService.getAllPizzas(params);
        setPizzas(response.data.pizzas);
        setError(null);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };

    fetchPizzas();
  }, [JSON.stringify(params)]);

  return { pizzas, loading, error };
};

// src/hooks/useCart.js
import { useState, useEffect } from 'react';
import { cartService } from '../services/cartService';

export const useCart = () => {
  const [cart, setCart] = useState(null);
  const [loading, setLoading] = useState(true);

  const fetchCart = async () => {
    try {
      const response = await cartService.getCart();
      setCart(response.data);
    } catch (err) {
      console.error('Failed to fetch cart:', err);
    } finally {
      setLoading(false);
    }
  };

  const addItem = async (item) => {
    try {
      await cartService.addToCart(item);
      await fetchCart();
    } catch (err) {
      throw err;
    }
  };

  const updateItem = async (itemId, updates) => {
    try {
      await cartService.updateCartItem(itemId, updates);
      await fetchCart();
    } catch (err) {
      throw err;
    }
  };

  const removeItem = async (itemId) => {
    try {
      await cartService.removeFromCart(itemId);
      await fetchCart();
    } catch (err) {
      throw err;
    }
  };

  useEffect(() => {
    fetchCart();
  }, []);

  return {
    cart,
    loading,
    addItem,
    updateItem,
    removeItem,
    refresh: fetchCart,
  };
};
```

### Usage in Components

```jsx
// Example: Using in PizzaMenu component
import { usePizzas } from '../../hooks/usePizzas';
import PizzaCard from '../common/PizzaCard';

const PizzaMenu = () => {
  const { pizzas, loading, error } = usePizzas({ category: 'all' });

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
      {pizzas.map((pizza) => (
        <PizzaCard
          key={pizza.id}
          image={pizza.image}
          price={pizza.price}
          title={pizza.name}
          description={pizza.description}
        />
      ))}
    </div>
  );
};
```

---

## Testing APIs

### Using Postman

1. Import this collection or manually add endpoints
2. Set environment variables:
   - `baseURL`: `http://localhost:8000/api/v1`
   - `token`: Your auth token
3. Test each endpoint

### Using cURL

```bash
# Login
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'

# Get pizzas
curl -X GET http://localhost:8000/api/v1/products \
  -H "Authorization: Bearer YOUR_TOKEN"

# Add to cart
curl -X POST http://localhost:8000/api/v1/cart/items \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"productId":"pizza_001","size":"medium","quantity":2}'
```

---

**Last Updated**: 2025  
**API Version**: 1.0.0

> This is a recommended API structure. Actual implementation may vary based on backend architecture.
