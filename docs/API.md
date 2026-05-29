# TripMind API Documentation

## Base URL
```
http://localhost:3001/api/v1
```

## Authentication

All endpoints (except public ones) require JWT token in Authorization header:

```
Authorization: Bearer <jwt_token>
```

## Core Endpoints

### Auth

#### POST /auth/register
Register new user

**Request:**
```json
{
  "email": "user@example.com",
  "password": "secure_password",
  "name": "John Doe"
}
```

**Response:**
```json
{
  "token": "jwt_token",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

#### POST /auth/login
Authenticate user

**Request:**
```json
{
  "email": "user@example.com",
  "password": "secure_password"
}
```

**Response:**
```json
{
  "token": "jwt_token",
  "user": { ... }
}
```

### Trips

#### POST /trips
Create new trip

**Request:**
```json
{
  "destination": "Paris",
  "startDate": "2024-07-01",
  "endDate": "2024-07-07",
  "budget": 2000,
  "travelType": "tourism",
  "travelers": 2
}
```

**Response:**
```json
{
  "id": "trip_uuid",
  "destination": "Paris",
  "duration": 7,
  "status": "planning"
}
```

#### GET /trips/:id
Get trip details

#### GET /trips
List all user trips

#### PUT /trips/:id
Update trip

#### DELETE /trips/:id
Delete trip

### Itineraries

#### POST /itineraries/generate
Generate AI itinerary

**Request:**
```json
{
  "tripId": "trip_uuid",
  "preferences": {
    "pace": "moderate",
    "interests": ["museums", "food", "nature"],
    "prioritizePhotography": true
  }
}
```

**Response:**
```json
{
  "itinerary": {
    "days": [
      {
        "day": 1,
        "activities": [...],
        "schedule": [...],
        "totalTime": 480
      }
    ]
  }
}
```

#### GET /itineraries/:tripId
Get trip itinerary

#### PUT /itineraries/:tripId
Update itinerary

### Recommendations

#### GET /recommendations/restaurants
Get restaurant recommendations

**Query params:**
- `tripId`: Trip ID
- `budget`: "budget" | "standard" | "luxury"
- `cuisine`: Cuisine type
- `dietary`: "halal" | "vegetarian" | "vegan"

#### GET /recommendations/hotels
Get hotel recommendations

**Query params:**
- `destination`: City
- `checkIn`: Date
- `checkOut`: Date
- `budget`: Price range

#### GET /recommendations/attractions
Get attraction recommendations

### Chat

#### POST /chat/message
Send message to AI assistant

**Request:**
```json
{
  "tripId": "trip_uuid",
  "message": "What should I do now?"
}
```

**Response:**
```json
{
  "response": "Based on your current location and time...",
  "suggestions": [...]
}
```

### Map

#### GET /map/pins/:tripId
Get all map pins for trip

**Response:**
```json
{
  "pins": [
    {
      "id": "pin_uuid",
      "lat": 48.8566,
      "lng": 2.3522,
      "category": "attraction",
      "name": "Eiffel Tower",
      "rating": 4.7
    }
  ]
}
```

#### GET /map/route/:tripId
Get optimized route for day

**Query params:**
- `day`: Day number

### Budget

#### GET /budget/:tripId
Get budget overview

#### POST /budget/:tripId/expense
Add expense

**Request:**
```json
{
  "category": "restaurant",
  "amount": 45.50,
  "currency": "EUR",
  "description": "Lunch at local cafe"
}
```

#### GET /budget/:tripId/summary
Get budget summary and alerts

## Error Handling

All errors follow this format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {}
  }
}
```

### Status Codes
- `200`: Success
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `403`: Forbidden
- `404`: Not Found
- `500`: Server Error
