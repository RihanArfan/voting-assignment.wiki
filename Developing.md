# Database

## Create migration

```sh
dotnet ef migrations add InitialCreate --project Data --startup-project Web
```

## Running migrations

```sh
dotnet ef database update --startup-project Web
```