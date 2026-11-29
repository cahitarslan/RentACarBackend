[English](README.md) | **Türkçe**

<p align="center">
  <img src="docs/assets/banner.tr.png" alt="Araç kiralama backend: bir araç kiralama işi için katmanlı bir ASP.NET Core Web API." width="100%">
</p>

<p align="center">
  <img alt="Öğrenme arşivi" src="https://img.shields.io/badge/durum-%C3%B6%C4%9Frenme%20ar%C5%9Fivi-2f5bd3?labelColor=1f2937">
  <img alt=".NET Core 3.1" src="https://img.shields.io/badge/.NET%20Core-3.1-2f5bd3?labelColor=1f2937&logo=dotnet&logoColor=white">
  <img alt="2022" src="https://img.shields.io/badge/y%C4%B1l-2022-2f5bd3?labelColor=1f2937">
</p>

# Araç kiralama backend

> **Öğrenme arşivi.** Bunu 2022 yılında öğrenirken yazdım. Kayıt olarak duruyor ve salt okunur: bakımı yapılmıyor, üretimde kullanmak için değil.

Bir araç kiralama işi için katmanlı bir ASP.NET Core Web API: markalar, renkler, görselli araçlar, müşteriler, kiralamalar ve JWT ile giriş yapan kullanıcılar. Aralık 2021 ve Ocak 2022'de yazıldı. Ortak işler (doğrulama, önbellek, transaction, performans logu) Autofac interceptor'ları olduğu için iş metotları kısa kalıyor.

## Yapı

```mermaid
flowchart TB
    api[WebAPI<br>controllers] --> biz[Business<br>managers, validation]
    biz --> dal[DataAccess<br>EF Core, SQL Server]
    dal --> ent[Entities]
    biz -. aspects .-> core[Core<br>Autofac interceptors, JWT, results]
    dal -.-> core
```

## İçinde ne var

| Proje | Görevi |
|---|---|
| `Entities` | `Brand`, `Car`, `Color`, `Customer`, `Image`, `Rental` ve DTO'lar |
| `DataAccess` | SQL Server için EF Core context ve repository'ler |
| `Business` | Manager'lar, FluentValidation kuralları, iş kuralları |
| `Core` | Aspect'ler (doğrulama, önbellek, transaction, performans), JWT, hash, sonuç tipleri |
| `WebAPI` | Auth, marka, araç, renk, müşteri, görsel, kiralama ve kullanıcı controller'ları |
| `ConsoleUI` | Manager'ları denemek için küçük bir konsol |

## Çalıştırmak

SQL Server gerekiyor; bağlantı cümlesini `DataAccess` içinde ayarlayıp `WebAPI` projesini çalıştır. Projeler desteği bitmiş .NET Core 3.1'i hedefliyor.

## Bugünkü işlerim

Bu repo nasıl öğrendiğimin bir kaydı, bugün nasıl yazdığımın değil. Güncel işler için [payment-core](https://github.com/cahitarslan/payment-core), [aldanma](https://github.com/cahitarslan/aldanma), [evrakci](https://github.com/cahitarslan/evrakci) ve [cahitarslan.com](https://cahitarslan.com).
