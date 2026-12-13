# Katmanlı Savunma ve Tespit Laboratuvarı

Kendi yazdığım web uygulamasına yönelik saldırıları tespit eden, engelleyen ve sonuçlarını ölçen savunma laboratuvarı. Tespit kuralları yazılım gibi test edilir ve her commit'te otomatik doğrulanır.

> **Durum:** Geliştiriliyor. Sonuçlar ölçüldükçe eklenecek.

## Kapsam ve yetki
Tüm testler yalnızca bana ait, internetten izole VirtualBox sanal makinelerinde (`labnet`, 10.0.2.0/24) yapılır. Üçüncü taraf sistemler kapsam dışıdır.

## Mimari

```mermaid
flowchart LR
    K[Kali<br/>saldırgan] -->|HTTP / SSH saldırıları| H
    subgraph H[hedef 10.0.2.3]
        W[ModSecurity WAF] --> A[Apache + PHP<br/>notsistemi, DVWA]
        A --> M[(MySQL)]
        AG[Wazuh ajanı]
    end
    AG -->|loglar, TCP 1514| S[wazuh 10.0.2.10<br/>SIEM sunucusu]
```

| Makine | Görev | IP | RAM / CPU |
|---|---|---|---|
| Kali | Saldırgan | 10.0.2.x (DHCP) | 4 GB / 2 |
| hedef | Hedef uygulama, WAF, Wazuh ajanı | 10.0.2.3 | 3 GB / 2 |
| wazuh | SIEM sunucusu | 10.0.2.10 | 8 GB / 4 |

## Tasarım kararları
- **SIEM ayrı makinede:** Hedefi ele geçiren saldırgan loglarını silse bile kopyaları SIEM'de kalır.
- **Wazuh sabit IP:** Ajanlar sunucuyu her zaman aynı adreste bulur.
- **SIEM olarak Wazuh:** Ücretsiz sürümde alarm üretme ve otomatik yanıt (IP engelleme) özelliklerini birlikte sunduğu için seçildi.

## Aşamalar
- [ ] 1. Tehdit modeli (STRIDE, güven sınırları)
- [ ] 2. Saldırı senaryoları ve MITRE ATT&CK eşlemesi
- [ ] 3. Wazuh ile tespit, otomatik IP engelleme
- [ ] 4. Tespit-kod olarak: kural testleri ve GitHub Actions ile otomatik doğrulama
- [ ] 5. ModSecurity WAF ile engelleme ve yanlış alarm analizi
- [ ] 6. Savunmayı test etme: saldırı varyasyonlarıyla kural ve WAF iyileştirme
- [ ] 7. MySQL denetimi
- [ ] 8. Python saldırı oynatıcısı ile ölçüm, ATT&CK kapsama haritası ve rapor
