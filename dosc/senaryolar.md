# Saldırı Senaryoları ve Test Planı

Her senaryo [tehdit modelindeki](tehdit-modeli.md) bir satırdan türetildi. Senaryolar yalnızca kendi laboratuvarımda (`labnet`) çalıştırılır.

## Ölçüm yöntemi

Her senaryo üç turda çalıştırılır ve sonuçlar karşılaştırılır:

1. **Tur A (temel ölçüm):** Wazuh'un hazır kurallarıyla, WAF kapalı. Hiçbir özel çalışma yapmadan ne görülüyor?
2. **Tur B (özel kurallar):** Yazdığım Wazuh kuralları ve otomatik yanıt devrede.
3. **Tur C (WAF):** ModSecurity de devrede.

Her turda kaydedilenler: **tespit edildi mi**, **ilk alarma kadar geçen süre (saniye)**, **engellendi mi**, **yanlış alarm sayısı**.

## Senaryolar

| ID | Senaryo | Hedef | Araç | MITRE ATT&CK | Log kaynağı | Başarı ölçütü (tespit) |
|---|---|---|---|---|---|---|
| S01 | Port ve servis taraması | `hedef` | nmap | T1046 | — | Bilinen boşluk: ağ IDS'i olmadan görülmesi beklenmiyor (bkz. Proje 4) |
| S02 | Gizli dizin/dosya taraması | Apache | gobuster | T1595.003 | Apache access log | Kısa sürede çok sayıda 404 alarmı |
| S03 | Web açık tarayıcısı | Apache | nikto | T1595.002 | Apache access log | Tarayıcı imzası veya istek yoğunluğu alarmı |
| S04 | SSH parola tahmini | SSH | hydra | T1110.001 | auth.log | Alarm + saldırgan IP'sinin otomatik engellenmesi |
| S05 | notsistemi giriş sayfasında parola tahmini | `login.php` | hydra | T1110.001 | Apache access log | Aynı IP'den sık `POST /login.php` alarmı |
| S06 | SQL injection (açıklı uygulama) | DVWA | sqlmap | T1190 | Apache access log | SQL injection kalıbı alarmı |
| S07 | SQL injection denemesi (güvenli uygulama) | notsistemi arama | sqlmap | T1190 | Apache access log | Saldırı başarısız olmalı, deneme yine de alarm üretmeli |
| S08 | Yansıtılan XSS | DVWA | Tarayıcı | Doğrudan karşılığı yok (web uygulama saldırısı) | Apache access log | XSS kalıbı alarmı |
| S09 | Komut enjeksiyonu ile sunucuda komut çalıştırma | DVWA | Tarayıcı | T1190, T1059.004 | Apache access log, Wazuh komut izleme | Web sunucusu kullanıcısının beklenmeyen komut çalıştırması alarmı |
| S10 | Web shell yükleme | DVWA dosya yükleme | Tarayıcı | T1505.003 | Wazuh dosya bütünlüğü izleme (FIM) | Web dizininde yeni PHP dosyası alarmı |
| S11 | İz silme: sunucudaki logları temizleme | `hedef` | bash | T1070.002 | Wazuh FIM | Log dosyası küçüldü/silindi alarmı; silinen kayıtlar SIEM'de duruyor olmalı |

## Bilinçli notlar

- **S01 bilerek eklendi.** Tespit edilemeyeceği önceden biliniyor. Amaç, sistemin görmediği şeyi de belgelemek. Kapsama haritasında kırmızı kalacak.
- **S05 ilginç bir mühendislik sorusu taşıyor.** `login.php`, başarısız girişte de HTTP 200 döndürüyor. Bu yüzden durum koduna bakan bir kural hiçbir şey yakalayamaz. Tespit, istek sıklığına dayanmak zorunda.
- **S07, savunmanın çalıştığını iki yönden gösteriyor:** Saldırı başarısız oluyor (prepared statement) ama deneme yine de görünür (tespit).
- **S11, mimarideki "SIEM ayrı makinede" kararının testidir.**
