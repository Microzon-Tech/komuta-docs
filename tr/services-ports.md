# Erişim ve Portlar

**Servis Detay → Yapılandırma → Erişim ve portlar** sayfası, servisin genel URL'ini kimlerin açabileceğini (erişim koruması) ve trafiğin hangi porttan gireceğini bir arada gösterir. Sayfanın üstündeki **Genel erişim** özeti, trafiğin servise nasıl ulaştığını adım adım (alan adları → ağ geçidi → erişim kontrolü → portlar → pod'lar) gösterir.

Portlar, servisinize trafiğin hangi kapıdan gireceğini ve uygulamanın içindeki hangi porta yönleneceğini belirler. Bir servis dışarıdan istek alacaksa en az bir port tanımlı olmalıdır.

![alt text](https://cdn.komuta.io/docs/tr/images/ports/services-ports-page.png)
---

## Port Tanımı

Her port kaydında girilen değerler:

- **Ad** — portu ayırt etmek için kullanılan etiket (`http`, `grpc` gibi).
- **Port** — servise dışarıdan gelen isteğin ulaştığı numara.
- **Hedef port** — uygulamanın container içinde dinlediği numara. İkisi farklı olabilir; trafik porttan hedef porta yönlendirilir.
- **Protokol** — TCP, UDP veya SCTP.
- **Birincil** — servisin varsayılan giriş noktası. Domain bağlandığında trafik bu porta gider.
- **Aktif** — kapalıyken port tanımlı kalır ama uygulamaya bağlanmaz.

Port ve hedef port 1 ile 65535 arasında bir değer alır.

![alt text](https://cdn.komuta.io/docs/tr/images/ports/services-ports-add-port.png)

---

## Özel Ağ (Mesh)

Servis, özel ağ üzerinden diğer cluster'larınıza açılabilir. Bu durumda uygulamalar birbirine public ingress olmadan, doğrudan erişir — internete çıkmayan servisler arası iletişim için kullanılır.

Açıldıktan sonra hangi cluster'ların erişebildiği listelenir; bağlantı kurulumu birkaç dakika sürebilir.

![alt text](https://cdn.komuta.io/docs/tr/images/ports/services-ports-private-mesh.png)

---

## Sabit Çıkış IP'si

**Ağ ve portlar** sekmesindeki **Sabit çıkış IP'si** kartı, servisin dışarı giden isteklerini organizasyonunuzun sabit adresinden çıkarır; böylece banka ya da pazaryeri o adresi izin listesine ekleyebilir. Anahtarı açıp kapatmak servisi yeniden dağıtır. Aynı kartta sabit adresten hangi çağrıların çıkacağını seçer, bağlantıları da o adresten çıkması gereken veritabanlarını ve diğer TCP hedeflerini listeler, organizasyonunuzun kendi iki sunucusu varsa servisin hangisinden çıkacağını seçersiniz. Kurulum ve koşullar [Sabit Çıkış IP'si](static-outbound-ip.md) sayfasındadır.

---

## Erişim Koruması

Sayfanın **Kurallar**, **Kişiler**, **Makineler**, **Etkinlik** ve **Ayarlar** sekmeleri erişim korumasını yönetir: ziyaretçilerden Komuta ile giriş istenebilir, erişim belirli IP adreslerine sınırlanabilir, belirli yollar ayrıca korunabilir ya da kapatılabilir, webhook'lar ve CI araçları için ayrı izinler verilebilir. Portlar, genel URL ve özel ağ **Ağ** sekmesindedir. Ayrıntılar için [Erişim Koruması](service-access-protection.md) dokümanına bakın.

---

## İlgili Dokümanlar

- [Servis Dashboard](service-dashboard.md) — Trafiğin ingress'ten pod'lara akışı.
- [Servis Erişim Koruması](service-access-protection.md) — Servisin genel URL'ini giriş, IP izin listesi ve yol kurallarıyla korumak.
