# PostgreSQL Database Configuration for BiteFlow

## Database Details
- **Service ID**: `dpg-d32h9q3uibrs739rargg-a`
- **Database Name**: `biteflow-database`
- **PostgreSQL Version**: 17
- **Region**: Oregon (US West)
- **Storage**: 1 GB (Free tier)
- **Expiry**: October 13, 2025 (upgrade to paid plan to keep)

## Connection Information
You'll find these details in your Render PostgreSQL dashboard:

- **Hostname**: (Internal hostname for Render services)
- **Port**: (Usually 5432)
- **Database**: (Database name)
- **Username**: (Database username)
- **Password**: (Database password)
- **Internal Database URL**: (For Render services)
- **External Database URL**: (For external connections)

## Environment Variables for Spring Boot Services

When deploying your services individually, use these environment variables:

### Required for all Java services that use database:

```bash
# Database Connection
SPRING_DATASOURCE_URL=postgresql://[hostname]:[port]/[database]
SPRING_DATASOURCE_USERNAME=[username]
SPRING_DATASOURCE_PASSWORD=[password]
SPRING_DATASOURCE_DRIVER_CLASS_NAME=org.postgresql.Driver

# JPA/Hibernate Configuration
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.PostgreSQLDialect
SPRING_JPA_HIBERNATE_DDL_AUTO=update
SPRING_JPA_SHOW_SQL=false
SPRING_JPA_PROPERTIES_HIBERNATE_FORMAT_SQL=false

# Connection Pool (Optional but recommended)
SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE=10
SPRING_DATASOURCE_HIKARI_MINIMUM_IDLE=5
```

## Services that need database connection:
- ✅ User Service (port 8081)
- ✅ Restaurant Service (port 8082) 
- ✅ Payment Service (port 8083)
- ✅ Delivery Service (port 8084)
- ❌ API Gateway (no direct DB access)
- ❌ AI Service (uses file storage)

## Maven Dependencies Required

Make sure your `pom.xml` files include PostgreSQL driver:

```xml
<!-- PostgreSQL Driver -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

## Database Schema Management

Your Spring Boot services will automatically create tables using JPA/Hibernate with `ddl-auto=update`. 

For production, consider:
1. Setting `ddl-auto=validate` 
2. Using Flyway or Liquibase for schema migrations
3. Creating separate databases for each service (microservices best practice)

## Connecting from Local Development

Use the **External Database URL** from your Render dashboard for local testing:

```properties
# application-dev.properties
spring.datasource.url=postgresql://[external-hostname]:[port]/[database]
spring.datasource.username=[username]
spring.datasource.password=[password]
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
```

## Security Notes

1. **IP Access Control**: Your database allows 1 IP range from outside Render's network
2. **SSL**: Always use SSL connections in production
3. **Credentials**: Never commit database credentials to Git
4. **Environment Variables**: Use Render's environment variable system

## Monitoring & Maintenance

- **Storage Usage**: Currently 1.7% of 1 GB used
- **Backup**: Render handles automated backups
- **Scaling**: Upgrade to paid plan for more storage/performance
- **High Availability**: Available with Pro instances

## Troubleshooting

### Common Connection Issues:
1. **Connection Timeout**: Check if service is in same region
2. **Authentication Failed**: Verify username/password
3. **Database Not Found**: Ensure database name is correct
4. **SSL Issues**: Add `?sslmode=require` to connection string

### Render-Specific:
- Services within Render can use internal hostname
- External connections need external hostname
- Free tier has connection limits
