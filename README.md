# C++ Cache Simulator (V4.0 Modular)

3 seviyeli (**L1 / L2 / L3**) hiyerarşik önbellek (cache) mimarisini, farklı değiştirme algoritmalarını (*replacement policies*), ön-getirici (*next-line prefetcher*), DMA gecikme etkilerini ve kesme (*interrupt*) cezalarını simüle eden modüler C++17 uygulaması.

## Mimari Akış

```mermaid
flowchart LR
    CPU["CPU Erişimi (R / W / M)"] --> L1["L1 Cache (4 cycle)"]
    L1 -- "Miss" --> L2["L2 Cache (12 cycle)"]
    L2 -- "Miss" --> L3["L3 Cache (40 cycle)"]
    L3 -- "Miss" --> RAM["RAM (200 cycle)"]
    L1 -. "Dirty Evict / Write-Back" .-> L2
    L2 -. "Dirty Evict / Write-Back" .-> L3
    L3 -. "Dirty Evict" .-> RAM
    L1 -. "L1 Load Miss" .-> PF["Next-Line Prefetcher"]
    CPU -. "Opsiyonel" .-> SYS["DMA & Interrupt Cezası"]
```

> Varsayılan gecikmeler `config.txt` üzerinden değiştirilebilir.

## Özellikler

* **3 Seviyeli Cache Hiyerarşisi:** Yapılandırılabilir L1, L2, L3 önbellek boyutları, yolluluk (*associativity*), gecikme süreleri ve blok boyutu.
* **5 Değiştirme Algoritması (`ReplacementPolicy`):** `LRU`, `FIFO`, `LFU`, `PLRU` (64-bit ağaç tabanlı) ve `RANDOM`.
* **Donanım Modülleri:**
  * *Next-Line Prefetcher:* L1 `LOAD` ıskalamasında bir sonraki bloğu (`address + BLOCK_SIZE`) önceden getirir.
  * *DMA Simülasyonu:* Yapılandırılabilir olasılıkla stall gecikmesi ve buffer doluluğuna göre *dropped frame* sayımı.
  * *Interrupt (Kesme):* Her `INTERRUPT_FREQ` komutta bir `INTERRUPT_PENALTY` cycle cezası.
* **Bellek Eşlemeli Yapı:** Cache satırları Windows `CreateFileMappingA` / `MapViewOfFile` ile yönetilir; `CacheLevel` kopyalamaya karşı korumalıdır (`= delete`).
* **Performans Analizi:** Hits/Misses, Hit Rate, Read/Write ayrımı, RAM erişimleri, AMAT, CPI, P95 gecikme, Jitter ve RAM bant genişliği (3.0 GHz varsayımıyla).
* **CSV Raporlama:** Tekli/toplu koşular `simulation_results.csv`, karşılaştırma koşuları `comparison_results.csv` dosyasına eklenir.

## Proje Yapısı

```text
.
├── CacheSim.h          # CacheLevel, MemorySystem, Config ve metrik hesaplamaları
├── main.cpp            # Etkileşimli konsol arayüzü ve test modları
├── TraceGenerator.cpp  # Sentetik .trace dosya üreteci (her biri 100.000 erişim)
└── config.txt          # Varsayılan simülasyon yapılandırması
```

## Değiştirme Algoritmaları

| Algoritma | Strateji | Kısa Not |
| --- | --- | --- |
| `LRU` | En uzun süredir erişilmeyen bloğu çıkarır | Genel amaçlı iş yüklerinde güçlü referans |
| `FIFO` | Kümeye ilk eklenen bloğu çıkarır | Hit olduğunda sırayı güncellemez |
| `LFU` | En az erişim sayısına (`accessCount`) sahip bloğu çıkarır | Sık kullanılan çekirdek verilerde avantajlı |
| `PLRU` | İkili ağaç bitleriyle yaklaşıksal LRU seçer | 64-way'e kadar düşük ek yükle çalışır |
| `RANDOM` | Kümeden rastgele bir yol seçer | Bazı döngüsel thrashing senaryoları için kıyas noktası |

## Sentetik Trace Desenleri (`TraceGenerator.cpp`)

Her çalıştırmada 100.000 erişimlik 5 farklı `.trace` dosyası üretir:

