# Bilişim Kulübü Sunucusu

BSAT 2026-2027 Güz dönem ödevi.

- **Ad Soyad:** Muzaffer Enes Alıcıoğlu
- **Port:** 8300 → http://localhost:8300

## Adımlar

**Adım 0 — Depo:** GitHub'da `bsat-kulup-sunucu` adında herkese açık bir depo açtım. Bilgisayarımda SSH anahtarı oluşturup GitHub'a ekledim, depoyu `~/kulup-sunucu` klasörüne klonladım.

**Adım 1 — Makine:** `free -h`, `df -h /`, `nproc` ve `ip -br a` ile makineye baktım. 30 GB bellek, 20 çekirdek var; kök diskin %61'i dolu; IP adresim 192.168.1.105 (wlo1).

**Adım 2 — Kulüp klasörü:** `kulup` grubunu açıp kendimi ekledim. `/srv/kulup` klasörünün sahibini ben, grubunu `kulup` yaptım ve izinlerini 775 (`drwxrwxr-x`) olarak ayarladım.

**Adım 3 — Nginx:** Nginx'i kurdum; ayar dosyasında portu 8300, kök klasörü `/srv/kulup` yaptım. `nginx -t` ile denetleyip servisi yeniden başlattım ve açılışta başlayacak şekilde etkinleştirdim. İlk başlatma başarısız oldu, çünkü 80 portunu makinedeki başka bir uygulamanın (ONLYOFFICE) nginx'i kullanıyordu; port 8300'e geçince düzeldi.

**Adım 4 — Duyuru betiği:** `duyurular.txt` dosyasına duyuruları yazdım. `duyuru.sh` betiğinde duyuru sayısını `cat | wc -l` ile, zamanı `date` ile buldum. Betik her 5 dakikada bir cron ile çalışıyor; yeni eklediğim duyurunun birkaç dakika sonra sayfaya geldiğini gördüm.

**Adım 5 — Ağ kontrolü:** `ss -tln | grep 8300` ile portun dinlendiğini, `curl -I` ile sunucunun `200 OK` döndüğünü gördüm. Sayfayı tarayıcıda da açtım.

**Adım 6 — Günlükler:** `journalctl` ile nginx servisinin son kayıtlarına, `tail` ile erişim günlüğüne baktım. Erişim günlüğünde isteğin hangi adresten, ne zaman geldiği, hangi sayfanın istendiği ve yanıt kodu (200, favicon için 404) görünüyor.

**Adım 7 — Yedek:** `~/yedek` klasörünü açıp `/srv/kulup` klasörünü `tar` ile tarihli bir arşive (`kulup-2026-12-18.tar.gz`) yedekledim ve içini açmadan listeledim.

**Adım 8 — README ve GitHub:** Her adımın sonunda kanıt dosyasını commit'leyip GitHub'a gönderdim.

## Yapay zekâ kullanımı

Bu ödevde Claude Code (Anthropic'in yapay zekâ asistanı) kullandım. Ödev metnini inceleyip plan çıkardı; GitHub deposunu açtı ve SSH anahtarını ekledi; adımlardaki komutları benim bilgisayarımda çalıştırdı, `duyuru.sh` betiğinin iki eksik satırını tamamladı, commit'leri attı ve bu README'nin taslağını yazdı. Ardından kanıt dosyalarındaki çıktıları ve komutları kendim inceledim.
