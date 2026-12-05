# Güvenlik Politikası (Security Policy) — Ares

## Desteklenen Sürümler

Yalnızca en güncel kararlı sürüm güvenlik güncellemeleri ve destek kapsamındadır:

| Sürüm | Durum |
| :--- | :--- |
| **v5.0.6 (New-Gen)** | ✅ Destekleniyor |
| < v5.0.6 | ❌ Desteklenmiyor (Autoupdater ile güncelleyin) |

---

## İndirme Doğrulama (SHA-256 & Dijital İmza)

Ares'i yalnızca resmi kanallardan indirin:
- **Resmi Web Sitesi:** https://fluveastudio.com/products-ares/download
- **Resmi GitHub Releases:** https://github.com/emrewyt/Ares/releases

### 1. Dijital İmza Kontrolü
Tüm resmi ikili dosyalar (`Ares Setup.exe`, `Autoupdater.exe`, `Uninstaller.exe`, `Ares.exe` ve `resources/bin` modülleri) **`CN=Fluvea Studio, O=Fluvea Studio`** sertifikası ve **DigiCert RFC 3161 SHA-256** zaman damgası ile imzalanmıştır.

### 2. SHA-256 Bütünlük Doğrulaması (PowerShell)
```powershell
Get-FileHash "Ares-v5.0.6.zip" -Algorithm SHA256
```
Çıkan özet değerini sürüm sayfasındaki `.sha256` dosyasıyla karşılaştırın.

---

## VirusTotal Yanlış Pozitif (False Positive) Açıklaması

Ares bağımsız bir stüdyo (**Fluvea Studio**) tarafından geliştirilmekte olup, büyük güvenlik motorlarının tamamında (**Windows Defender, Kaspersky, Bitdefender, ESET, Malwarebytes, CrowdStrike, Avast, AVG, Sophos, Acronis**) **temiz (Undetected)** olarak geçmektedir.

Buna rağmen birkaç küçük sezgisel (heuristic) tarayıcı şu iki teknik sebeple yanlış pozitif uyarısı üretebilir:
1. **`Ares Setup.exe` (`1/70` — Zillya):** .NET 8 tek-dosya (single-file) WPF kurulum paketleri, bağımsız geliştirici sertifikasıyla imzalandığında `Zillya` tarafından sıklıkla jenerik `Trojan.AgentAGen` olarak işaretlenir.
2. **`Ares-v5.0.6.zip` (`4/58` — Avira / WithSecure / Bkav Pro / Zillya):** Paketin içindeki `AresGuard.dll` ve `version.dll` modülleri, uygulamayı yetkisiz müdahalelere ve bellek kurcalamalarına karşı koruyan yerel C++ anti-tamper (kurcalama önleme) kontrolleri içerir. Sezgisel motorlar bu koruma mekanizmalarını şüpheli davranış olarak sınıflandırabilmektedir; paket içindeki diğer tüm uygulama ve eklenti dosyaları `0/69` temizdir.

---

## Güvenlik Açığı Bildirimi

Bir güvenlik açığı keşfettiyseniz lütfen herkese açık Issue açmak yerine doğrudan bizimle iletişime geçin:
- **E-posta:** `privacy@fluveastudio.com`
- **GitHub:** Repository → **Security** → **Report a vulnerability**
- **Discord:** https://discord.gg/PXtH2kV9rg

Bildirilen tüm güvenlik raporları öncelikli olarak incelenir ve en kısa sürede dönüş yapılır.