| Dosya | Erişim Deseni | Test Ettiği Davranış |
| --- | --- | --- |
| `streaming.trace` | %80 R / %20 W, ardışık `64B` artış | Yüksek uzamsal yerellik, prefetcher etkisi |
| `random.trace` | %60 R / %40 W, rastgele 64B hizalı adres | Düşük yerellik, maksimum miss davranışı |
| `gaming.trace` | Kod (PC+atlama), stack ve heap nesne erişimleri | Karma gerçekçi iş yükü |
| `looping.trace` | %90 çekirdek (sık tekrar), %10 gürültü | `LFU` / `LRU` farkı ve sıcak veri koruması |
| `thrashing.trace` | 600 blokluk sabit döngü (L1'i aşan küme) | Associativity ve çakışma kaynaklı thrashing |

## Örnek Test Sonuçları

Varsayılan `config.txt` (L1=`32KB / 4-way`, L2=`256KB / 8-way`, L3=`2MB / 16-way`, Block=`64B`, `DMA=OFF`, `INTERRUPT=OFF`) ile gerçek çalıştırma çıktıları:

### Algoritma ve Prefetcher Karşılaştırması (`looping.trace`)

| Model | Toplam Cycle | AMAT | L1 Hit Rate | CPI | Fark (vs LRU) |
| --- | ---: | ---: | ---: | ---: | --- |
| `LRU` | 1,221,892 | 12.22 | 82.39% | 12.22 | Referans |
| `FIFO` | 1,234,144 | 12.34 | 81.37% | 12.34 | `+1.00%` (Yavaş) |
| `LFU` | 1,187,968 | 11.88 | 85.22% | 11.88 | `-2.78%` (Hızlı) |
| `PLRU` | 1,221,712 | 12.22 | 82.40% | 12.22 | `-0.01%` (Hızlı) |
| `LRU (P+)` | 923,404 | 9.23 | 82.50% | 9.23 | **`-24.43%` (Hızlı)** |

### Associativity Etkisi (`thrashing.trace`, L1=`32KB`, Block=`64B`)

| Tasarım | L1 Hit Rate | Sim Cycles | Bandwidth |
| --- | ---: | ---: | ---: |
| Direct (1-Way) | 70.27% | 900,736 | 0.12 GB/s |
| 2-Way | 55.66% | 1,076,032 | 0.10 GB/s |
| 4-Way | 26.52% | 1,425,760 | 0.08 GB/s |
| 8-Way | 0.00% | 1,744,000 | 0.06 GB/s |
| 16-Way | 0.00% | 1,744,000 | 0.06 GB/s |
| 32-Way | 0.00% | 1,744,000 | 0.06 GB/s |

## Gereksinimler

* **C++17** destekli derleyici (ör. MinGW-w64 / MSYS2 `g++`)
* **Windows** (`CacheLevel` şu an bellek eşleme için Windows API `windows.h` kullanmaktadır)

## Derleme ve Çalıştırma

```bash
# Simülatörü derle
g++ -std=c++17 -O2 -Wall -Wextra main.cpp -o cachesim.exe

# Trace üretecini derle ve çalıştır
g++ -std=c++17 -O2 -Wall -Wextra TraceGenerator.cpp -o tracegen.exe
./tracegen.exe

# Simülatörü başlat (config.txt aynı klasörde olmalıdır)
./cachesim.exe
```

### Menü Seçenekleri

1. **Tek Trace Dosyası Çalıştır:** Seçilen dosya, algoritma ve prefetcher ayarıyla tek simülasyon çalıştırır ve raporu `simulation_results.csv` dosyasına ekler.
2. **Klasördeki Tüm Dosyaları Tara (Batch):** Klasördeki tüm `.trace` dosyalarını sırayla test eder.
3. **Karşılaştırma Modu:** Birden fazla algoritma / prefetcher kombinasyonunu aynı trace üzerinde karşılaştırır ve `comparison_results.csv` dosyasına kaydeder.
4. **Donanım Analizi (Associativity Testi):** L1 yolluluğunu `1-Way (Direct)` ile `32-Way` arasında tarayarak hit rate, cycle ve bant genişliği etkisini gösterir.
5. **Geçmiş Sonuçları Temizle:** `simulation_results.csv` ve `comparison_results.csv` dosyalarını siler.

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

## Performans Metrikleri

| Metrik | Açıklama |
| --- | --- |
| **AMAT** | *Average Memory Access Time* — toplam simüle edilen cycle / toplam L1 erişimi |
| **CPI** | *Cycles Per Instruction* — toplam simüle edilen cycle / toplam işlenen komut |
| **P95** | Her 100 komutta bir örneklenen gecikmelerin %95'lik dilimi (kuyruk gecikmesi) |
| **Jitter** | Örneklenen erişim gecikmelerinin standart sapması |
| **Bandwidth** | 3.0 GHz saat hızı varsayımıyla RAM erişimlerinden hesaplanan bant genişliği (`GB/s`) |

## Trace Dosya Formatı

Her satır erişim türü ve onaltılık (hexadecimal) adres içerir:

```text
R 10000000
W 10000040
R 10000080
```

Desteklenen erişim türleri: `I`, `L`, `R` (Load), `S`, `W` (Store), `M` (Modify = Load + Store).

## Bilinen Sınırlamalar ve Yol Haritası

* `linux-port` dalında `std::filesystem`, sabit genişlikli tamsayılar, `enum class` ve ANSI renk desteği eklenmiştir; ancak `CacheLevel` içindeki bellek eşleme hâlâ Windows API (`CreateFileMappingA` / `MapViewOfFile`) kullandığı için tam Linux derlemesi için POSIX `mmap` soyutlaması tamamlanmalıdır.
* `simulation_results.csv` dosyası tek bir simülasyonda her seviye için 3 satır (`L1`, `L2`, `L3`) yazar.
