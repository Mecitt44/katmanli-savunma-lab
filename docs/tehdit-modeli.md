# Tehdit Modeli

Bu belge, laboratuvardaki sistemin neyi, kime karşı ve hangi kontrollerle koruduğunu tanımlar. Saldırı senaryoları (Aşama 2) ve tespit kuralları (Aşama 3–6) bu belgeden türetilir.

Yöntem: **STRIDE**, mimarideki her güven sınırı için ayrı ayrı uygulandı.

## 1. Korunan varlıklar

| Varlık | Neden değerli |
|---|---|
| Kullanıcı verileri (`notlar` tablosu) | Gizlilik ve bütünlük: notlar değiştirilmemeli, başkası görmemeli |
| Parola hash'leri (`users` tablosu) | Sızarsa çevrimdışı kırma denemesine açık olur |
| Oturum çerezleri | Çalınırsa kullanıcının kimliğine bürünülür |
| `hedef` sunucusu | Ele geçirilirse üzerindeki tüm uygulamalar ve veriler tehlikeye girer |
| Loglar ve alarmlar | Silinir veya değiştirilirse saldırı görünmez olur |
| Wazuh sunucusu | Ele geçirilirse tüm izleme körleşir |

## 2. Tehdit aktörleri

| Aktör | Başlangıç noktası |
|---|---|
| **A1. Kimliği doğrulanmamış dış saldırgan** | Kali'den ağ erişimi, hesabı yok |
| **A2. Kötü niyetli kayıtlı kullanıcı** | notsistemi'nde geçerli bir hesabı var (ör. `deneme`) |
| **A3. Sunucuyu ele geçirmiş saldırgan** | `hedef` üzerinde komut çalıştırabiliyor ("assumed breach") |

## 3. Giriş noktaları

| Port / arayüz | Servis | Kim erişebilir |
|---|---|---|
| TCP 80 | Apache: notsistemi, DVWA | `labnet` içindeki herkes |
| TCP 22 | SSH | `labnet` içindeki herkes |
| TCP 1514 / 1515 | Wazuh ajan iletişimi ve kaydı | `hedef` → `wazuh` |
| TCP 443 | Wazuh panosu | Yönetici |

## 4. Güven sınırları

- **G1:** Kali ↔ `hedef` (ağ sınırı, güvenilmeyen taraf Kali)
- **G2:** Web uygulaması ↔ MySQL (uygulama kendi kısıtlı kullanıcısıyla bağlanır)
- **G3:** `hedef` ↔ `wazuh` (izlenen ↔ izleyen)
- **G4:** Yönetici ↔ Wazuh panosu

## 5. STRIDE analizi

| STRIDE | Senaryo | Aktör | MITRE ATT&CK | Mevcut kontrol | Planlanan kontrol (aşama) |
|---|---|---|---|---|---|
| **S**poofing | `login.php` üzerinde parola tahmini | A1 | T1110.001 | Genel hata mesajı, bcrypt | Wazuh kuralı + IP engelleme (3) |
| **S**poofing | SSH parola tahmini | A1 | T1110.001 | — | Wazuh kuralı + IP engelleme (3) |
| **T**ampering | SQL injection ile veri değiştirme | A1, A2 | T1190 | Prepared statement | WAF (5), tespit kuralı (3) |
| **T**ampering | Saldırganın `hedef` üzerindeki logları silmesi | A3 | T1070 | — | Loglar anında ayrı SIEM'e gönderilir (mimari) |
| **R**epudiation | Kullanıcının not eklediğini inkâr etmesi | A2 | — | — | MySQL denetim kaydı (7) |
| **I**nformation disclosure | SQL injection ile parola hash'lerini çekme | A1 | T1190 | Prepared statement, en az yetkili DB kullanıcısı | WAF (5), tespit (3) |
| **I**nformation disclosure | XSS ile oturum çerezi çalma | A1, A2 | T1539 | `htmlspecialchars`, `HttpOnly` | WAF (5) |
| **I**nformation disclosure | Gizli dosya/dizin taraması | A1 | T1595.003 | — | Wazuh kuralı (3) |
| **I**nformation disclosure | Başka kullanıcının notlarını görme (IDOR) | A2 | — | `user_id` oturumdan alınır | Test ile doğrulama (2) |
| **D**enial of service | Giriş sayfasına yoğun istek | A1 | T1499 | — | Kapsam dışı (bkz. 6) |
| **E**levation of privilege | DVWA komut enjeksiyonu ile sunucuda kabuk | A1 | T1190, T1059.004 | — | Tespit (3), WAF (5) |
| **E**levation of privilege | Ele geçirilen sunucudan veritabanına erişim | A3 | T1078 | Uygulama kullanıcısı yalnızca `SELECT, INSERT, UPDATE` | MySQL denetimi (7) |

## 6. Kapsam dışı

- Hacimsel servis dışı bırakma (DoS) saldırıları: tek makineli lab'da anlamlı ölçülemez.
- Fiziksel erişim ve sosyal mühendislik.
- Tedarik zinciri (Apache, PHP, MySQL paketlerinin kendisi).
- Wazuh sunucusunun kendisine yönelik saldırılar (ileride ayrı ele alınabilir).

## 7. Bilinçli tasarım riski

DVWA kasıtlı olarak açıklı bir uygulamadır ve notsistemi ile aynı sunucuda çalışır. DVWA'daki bir açıkla `hedef` ele geçirilirse notsistemi de etkilenir. Bu bilinçli bir tercihtir: **A3 (sunucuyu ele geçirmiş saldırgan)** senaryosunu gerçekçi biçimde test etmeyi ve bu durumda logların SIEM'de korunduğunu göstermeyi sağlar. Gerçek bir ortamda açıklı uygulamalar üretim sunucusunda asla barındırılmaz.

## 8. Kalan riskler

- Giriş sayfasında hız sınırı yok; koruma yalnızca Wazuh'un IP engellemesine bağlı.
- Uygulama kendi güvenlik olaylarını loglamıyor; tespit Apache ve MySQL loglarına dayanıyor.
- Trafik HTTP; ağ dinlenirse çerezler okunabilir (lab'da kabul edilmiş risk).
