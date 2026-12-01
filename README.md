# Uso Together

Oda koduyla YouTube videosunu birlikte izlemeye yönelik bir web prototipi. Arayüzde oynatma eşitleme, yazışma ve bas-konuş kontrolleri bulunur. Sunucu, oda olayları ve ses bağlantısı sinyallerini Socket.IO üzerinden iletir.

## Depo yapısı

- [`frontend/`](frontend/) tarayıcı arayüzünü, YouTube oynatıcısını, yazışma ve ses kodunu içerir.
- [`uso-together-backend/`](uso-together-backend/) Express ve Socket.IO sunucusunu içerir. Sunucu aynı adresten ön yüzü de sunacak şekilde yapılandırılmıştır.

## Yerel geliştirme

Node.js ve npm gerekir. Sunucu için tanımlı giriş dosyası [`server.js`](uso-together-backend/server.js), varsayılan adresi `http://localhost:3000` ve bağlantı noktası ayarı `PORT` ortam değişkenidir.

```sh
cd uso-together-backend
npm ci
node server.js
```

Mevcut sürümde sunucunun başlangıcını engelleyen bir hata bulunuyor. Oda, eşitleme ve yazışma akışını kontrol etmek için önce sunucunun hatasız açılması, ardından aynı adreste iki tarayıcı sekmesinin açılması gerekir. Mikrofon için tarayıcı izni ve güvenli bir bağlam (örneğin localhost) gerekir.
