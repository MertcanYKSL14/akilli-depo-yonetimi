# Projeyi Çalıştırma Kılavuzu

## Gereksinimler

- .NET 9.0 SDK
- Node.js 18+
- MS SQL Server
- Visual Studio 2022

## 1. Veritabanı Kurulumu

MS SQL Server kurulu ve çalışır durumda olmalıdır.
Veritabanı migration ile otomatik oluşturulacağından
elle bir şey yapmanıza gerek yoktur.

## 2. Backend Kurulumu

1. `WarehouseAPI` klasörünü Visual Studio ile açın
2. `appsettings.json` dosyasında bağlantı dizesini kontrol edin:
```json
"ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=WarehouseDB;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

3. Package Manager Console'u açın (Tools → NuGet Package Manager → Package Manager Console)
4. Aşağıdaki komutu çalıştırın:
```
Update-Database
```

5. F5 ile projeyi başlatın
6. Tarayıcıda Swagger arayüzü açılacaktır:
```
https://localhost:7112/swagger
```

## 3. Frontend Kurulumu

1. Terminali açın
2. `warehouse-ui` klasörüne gidin:
```bash
cd warehouse-ui
```

3. Bağımlılıkları yükleyin:
```bash
npm install
```

4. Projeyi başlatın:
```bash
npm start
```

5. Tarayıcıda uygulama açılacaktır:
```
http://localhost:3000
```

## 4. Kullanım

1. Önce backend'i (Visual Studio), sonra frontend'i (npm start) başlatın
2. Tarayıcıda `http://localhost:3000` adresine gidin
3. Sisteme giriş yapın ve işlemlere başlayın:
   - **Ürünler** sekmesi: Ürün ekle, düzenle, sil
   - **Depolar** sekmesi: Depo ekle, düzenle, sil
   - **Raflar** sekmesi: Raf ekle, düzenle, sil
   - **Stok Hareketleri** sekmesi: Ürün giriş/çıkış işlemleri

## Notlar

- Backend çalışmadan frontend düzgün çalışmaz
- CompanyId olarak `COMP001` kullanılmaktadır
- Tüm silme işlemleri soft delete ile yapılır, veriler fiziksel olarak silinmez