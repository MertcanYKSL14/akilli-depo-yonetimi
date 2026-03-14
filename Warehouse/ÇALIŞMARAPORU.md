# ÇALIŞMA RAPORU

## Ne Yapıldı

Akıllı Depo Yönetimi sistemi sıfırdan geliştirildi. Sistem;
- Ürün tanımlama
- Depoya ürün girişi (stok hareketi)
- Depodan ürün çıkışı (stok hareketi)
- Depo ve raf yönetimi işlemlerini desteklemektedir.

## Kullanılan Teknolojiler


-- Backend = ASP.NET Core Web API = .NET 9.0 
-- ORM = Entity Framework Core = 9.0.13 
-- Veritabanı = MS SQL Server = LocalDB 
-- Frontend = React + TypeScript = 18.x 
-- UI Kütüphanesi  Material UI (MUI) = 5.x
-- HTTP İstemci = Axios = 1.x 

## Mimari Kararlar

**Katmanlı Mimari** Controller → Manager → Repository → Entity yapısı kullanıldı.
- Controller: HTTP endpoint'leri
- Manager: İş mantığı ve validasyon
- Repository: EF Core veritabanı işlemleri
- Entity: Veritabanı modelleri

**Entity Tasarımı:**
- Product: Ürün bilgileri
- Warehouse: Depo bilgileri
- Shelf: Raf bilgileri (depoya bağlı)
- StockMovement: Stok giriş/çıkış hareketleri

**Multi-Tenant:** Her entity'de CompanyId alanı bulunmakta, tüm sorgular CompanyId bazlı filtrelenmektedir.

**Soft Delete:** Silme işlemleri IsDeleted=true yapılarak gerçekleştirilmektedir, veriler fiziksel olarak silinmemektedir.

**Server-Side Pagination:** Tüm listeleme endpoint'lerinde Skip/Take ile sayfalama yapılmakta, toplam kayıt sayısı ve sayfa bilgisi döndürülmektedir.

## Karşılaşılan Sorunlar ve Çözümler

1. **JSON Döngüsel Referans Hatası:** Shelf → Warehouse → Shelves döngüsü JSON serializasyonunda hata verdi. `ReferenceHandler.IgnoreCycles` eklenerek çözüldü.

2. **MUI Grid Uyumsuzluğu:** MUI v5'te `Grid size={}` syntax'ı desteklenmiyordu. `Stack` ve `Box` bileşenlerine geçilerek çözüldü.

3. **Swashbuckle Paket Uyumsuzluğu:** .NET 9 ile Swashbuckle paket versiyonu uyuşmazlığı yaşandı. Swashbuckle 6.5.0 kurularak çözüldü.

## Yapay Zeka Kullanımı

Bu projede geliştirme sürecinde belirli ölçüde yapay zeka araçlarından yararlanılmıştır.

Yapay zeka aşağıdaki alanlarda yardımcı olmak için kullanılmıştır:
- Bazı tekrar eden kod bloklarının (boilerplate) hızlandırılmasında
- Karşılaşılan hataların tespiti sırasında öneri almak için
- Dokümantasyon yazımında

Projede mimari tasarım kararları, entity ilişkileri,
iş mantığı, validasyonlar, frontend tasarımı ve hata çözümleri
geliştirici tarafından yazılmış ve uygulanmıştır.
