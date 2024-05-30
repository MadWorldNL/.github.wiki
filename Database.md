## Dotnet EF commands

Add new migration
```shell
dotnet ef migrations add {{MigrationName}} --project {{ProjectLocation}} -o {{MigrationsLocation}}
```

```shell
dotnet ef migrations add InitialCreate --project ../MadWorldNL.HomeFriend.Server.Infrastructure -o ../MadWorldNL.HomeFriend.Server.Infrastructure/Energy/Migrations
```