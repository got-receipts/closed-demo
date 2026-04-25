# BudHub Moved Notice

Small Flask app that shows a moved-site notice and cache-clearing instructions.

## Local Python

```powershell
python -m pip install -r requirements.txt
python app.py
```

Open `http://localhost:8080`.

## Docker

```powershell
docker build -t budhub-moved .
docker run -p 8080:8080 budhub-moved
```

Open `http://localhost:8080`.

## Railway

Railway can deploy this project from the included `Dockerfile` and
`railway.toml`. The container binds to Railway's `PORT` environment variable.
