# Nmap ve Zenmap karşılaştırması

Aynı yerel hedefte Nmap ve Zenmap’in tarama süresini, çıktısını ve kullanım kolaylığını karşılaştıran laboratuvar projesi. Deney yalnızca `127.0.0.1` üzerinde, dört TCP portuyla ve arayüz başına beş tekrarla yapıldı.

| Ortanca süre | Nmap | Zenmap |
| --- | ---: | ---: |
| Tarama motoru | 0,06 sn | 0,07 sn |
| Sonucun hazır olması | 0,133 sn | 1,064 sn |

Her tarama aynı iki açık ve iki kapalı portu gösterdi. Kullanım kolaylığı, her arayüzdeki görev adımları ve çıktının sunumu üzerinden değerlendirildi.

- [Proje raporu (PDF)](Nmap_ve_Zenmap_Proje_Raporu.pdf)
- [Deney kanıtları (ZIP)](Nmap_ve_Zenmap_Deney_Kanitlari.zip) — ölçüm tablosu, XML ve metin çıktıları, Zenmap ekran görüntüsü ve yerel hedef betiği.
