# NemesIIS (CVE-2026-142748)

![CVE](https://img.shields.io/badge/CVE-2026--142748-critical-red?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-Module-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**Security Research & PoC Repository for Microsoft IIS + ASP.NET Framework (CVE-2026-142748)**

Bu depo, Microsoft IIS ve ASP.NET Framework üzerinde çalışan sistemlerde (Windows Server 2016, 2019, 2022) **CVE-2026-142748** (NemesIIS) zafiyetini incelemek ve yetkili test ortamlarında doğrulamak amacıyla hazırlanmış Python aracını ve Metasploit modülünü içerir.

> ⚠️ **Yasal Uyarı (Disclaimer):** Bu araçlar ve dokümantasyon yalnızca **eğitim**, **güvenlik araştırması**, **yetkili sızma testleri (Pentest)** ve **izole lab/CTF** ortamları için geliştirilmiştir. İzinsiz sistemlerde kullanılması yasa dışıdır. Kullanımdan doğacak tüm sorumluluk kullanıcıya aittir.

---

## 📁 Depo Yapısı (Repository Structure)

```text
nemesiis/
├── README.md
├── LICENSE
├── .gitignore
├── python/
│   └── exploit.py                     # Standalone Python aracı (harici bağımlılık yok)
└── metasploit/
    └── modules/
        └── exploits/
            └── windows/
                └── iis/
                    └── cve_2026_142748_nemesiis.rb    # Metasploit Framework modülü
```

---

## 🚀 Araçlar ve Özellikler (Tools & Features)

Depo iki farklı kullanım seçeneği sunar:

1. **Metasploit Modülü (Önerilen):** [cve_2026_142748_nemesiis.rb](metasploit/modules/exploits/windows/iis/cve_2026_142748_nemesiis.rb) — En stabil, kapsamlı ve önerilen yöntemdir. Metasploit Framework'ün standart modül dizin yapısına (`modules/exploits/windows/iis/`) uygun şekilde hazırlanmıştır.
2. **Standalone Python Aracı (Alternatif / Hafif):** [exploit.py](python/exploit.py) — Harici bağımlılık gerektirmeyen hafif bir alternatiftir; Metasploit modülüne kıyasla daha sınırlı özelliklere sahiptir ve daha az stabil çalışabilir.
   - **Raw TCP Socket:** `requests` veya `urllib` yerine ham TCP soketi kullanır.
   - **Dinamik Padding:** `MAX_PATH` (260 karakter) sınırına göre yol uzunluğunu dinamik olarak hesaplar.
   - **WinSxS Corpus:** Farklı Windows sürümleri ve mimarileri (`x86`, `amd64`, `arm64`) için bilinen `WinSxS` yollarını sırayla dener.
   - **HTTPS / TLS & Chunked Desteği:** `--https` bayrağı, `443` portu ve `Transfer-Encoding: chunked` çözümlemesini destekler.

---

## 🧠 Teknik Özet (How It Works)

Zafiyet, IIS ve ASP.NET mimarisindeki üç davranışın bir araya gelmesiyle ortaya çıkar:

1. **Legacy Path Normalization:** `targetFramework` değeri 4.6.2'den küçük olduğunda devreye giren eski .NET yol normalizasyonu ve `MAX_PATH` sınırı.
2. **Cookieless Session Token Parsing:** `/(X(A))/` biçimindeki cookieless token işleme davranışı üzerinden path/query ayrımının etkilenmesi.
3. **ASP.NET Temporary Compilation (VB.NET):** İlgili `.aspx` dosyasının VB.NET olarak derlenmesi sırasında `#ExternalSource` yönergesinin beklenmeyen şekilde sonlandırılması.

---

## 🛠️ Kurulum ve Kullanım (Usage)

### 1. Metasploit Modülü (Önerilen)

> 💡 **Önerilen Yöntem:** En kararlı çalışma, oturum yönetimi ve kapsamlı özellikler için Metasploit modülünün kullanılması tavsiye edilir.

Modül, Metasploit Framework'ün standart dizin hiyerarşisine (`modules/exploits/windows/iis/`) uygun şekilde yerleştirilmiştir. Doğrudan `loadpath` ile veya `~/.msf4/modules/` altına kopyalayarak yükleyebilirsiniz:

**Seçenek A — Lokal `.msf4` Dizinine Kopyalama:**

```bash
mkdir -p ~/.msf4/modules/
cp -r metasploit/modules/* ~/.msf4/modules/
```

**Seçenek B — Doğrudan `msfconsole` Üzerinden `loadpath` ile Yükleme:**

```text
msf6 > loadpath /path/to/nemesiis/metasploit/modules
```

Ardından `msfconsole` içerisinde modülü seçin:

```text
msf6 > reload_all
msf6 > use exploit/windows/iis/cve_2026_142748_nemesiis
msf6 exploit(windows/iis/cve_2026_142748_nemesiis) > show options
```

---

### 2. Python Aracı (Alternatif / Standalone)

> ℹ️ **Not:** Python scripti harici kütüphane gerektirmeyen hafif bir alternatif olarak sunulmuştur. Metasploit modülüne kıyasla daha sınırlı özelliklere sahiptir ve hedef ortamına bağlı olarak daha az stabil çalışabilir.

```bash
git clone https://github.com/ahmedeaygoren/nemesiis-poc.git
cd nemesiis-poc
python python/exploit.py --host <TARGET_IP> --cmd whoami
```

#### Parametreler

| Parametre | Açıklama                          | Varsayılan |
| :-------- | :-------------------------------- | :--------- |
| `--host`  | Hedef IP veya `IP:PORT` (zorunlu) | -          |
| `--port`  | Hedef port                        | `80`       |
| `--https` | SSL/TLS (HTTPS) bağlantısı kullan | `False`    |
| `--cmd`   | Tek seferlik çalıştırılacak komut | -          |
| `--shell` | Etkileşimli komut istemi başlat   | `False`    |

#### Örnek Çıktı

```text
[*] Hedef: http://192.0.2.10
[*] Çalıştırılan Komut: whoami

[+++] KOMUT ÇIKTISI:
========================================
iis apppool\defaultapppool
========================================
```

---

## 🛡️ Tespit ve Korunma (Detection & Mitigation)

Windows Defender, geçici ASP.NET derleme dizininde oluşan `.vb` dosyalarını tespit edip engelleyebilmektedir:

```text
Category: Exploit
Description: This program is dangerous and exploits the computer on which it is run.
Recommended action: Remove this software immediately.

Items:
file:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\root\e22c2559\92c7e946\App_Web_default.aspx.721ba3a2.k3fbl9_m.0.vb->(UTF-8)
```

- **İzleme (Monitoring):** `Temporary ASP.NET Files` dizinindeki olağan dışı `.vb` derleme artıkları ve IIS erişim loglarında `/(X(A))/` veya uzun `WinSxS` traversal desenleri izlenmelidir.
- **Önlem:** Microsoft tarafından yayınlanan ilgili güvenlik güncellemelerinin uygulanması ve `targetFramework` sürümünün güncel tutulması önerilir.

---

## 📄 Lisans (License)

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
