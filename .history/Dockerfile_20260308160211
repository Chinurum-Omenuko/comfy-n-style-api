# Build stage
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /app

# copy solution
COPY *.sln .

# copy project files
COPY src ./src

# restore dependencies
RUN dotnet restore

# publish application
RUN dotnet publish src/API/API.csproj -c Release -o /publish

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app

COPY --from=build /publish .

EXPOSE 8080

ENTRYPOINT ["dotnet", "API.dll"]