# Eşzamanlı yük testi

Query Store `OFF`, `AUTO` ve `ALL` modlarının 8 eşzamanlı oturumla karşılaştırması. Ölçüm SQL Server 2025 RTM üzerinde yapıldı ve sonucu kitabın Bölüm 6'sındadır.

English summary. The PowerShell drivers look for the SQL files under `C:\qs\` with names that differ from the ones in this folder. `kurulum.sql` is `ov_setup.sql`, `is-1-prosedur-cagrisi.sql` is `w1.sql`, `is-2-ad-hoc.sql` is `w2.sql` and `is-2-uzun-ad-hoc.sql` is `w2b.sql`. Copy them with the commands below. The table in the book comes from `w1` and `w2b`.

## Dosya adları

| Depodaki dosya | Sürücünün aradığı yol | İçeriği | Çıktıdaki etiket |
|---|---|---|---|
| `kurulum.sql` | `C:\qs\ov_setup.sql` | `qs_lab_yuk` veritabanını, tabloyu ve `dbo.p` yordamını kurar | yok |
| `is-1-prosedur-cagrisi.sql` | `C:\qs\w1.sql` | oturum başına 30.000 `dbo.p` çağrısı | `w1` |
| `is-2-ad-hoc.sql` | `C:\qs\w2.sql` | oturum başına 3.000 ad hoc query | `w2` |
| `is-2-uzun-ad-hoc.sql` | `C:\qs\w2b.sql` | oturum başına 20.000 ad hoc query | `w2b` |

| Sürücü | Yaptığı iş | Yazdığı dosya | Depodaki çıktı |
|---|---|---|---|
| `kos-1.ps1` | kurulumu çalıştırır, `w1` ve `w2` yüklerini koşar | `C:\qs\ov_sonuc.txt` | `cikti-1.txt` |
| `kos-2.ps1` | kurulumu tekrarlamaz, `w2b` yükünü koşar | `C:\qs\ov2_sonuc.txt` | `cikti-2.txt` |

## Çalıştırma

Yalnızca test sunucusunda çalıştırın. `kurulum.sql`, `qs_lab_yuk` adlı veritabanı varsa siler ve yeniden kurar.

Betikler Windows PowerShell ve `sqlcmd` ister. Sunucu adı vermedikleri için yereldeki varsayılan instance'a Windows kimlik doğrulamasıyla (`-E`) bağlanırlar. Hesabın veritabanı oluşturma ve silme yetkisi olmalıdır.

Komutları bu klasörün içinden verin.

```powershell
New-Item -ItemType Directory -Force C:\qs | Out-Null
Copy-Item .\kurulum.sql               C:\qs\ov_setup.sql
Copy-Item .\is-1-prosedur-cagrisi.sql C:\qs\w1.sql
Copy-Item .\is-2-ad-hoc.sql           C:\qs\w2.sql
Copy-Item .\is-2-uzun-ad-hoc.sql      C:\qs\w2b.sql
.\kos-1.ps1
.\kos-2.ps1
```

Eşleşme ve adımlar sürücü betiklerinden, SQL dosyalarından ve çıktılardaki etiketlerden çıkarıldı. Bu belge yazılırken ölçüm yeniden koşulmadı.

## Çıktıyı okurken

- Kitaptaki tablo `w1` ve `w2b` satırlarının ortalamasıdır.
- `w2` (oturum başına 3.000 query) o tabloda yoktur. `cikti-1.txt` içindeki `w2|OFF|4` satırı 0,27 saniyedir ve diğer tekrarlardan çok kısadır. Nedeni kayıtlı değildir.
- `cikti-2.txt` dosyasında `w2b` yükünün `AUTO` modu için 3 ölçüm vardır. Dördüncüsü ve `BITTI` satırı dosyada yoktur.
- Kitabın Bölüm 18'inde `w2.sql` adıyla basılı metin 3.000 turluk sürümdür. Bölüm 6'daki yaklaşık 160.000 farklı query'lik sonuç 20.000 turluk `w2b` ile alındı. O tabloyu yinelemek için `is-2-uzun-ad-hoc.sql` dosyasını kullanın.
