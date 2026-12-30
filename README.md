# Oltalama-Link-kontrolc-s-
Bildiğimiz linkin güvenlimi yoksa değilmi sorusunun cevabını söyleyen link kontrolcüsü :D
# Python Oltalama (Phishing) Link Kontrol Aracı

Kullanıcının girdiği web sitesi bağlantılarındaki temel güvenlik risklerini tespit etmek amacıyla Python ile geliştirilmiş başlangıç seviyesi bir kontrol aracıdır.

# Ne Kontrol Eder?
* Bağlantının güvenli protokol (`HTTPS`) kullanıp kullanmadığını,
* Link içerisinde yanıltıcı yönlendirme işareti (`@`) bulunup bulunmadığını,
* Sahte alan adlarında sıkça kullanılan tire (`-`) işaretini kontrol eder.

# Nasıl Çalıştırılır?
```bash
python phishing_kontrol.py
```

