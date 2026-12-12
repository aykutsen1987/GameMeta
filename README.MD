<div align="center">

# 🎮 GameMeta

**Telefonunu Windows için kablosuz oyun kumandasına çevir · Turn your phone into a wireless game controller for Windows**

[![İndir / Download](https://img.shields.io/badge/⬇_İndir_/_Download-GameMeta--Setup.exe-19D3F3?style=for-the-badge&labelColor=0B1220)](https://github.com/aykutsen1987/GameMeta/releases/latest/download/GameMeta-Setup.exe)

[![Sürüm](https://img.shields.io/github/v/release/aykutsen1987/GameMeta?label=s%C3%BCr%C3%BCm%20%2F%20version&color=19D3F3)](https://github.com/aykutsen1987/GameMeta/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84)
![Dil](https://img.shields.io/badge/TR%20%7C%20EN-lightgrey)

[🇹🇷 Türkçe](#-türkçe) · [🇬🇧 English](#-english) · [🛠 Geliştirici / Developer](#-geliştirici--developer)

<img src="assets/screenshot-pc.png" alt="GameMeta PC" width="520">

</div>

---

## 🇹🇷 Türkçe

GameMeta iki parçadan oluşur: telefonundaki **GameMeta uygulaması** (kumanda) ve bilgisayarındaki **GameMeta PC** (bu depo). PC uygulaması, telefonunu Windows'ta gerçek bir **Xbox 360 oyun kumandası** gibi tanıtır; oyunlar telefonunu kumanda olarak görür. Tuşlar, çubuklar, hareket sensörü ve titreşim desteklenir.

### 📱 Android uygulamasını edin
| | |
|---|---|
| ▶️ **Google Play** | [play.google.com/store/apps/details?id=com.gamemeta.controller](https://play.google.com/store/apps/details?id=com.gamemeta.controller) |
| 🧪 **Test katılımı** | [play.google.com/apps/testing/com.gamemeta.controller](https://play.google.com/apps/testing/com.gamemeta.controller) |

### ⬇️ PC kurulumu (3 adım)
1. **[GameMeta-Setup.exe dosyasını indir](https://github.com/aykutsen1987/GameMeta/releases/latest/download/GameMeta-Setup.exe)** ve çalıştır. Yönetici izni (UAC) istenir; sürücü ve güvenlik duvarı ayarı için gereklidir.
2. Dil seçip **Başla**'ya bas. Kurulum program ekranında adım adım ilerler: sanal kumanda sürücüsü (ViGEmBus, imzası doğrulanarak), güvenlik duvarı izni, kısayollar. Bitince GameMeta PC kendiliğinden açılır.
3. Telefondaki uygulamayı aç → **QR ile bağlan** → PC penceresindeki QR'ı okut. Bağlandın. 🎉

> Sürüm sayfası: [v1.0](https://github.com/aykutsen1987/GameMeta/releases/tag/v1.0) · Doğrudan indirme: `https://github.com/aykutsen1987/GameMeta/releases/latest/download/GameMeta-Setup.exe`

> **Windows "SmartScreen" uyarısı verirse:** Kurulum dosyası henüz kod imzası taşımadığı için "Windows bilgisayarınızı korudu" çıkabilir. **Daha fazla bilgi → Yine de çalıştır**'ı seç. Bazı antivirüs programları paketlenmiş kurulum dosyalarını yanlışlıkla işaretleyebilir; şüphen olursa kaynak kodu depodadır ve kendin derleyebilirsin.

### 🔗 Bağlanma yolları
| Yol | Nasıl |
|---|---|
| 📷 **QR kod** (en kolayı) | Telefon → *QR ile bağlan* → PC'deki QR'ı okut |
| 🔢 **IP + kod** | Telefon → Bağlan → *IP ve kodu elle gir* (ikisi de PC penceresinde yazar) |
| 🔎 **PC bul** | Aynı Wi-Fi'de *Ağdaki PC'leri bul* → PC'ni seç → kodu gir |
| 🔵 **Bluetooth** | Önce telefonu Windows → Bluetooth ayarlarından eşleştir; sonra telefonda *Bluetooth* → PC'ni seç |

### ✨ Özellikler
- 📶 **Wi-Fi ve Bluetooth** bağlantısı; QR ile tek dokunuş eşleşme
- 🔒 **Şifreli:** Tüm kumanda verisi AES-256-GCM ile şifrelenir, yalnızca kendi bilgisayarına gider. Hesap, bulut ve izleme yok
- 🎮 **Gerçek Xbox 360 kumandası** olarak tanınır (XInput) — oyunlarda ek ayar gerekmez
- 📳 **Oyun titreşimi** telefonda hissedilir
- 🧭 **Hareket kontrolü:** telefonu direksiyon gibi çevir, jiroskopla nişan al
- 🕹️ **Kumanda tipleri:** Xbox, PlayStation, Yarış, FPS, Futbol, Uçuş ve kendi yerleşimin; tuşları taşı, boyutlandır, istediğin göreve ata
- ⌨️ **Klavye ve fare eşleme:** çubuğu WASD veya fare yap, tuşa klavye kısayolu ata
- 🏃 **Yürüme / koşma halkası** ve **koşu kilidi** (belli süre basılı tutunca parmağını kaldırsan da koşmaya devam eder)
- 🎯 **Oyuna özel profil:** PC'de hangi oyun açıksa o oyunun kumandasına otomatik geçer
- ✅ **Gamepad Testi:** PC'deki test penceresi tüm tuşları, çubukları ve titreşimi canlı gösterir
- 🖥️ Windows ile başlat, sistem tepsisi, dahili tanılama raporu

### 🧰 Sorun giderme
| Sorun | Çözüm |
|---|---|
| Telefon bağlanamıyor | Telefon ve PC **aynı Wi-Fi'de** olmalı (misafir/izole ağ olmaz). Güvenlik duvarında GameMeta'ya izin ver (UDP 26760 ve 26761). Kod yanlışsa bağlantı sessizce reddedilir |
| Windows kumandayı görmüyor | PC penceresinde **ViGEmBus: kurulu ✔** yazmalı. Yazmıyorsa `GameMeta-Setup.exe`'yi tekrar çalıştır. **Gamepad Testi**'ne bas, tüm satırlar ✔ olmalı |
| Bluetooth'ta cihaz listesi boş | Önce Windows'ta telefonu eşleştir; PC penceresinde *Bluetooth etkin* işaretli olsun |
| Oyunda titreşim yok | Oyunun ayarında "kumanda titreşimi" açık olsun; oyunu telefon bağlandıktan sonra başlat. **Gamepad Testi → Oyun titreşimi simülasyonu** ile yolu denetle |
| Klavye/fare tuşları bazı oyunlarda çalışmıyor | Yönetici olarak çalışan oyunlar, normal çalışan GameMeta'dan gelen klavye/fareyi yok sayar. GameMeta PC'yi de yönetici olarak çalıştır |
| Başka bir sorun | PC'de **Tanılama raporu**'na bas; oluşan dosyada PC ve telefon logları birlikte bulunur (eşleştirme kodu içermez) |

### 🗑️ Kaldırma
`GameMeta-Uninstall.bat` dosyasını çalıştır (sanal kumanda sürücüsü başka programlar kullanabileceği için bırakılır). Ayar ve günlük dosyalarını silmek için `%AppData%\GameMeta` klasörünü sil.

### 🔐 Gizlilik ve güvenlik
- PC uygulaması **telemetri, analiz veya otomatik hata gönderimi yapmaz**; internete yalnızca kurulumda sürücüyü indirmek için bağlanır.
- Eşleştirme kodun PC'de `%AppData%\GameMeta` içinde durur. Kodu başkasıyla paylaşma; **Yeni kod** düğmesi eski cihazların tamamını geçersiz kılar.
- Android uygulaması reklam içerir (Unity LevelPlay); tercihin ilk açılışta sorulur. Ayrıntı: **[Gizlilik Politikası](https://aykutsen1987.github.io/gamemeta-privacy/)**

### ⚠️ Bilmen gerekenler
- Sanal kumanda sürücüsü **ViGEmBus**'tır (üçüncü taraf, resmî kaynağından indirilir ve imzası doğrulanır). Proje geliştiricisi tarafından artık geliştirilmemektedir; Windows 10/11'de çalışır.
- **Çevrimiçi oyunlarda hile koruması** (EasyAntiCheat, BattlEye, Vanguard vb.) sanal kumanda sürücülerini veya yazılımsal klavye/fare girişini engelleyebilir. Bu tür oyunlarda kullanım kendi sorumluluğundadır.
- Her oyunun her kumanda yerleşimiyle sorunsuz çalışacağı garanti edilemez.

---

## 🇬🇧 English

GameMeta has two parts: the **GameMeta app** on your phone (the controller) and **GameMeta PC** on your computer (this repository). The PC app presents your phone to Windows as a real **Xbox 360 controller**, so games simply see a gamepad. Buttons, sticks, motion sensors and rumble are supported.

### 📱 Get the Android app
| | |
|---|---|
| ▶️ **Google Play** | [play.google.com/store/apps/details?id=com.gamemeta.controller](https://play.google.com/store/apps/details?id=com.gamemeta.controller) |
| 🧪 **Join the test** | [play.google.com/apps/testing/com.gamemeta.controller](https://play.google.com/apps/testing/com.gamemeta.controller) |

### ⬇️ PC setup (3 steps)
1. **[Download GameMeta-Setup.exe](https://github.com/aykutsen1987/GameMeta/releases/latest/download/GameMeta-Setup.exe)** and run it. It asks for administrator permission (UAC); that is needed for the driver and firewall rules.
2. Pick a language and press **Start**. Setup shows each step: virtual controller driver (ViGEmBus, signature verified), firewall rule, shortcuts. GameMeta PC then opens by itself.
3. Open the phone app → **Connect with QR** → scan the QR shown in the PC window. You're connected. 🎉

> Release page: [v1.0](https://github.com/aykutsen1987/GameMeta/releases/tag/v1.0) · Direct download: `https://github.com/aykutsen1987/GameMeta/releases/latest/download/GameMeta-Setup.exe`

> **If Windows SmartScreen warns you:** the installer is not code-signed yet, so "Windows protected your PC" may appear. Choose **More info → Run anyway**. Some antivirus tools flag packaged installers by mistake; the source is in this repository if you prefer to build it yourself.

### 🔗 Ways to connect
| Way | How |
|---|---|
| 📷 **QR code** (easiest) | Phone → *Connect with QR* → scan the QR on the PC |
| 🔢 **IP + code** | Phone → Connect → *Enter IP and code manually* (both shown in the PC window) |
| 🔎 **Find PCs** | On the same Wi-Fi: *Find PCs on my network* → pick your PC → enter the code |
| 🔵 **Bluetooth** | First pair the phone in Windows → Bluetooth settings; then in the phone app choose *Bluetooth* → your PC |

### ✨ Features
- 📶 **Wi-Fi and Bluetooth**, one-tap QR pairing
- 🔒 **Encrypted:** all controller data uses AES-256-GCM and goes only to your own PC. No account, no cloud, no tracking
- 🎮 Recognised as a **real Xbox 360 controller** (XInput) — no per-game setup
- 📳 **Game rumble** is felt on the phone
- 🧭 **Motion control:** turn the phone like a steering wheel, aim with the gyroscope
- 🕹️ **Layouts:** Xbox, PlayStation, Racing, FPS, Football, Flight and your own; move and resize buttons, assign any action
- ⌨️ **Keyboard and mouse mapping:** make a stick WASD or mouse, bind keys to buttons
- 🏃 **Walk / run ring** and **sprint lock** (hold for a set time and the character keeps running even after you lift your finger)
- 🎯 **Per-game profiles:** switches to the right controller automatically for the game running on the PC
- ✅ **Gamepad Test:** a window on the PC shows every button, stick and rumble live
- 🖥️ Start with Windows, tray icon, built-in diagnostics report

### 🧰 Troubleshooting
| Problem | Fix |
|---|---|
| Phone can't connect | Phone and PC must be on the **same Wi-Fi** (not a guest/isolated network). Allow GameMeta in the firewall (UDP 26760 and 26761). A wrong code is rejected silently |
| Windows doesn't see the controller | The PC window must say **ViGEmBus: installed ✔**. If not, run `GameMeta-Setup.exe` again. Press **Gamepad Test**; every line should show ✔ |
| Bluetooth device list is empty | Pair the phone in Windows first; keep *Bluetooth enabled* ticked in the PC window |
| No rumble in a game | Turn on "controller vibration" in the game's options and start the game after the phone is connected. Check the path with **Gamepad Test → Game rumble simulation** |
| Keyboard/mouse mapping ignored in some games | Games running as Administrator ignore keyboard/mouse from a normal GameMeta. Run GameMeta PC as administrator too |
| Anything else | Press **Diagnostics report** on the PC; the file contains PC and phone logs together (it never includes your pairing code) |

### 🗑️ Uninstall
Run `GameMeta-Uninstall.bat` (the virtual controller driver is kept because other programs may use it). To remove settings and logs, delete the `%AppData%\GameMeta` folder.

### 🔐 Privacy and security
- The PC app does **no telemetry, analytics or automatic error reporting**; it uses the internet only to download the driver during setup.
- Your pairing code is stored in `%AppData%\GameMeta`. Don't share it; the **New code** button revokes every paired device.
- The Android app contains ads (Unity LevelPlay); your choice is asked on first launch. Details: **[Privacy Policy](https://aykutsen1987.github.io/gamemeta-privacy/)**

### ⚠️ Good to know
- The virtual controller driver is **ViGEmBus** (third party, downloaded from its official source with signature verification). It is no longer developed by its author; it works on Windows 10/11.
- **Anti-cheat in online games** (EasyAntiCheat, BattlEye, Vanguard, etc.) may block virtual controller drivers or software keyboard/mouse input. Use in such games is at your own risk.
- We can't guarantee every game works with every layout.

---

## 🛠 Geliştirici / Developer

<details>
<summary><b>Derleme ve yayınlama (TR)</b></summary>

C# (.NET 8, WinForms) · ViGEm.Client · QRCoder · kurulum: Python (tkinter) + PyInstaller. Android: Kotlin · Jetpack Compose.

**Kurulum dosyasını üretme**
1. .NET 8 SDK ve Python 3.10+ kur.
2. Kök dizinde `build_setup.bat` çalıştır → `dist\GameMeta-Setup.exe`.
3. Sadece uygulamayı denemek için: `cd pc\GameMeta.PC` → `dotnet run` (ViGEmBus kurulu olmalı).

**Sürüm yayınlama**
1. `pc/GameMeta.PC/GameMeta.PC.csproj` içinde `<Version>`'ı ve `installer/gamemeta_setup.py` içindeki `VERSION`'ı yükselt.
2. GitHub → Releases → yeni sürüm: etiket `v1.0` (şu anki sürüm: <https://github.com/aykutsen1987/GameMeta/releases/tag/v1.0>), dosyayı **`GameMeta-Setup.exe`** adıyla ekle (indirme düğmesi bu adı kullanır). Sürüm "Pre-release" veya "Draft" olmamalı; yoksa `latest` bağlantısı çalışmaz.

**Telefon simülatörü (PC'yi telefonsuz denemek için):** `python tools/phone_sim.py`

**Protokol ve test:** `docs/PROTOCOL.md`, `docs/TESTING.md`
</details>

<details>
<summary><b>Build and release (EN)</b></summary>

C# (.NET 8, WinForms) · ViGEm.Client · QRCoder · installer: Python (tkinter) + PyInstaller. Android: Kotlin · Jetpack Compose.

- **Build the installer:** install the .NET 8 SDK and Python 3.10+, run `build_setup.bat` → `dist\GameMeta-Setup.exe`. Run the app only: `cd pc\GameMeta.PC && dotnet run` (ViGEmBus required).
- **Release:** bump `<Version>` in `GameMeta.PC.csproj` and `VERSION` in `installer/gamemeta_setup.py`, then create a GitHub release tagged `v1.0` (current: <https://github.com/aykutsen1987/GameMeta/releases/tag/v1.0>) with the file named **`GameMeta-Setup.exe`**. It must not be a Pre-release or Draft, or the `latest` link will not work.
- **Phone simulator:** `python tools/phone_sim.py` · **Docs:** `docs/PROTOCOL.md`, `docs/TESTING.md`
</details>

---

<div align="center">

Made with ❤️ by [@aykutsen1987](https://www.youtube.com/@aykutsen1987) · GameMeta v1.0.0

</div>
