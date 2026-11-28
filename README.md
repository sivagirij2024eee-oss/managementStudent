# managementStudent

## Database configuration

The application connects to PostgreSQL at `jdbc:postgresql://localhost:5432/Learning`
using the `postgres` username. Set the `DB_PASSWORD` environment variable before
starting the application.

In PowerShell:

```powershell
$env:DB_PASSWORD = "your-postgres-password"
.\mvnw.cmd spring-boot:run
```
