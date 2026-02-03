# PrimeTrade.AI — Backend Developer Intern Task

**Anshul Palarpwar** • Final Year B.Tech CSE • RCOEM Nagpur • Feb 2026

## Live Demo
**Backend API**:https://backendinterntask-k86q.onrender.com 
**Swagger Docs**:https://backendinterntask-k86q.onrender.com/docs
(Free tier note: Initial request may take 30–90 seconds to wake the instance)
**Frontend UI**:https://cool-moxie-aa646f.netlify.app/

## Features Implemented
- JWT Authentication with bcrypt hashing
- Role-based access (user/admin)
- Full CRUD on Tasks with ownership
- Admin endpoint `/admin/users`
- Swagger UI + Redoc
- CORS enabled
- Proper error handling & validation
- Clean project structure

## Tech Stack
FastAPI • SQLAlchemy • SQLite • PyJWT • passlib • bcrypt==4.0.1

## Scalability Notes
- Ready for PostgreSQL + Alembic migrations
- Add Redis for task list caching
- Horizontal scaling via Docker + Kubernetes
- Rate limiting & logging ready

**Note**: Used `bcrypt==4.0.1` for compatibility with passlib (known issue with 4.1+)

Built & tested in <3 hours — ready for production scaling.
