NeuroRisk – Cloud-Deployed Mental Health Risk Detection System


📌 Overview:

NeuroRisk is a full-stack web application designed for adaptive mental health risk detection.

The system consists of:

Frontend: React (Vite build)

Backend: FastAPI (served via Gunicorn)

Database: AWS RDS (PostgreSQL)

Web Server / Reverse Proxy: Nginx

Infrastructure: AWS EC2 + Private RDS

This project demonstrates real-world cloud deployment, backend integration, and infrastructure debugging under production-like constraints.



🏗 Architecture:

High-Level Flow::

User (Browser)
        ↓
Nginx (Port 80)
        ↓
React Static Build (dist/)
        ↓
FastAPI (Gunicorn, Port 8000)
        ↓
AWS RDS PostgreSQL (Private)

Infrastructure Components

EC2 Instance (Ubuntu)

Hosts Nginx

Runs FastAPI via Gunicorn

Connects to RDS

RDS PostgreSQL

Private access (not publicly exposed)

Accessible only via EC2 Security Group

Security Groups

EC2 allows HTTP (80)

RDS allows PostgreSQL (5432) only from EC2 SG



🚀 Deployment Process:

1️⃣ Backend Deployment:

Created Python virtual environment
apt install python3 python3-venv postgresql-client

Installed node in EC2

Installed dependencies:
pip install -r requirements.txt
npm run dev

Configured environment variable:

DATABASE_URL=postgresql://user:password@rds-endpoint:5432/NeuroRisk?sslmode=require


Ran production server using:

gunicorn -k uvicorn.workers.UvicornWorker backend.main:app \
  --bind 0.0.0.0:8000 \
  --workers 2 \
  --daemon


2️⃣ Database Configuration (AWS RDS):

PostgreSQL instance created inside same VPC as EC2

Public access disabled

Inbound rule allowed only EC2 Security Group

SSL required for connections (sslmode=require)


3️⃣ Frontend Deployment:

Built React app:

npm run build

Served static files via Nginx

Configured API base URL:

VITE_API_URL=http://<EC2_PUBLIC_IP>


4️⃣ Nginx Configuration:

SPA Routing Fix

To prevent 404 errors on page reload:

location / {
    try_files $uri $uri/ /index.html;
}

change in /etc/nginx/sites-available/default

This ensures React Router handles client-side routing properly.

Reverse Proxy to Backend
location /risk/ {
    proxy_pass http://127.0.0.1:8000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}



🔥 Major Issues Faced & Solutions:

1️⃣ RDS Connection Timeout:

Cause: RDS Security Group did not allow EC2 SG
Fix: Added EC2 Security Group as inbound source on port 5432

2️⃣ SSL / pg_hba Errors:

Cause: AWS RDS requires encrypted connections
Fix: Added sslmode=require in DATABASE_URL

Why required?
RDS enforces encrypted connections via PostgreSQL configuration.

3️⃣ Password Authentication Failed:

Cause: Incorrect password / special characters not URL encoded
Fix: Reset password and properly encoded special characters

4️⃣ DATABASE_URL was None:

Cause: Environment variable not loaded in shell
Fix: Exported variable before starting Gunicorn

5️⃣ CORS Errors:

Cause: Frontend (port 5173) and backend (port 8000) are different origins
Fix: Added FastAPI CORS middleware:
Fastapi:
In main.py:

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://<EC2_PUBLIC_IP>:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

in frotend:
    BASE_URL = "http://<EC2_PUBLIC_IP>:8000";

6️⃣ React Reload 404 Error:

Cause: Nginx tried to resolve route as physical file
Fix: Added try_files rule to serve index.html



🔐 Security Considerations:

RDS is not publicly accessible

Database only reachable from EC2 SG

No credentials hardcoded in codebase

Environment variables used for secrets

SSL enforced for DB communication



📚 Key Learnings:

Security Groups operate at network layer

RDS requires SSL unless explicitly configured otherwise

CORS is enforced by browsers, not servers

SPA applications require special Nginx routing

Production servers (Gunicorn) must be restarted after config changes

Environment variables must exist before application startup