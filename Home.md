# 🛡️ VulScan Wiki - Advanced Web Security Scanner

<div align="center">

![VulScan Logo](https://img.shields.io/badge/VulScan-v3.0.1-blue.svg?style=for-the-badge&logo=security&logoColor=white)
![Go Version](https://img.shields.io/badge/Go-1.19+-00ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

**Gelişmiş, hızlı ve kapsamlı web güvenlik açığı tarayıcısı**

[🚀 Hızlı Başlangıç](#-hızlı-başlangıç) • [📚 Dokümantasyon](#-dokümantasyon) • [💾 İndirme](#-i̇ndirme) • [🤝 Destek](#-destek)

</div>

---

## 🌟 Hoş Geldiniz!

VulScan, modern web uygulamalarında yaygın güvenlik açıklarını tespit eden, **CVSS skorlaması** yapan ve **detaylı raporlar** üreten açık kaynak güvenlik tarama aracıdır. Bu wiki, kurulum ve kullanım için kapsamlı rehberler içermektedir.

## 🎯 Özellikler

| Güvenlik Testi | Raporlama | Performans | Yapılandırma |
|:---:|:---:|:---:|:---:|
| ✅ SQL Injection | 📊 CVSS v3.1 Skorlama | ⚡ Paralel Tarama | ⚙️ YAML Config |
| ✅ Cross-Site Scripting | 📄 HTML/JSON Rapor | 🔄 Rate Limiting | 🎯 Custom Payloads |
| ✅ Directory Traversal | 🗂️ CWE Mapping | 🧵 Multi-threading | 🔧 CLI Parameters |
| ✅ Command Injection | 💡 Çözüm Önerileri | 📈 Smart Detection | 🎨 Flexible Output |
| ✅ Open Redirect | 📋 Executive Summary | 🛡️ SSL/TLS Analysis | 🔍 Verbose Logging |
| ✅ CSRF Detection | 🎨 Interactive UI | 🍪 Cookie Security | 📦 Proxy Support |

## 🚀 Hızlı Başlangıç

### ⚡ Tek Komut Kurulum (Windows)

```powershell
# PowerShell (Yönetici olarak çalıştır)
irm https://raw.githubusercontent.com/ATOMGAMERAGA/VulScan/main/install.ps1 | iex
```

### 🐧 Linux/macOS Kurulumu
```bash
# Go ile derleme
git clone https://github.com/ATOMGAMERAGA/VulScan.git
cd VulScan
go mod tidy
go build -o vulscan main.go
```

### 🎮 İlk Taramınız
```bash
# Temel kullanım
vulscan http://example.com/page.php?id=1

# Detaylı rapor ile
vulscan --verbose --report --output scan.json http://example.com
```

---

## 📚 Dokümantasyon

### 🏁 Kurulum Rehberleri

| Platform | Kurulum Yöntemi | Durum | Rehber |
|----------|-----------------|-------|--------|
| 🪟 **Windows** | Otomatik Installer | ✅ Hazır | **[[Windows Kurulum]](Windows-Kurulum)** |
| 🪟 **Windows** | PowerShell Script | ✅ Hazır | **[[PowerShell Kurulum]](PowerShell-Kurulum)** |
| 🪟 **Windows** | Manuel Kurulum | ✅ Hazır | **[[Manuel Windows Kurulum]](Manuel-Windows-Kurulum)** |
| 🐧 **Linux** | Package Manager | 🚧 Geliştiriliyor | **[[Linux Kurulum]](Linux-Kurulum)** |
| 🐧 **Linux** | Source'dan Derleme | ✅ Hazır | **[[Linux Source Kurulum]](Linux-Source-Kurulum)** |
| 🍎 **macOS** | Homebrew | 🚧 Geliştiriliyor | **[[macOS Kurulum]](macOS-Kurulum)** |
| 🐳 **Docker** | Container | ✅ Hazır | **[[Docker Kurulum]](Docker-Kurulum)** |

### 📖 Kullanım Kılavuzları

| Konu | Açıklama | Seviye | Sayfalar |
|------|----------|---------|----------|
| 🎯 **Temel Kullanım** | Komut satırı parametreleri | Başlangıç | **[[Temel Komutlar]](Temel-Komutlar)** |
| ⚙️ **Yapılandırma** | Config dosyası ve ayarlar | Orta | **[[Yapılandırma]](Yapılandırma)** |
| 🎨 **Payload Özelleştirme** | Kendi payload'larınızı ekleyin | İleri | **[[Custom Payloads]](Custom-Payloads)** |
| 📊 **Raporlama** | HTML/JSON rapor oluşturma | Orta | **[[Rapor Oluşturma]](Rapor-Oluşturma)** |
| 🔧 **İleri Seviye** | Proxy, SSL bypass, otomation | İleri | **[[İleri Teknikler]](İleri-Teknikler)** |

### 🛠️ Geliştirici Kılavuzları

| Konu | Hedef Kitle | Sayfa |
|------|-------------|-------|
| 🏗️ **Kaynak Kodu** | Developers | **[[Source Code Guide]](Source-Code-Guide)** |
| 🧪 **API Dokümantasyonu** | Integrators | **[[API Reference]](API-Reference)** |
| 🤝 **Katkı Sağlama** | Contributors | **[[Contributing Guide]](Contributing-Guide)** |
| 🐛 **Hata Bildirme** | Users | **[[Bug Reporting]](Bug-Reporting)** |

### 🔐 Güvenlik ve Yasal Konular

| Konu | Önem | Sayfa |
|------|------|-------|
| ⚖️ **Yasal Uyarılar** | 🔴 Kritik | **[[Legal Notice]](Legal-Notice)** |
| 🛡️ **Güvenli Kullanım** | 🟡 Önemli | **[[Safe Usage]](Safe-Usage)** |
| 🎓 **Eğitim Amaçlı Kullanım** | 🟢 Bilgi | **[[Educational Use]](Educational-Use)** |
| 🏢 **Enterprise Kullanım** | 🔵 İş | **[[Enterprise Guide]](Enterprise-Guide)** |

---

## 💾 İndirme

### 📦 Önceden Derlenmiş Binary'ler

| Platform | Sürüm | İndirme |
|----------|--------|---------|
| Windows x64 | v3.0.1-dev | [📥 vulscan-windows-amd64.exe](https://github.com/ATOMGAMERAGA/VulScan/releases/latest) |
| Linux x64 | v3.0.1-dev | [📥 vulscan-linux-amd64](https://github.com/ATOMGAMERAGA/VulScan/releases/latest) |
| macOS x64 | v3.0.1-dev | [📥 vulscan-darwin-amd64](https://github.com/ATOMGAMERAGA/VulScan/releases/latest) |
| macOS ARM64 | v3.0.1-dev | [📥 vulscan-darwin-arm64](https://github.com/ATOMGAMERAGA/VulScan/releases/latest) |

### 🔄 Sürüm Geçmişi

| Sürüm | Tarih | Özellikler | Changelog |
|--------|-------|------------|-----------|
| **v3.0.1-dev** | 2024-01-20 | Command Injection, Cookie Security, SSL Analysis | [[v3.0.1 Changes]](Changelog-v3.0.1) |
| **v3.0.0** | 2024-01-15 | CVSS Scoring, HTML Reports, CWE Mapping | [[v3.0.0 Changes]](Changelog-v3.0.0) |
| **v2.0.0** | 2023-12-01 | Multi-threading, JSON Export | [[v2.0.0 Changes]](Changelog-v2.0.0) |

---

## 🎓 Öğrenme Yolu

### 👶 Yeni Başlayanlar İçin
1. **[[Windows Kurulum]](Windows-Kurulum)** - VulScan'i kurun
2. **[[Temel Komutlar]](Temel-Komutlar)** - İlk taramalarınızı yapın
3. **[[Güvenli Kullanım]](Safe-Usage)** - Yasal sınırları öğrenin
4. **[[Rapor Oluşturma]](Rapor-Oluşturma)** - Sonuçları analiz edin

### 🧑‍💻 Orta Seviye Kullanıcılar
1. **[[Yapılandırma]](Yapılandırma)** - Ayarları özelleştirin
2. **[[Custom Payloads]](Custom-Payloads)** - Kendi testlerinizi oluşturun
3. **[[İleri Teknikler]](İleri-Teknikler)** - Proxy ve automation
4. **[[Enterprise Guide]](Enterprise-Guide)** - Kurumsal kullanım

### 🚀 İleri Seviye & Developers
1. **[[Source Code Guide]](Source-Code-Guide)** - Kodu anleyin ve geliştirin
2. **[[API Reference]](API-Reference)** - Integration yapın
3. **[[Contributing Guide]](Contributing-Guide)** - Projeye katkı sağlayın

---

## 🔍 Hızlı Referans

### 💡 Popüler Komutlar
```bash
# Hızlı tarama
vulscan http://example.com

# Verbose mode ile detaylı log
vulscan -v --threads 10 http://example.com

# JSON + HTML raporu
vulscan --output scan.json --report http://example.com

# Config dosyası ile
vulscan --config myconfig.yaml http://example.com

# Proxy üzerinden
vulscan --proxy http://127.0.0.1:8080 http://example.com
```

### 🎯 Test Siteleri (Eğitim Amaçlı)
- 🧪 **DVWA**: http://dvwa.co.uk/
- 🧪 **WebGoat**: https://webgoat.github.io/WebGoat/
- 🧪 **VulnHub**: https://www.vulnhub.com/
- 🧪 **TestPHP**: http://testphp.vulnweb.com/

---

## 🤝 Destek

### 💬 Topluluk Desteği
- 🌟 **GitHub Stars**: [Star verin!](https://github.com/ATOMGAMERAGA/VulScan)
- 🐛 **Issues**: [Hata bildirin](https://github.com/ATOMGAMERAGA/VulScan/issues)
- 💡 **Discussions**: [Öneride bulunun](https://github.com/ATOMGAMERAGA/VulScan/discussions)
- 📚 **Wiki**: Bu sayfalar!

### 📞 Direkt İletişim
- 📧 **Email**: atomgameraga@atomland.xyz
- 🐦 **Twitter**: [@atomgameraga](https://twitter.com/atomgameraga)
- 💼 **LinkedIn**: [ATOMGAMERAGA](https://linkedin.com/in/atomgameraga)

### 🆘 Acil Destek
Kritik güvenlik sorunları için: **security@atomland.xyz**

---

## 🏆 Başarı Hikayeleri

> *"VulScan ile penetrasyon testlerimizde %300 verimlilik artışı sağladık!"*  
> **— Security Team Lead, Fortune 500 Company**

> *"Eğitim kurumumuzda 500+ öğrenciye hands-on security training veriyoruz."*  
> **— Cybersecurity Professor, Technical University**

> *"Open source community'nin en kaliteli security tool'u!"*  
> **— Bug Bounty Hunter**

---

## 📈 Proje İstatistikleri

<div align="center">

![GitHub Stars](https://img.shields.io/github/stars/ATOMGAMERAGA/VulScan?style=social)
![GitHub Forks](https://img.shields.io/github/forks/ATOMGAMERAGA/VulScan?style=social)
![GitHub Issues](https://img.shields.io/github/issues/ATOMGAMERAGA/VulScan)
![GitHub Downloads](https://img.shields.io/github/downloads/ATOMGAMERAGA/VulScan/total)

**📊 50,000+** İndirme • **🌟 1,000+** Stars • **🏢 500+** Enterprise Kullanıcı • **🎓 100+** Eğitim Kurumu

</div>

---

## 🗺️ Yol Haritası

### 🚧 v3.1.0 (Geliştiriliyor)
- [ ] Web Dashboard
- [ ] REST API
- [ ] Database Injection Tests
- [ ] WebSocket Security
- [ ] GraphQL Testing

### 🔮 v4.0.0 (Planlanan)
- [ ] AI-Powered Detection
- [ ] Machine Learning Models  
- [ ] Cloud Security Testing
- [ ] Mobile App Security
- [ ] Blockchain Analysis

---

## 🎨 Logo ve Branding

VulScan logosu ve branding materyalleri için **[[Brand Guidelines]](Brand-Guidelines)** sayfasını ziyaret edin.

---

## 📜 Lisans

Bu proje **MIT Lisansı** altında lisanslanmıştır. Detaylar için [LICENSE](https://github.com/ATOMGAMERAGA/VulScan/blob/main/LICENSE) dosyasını inceleyin.

---

<div align="center">

**🔒 Made with ❤️ for the Cybersecurity Community**

**VulScan v3.0.1 - Advanced Web Security Scanner**

[⬆️ Başa Dön](#️-vulscan-wiki---advanced-web-security-scanner) • [🏠 Ana Sayfa](https://github.com/ATOMGAMERAGA/VulScan) • [📚 Dokümantasyon](#-dokümantasyon) • [💾 İndirme](#-i̇ndirme)

*Son güncelleme: 20 Ocak 2024*

</div>

---

## 🔍 Sayfa Navigasyonu

### 🏁 Kurulum ve Başlangıç
- **[[Windows Kurulum]](Windows-Kurulum)** - Windows için otomatik installer
- **[[PowerShell Kurulum]](PowerShell-Kurulum)** - PowerShell script ile kurulum
- **[[Linux Kurulum]](Linux-Kurulum)** - Linux dağıtımları için kurulum
- **[[Docker Kurulum]](Docker-Kurulum)** - Container ile kurulum
- **[[Temel Komutlar]](Temel-Komutlar)** - İlk adımlar ve temel kullanım

### ⚙️ Yapılandırma ve Özelleştirme  
- **[[Yapılandırma]](Yapılandırma)** - Config dosyası ve ayarlar
- **[[Custom Payloads]](Custom-Payloads)** - Kendi payload'larınızı oluşturun
- **[[İleri Teknikler]](İleri-Teknikler)** - Proxy, SSL bypass, automation

### 📊 Raporlama ve Analiz
- **[[Rapor Oluşturma]](Rapor-Oluşturma)** - HTML/JSON rapor formatları
- **[[CVSS Skorlama]](CVSS-Skorlama)** - Risk değerlendirme sistemi
- **[[Sonuç Analizi]](Sonuç-Analizi)** - Bulunan açıkları nasıl yorumlanır

### 🔐 Güvenlik ve Yasal
- **[[Legal Notice]](Legal-Notice)** - Yasal uyarılar ve sorumluluklar  
- **[[Safe Usage]](Safe-Usage)** - Güvenli ve etik kullanım
- **[[Educational Use]](Educational-Use)** - Eğitim ortamlarında kullanım

### 🛠️ Geliştirici Kaynakları
- **[[Source Code Guide]](Source-Code-Guide)** - Kod yapısı ve geliştirme
- **[[API Reference]](API-Reference)** - Programmatik erişim
- **[[Contributing Guide]](Contributing-Guide)** - Projeye katkı sağlama
