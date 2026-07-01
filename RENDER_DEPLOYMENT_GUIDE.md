# Render Deployment Guide

This guide provides the exact configuration needed to deploy your FastAPI regression model backend to Render.

## Build Command

```
pip install -r requirements.txt
```

## Start Command

```
uvicorn main:app --host 0.0.0.0 --port $PORT
```

## Environment Variables

### Required Environment Variables

- **PORT**: Automatically set by Render (do not set manually)
- **PYTHON_VERSION**: `3.11.0` (recommended, matches your local environment)

### Optional Environment Variables

- **ALLOWED_ORIGINS**: Comma-separated list of allowed CORS origins
  - Default: `http://localhost:3000`
  - For production frontend: `https://your-frontend-domain.com`
  - Example: `https://your-frontend.com,https://another-domain.com`

## Directory Structure

Your deployment should point to the `backend` directory as the root, which contains:
- `main.py` - Entry point with production-ready server configuration
- `api/main.py` - FastAPI application with regression model
- `requirements.txt` - Production dependencies
- `ethical_discount_model_v1.joblib` - Trained regression model

## Key Production Features

✅ **Host Binding**: Server binds to `0.0.0.0` for external access
✅ **Dynamic Port**: Uses `$PORT` environment variable from Render
✅ **CORS Configuration**: Configurable via `ALLOWED_ORIGINS` environment variable
✅ **Model Loading**: Robust path resolution for model file
✅ **Dependencies**: Clean, production-ready requirements.txt

## Testing the Deployment

After deployment, test your API with:

```bash
curl -X POST https://your-app.onrender.com/predict \
  -H "Content-Type: application/json" \
  -d '{
    "distance_miles": 10,
    "loyalty_index": 5,
    "attendance_rate": 0.85,
    "scarcity": 0.3
  }'
```

Expected response:
```json
{
  "raw_model_output": 0.4701,
  "final_discount": 0.4701,
  "audit_trail": "PASS: Clean calculation within normal operational parameters."
}
```

## Troubleshooting

### Model Loading Issues
If the model fails to load, ensure `ethical_discount_model_v1.joblib` is in the same directory as `main.py`.

### CORS Errors
Set the `ALLOWED_ORIGINS` environment variable to match your frontend domain.

### Port Binding Issues
The start command uses `$PORT` which Render automatically provides. Do not hardcode port numbers.
