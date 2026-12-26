# MTK Mali GPU Kontrol

Root erişimli **MediaTek / Mali / Immortalis** cihazlar için dinamik GPU frekans kontrolü, kademeli termal koruma ve canlı izleme uygulaması.

> **Geliştirme Notu:** Bu proje tamamen telefon üzerinden **Termux**, **Gemini 4 Helium** ve **AIDE Pro** kullanılarak geliştirilmiştir.
>
> **Kullanım Notu:** Kaynak kod olarak paylaşılmıştır. **Kişisel kullanım ve kendi cihazınıza uyarlama için serbesttir; izinsiz yeniden dağıtım yapmayın.**

## Özellikler
- **Çoklu sürücü desteği:** `GPUFreq v2` (DualBuck dahil), `GPUFreq v1`, `/sys/kernel/gpu`, sıkı filtreli `devfreq` ve `GED DVFS`
- **Kademeli termal koruma:** `75°C / 85°C / 90°C` tavan kısma ve `100°C` üstünde otomatik fabrika ayarına sıfırlama
- **Donanım güvenliği:** Voltaj değiştirmez, fabrika OPP sınırlarının dışına overclock yapmaz ve `ufshci`, `dvfsrc`, `apu` gibi GPU dışı `devfreq` aygıtlarını kara listeyle atlar
- **Doğrudan test edilmiş cihaz:** POCO X8 Pro Max (`mt6991`, Immortalis-G925)

## Kendi Telefonunuza Göre Uyarlama ve Termux ile Hızlı Güncelleme

### 1. Cihaz bilgilerinizi Termux'tan alın
Aşağıdaki komutu Termux'a yapıştırıp çalıştırın:

```bash
su -c '
echo "SoC: $(getprop ro.soc.model) | HW: $(getprop ro.hardware) | Android: $(getprop ro.build.version.release)"
ls -d /proc/gpufreq* /sys/kernel/gpu /sys/class/devfreq/* /sys/class/misc/mali* 2>/dev/null
for z in /sys/class/thermal/thermal_zone*; do
  [ -d "$z" ] && echo "$(basename "$z"): $(cat "$z/type" 2>/dev/null) = $(cat "$z/temp" 2>/dev/null)"
done
' > /storage/emulated/0/Download/cihaz_bilgisi.txt
```

### 2. Yapay zekâya verilecek istem (Prompt)
`MTKGpuKontrol_GitHub.zip` dosyasını (veya `MainActivity.java` dosyasını) ve oluşturduğunuz `cihaz_bilgisi.txt` dosyasını yapay zekâya yükleyip şu metni yapıştırın:

> "Bu MTK Mali GPU Kontrol projesini benim cihazıma göre uyarla. Eklediğim `cihaz_bilgisi.txt` çıktısındaki gerçek GPU ve thermal_zone yollarını kullan. Şunlara KESİNLİKLE dokunma: voltaj ayarı veya overclock ekleme, `DEVFREQ_BLACKLIST`, `101°C` acil sıfırlama, `runRoot` içindeki `{ command; } 2>&1` yapısı, `parseThermalValueC` tam satır regex'i, `synchronized(dataLock)` güvenliği ve Java 7 uyumluluğu (lambda/`::`/`Optional`/`var` yok). Görsel yapıyı ve drawable dosyalarını koru. **Güncellemeyi bana tek tek dosya kopyalamakla uğraştırmadan, doğrudan Termux'a yapıştırıp `/storage/emulated/0/AideProjects/MTKGpuKontrol` içindeki ilgili dosyaları otomatik güncelleyeceğim tek bir Termux komutu olarak ver.**"

### 3. Termux + AIDE Pro ile hızlı güncelleme ve derleme
Bundan sonraki her değişiklik veya iyileştirmede:
1. Yapay zekânın verdiği **Termux komutunu** yapıştırıp çalıştırın (dosyalar anında güncellenir).
2. **AIDE Pro** uygulamasını açıp **Play (▶)** butonuna basarak APK'yı derleyip kurun.

## Uyarı
Root yetkisiyle çekirdek düğümlerine yazma yapılır. İlk kurulumda **`TEŞHİS KOPYALA`** çıktısından sıcaklık (°C) ve seçilen `devfreq` yolunun doğru olduğunu kontrol edin. Tüm sorumluluk kullanıcıya aittir.
