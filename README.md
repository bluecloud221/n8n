# Self-Hosted n8n Kurulumu

Bu proje, Docker üzerinde çalışan tam güvenli bir n8n kurulumudur.

## Kurulum Adımları

### 1. Şifrenizi Değiştirin
`.env` dosyasını açın ve `N8N_BASIC_AUTH_PASSWORD` değerini güçlü bir şifre ile değiştirin.

### 2. Docker Container'ı Başlatın
```bash
docker-compose up -d
```

### 3. Durumu Kontrol Edin
```bash
docker-compose ps
docker-compose logs -f n8n
```

### 4. n8n'e Erişin
Tarayıcınızda şu adresi açın:
```
http://localhost:5678
```

Giriş bilgileri:
- Kullanıcı adı: `admin`
- Şifre: `.env` dosyasında belirlediğiniz şifre

## Dışarıdan Erişim

Sunucunuza dışarıdan erişmek için:

1. **Firewall'da port açın:**
```bash
# Windows Firewall
netsh advfirewall firewall add rule name="n8n" dir=in action=allow protocol=TCP localport=5678

# Linux (ufw)
sudo ufw allow 5678/tcp
```

2. **Sunucu IP'niz ile erişin:**
```
http://SUNUCU_IP_ADRESINIZ:5678
```

## Yönetim Komutları

### Container'ı Durdur
```bash
docker-compose stop
```

### Container'ı Başlat
```bash
docker-compose start
```

### Container'ı Yeniden Başlat
```bash
docker-compose restart
```

### Container'ı Kaldır
```bash
docker-compose down
```

### Logları Görüntüle
```bash
docker-compose logs -f n8n
```

## Veri Yedekleme

Tüm n8n verileriniz `./n8n_data` klasöründe saklanır. Bu klasörü yedekleyerek verilerinizi koruyabilirsiniz.

```bash
# Yedekleme
tar -czf n8n_backup_$(date +%Y%m%d).tar.gz n8n_data/

# Geri Yükleme
tar -xzf n8n_backup_YYYYMMDD.tar.gz
```

## Güvenlik Notları

- ✅ Basic Authentication aktif
- ✅ Şifre korumalı giriş
- ✅ Secure cookie hatası yok
- ✅ Tüm veriler kalıcı olarak saklanıyor
- ✅ Container otomatik yeniden başlıyor

## Sorun Giderme

### Container çalışmıyor mu?
```bash
docker-compose logs n8n
```

### Port zaten kullanımda mı?
`.env` dosyasında `N8N_PORT` değerini değiştirin ve `docker-compose.yml` dosyasındaki port eşleştirmesini güncelleyin.

### Şifremi unuttum?
`.env` dosyasında yeni bir şifre belirleyin ve container'ı yeniden başlatın:
```bash
docker-compose restart
```
