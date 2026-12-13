# Senaryo ölçümleri

Kitabın Bölüm 18'indeki ve sonradan eklenen bölümlerdeki senaryoların ham ölçüm çıktıları. Betikler `betikler/senaryolar/` ve `betikler/senaryolar-en/` klasöründedir, kitaptaki Bölüm 18 ile aynı metindir.

| Klasör | İçeriği | Sürüm |
|---|---|---|
| `psp-olaylari/` | PSP ve multiplan olaylarının keşfi ve sayımı | SQL Server 2022 CU25 ve 2025 RTM |
| `flush-penceresi/` | Elle flush sırasında örnekleyici çıktısı, bekleme testi | SQL Server 2025 RTM |
| `otomatik-parametrelendirme/` | 24 query için simple ve forced parametrelendirme tablosu | SQL Server 2022 CU25 ve 2025 RTM |
| `native-procedure/` | `sp_xtp_control_query_exec_stats` açıkken ve kapalıyken süre | SQL Server 2022 CU25 ve 2025 RTM |
| `apc-durum-gecisleri/` | `Verifying` durumundan `Expired` durumuna geçiş ve alarm sorgusu | SQL Server 2022 CU25 ve 2025 RTM'de gözlendi, buradaki çıktı 2022'den |
| `index-bakimi/` | `REBUILD`, `DROP_EXISTING`, `DISABLE` sonrası sabitlenen planın durumu | SQL Server 2022 CU25 ve 2025 RTM |
| `flush-islem-sayaclari/` | Flush öncesi ve sonrası işlem ve log sayaçları | SQL Server 2025 RTM |
| `ag-calistirma-bicimleri/` | Secondary'de sekiz farklı çalıştırma biçiminin iki düğümde okunması | SQL Server 2025 RTM |
| `kuyruk-alarmi/` | `pending_message_count` eşiği için hata günlüğü uyarısı ve Agent alert sayacı | SQL Server 2025 RTM |
| `apc-yakalayici-yordam/` | Sağlamlaştırılmış `qs_apc_yakala` yordamıyla 24 turluk `Verifying` ve `Expired` izlemesi | SQL Server 2025 RTM |
| `ag-geri-basinc/` | İki düğümlü Availability Group'ta kuyruk doygunluğu ve `pending_message_count` örneklemesi | SQL Server 2025 RTM |

## Sayaç birimi

`flush-islem-sayaclari/f1.txt` dosyasındaki `Transactions/sec`, `Log Flushes/sec`, `Log Bytes Flushed/sec` ve `Log Flush Waits/sec` adları saniyelik hız izlenimi verir. `sys.dm_os_performance_counters` görünümünde saniyelik sayaçların `cntr_value` değeri ise kümülatiftir. Hız, iki okuma arasındaki farkın geçen süreye bölünmesiyle bulunur ([Microsoft belgesi](https://learn.microsoft.com/sql/relational-databases/system-dynamic-management-views/sys-dm-os-performance-counters-transact-sql)).

Bu yüzden `once` ve `sonra` sütunları o ana kadarki toplamlar, `fark` sütunu da flush'tan önceki ve sonraki okuma arasındaki toplam artıştır. Örneğin `Transactions/sec` satırındaki 228.152, saniyede 228.152 işlem demek değildir. Flush süresine (178,383 saniye) bölününce yaklaşık saniyede 1.280 işlem eder. Kitaptaki query başına değerler bu toplam artışın 43.056 yeni query'ye bölünmesidir.

Dosyalar ölçüm sırasında alındığı gibi durur, düzenlenmedi. Bu klasörde olmayan ölçümler kitapta anlatılır ama ham çıktıları depoda yoktur. Bunun için kitaptaki betikleri çalıştırıp kendi çıktınızı alabilirsiniz.

Bilinen sınırlar: Availability Group, `CLUSTER_TYPE = NONE` ile kurulmuş iki düğümlüdür. `Success` durumu hiçbir koşuda görülmedi. Ayrıntı kitabın Kaynaklar bölümündedir.
