# C++ Cache Simulator (V4.0 Modular)

3 seviyeli (**L1 / L2 / L3**) hiyerarşik önbellek (cache) mimarisini, farklı değiştirme algoritmalarını (*replacement policies*), ön-getirici (*next-line prefetcher*), DMA gecikme etkilerini ve kesme (*interrupt*) cezalarını simüle eden modüler C++17 uygulaması.

## Özellikler

* **3 Seviyeli Cache Hiyerarşisi:** Yapılandırılabilir L1, L2, L3 önbellek boyutları, yolluluk (*associativity*), gecikme süreleri ve blok boyutu (`config.txt`).
* **5 Değiştirme Algoritması (`ReplacementPolicy`):**
  * `LRU` (*Least Recently Used*)
  * `FIFO` (*First-In, First-Out*)
  * `LFU` (*Least Frequently Used*)
  * `PLRU` (*Pseudo-LRU* — 64-bit ağaç tabanlı)
  * `RANDOM`
* **Donanım Modülleri:**
  * *Next-Line Prefetcher* (L1 read miss durumunda bir sonraki bloğu önceden getirir)
  * *DMA* gecikme ve buffer drop simülasyonu
  * *Interrupt* (kesme) gecikme cezası
* **Bellek Eşlemeli Yapı:** Cache blok dizisi Windows `CreateFileMappingA` / `MapViewOfFile` ile yönetilir (kopyalama korumalı).
* **Performans Metrikleri:** Hits / Misses, Hit Rate, Read/Write ayrımı, RAM erişim sayısı, AMAT, CPI, P95 gecikme, Jitter ve RAM bant genişliği (3.0 GHz varsayımıyla).
* **CSV Çıktısı & Karşılaştırma:** Sonuçlar `simulation_results.csv` ve `comparison_results.csv` dosyalarına eklenir.
* **Trace Üreteci:** `TraceGenerator.cpp` ile 5 farklı bellek erişim deseni (`streaming`, `random`, `gaming`, `looping`, `thrashing`) üretilebilir.

## Proje Yapısı

```text
.
├── CacheSim.h          # CacheLevel, MemorySystem, Config ve metrik hesaplamaları
├── main.cpp            # Etkileşimli konsol arayüzü ve test modları
├── TraceGenerator.cpp  # Sentetik .trace dosya üreteci (her biri 100.000 erişim)
└── config.txt          # Varsayılan simülasyon yapılandırması
```

## Gereksinimler

* **C++17** destekli derleyici (ör. MinGW-w64 / MSYS2 `g++`)
* **Windows** (`CacheLevel` şu an bellek eşleme için Windows API `windows.h` kullanmaktadır)

## Derleme

```bash
# Simülatörü derle
g++ -std=c++17 -O2 -Wall -Wextra main.cpp -o cachesim.exe

# (İsteğe bağlı) Trace üretecini derle
g++ -std=c++17 -O2 -Wall -Wextra TraceGenerator.cpp -o tracegen.exe
```

## Kullanım

1. Örnek `.trace` dosyalarını oluşturun:
   ```bash
   ./tracegen.exe
   ```
   Bu komut aynı klasörde `streaming.trace`, `random.trace`, `gaming.trace`, `looping.trace` ve `thrashing.trace` dosyalarını üretir.

2. Simülatörü başlatın (`config.txt` aynı klasörde olmalıdır):
   ```bash
   ./cachesim.exe
   ```

3. Menü seçenekleri:
   * **1 — Tek Trace Dosyası Çalıştır:** Seçilen dosya, algoritma ve prefetcher ayarıyla tek simülasyon çalıştırır ve raporu `simulation_results.csv` dosyasına yazar.
   * **2 — Klasördeki Tüm Dosyaları Tara (Batch):** Klasördeki tüm `.trace` dosyalarını sırayla test eder.
   * **3 — Karşılaştırma Modu:** Birden fazla algoritma / prefetcher kombinasyonunu aynı trace üzerinde karşılaştırır ve `comparison_results.csv` dosyasına kaydeder.
   * **4 — Donanım Analizi (Associativity Testi):** L1 yolluluğunu `1-Way (Direct)` ile `32-Way` arasında tarayarak hit rate, cycle ve bant genişliği etkisini tablo halinde gösterir.
   * **5 — Geçmiş Sonuçları Temizle:** `simulation_results.csv` ve `comparison_results.csv` dosyalarını siler.

## Yapılandırma (`config.txt`)

| Anahtar | Varsayılan | Açıklama |
| --- | --- | --- |
| `L1_SIZE` / `L2_SIZE` / `L3_SIZE` | `32768` / `262144` / `2097152` | Cache boyutları (byte) |
| `L1_ASSOCIATIVITY` / `L2_ASSOCIATIVITY` / `L3_ASSOCIATIVITY` | `4` / `8` / `16` | Yolluluk sayısı (2'nin kuvveti olmalı) |
| `L1_LATENCY` / `L2_LATENCY` / `L3_LATENCY` | `4` / `12` / `40` | Erişim gecikmeleri (cycle) |
| `RAM_LATENCY` | `200` | Ana bellek gecikmesi (cycle) |
| `BLOCK_SIZE` | `64` | Cache satır boyutu (byte, 2'nin kuvveti olmalı) |
| `ALGORITHM` | `LRU` | `LRU`, `FIFO`, `LFU`, `PLRU`, `RANDOM` |
| `PREFETCHER_ENABLED` | `0` | Next-line prefetcher (`1` / `true` veya `0`) |
| `DMA_ENABLED` / `DMA_CHANCE_PERCENT` / `DMA_PENALTY` | `0` / `0` / `50` | DMA simülasyon ayarları |
| `INTERRUPT_FREQ` / `INTERRUPT_PENALTY` | `0` / `200` | Kesme sıklığı (komut) ve cezası (cycle) |

## Trace Dosya Formatı

Her satır erişim türü ve onaltılık (hexadecimal) adres içerir:

```text
R 10000000
W 10000040
R 10000080
```

Desteklenen erişim türleri: `I`, `L`, `R` (Load), `S`, `W` (Store), `M` (Modify = Load + Store).

## Çıktı Dosyaları

* **`simulation_results.csv`:** Her cache katmanı (`L1`, `L2`, `L3`) için hit/miss, hit rate, read/write dağılımı, RAM erişimi, AMAT, CPI, P95, jitter, drop ve bant genişliği.
* **`comparison_results.csv`:** Karşılaştırma modunda denenen her modelin özet performans metrikleri.
