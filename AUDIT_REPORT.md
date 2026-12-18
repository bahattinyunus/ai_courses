# Depo Denetim Raporu

**Depo:** `bahattinyunus/turkish-ai-learning-resources`  
**Denetim tarihi:** 2026-12-18  
**Çalışma dizini:** `/home/ubuntu/repo-audit/04-turkish-ai-learning-resources`

## Kapsam

README ve katkı talimatları, lisans, `.gitignore`, GitHub Actions/CI yapılandırması, Python örnekleri, yerel README bağlantıları, seçili harici bağlantılar, bağımlılık/kurulum göstergeleri, metadata tutarlılığı ve gizli bilgi desenleri incelendi. Depo başlangıçta temizdi; mevcut kullanıcı dosyaları silinmedi veya yeniden yazılmadı.

## Bulgular

- MIT lisansı mevcuttu ve lisans metni tam görünüyordu.
- `.gitignore` Python derleme çıktılarının çoğunu kapsıyordu; kapsama test/coverage çıktıları eklendi.
- CI yapılandırması yoktu. Projede paket bağımlılığı veya test framework'ü bulunmadığından, Python örneklerinin sözdizimini doğrulayan düşük riskli bir iş akışı taslağı hazırlandı; GitHub App'in `workflows` yetkisi bulunmadığı için uzak depoya gönderilemedi.
- README'deki GitHub rozetleri farklı bir `ai_courses` deposunu gösteriyordu; mevcut depo adına düzeltildi.
- README, depoda bulunmayan `vizyon` klasörüne bağlantı veriyor ve yol haritasında bu klasöre yönlendiriyordu; iki bozuk referans kaldırıldı.
- README'deki `arch-yunus` profil bağlantısı 404 dönüyordu; mevcut `bahattinyunus` profiline düzeltildi.
- README'ye Python 3 ile `python3 -m compileall -q .` doğrulama komutu eklendi.
- Lisans, katkı rehberi ve mevcut içerik dosyaları korunmuştur.
- Gizli bilgiye benzeyen anahtar/token/özel anahtar desenleri tespit edilmedi.

## Uygulanan değişiklikler

1. `README.md`: repo rozetleri, bozuk yerel klasör referansları ve ölü profil bağlantısı düzeltildi; doğrulama bölümü eklendi.
2. `.gitignore`: coverage ve pytest önbelleği çıktıları eklendi.
3. CI için `push` ve `pull_request` olaylarında Python 3.x ile `compileall` çalıştıran workflow hazırlandı ancak GitHub'ın `workflows` yetki kısıtı nedeniyle uzak depoya eklenmedi.

## Doğrulama

Başarılı kontroller:

- `python3 -m compileall -q .`
- Depodaki tüm `*.py` dosyalarının Python 3 ile doğrudan çalıştırılması
- README içindeki yerel bağlantıların dosya/klasör olarak mevcut olduğunun kontrolü
- README içindeki harici rozet ve profil URL'lerinin HTTP 200 döndürdüğünün kontrolü
- Git çalışma ağacının değişiklik öncesinde temiz olduğunun kontrolü

## Giderilmeyen veya kapsam dışı noktalar

- Projede otomatik birim testleri veya paket yöneticisi manifestosu bulunmadığı için davranışsal test paketi ve bağımlılık kurulumu eklenmedi; amaç eğitim örneklerini korumaktı.
- `test.txt` mevcut depoda tutuldu; yeni eklenmiş görünse de içeriği ve amacı belirsiz olduğundan güvenli olmayan bir silme yapılmadı.
- Python örneklerinin bazıları öğretim amacıyla modül yüklenirken çıktı üretmektedir; kapsamlı API yeniden tasarımı veya davranış değişikliği yapılmadı.
- GitHub App yetkisi `.github/workflows` dosyası oluşturma/güncelleme izni vermediği için CI yapılandırması uzak depoda eksik kaldı; bu, `workflows` yetkili bir kimlikle ayrıca eklenmelidir.
