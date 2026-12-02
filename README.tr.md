<div align="center">

# TeknokentStajTakip

### Uçtan Uca Kurumsal Stajyer Yönetim ve Takip Platformu

[🇬🇧 English](README.md) | 🇹🇷 **Türkçe**

[![Durum](https://img.shields.io/badge/Kaynak_Kod-Private-1f2937?style=for-the-badge&logo=github)](https://github.com/MEmretoprak)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Flutter](https://img.shields.io/badge/Flutter-%C3%87apraz_Platform-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-EF_Core_10-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![SignalR](https://img.shields.io/badge/SignalR-Ger%C3%A7ek_Zamanl%C4%B1-2EA8D3?style=for-the-badge)](https://learn.microsoft.com/aspnet/core/signalr/)

</div>

---

> [!NOTE]
> **Vitrin (Showcase) Reposu:** **TeknokentStajTakip** projesinin kaynak kodları gizli (private) bir repoda barındırılmaktadır. Bu herkese açık repo; projenin mimarisini, özelliklerini, API yapısını ve teknoloji yığınını belgeleyen teknik bir vitrin olarak hazırlanmıştır.

---

## Proje Özeti

**TeknokentStajTakip**, kurum ve teknokent bünyesindeki **Yöneticiler (Admin)**, **Mentorler** ve **Stajyerler (Öğrenciler)** arasındaki günlük süreçleri dijitalleştirmek amacıyla geliştirilmiş uçtan uca bir stajyer yönetim ve takip platformudur.

Platform; hem kapsamlı bir **Razor Pages / MVC Web Uygulaması** hem de **JWT korumalı REST API + SignalR Hub** sunan **ASP.NET Core 10** arka ucunu, tam senkronize çalışan **Flutter** çapraz platform mobil istemcisiyle birleştirir. Görev atama, dosya teslimi, takvim takibi, performans değerlendirme, rozet sistemi ve anlık mesajlaşma süreçlerinin tamamı web ve mobilde eşzamanlı yürütülür.

---

## Temel Özellikler

### Rol Bazlı Deneyim

#### Yönetici (Admin) Paneli
- **Merkezi Dashboard ve İstatistikler:** Kayıt istatistikleri, aktif/pasif stajyer takibi ve program metrikleri.
- **Başvuru Onay Süreci:** Bekleyen stajyer başvurularını inceleme, onaylama veya reddetme.
- **Kurum ve Program Yönetimi:** Stajyer, mentor/personel, departman, ünvan, staj dönemi ve duyuru yönetimi.
- **Değerlendirme ve Oyunlaştırma:** Başarı rozeti yönetimi, liderlik tablosu (Leaderboard) ve PDF dışa aktarımı destekli stajyer değerlendirmeleri.

#### Mentor Paneli
- **Dinamik Mentor Dashboard'u:** Atanan stajyer sayısı ve onay bekleyen teslimlerin anlık özeti.
- **Görev Atama (`WorkItem`):** Başlangıç/bitiş tarihi, açıklama, kategori ve yetenek etiketleriyle stajyerlere görev atama.
- **İnceleme, Puanlama ve Revizyon:** Yüklenen teslim dosyalarını kontrol etme, **1–100 arası puanla** onaylama veya geri bildirim notuyla revizyon isteme.
- **Görev Arşivi ve Canlı Sohbet:** Geçmiş görev kayıtlarını takip etme ve stajyerlerle gerçek zamanlı iletişim kurma.

#### Stajyer (Öğrenci) Paneli
- **Kişisel Dashboard ve Analitik:** Aktif/tamamlanan görevler, yetenek profili ve ilerleme grafikleri.
- **Dosyalı Görev Teslimi:** Görev kanıt dosyalarını (`.pdf`, `.zip` vb.) web veya mobil üzerinden multipart dosya transferiyle yükleme.
- **Etkileşimli Takvim ve Günlük Notlar:** Staj takvimi, çalışma günleri ve günlük notların yönetimi.
- **Rozet ve Eşleştirme Sistemi:** `BadgeEvaluationService` ile otomatik kazanılan başarı rozetleri ve yetenek odaklı görev önerileri.
- **Gerçek Zamanlı Mesajlaşma:** SignalR destekli anlık sohbet ve çevrimiçi durum (online presence) bildirimi.

---

## Sistem Mimarisi

Arka uç; sunum, REST/WebSocket giriş noktaları, iş mantığı servisleri ve repository tabanlı veri erişim katmanlarını ayıran temiz, katmanlı bir mimari izler. Web arayüzü ve Flutter mobil uygulaması aynı ASP.NET Core altyapısı üzerinden senkronize çalışır.

```mermaid
flowchart TD
    Web["Web İstemcisi (Razor Pages / MVC + Bootstrap 5)"]
    Mobile["Mobil İstemci (Flutter / Dart + Provider)"]

    subgraph Backend["ASP.NET Core 10 Arka Ucu"]
        API["REST API Controller Katmanı (JWT Bearer Auth)"]
        Hub["SignalR ChatHub (Anlık Sohbet ve Çevrimiçi Durum)"]
        Middleware["Global Exception Middleware ve Serilog"]
        Handlers["Handler ve İş Mantığı Servis Katmanı"]
        Repos["Generic ve Domain Repository Katmanı (EF Core 10)"]
        Worker["Arka Plan Servisi (MessageCleanupWorker)"]
    end

    DB[("SQL Server Veritabanı")]
    Files[("Teslim Dosyası Depolama")]

    Web --> Handlers
    Web <--> Hub
    Mobile -->|HTTPS / JSON| API
    Mobile <-->|WebSockets| Hub
    API --> Middleware --> Handlers
    Hub --> Handlers
    Handlers --> Repos --> DB
    Handlers --> Files
    Worker --> Repos
```

---

## REST API ve Gerçek Zamanlı İletişim Yüzeyi

Mobil istemci, **JWT Bearer Authentication** ile korunan rol bazlı REST uç noktalarını ve kalıcı **SignalR** bağlantısını kullanır:

| Uç Nokta Grubu | Sorumluluk | Yetkili Roller |
| :--- | :--- | :--- |
| `/api/auth` | JWT kimlik doğrulama ve token üretimi | Herkese Açık |
| `/api/admin` | Dashboard istatistikleri, başvuru onay/ret, stajyer ve mentor yönetimi | `Admin` |
| `/api/mentor` | Mentor özeti, bağlı stajyerler, görev atama, puanlı onay ve revizyon akışları | `Mentor` |
| `/api/student` | Stajyer profili, kişisel dashboard, atanmış mentor bilgisi | `Student`, Giriş Yapmış |
| `/api/workitem` | Aktif/tamamlanan görevler, kategoriler, görev oluşturma ve dosyalı teslim | `Student`, `Mentor`, `Admin` |
| `/api/calendar` | Tarih aralığına göre takvim ve staj etkinlikleri | `Student` |
| `/api/badges` | Kazanılan başarı rozetleri | `Student` |
| `/api/chat` & `ChatHub` | Mesaj geçmişi, kişi listesi, canlı mesajlaşma ve çevrimiçi durum takibi | Giriş Yapmış |

---

## Flutter Mobil Uygulama Modülleri

Senkronize Flutter istemcisi (`stajyertakip_flutter`) her üç rol için özel ekranlar içerir:

- **Kimlik Doğrulama:** Giriş ve kayıt ekranları, `shared_preferences` ile güvenli oturum/token saklama.
- **Stajyer Akışı:** Stajyer Dashboard'u, Görev Listesi ve `file_picker` ile dosya teslimi.
- **Mentor Akışı:** Mentor Dashboard'u, Atanan Stajyerler, Onay Bekleyen Görevler ve Görev Atama ekranı.
- **Yönetici Akışı:** Admin Dashboard'u, Bekleyen Onaylar, Stajyer ve Mentor listeleri.
- **Canlı Sohbet:** `signalr_netcore` tabanlı sohbet listesi ve anlık mesajlaşma ekranı.

---

## Teknoloji Yığını

| Katman | Teknolojiler |
| :--- | :--- |
| **Backend Çatısı** | C#, ASP.NET Core 10.0 (Web API, Razor Pages, MVC) |
| **Veritabanı & ORM** | SQL Server, Entity Framework Core 10 (Code-First Migrations), Repository Pattern |
| **Kimlik Doğrulama & Güvenlik** | ASP.NET Core Identity, JWT Bearer Authentication, Rol Bazlı Yetkilendirme |
| **Gerçek Zamanlı & Arka Plan** | ASP.NET Core SignalR (`ChatHub`), Hosted Background Services |
| **Araçlar & Gözlemlenebilirlik** | AutoMapper 16.2, Serilog (Yapılandırılmış Dosya Loglama), Global Exception Middleware |
| **Web Arayüzü** | Bootstrap 5.3, Modüler CSS/JS, FullCalendar.js, SweetAlert2, html2pdf.js |
| **Mobil İstemci** | Flutter, Dart 3.13, Provider, `http`, `signalr_netcore`, `shared_preferences`, `file_picker` |

---

## İletişim ve Demo

Teknik detaylar veya canlı demo için [GitHub (@MEmretoprak)](https://github.com/MEmretoprak) üzerinden iletişime geçebilirsiniz.
