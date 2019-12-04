**EF Core Code First Approach**

here some steps to complete fully.

1. Clone the source
2.  >dotnet restore
3.  >dotnet build
4. Migration 
     go to Persistence folder then use CLI command to create migrations
     *  >dotnet ef migrations add mg_dec4 -s ..\Startup\
     *  >dotnet ef database update -s ..\Startup\
5. If everything went well, check the configured data source