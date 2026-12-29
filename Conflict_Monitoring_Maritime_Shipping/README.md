# Deniz taşımacılığında çatışma durumlarının izlenmesi

**Hazırlayan:** Fatma Kuşçu Koç  
**GitHub:** [fkuscukoc](https://github.com/fkuscukoc)

Ocak–Haziran 2024 döneminde Karadeniz, Doğu Akdeniz ve Yemen çevresindeki uydu tespitleri ile çatışma haberleri arasındaki coğrafi ve zamansal ilişki incelenir. Haber eşleşmesi, bir çatışmanın gerçekleştiğini kanıtlamaz.

## Dosyalar

- `Conflict_Monitoring_Final.ipynb` veri toplama, SQL, DBSCAN, eşleştirme, Welch testi, sınıflandırma, dashboard ve tartışmayı içerir.
- `ukrinform_2024.csv` tarih, başlık ve bağlantıdan oluşan 2.010 satırlık sabit arşiv örneklemidir. Notebook ile aynı klasörde tutun.
- `requirements.txt` Python ortamının bağımlılıklarını listeler.
- `dashboard.png` bölüm 10.2 çalışınca aynı klasörde 300 DPI olarak oluşturulur.

## Çalıştırma

Python 3.11 veya 3.12, Jupyter ve Docker Desktop kullanın. Paketlerin kurulu olmadığı yeni bir ortamda proje klasöründe şu komutu çalıştırın.

```bash
python -m pip install -r requirements.txt
```

Docker Desktop açıkken mevcut konteyneri kontrol edin.

```bash
docker ps -a
```

`proj-postgres` durdurulmuşsa yalnızca `docker start proj-postgres` çalıştırın. Çalışıyorsa yeni konteyner oluşturmayın. **İlk kurulumda**, isim ve 5432 portu boşsa aşağıdaki tek satır yeterlidir. Parolasız erişim yalnız yerel geliştirme içindir.

```bash
docker run --name proj-postgres -e POSTGRES_USER=proj -e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=conflict_monitoring -p 127.0.0.1:5432:5432 -d postgres:16
```

Notebook proje tablolarını yeniden oluşturur. İstenirse mevcut çalışmanın yedeği terminalde aşağıdaki komutlarla alınabilir. Yedeği depoya yüklemeyin.

```bash
docker exec proj-postgres pg_dump -U proj -d conflict_monitoring -Fc -f /tmp/conflict_backup.dump
docker cp proj-postgres:/tmp/conflict_backup.dump ./conflict_backup.dump
```

Jupyter'ı proje klasöründe açın. Kernel → Restart & Run All ile tek sefer çalıştırın. `firms_raw` yoksa hücreye kendi NASA MAP_KEY anahtarınızı girin. Anahtarı dosyaya yazmayın. BBC için önce PostgreSQL, sonra yerel önbellek, ardından çevrim içi arşiv kullanılır. CNN tablosu yoksa CSV indirilir. GeoNames ve Natural Earth için internet gerekir. Ukrinform dosyasını koruyun. Arşiv sayfa numaraları değişebildiğinden yeniden indirme aynı sonuçları vermeyebilir.

## Örneklemler ve veritabanı

| Tablo | Kullanım |
|---|---|
| firms_detections | Temizlenmiş 21.297 tespit |
| thermal_events | İki günlük dönemlerde 7 km komşuluk ile 6.900 olay |
| news_articles, news_regions | İki uluslararası kaynakta 1.023 aday haber ve 1.155 bölge bağı |
| ukrinform_raw | Ukrinform arşiv örneklemi |
| news_corpus | Başlığında açık yer adı ve çatışma sözcüğü geçen 1.283 benzersiz bağlantı |
| event_matches, event_news_links | Ana çalışmada olay özellikleri ve olay-haber bağları |
| ukrinform_links | Karadeniz için ek bağlantılar |

4.28'de BBC News (405), CNN News (43) ve Ukrinform (835) başlıklarına aynı filtre uygulanmıştır. 448 BBC ve CNN kaydı, 1.023 adayın alt kümesidir. Rakamlar toplanmaz. Birden fazla haber aynı olayı anlatabilir. Filtreler otomatik olduğundan yanlış eşleşmeler mümkündür.

7.1–7.14 ve 8–11'de bölgelere aynı iki kaynaktan bakılır. Haber metninde şehir ve çatışma sözcüğü aynı cümlede aranır. Yayın 0–3 gün içerisinde olmalı ve şehir merkezi olaya en fazla 50 km uzaklıkta bulunmalıdır. Ana çalışmada 539 olay eşleşmiştir (%7,81). En yüksek oran Doğu Akdeniz'dedir (%22,52). Karadeniz'de 352, Doğu Akdeniz'de 179, Yemen'de 8 olay eşleşmiştir.

7.15'te Ukrinform başlıklarındaki şehirleri eklemekle bulunan farklı olay sayısı ayrıca hesaplanır. Ukrayna odaklı bir kaynağı yalnız bir bölgeye eklemek karşılaştırmayı etkiler. Bu nedenle ek analiz ana model etiketlerini veya dashboard'u değiştirmez.

## Kaynaklar

- 28.12.2026 • [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/api/area/) • VIIRS_SNPP_SP, en fazla beş günlük istekler
- 28.12.2026 • [BBC News](https://huggingface.co/datasets/RealTimeData/bbc_news_alltime) • Hugging Face satır API'si
- 28.12.2026 • [CNN News](https://huggingface.co/datasets/heresanurag/CNN_NEWS_DATASET) • çevrim içi CSV
- 29.12.2026 • [Ukrinform](https://www.ukrinform.net/rubric-ato/block-lastnews?page=1100) • savaş arşivinde 1155–951 aralığında üçer sayfa arayla 69 sayfa, tarih filtresi ve bağlantı tekilleştirmesi
- 29.12.2026 • [GeoNames](https://download.geonames.org/export/dump/) • cities15000, CC BY 4.0
- 29.12.2026 • [Natural Earth](https://github.com/nvkelso/natural-earth-vector) • ülke sınırları

## Teslim ve sunum

Çalıştırma sonunda 4.28'de kaynak toplamlarını, 7.15'te ek olay sayısını, 10.2'de görseli ve yeni sayılarla Markdown yorumlarının tutarlılığını kontrol edin. Defteri çıktılarla kaydedin. Bu klasördeki dört proje dosyasını ve oluşan dashboard.png dosyasını ders için çatalladığınız GitHub deposuna ekleyin.

12 dakikalık sunum önerisi • 2 dakika araştırma sorusu ve veri kaynakları, 4 dakika kümeleme, eşleşme ve model sonuçları, 4 dakika soru-cevap, 2 dakika sınırlılıklar ve gelecek çalışmalar.
