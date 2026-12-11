# PollApp

Веб-приложение для создания опросов и голосования по ссылке. Позволяет добавить варианты ответа, поделиться опросом и посмотреть результаты: количество голосов и процент по каждому варианту.

## Стек

C#, .NET 7, ASP.NET Core MVC, Entity Framework Core, SQL Server, Razor, JavaScript, Prometheus, xUnit.

## Запуск

Нужны .NET 7 SDK и SQL Server. По умолчанию используется SQL Server LocalDB.

Строка подключения задаётся в `devops/appsettings.json`, параметр `ConnectionStrings:Default`.

```sh
git clone https://github.com/Fencerror/PollApp.git
cd PollApp
dotnet run --project devops/devops.csproj --launch-profile http
```

Открыть http://localhost:5086.

Миграции базы данных применяются автоматически при запуске.

## Тесты

```sh
dotnet test
```
