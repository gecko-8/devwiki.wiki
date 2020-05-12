# Entity Framework

## Add Migration
```Add-Migration <Migration Name> -Context ApplicationDbContext -StartupProject <Project Name>.Api```

## Revert Migration (rollback database)
```Update-Database <Last Good Migration Name> -Context ApplicationDbContext -StartupProject <Project Name>.Api```

## Remove Migration
```Remove-Migration -Context ApplicationDbContext -StartupProject <Project Name>.Api```

## Update Database (apply current migrations)
```Update-Database -Context ApplicationDbContext -StartupProject <Project Name>.Api```
