**English** | [Türkçe](README.tr.md)

<p align="center">
  <img src="docs/assets/banner.png" alt="Rent a car backend: a layered ASP.NET Core Web API for a car rental business." width="100%">
</p>

<p align="center">
  <img alt="Learning archive" src="https://img.shields.io/badge/status-learning%20archive-2f5bd3?labelColor=1f2937">
  <img alt=".NET Core 3.1" src="https://img.shields.io/badge/.NET%20Core-3.1-2f5bd3?labelColor=1f2937&logo=dotnet&logoColor=white">
  <img alt="2022" src="https://img.shields.io/badge/year-2022-2f5bd3?labelColor=1f2937">
</p>

# Rent a car backend

> **Learning archive.** I wrote this while learning, in 2022. It is kept as a record and is read-only: not maintained and not meant for production use.

A layered ASP.NET Core Web API for a car rental business: brands, colours, cars with images, customers, rentals and users with JWT sign-in. Written in December 2021 and January 2022. Cross-cutting concerns (validation, caching, transactions, performance logging) are Autofac interceptors, so the business methods stay short.

## Structure

```mermaid
flowchart TB
    api[WebAPI<br>controllers] --> biz[Business<br>managers, validation]
    biz --> dal[DataAccess<br>EF Core, SQL Server]
    dal --> ent[Entities]
    biz -. aspects .-> core[Core<br>Autofac interceptors, JWT, results]
    dal -.-> core
```

## What's inside

| Project | Role |
|---|---|
| `Entities` | `Brand`, `Car`, `Color`, `Customer`, `Image`, `Rental` and DTOs |
| `DataAccess` | EF Core context and repositories for SQL Server |
| `Business` | Managers, FluentValidation rules, business rules |
| `Core` | Aspects (validation, caching, transaction, performance), JWT, hashing, result types |
| `WebAPI` | Controllers for auth, brands, cars, colours, customers, images, rentals, users |
| `ConsoleUI` | A small console for trying the managers |

## Running it

Needs SQL Server; set the connection string in `DataAccess` and run the `WebAPI` project. The projects target .NET Core 3.1, which is out of support.

## Where my work is now

This repository is a snapshot of how I learned, not how I build today. For current work see [payment-core](https://github.com/cahitarslan/payment-core), [aldanma](https://github.com/cahitarslan/aldanma), [evrakci](https://github.com/cahitarslan/evrakci) and [cahitarslan.com](https://cahitarslan.com).
