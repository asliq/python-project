# Deployment Guide

This guide covers deploying the Event Processing Platform to production.

## Prerequisites

- Docker and Docker Compose
- PostgreSQL 14+ database
- Redis 7+ instance
- Domain name (optional, for production)

## Environment Variables

Create a `.env` file with the following variables:

```bash
# Database
DATABASE_URL=postgresql+asyncpg://user:password@host:5432/dbname
DATABASE_SYNC_URL=postgresql://user:password@host:5432/dbname

# Redis
REDIS_URL=redis://host:6379/0

# Celery
CELERY_BROKER_URL=redis://host:6379/1
CELERY_RESULT_BACKEND=redis://host:6379/2

# Security (IMPORTANT: Change in production!)
SECRET_KEY=your-very-secure-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Application
APP_NAME=Event Processing Platform
DEBUG=False
LOG_LEVEL=INFO
```

## Docker Deployment

### Development

```bash
docker-compose up -d
```

### Production

1. Update `docker-compose.yml` with production settings
2. Set `DEBUG=False` in environment
3. Use strong `SECRET_KEY`
4. Configure proper CORS origins
5. Set up SSL/TLS certificates

## Database Migrations

Run migrations before starting the application:

```bash
alembic upgrade head
```

## Monitoring

- Prometheus metrics available at `/metrics`
- Health check endpoint: `/health`
- Logs are structured JSON format

## Scaling

- API: Scale horizontally with load balancer
- Celery Workers: Add more worker instances
- Database: Use connection pooling
- Redis: Configure Redis Cluster for high availability

## Security Checklist

- [ ] Change default `SECRET_KEY`
- [ ] Configure CORS properly
- [ ] Use HTTPS in production
- [ ] Set up firewall rules
- [ ] Enable database SSL
- [ ] Regular security updates
- [ ] Monitor for vulnerabilities

## Backup

- Database: Regular PostgreSQL backups
- Redis: Persistence enabled
- Configuration: Version controlled

## Troubleshooting

- Check logs: `docker-compose logs -f`
- Verify database connection
- Check Redis connectivity
- Monitor resource usage

