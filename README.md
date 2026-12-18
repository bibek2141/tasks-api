# Tasks API

ASP.NET Core REST API with EF Core and Neon Postgres, deployed to
Azure App Service with GitHub Actions CI/CD on every push.

**Live:** https://bibek-tasks-api-gvb4gag7bgeudwfm.westus3-01.azurewebsites.net/api/tasks

## Endpoints

- `GET /api/tasks` — list all tasks
- `GET /api/tasks/{id}` — get one task
- `POST /api/tasks` — create task
- `PUT /api/tasks/{id}` — update task
- `DELETE /api/tasks/{id}` — delete task

## Run with Docker

​```bash
git clone 
cd tasks-api
docker build -t tasks-api .
docker run -p 8080:8080 -e ConnectionStrings__Default="<your-connection-string>" tasks-api
​```

## Tech

C# · .NET 10 · EF Core · Neon Postgres · Azure App Service · GitHub Actions · Docker
