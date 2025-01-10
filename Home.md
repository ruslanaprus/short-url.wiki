# Description of endpoints:

1. [Authentication Endpoints](#authentication-endpoints)
2. [URL Shortening Endpoints](#url-shortening-endpoints)
3. [URL Management Endpoints](#url-management-endpoints)
4. [URL Redirection Endpoint](#url-redirection-endpoints)
5. [Error Handling](#error-handling)

## Authentication Endpoints

### `POST /api/v1/signup`

- **Description**: Allows a new user to register and create an account.
- **Request Body (JSON)**:
```json
{
  "email": "user@example.com",
  "password": "your-password"
}

```

### `POST /api/v1/login`

- **Description**: Allows an existing user to log in and receive an authentication token.
- **Request Body (JSON)**:
```json
{
  "email": "user@example.com",
  "password": "your-password"
}
```


## URL Shortening Endpoints (require authentication)

### `POST /api/v1/urls`

- **Description**: Creates a short URL for an external domain.
- **Request Body (JSON)**:
```json
{
  "originalUrl": "https://google.com",
  "shortCode": "AaAaAB" // Optional, if user wants to define a custom short URL
}
```
  
- **Response (JSON)**:
```json
{
  "originalUrl": "https://google.com",
  "shortCode": "AaAaAB"
}
```

**Notes**:
- `originalUrl`: The URL to be shortened.
- `shortCode`:  short URL code. If not provided in the body, a random code will be generated.

---

## URL Management Endpoints (require authentication)

- Check statistics
- List all urls (all, active, expired)
- Edit
- Delete

### `GET /api/v1/urls/{id}`

- **Description**: Retrieves details of a specific short URL, including its click count. 
- **Response (JSON)**:
```json
{
  "originalUrl": "https://google.com",
  "shortCode": "AaAaAB",
  "clickCount": 100
}
```

**Notes**:
- `id`: The unique identifier for the short URL.

### `GET /api/v1/urls`
### `GET /api/v1/urls?page=0&size=10`

- **Description**: Retrieves a list of all short URLs associated with the authenticated user. Pagination is supported.
- **Query Parameters**:
    - `page`: Page number for pagination (optional, default 0).
    - `size`: Number of items per page (optional, default 10).
- **Response (JSON)**:
```json
[
  {
    "originalUrl": "https://google.com",
    "shortCode": "AaAaAB"
  },
  {
    "originalUrl": "https://example.com",
    "shortCode": "BbBbCD"
  }
]
```
### `GET /api/v1/urls?show=all //active or expired`

- **Description**: Retrieves a list of short URLs with a filter on their status:
- `all`: All URLs (active and expired).
- `active`: Only active URLs.
- `expired`: Only expired URLs.
- **Query Parameters**:
- `show`: Specifies the filter (`all`, `active`, or `expired`).
- **Response (JSON)**:

```json
[
  {
    "originalUrl": "https://google.com",
    "shortCode": "AaAaAB",
    "status": "active"
  },
  {
    "originalUrl": "https://expired.com",
    "shortCode": "BbBbCD",
    "status": "expired"
  }
]
```

### `PUT /api/v1/urls/{id}`

- **Description**: Allows the authenticated user to update:
1) the target URL
2) the short code of an existing short URL.
- **Request Body (JSON)**:
```json
{
  "originalUrl": "https://new-url.com",
  "shortCode": "BbBbBA"
}
```
- **Response (JSON)**:
```json
{
  "originalUrl": "https://new-url.com",
  "shortCode": "BbBbBA"
}
```

### `DELETE /api/v1/urls/{id}`

- **Description**: Deletes a short URL. Authentication is required.
- **Response**:
- **Status Code 204**: No content, indicating successful deletion.
- **Status Code 404**: If the short URL with the provided `id` does not exist.

---

## URL Redirection Endpoint (doesn't require authentication)

### `GET /s/{shortCode}`

- **Description**: Redirects the user to the original URL of a short URL using an HTTP 301 or 302 redirect.
- **Path Parameter**:
- `{shortCode}`: The short URL identifier.
- **Response**:
- The user will be redirected to the original URL associated with the short URL.

---

## Error Handling

- **404 Not Found**: Resource not found (e.g., non-existent short URL or URL ID).
- **401 Unauthorized**: User is not authenticated.
- **400 Bad Request**: Invalid request data or missing required parameters.
- **410 Gone**: No longer available - if shortCode expired
- **500 Internal Server Error**: Generic error for unexpected server issues.

---
