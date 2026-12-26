# syntax=docker/dockerfile:1

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY ["RedGrape.sln", "./"]
COPY ["RedGrape.Rest/RedGrape.Rest.csproj", "RedGrape.Rest/"]
COPY ["RedGrape.Application/RedGrape.Application.csproj", "RedGrape.Application/"]
COPY ["RedGrape.Domain/RedGrape.Domain.csproj", "RedGrape.Domain/"]
COPY ["Infrastructure/RedGrape.DB/RedGrape.DB.csproj", "Infrastructure/RedGrape.DB/"]

RUN dotnet restore "RedGrape.sln"

COPY . .
WORKDIR /src/RedGrape.Rest
RUN dotnet publish "RedGrape.Rest.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "RedGrape.Rest.dll"]
