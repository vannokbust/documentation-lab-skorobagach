# Приклад технічної документації (API Overview) — CinePulse

Нижче наведено демонстраційний приклад роботи з API для отримання списку фільмів/серіалів та додавання огляду.

## 1. Отримати список фільмів і серіалів (`GET`)

* **Endpoint:** `GET /api/titles`

### Приклад запиту
```http
GET /api/titles?type=movie HTTP/1.1
Host: cinepulse.example.com
