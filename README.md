# LinguaDetect - Kısa Metinlerde Dil Tespiti

LinguaDetect, kısa metinlerin hangi dilde yazıldığını otomatik olarak belirlemek amacıyla geliştirilmiş bir doğal dil işleme ve makine öğrenmesi uygulamasıdır.

Proje, Doğal Dil İşleme dersi kapsamında üç kişilik bir ekip tarafından geliştirilmiştir.

## Desteklenen Diller

| Dil | Dil Kodu |
|---|---|
| Türkçe | tr |
| Azerbaycanca | az |
| İngilizce | en |
| Almanca | de |
| İspanyolca | es |
| Portekizce | pt |

## Projenin Özellikleri

- 1–15 kelimelik metinlerde dil tespiti
- Karakter n-gram tabanlı kalibre edilmiş SVM modeli
- Sözlük destekli hibrit karar mekanizması
- Dil olasılıklarının görselleştirilmesi
- Streamlit tabanlı kullanıcı arayüzü
- Tek kelimelik ve kısa ifadelerin analizi
- Analiz yönteminin ve ilk model tahmininin gösterilmesi

## Kullanılan Teknolojiler

- Python 3.13.9
- Scikit-learn
- Streamlit
- Pandas
- NumPy
- Joblib
- Wordfreq

## Veri Seti

Projede Mozilla Common Voice Text Language Identification veri setinden yararlanılmıştır. Altı dil için veri seçimi, temizleme, tekrar kontrolü, dengeleme ve eğitim/test ayrımı işlemleri gerçekleştirilmiştir.

Ana veri seti yaklaşık 2 GB boyutunda olduğu için GitHub deposuna dahil edilmemiştir. Eğitilmiş model ve uygulamanın ihtiyaç duyduğu sözlük dosyaları ile uygulama çalıştırılabilmektedir.

Veri kaynağı:
https://mozilladatacollective.com/datasets/cmj8ddapc02c8mb07l6wyr882

Common Voice veri seti lisansı: CC0-1.0.

## Model Mimarisi

Uygulamada karakter n-gram özelliklerini kullanan kalibre edilmiş SVM modeli bulunmaktadır.

Kullanıcının girdiği metin SVM modeli ile analiz edilir. Özellikle tek veya iki kelimelik metinlerde sözlük bilgileri de değerlendirilerek nihai dil tahmini oluşturulur.

## Performans Sonuçları

| Değerlendirme Ölçütü | Sonuç |
|---|---:|
| Genel Accuracy (SVM) | %96,94 |
| Genel Accuracy (Hibrit) | %97,18 |
| Genel Macro F1 (Hibrit) | %97,06 |
| Kısa Metin Accuracy (Hibrit) | %91,25 |
| Kısa Metin Macro F1 (Hibrit) | %87,63 |
| Uzun Metin Accuracy (Hibrit) | %99,72 |

**Değerlendirme notu:** Bu sonuçlar, örtüşen metinlerin filtrelendiği değerlendirme kümesinde elde edilmiştir. Tamamen bağımsız ve daha önce hiç görülmemiş bir test kümesine ait sonuçlar olarak değerlendirilmemelidir.

## Uygulama Ekran Görüntüleri

### Ana Kullanıcı Arayüzü

![Ana kullanıcı arayüzü](screenshots/ana_ekran.png)

### Türkçe Metin Analizi

![Türkçe dil tahmini](screenshots/turkce_tahmin.png)

Türkçe olarak girilen örnek cümle %99,7 SVM güveniyle doğru sınıflandırılmıştır.

### Sözlük Destekli Hibrit Tahmin

![Hibrit dil tahmini](screenshots/hibrit_tahmin.png)

Despacito kelimesi SVM modeli tarafından Portekizce olarak tahmin edilmiş, sözlük destekli mekanizma tarafından İspanyolca olarak düzeltilmiştir.

### Birden Fazla Dilde Kullanılan Kelimeler

![Ortak kelime analizi](screenshots/ortak_kelime.png)

Casa kelimesi hem İspanyolcada hem Portekizcede kullanılmaktadır. Bu durum, bağlam içermeyen tek kelimelik girdilerde dil tespitinin sınırlılıklarını göstermektedir.

## Kurulum ve Çalıştırma

Projeyi bilgisayarınıza indirin veya klonlayın.

Proje klasöründe terminal açarak gerekli bağımlılıkları yükleyin:

```bash
python -m pip install -r requirements.txt
```

Uygulamayı başlatın:

```bash
streamlit run app.py
```

Uygulama internet tarayıcısında açılacaktır.

## Proje Dosya Yapısı

```text
kisa_metin_dil_tespiti/
├── app.py
├── nihai_hibrit.py
├── optimize_hibrit.py
├── hibrit_dil_tespiti.py
├── requirements.txt
├── README.md
├── .gitignore
├── data/
│   ├── alti_dil_sozlugu.csv
│   └── gelismis_kelime_sozlugu.csv
├── models/
│   └── kalibre_svm_modeli.pkl
└── screenshots/
    ├── ana_ekran.png
    ├── turkce_tahmin.png
    ├── hibrit_tahmin.png
    └── ortak_kelime.png
```

## Sınırlılıklar

- Uygulama yalnızca belirtilen altı dili desteklemektedir.
- Tek kelimelik ve birden fazla dilde ortak kullanılan ifadelerde kesin dil tespiti her zaman mümkün değildir.
- SVM güven yüzdesi, tahminin kesinlikle doğru olduğunu göstermez.
- Sözlük müdahalesiyle değiştirilen tahminler için ayrı bir kalibre edilmiş hibrit güven yüzdesi hesaplanmamaktadır.

## Kaynaklar

- Mozilla Common Voice: https://mozilladatacollective.com/datasets/cmj8ddapc02c8mb07l6wyr882
- Scikit-learn: https://scikit-learn.org/
- Streamlit: https://streamlit.io/
- Wordfreq, Robyn Speer: https://github.com/rspeer/wordfreq

Wordfreq: Copyright 2022 Robyn Speer.
Wordfreq kaynaklı veri bileşenleri için upstream atıf ve lisans koşulları geçerlidir:
https://github.com/rspeer/wordfreq/blob/master/NOTICE.md

## Akademik Kullanım

Bu proje eğitim ve akademik çalışma amacıyla geliştirilmiştir.

## Veri Kaynakları ve Lisans Bilgileri

Mozilla Common Voice kaynaklı veriler proje kapsamında filtrelenmiş ve düzenlenmiştir. Kaynak veri seti CC0-1.0 lisansına sahiptir.

Wordfreq kaynaklı sözlük verileri filtrelenerek ve düzenlenerek kullanılmıştır. Wordfreq kaynaklı veri bileşenleri CC BY-SA 4.0 lisans koşullarına tabidir.

- Wordfreq - Robyn Speer
- Google Books Ngrams
- OpenSubtitles
- SUBTLEX - Marc Brysbaert ve çalışma arkadaşları
- Diğer kaynak ve atıflar: https://github.com/rspeer/wordfreq/blob/master/NOTICE.md
- Veri lisansı: https://creativecommons.org/licenses/by-sa/4.0/

Bu veri lisansı proje kaynak kodunun lisansından ayrıdır.
