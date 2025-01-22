- F-Droid uygulaması üzerinden veya [doğrudan bu link üzerinden](https://github.com/aj3423/SpamBlocker/releases/latest/download/app-release.apk) ```SpamBlocker``` uygulamasını indirin ve kurun.
- Uygulamaya çalıştırıp gerekli izinleri verdikten sonra ```Ayarlar``` sekmesindeki ```İş Akışları``` > ```Yeni``` > ```İçe Aktar``` seçeneğini seçtikten sonra ```Yapılandırma Metni``` yazan yere aşağıdaki kod yapıştırıp ```İçe Aktar``` butonuna basın:
```
{
    "id": 3,
    "desc": "Turkish Spam Numbers",
    "schedule": {
        "type": "Daily",
        "time": {
            "hour": 0,
            "min": 0
        }
    },
    "actions": [
        {
            "type": "HttpDownload",
            "method": 0,
            "url": "https://github.com/symbuzzer/Turkish-Spam-Numbers/releases/latest/download/SpamBlocker.csv",
            "header": "",
            "body": ""
        },
        {
            "type": "ParseCSV",
            "columnMapping": "{'number': 'pattern'}"
        },
        {
            "type": "ConvertNumber",
            "from": "(\\+90)",
            "flags": 5,
            "to": ""
        },
        {
            "type": "ImportToSpamDB",
            "importReason": "Manually"
        }
    ],
    "enabled": true,
    "workUUID": "369a8a0c-8bc4-4387-86ca-d466af9c1bda"
}
```
- Kodu ekledikten sonra yine ```Ayarlar``` sekmesinde en üstten ```Etkinleştir``` seçeneğini aktif edin.
- ```Etkinleştir``` seçeneği aktif edildikten sonra yeni açılan menüden ```Veritabanı``` seçeneğini aktif edin.
- Bu işlemden sonra uygulamadan ayrılarak telefonunuzu normal şekilde kullanmaya devam edebilirsiniz.

*Not: Yukarıda belirtilenler Turkish Spam Numbers listesini kullanmak için gerekli minimum ayarlardır.*