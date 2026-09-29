# API Guidelines & Standards

## 🌐 Base URL Format
`https://api.library.domain/v1`

## 🔑 Authentication
All protected routes require a Bearer JWT Token in headers:
`Authorization: Bearer <jwt_token>`

## 📩 Response Structure
```json
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully"
}