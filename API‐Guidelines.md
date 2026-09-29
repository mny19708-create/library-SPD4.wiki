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
### 4. បង្កើតទំព័រ `_Sidebar` សម្រាប់ Navigation លើ Wiki

បង្កើតទំព័រមួយក្នុង Wiki ដាក់ឈ្មោះថា **`_Sidebar`** ហើយ Paste ខ្លឹមសារនេះចូល៖

```markdown
### 📚 Library Documentation

- **[[Home]]**
- **[[Overview]]**
- **[[Architecture]]**
- **[[API-Guidelines]]**