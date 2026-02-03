# DBA Raporlama (Laravel)

> This project was developed at a previous company.  
> Due to confidentiality and company policies, the source code cannot be shared.  
> This document explains the system architecture, features, and my technical contributions.

---


## Project Overview
DBA Reporting is a web-based accounting and financial reporting application built with Laravel.  
The system dynamically connects to company-specific databases and executes predefined SQL queries to generate real-time financial reports.  
Users can filter data by date ranges, view results in interactive tables, and export reports in multiple formats.

## Purpose
The application centralizes financial data access and allows accounting teams to:
- Run categorized reports quickly
- Analyze large datasets efficiently
- Export reports for external use
- Manage multiple companies from a single interface

## Core Features
- Multi-tenant database architecture (company-based dynamic connections)
- Dynamic SQL-based report engine
- Date range filtering
- Role & permission-based access control
- Interactive DataTables (sorting, filtering, column visibility)
- Export options: Excel / CSV / PDF
- Secure encrypted database credentials
- Error handling and user notifications

## Tech Stack
- Laravel 12
- PHP 8.2
- Livewire 3
- MSSQL (sqlsrv)
- Yajra DataTables + Buttons
- Vite

## Project Highlights
- Optimized application performance by improving database queries and reducing unnecessary requests.
- Detected, debugged, and fixed runtime and logic errors to increase system stability.
- Developed and integrated new financial reports using dynamic SQL queries based on business needs.
- Refactored backend code to improve maintainability and readability.
- Contributed to a multi-tenant architecture that dynamically connects users to their company databases.
- Improved data loading, filtering, and export processes for a smoother user experience.

## My Responsibilities
- Performance optimization
- Bug fixing and debugging
- Adding new reports and queries
- Backend logic improvements
- System reliability enhancements

---


## Proje Özeti
DBA Raporlama, Laravel ile geliştirilmiş web tabanlı bir muhasebe ve finansal raporlama uygulamasıdır.  
Sistem, firma bazlı veritabanlarına dinamik olarak bağlanarak tanımlı SQL sorgularını çalıştırır ve finansal raporları gerçek zamanlı üretir.  
Kullanıcılar verileri tarih aralığına göre filtreleyebilir, tabloda görüntüleyebilir ve farklı formatlarda dışa aktarabilir.

## Amaç
Uygulama, muhasebe ekiplerinin:
- Raporlara hızlı erişmesini
- Büyük veri setlerini kolay analiz etmesini
- Raporları dışa aktarmasını
- Birden fazla firmayı tek panelden yönetmesini sağlar

## Temel Özellikler
- Firma bazlı dinamik veritabanı bağlantısı (multi-tenant mimari)
- Dinamik SQL tabanlı rapor motoru
- Tarih aralığı filtreleme
- Rol ve yetki bazlı erişim kontrolü
- Gelişmiş tablo arayüzü (sıralama, filtreleme, kolon gizleme)
- Excel / CSV / PDF dışa aktarma
- Şifreli veritabanı bilgileri
- Hata yönetimi ve kullanıcı bildirimleri

## Kullanılan Teknolojiler
- Laravel 12
- PHP 8.2
- Livewire 3
- MSSQL (sqlsrv)
- Yajra DataTables + Buttons
- Vite

## Proje Katkıları / Öne Çıkan Çalışmalar
- Veritabanı sorgularını optimize ederek performansı artırdım.
- Çalışma zamanı ve mantıksal hataları tespit edip düzelterek sistemi daha kararlı hale getirdim.
- İş ihtiyaçlarına göre yeni finansal raporlar geliştirip entegre ettim.
- Backend kod yapısını düzenleyerek sürdürülebilirliği ve okunabilirliği artırdım.
- Dinamik firma bağlantısı kullanan çok kiracılı mimariye katkı sağladım.
- Veri yükleme, filtreleme ve dışa aktarma süreçlerini daha stabil hale getirdim.

## Sorumluluklarım
- Performans iyileştirmeleri
- Hata yakalama ve düzeltme
- Yeni rapor geliştirme
- Backend mantık geliştirmeleri
- Sistem güvenilirliğini artırma
