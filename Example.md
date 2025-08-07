# Example API Documentation

## Overview
Some Description......

**Base URL:** `https://api.example.com/api/v1`
**Authentication:** JWT Bearer Token
**Content-Type:** `application/json`

## New Features Added (v2.0)
- **Admin Panel**: Complete administrative control system
- **Theme System**: Light, dark, and system theme support
- **Advanced Reactions**: 5 spiritual reaction types (Like, Love, Pray, Amen, Praise)
- **Enhanced Comments**: Nested comments with reactions
- **Direct Messaging**: Real-time messaging system
- **Settings Management**: Comprehensive user preferences
- **Help & Support**: Built-in support system

---

## Authentication Endpoints

### POST /auth/login
**Description:** Authenticate user and return JWT token
**Access:** Public

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securepassword123"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "uuid-string",
      "username": "johndoe",
      "email": "john@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "bio": "Passionate about faith and community",
      "avatar": "https://example.com/avatar.jpg",
      "coverImage": "https://example.com/cover.jpg",
      "location": "New York, NY",
      "churchName": "Grace Community Church",
      "joinedAt": "2023-01-15T00:00:00Z",
      "followersCount": 156,
      "followingCount": 89,
      "postsCount": 42,
      "isVerified": true,
      "spiritualJourney": {
        "baptized": true,
        "memberSince": "2020-03-15",
        "ministries": ["Youth Ministry", "Worship Team"],
        "favoriteVerse": "Philippians 4:13"
      }
    }
  },
  "theme": "light",
  "preferences": {
    "notifications": {
      "email": true,
      "push": true,
      "likes": true,
      "comments": true,
      "mentions": true
    },
    "privacy": {
      "profileVisibility": "public",
      "showEmail": false,
      "allowMessages": "everyone"
    }
  }
}
```

**Error Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password"
  }
}
```

### POST /auth/register
**Description:** Register new user account
**Access:** Public

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securepassword123",
  "firstName": "John",
  "lastName": "Doe",
  "username": "johndoe",
  "churchName": "Grace Community Church"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "uuid-string",
      "username": "johndoe",
      "email": "john@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "bio": "",
      "avatar": null,
      "coverImage": null,
      "location": "",
      "churchName": "Grace Community Church",
      "joinedAt": "2024-01-15T00:00:00Z",
      "followersCount": 0,
      "followingCount": 0,
      "postsCount": 0,
      "isVerified": false,
      "spiritualJourney": {
        "baptized": false,
        "memberSince": null,
        "ministries": [],
        "favoriteVerse": ""
      }
    }
  }
}
```

### GET /auth/me
**Description:** Get current authenticated user profile
**Access:** Private (JWT Required)
**Headers:** `Authorization: Bearer <token>`

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid-string",
      "username": "johndoe",
      "email": "john@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "bio": "Passionate about faith and community",
      "avatar": "https://example.com/avatar.jpg",
      "coverImage": "https://example.com/cover.jpg",
      "location": "New York, NY",
      "churchName": "Grace Community Church",
      "joinedAt": "2023-01-15T00:00:00Z",
      "followersCount": 156,
      "followingCount": 89,
      "postsCount": 42,
      "isVerified": true,
      "spiritualJourney": {
        "baptized": true,
        "memberSince": "2020-03-15",
        "ministries": ["Youth Ministry", "Worship Team"],
        "favoriteVerse": "Philippians 4:13"
      }
    }
  }
}
```