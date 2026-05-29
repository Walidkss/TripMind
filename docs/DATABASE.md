# TripMind Database Schema

## Overview

PostgreSQL database with Prisma ORM for data management.

## Core Tables

### Users
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  profile_image_url TEXT,
  bio TEXT,
  travel_preferences JSONB,
  personality_type VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Trips
```sql
CREATE TABLE trips (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  destination VARCHAR(255) NOT NULL,
  destination_coordinates POINT,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  budget DECIMAL(10, 2),
  travel_type VARCHAR(50),
  travelers_count INT DEFAULT 1,
  status VARCHAR(50) DEFAULT 'planning',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Itineraries
```sql
CREATE TABLE itineraries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  trip_id UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
  day_number INT NOT NULL,
  title VARCHAR(255),
  description TEXT,
  schedule JSONB,
  estimated_cost DECIMAL(10, 2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Activities
```sql
CREATE TABLE activities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  itinerary_id UUID NOT NULL REFERENCES itineraries(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  category VARCHAR(50),
  start_time TIME NOT NULL,
  end_time TIME NOT NULL,
  duration_minutes INT,
  location POINT,
  address VARCHAR(255),
  cost DECIMAL(10, 2),
  priority INT,
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Locations
```sql
CREATE TABLE locations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  category VARCHAR(50),
  coordinates POINT NOT NULL,
  address VARCHAR(255),
  rating DECIMAL(3, 2),
  review_count INT DEFAULT 0,
  image_url TEXT,
  website TEXT,
  phone VARCHAR(20),
  opening_hours JSONB,
  price_level INT,
  is_hidden_gem BOOLEAN DEFAULT false,
  is_tourist_trap BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Reviews
```sql
CREATE TABLE reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  location_id UUID NOT NULL REFERENCES locations(id) ON DELETE CASCADE,
  rating INT CHECK (rating >= 1 AND rating <= 5),
  title VARCHAR(255),
  content TEXT,
  images TEXT[],
  helpful_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Budget
```sql
CREATE TABLE budget_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  trip_id UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
  category VARCHAR(50) NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'USD',
  description TEXT,
  date DATE DEFAULT CURRENT_DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Restaurants
```sql
CREATE TABLE restaurants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  location_id UUID REFERENCES locations(id),
  cuisine VARCHAR(100),
  average_price DECIMAL(10, 2),
  dietary_options TEXT[],
  reservation_required BOOLEAN DEFAULT false,
  website TEXT,
  phone VARCHAR(20),
  ai_worth_it_score DECIMAL(3, 2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Hotels
```sql
CREATE TABLE hotels (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  location_id UUID REFERENCES locations(id),
  price_per_night DECIMAL(10, 2),
  rating DECIMAL(3, 2),
  cleanliness_score DECIMAL(3, 2),
  comfort_score DECIMAL(3, 2),
  location_convenience_score DECIMAL(3, 2),
  ai_value_score DECIMAL(3, 2),
  amenities TEXT[],
  website TEXT,
  phone VARCHAR(20),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Community Posts
```sql
CREATE TABLE community_posts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  trip_id UUID REFERENCES trips(id) ON DELETE SET NULL,
  title VARCHAR(255) NOT NULL,
  content TEXT,
  images TEXT[],
  location_id UUID REFERENCES locations(id),
  likes_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Indexes

```sql
CREATE INDEX idx_trips_user_id ON trips(user_id);
CREATE INDEX idx_trips_destination ON trips(destination);
CREATE INDEX idx_reviews_location_id ON reviews(location_id);
CREATE INDEX idx_locations_category ON locations(category);
CREATE INDEX idx_activities_itinerary_id ON activities(itinerary_id);
CREATE INDEX idx_budget_trip_id ON budget_entries(trip_id);
CREATE INDEX idx_coordinates ON locations USING GIST(coordinates);
```

## Relationships

```
Users
  ├── Trips (1-to-many)
  ├── Reviews (1-to-many)
  └── Community Posts (1-to-many)

Trips
  ├── Itineraries (1-to-many)
  ├── Budget Entries (1-to-many)
  └── Community Posts (1-to-many)

Itineraries
  └── Activities (1-to-many)

Locations
  ├── Restaurants (1-to-many)
  ├── Hotels (1-to-many)
  └── Reviews (1-to-many)
```
