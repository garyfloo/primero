FROM mcr.microsoft.com/dotnet/sdk:3.1 AS build
WORKDIR /src
COPY AngularDotNetProject.sln ./
COPY AngularDotNetProject/AngularDotNetProject.API.csproj AngularDotNetProject/
COPY AngularDotNetProject.Domain/AngularDotNetProject.Domain.csproj AngularDotNetProject.Domain/
COPY AngularDotNetProject.Repository/AngularDotNetProject.Repository.csproj AngularDotNetProject.Repository/
RUN dotnet restore AngularDotNetProject/AngularDotNetProject.API.csproj
COPY . .
RUN dotnet publish AngularDotNetProject/AngularDotNetProject.API.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:3.1 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_ENVIRONMENT=Production
EXPOSE 5002
ENTRYPOINT ["dotnet", "AngularDotNetProject.API.dll"]
