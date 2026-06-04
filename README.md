# TripWell ML Backend

Flask API untuk klasifikasi sentimen aksesibilitas wisata.

## Deploy ke Railway

1. Push folder ini ke GitHub repo tersendiri
2. Buka [railway.app](https://railway.app) → New Project → Deploy from GitHub
3. Railway otomatis deteksi `Procfile` dan `requirements.txt`
4. Setelah deploy, copy URL-nya (contoh: `https://tripwell-backend.up.railway.app`)
5. Masukkan URL itu ke environment variable frontend: `NEXT_PUBLIC_ML_API_URL`

## Endpoints

- `GET /health` — cek status server
- `POST /predict` — klasifikasi teks

### Contoh request `/predict`

```json
POST /predict
Content-Type: application/json

{ "text": "tempat ini sangat mudah diakses dengan kursi roda" }
```

### Contoh response

```json
{
  "label": "positif",
  "confidence": 0.92,
  "prediction": 1
}
```
