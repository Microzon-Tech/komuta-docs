# Sabit Çıkış IP'si

Bankalar, ödeme kuruluşları ve pazaryerleri çoğu zaman yalnızca önceden bildirdiğiniz bir IP adresinden gelen istekleri kabul eder. Sabit çıkış IP'si, servislerinizin internete giden isteklerini tek ve değişmeyen bir adresten çıkarır; siz o adresi karşı tarafa bir kez bildirirsiniz.

Bunu bir şirketin tek santral numarası gibi düşünün: içeride kaç kişi ararsa arasın, karşı taraf hep aynı numarayı görür. Açmadığınız servisler cluster'ın olağan adreslerinden çıkmaya devam eder; o adresler sabit değildir.

Kurulum iki adımdır: organizasyon için çıkışın **nereden** olacağını bir kez seçersiniz, sonra bunu kullanacak **her serviste** anahtarı açarsınız.

---

## İki Seçenek

| | Komuta adresi | Kendi sunucum |
|---|---|---|
| **Adres** | Komuta'nın size ayırdığı sabit bir adres | Sizin Linux sunucunuzun adresi |
| **Ne yaparsınız** | Tek tıkla alırsınız | Sunucunuzda tek satırlık bir kurulum komutu çalıştırırsınız |
| **Ne zaman uygun** | Karşı tarafa yeni bir adres bildirebiliyorsanız | Karşı tarafta zaten izinli bir adresiniz varsa ve değiştirmek istemiyorsanız |
| **Ücret** | Adres sizde olduğu sürece | Servisleriniz sunucunuzdan çıktığı sürece; Komuta adresi de sizdeyse ek ücret yok |

Güncel aylık ücreti konsolda, onay vermeden önce görürsünüz. Ücret saatlik hesaplanır ve ekstrenize yansır.

İkisi arasında dilediğiniz zaman geçebilirsiniz. Geçiş hemen geçerli olur ve servislerinizi yeniden başlatmaz. Komuta adresiniz, kendi sunucunuza geçtiğinizde de sizde kalır.

---

## Hangi Servislerde Kullanılır

- Servis **ücretli bir planda** olmalıdır. Ücretsiz plandaki serviste anahtar açılmaz.
- Servis **Komuta'nın cluster'larında** çalışmalıdır. Organizasyonunuzun kendi bağladığı cluster'lardaki servislere sunulmaz.
- Servisler, job'lar ve cron job'lar kullanabilir. API gateway'lerde açılmaz.
- Çıkışı seçmek, kapatmak ve adresi bırakmak için organizasyon ayarlarını değiştirme yetkisi gerekir. Servisin anahtarını, o servisi düzenleyebilen herkes açıp kapatabilir.

---

## 1. Organizasyon İçin Çıkışı Seçin

Konsolda **Hesap → Sabit çıkış IP'si** sayfasını açın (`https://console.komuta.io/account/static-egress`).

### Komuta adresi

1. **Komuta adresi al** düğmesine basın.
2. Onay penceresi aylık ücreti gösterir. **Adresi al** ile onaylayın.
3. Adresiniz **Komuta adresiniz** bölümünde görünür.

Adres siz bırakana kadar organizasyonunuzundur. Aynı bölümde, bankanıza ya da pazaryerinize gönderebileceğiniz hazır bir mesaj da vardır; Türkçe ya da İngilizce kopyalayabilirsiniz.

### Kendi sunucum

Gerekenler: 64 bit (amd64 ya da arm64), systemd kullanan bir Linux sunucu ve o sunucuda root ya da sudo yetkisi. Sunucu Komuta'ya **kendisi** bağlanır; sunucunuzda dışarıya bir port açmanız gerekmez, yalnızca dışarıya 443 numaralı porttan çıkabilmesi yeterlidir.

1. **Sunucunuz** bölümünde **Kurulum komutu oluştur** düğmesine basın ve sunucuya tanıyacağınız bir ad verin.
2. Komuta tek satırlık bir komut gösterir. **Hemen kopyalayın:** komut yalnızca bir kez gösterilir, yalnızca bir kez çalışır ve pencerede yazan saate kadar geçerlidir.
3. Komutu sunucunuzda çalıştırın. Komut küçük bir ajan kurar ve sunucuyu Komuta'ya bağlar.
4. Sayfada durum **Bağlı** olur ve sunucunuzun çıkış adresi görünür. Bu adres, tünelden gönderilen gerçek bir istekle ölçülür.
5. **Kendi sunucumu kullan** düğmesine basın.

Sunucunuz Komuta'ya bir adresten bağlanıp dışarıya başka bir adresten çıkıyorsa sayfa ikisini de gösterir ve izin listesine hangisinin yazılacağını söyler.

Komutu kaybettiyseniz ya da süresi dolduysa yenisini oluşturun; yeni komut, kullanılmamış olanın yerini alır.

---

## 2. Serviste Anahtarı Açın

1. Servisi açın ve **Yapılandırma → Erişim ve portlar** sayfasında **Ağ ve portlar** sekmesine geçin.
2. **Sabit çıkış IP'si** kartındaki anahtarı açın ve **Aç ve yeniden dağıt** ile onaylayın.

Servis yeniden dağıtılır ve dışarı giden istekleri organizasyonunuzun sabit adresinden çıkmaya başlar. Anahtarı kapatmak da servisi yeniden dağıtır.

Kart ayrıca çıkıştan geçen son isteğin zamanını ve son 24 saatteki istek sayısını gösterir. Sayı yaklaşıktır ve birkaç dakika geriden gelir; fatura değildir.

---

## Uygulamanız Açısından Ne Değişir

Anahtar açıkken Komuta servise proxy ayarlarını kendisi yazar. Kodunuzu değiştirmeniz gerekmez; çoğu HTTP istemcisi bu değişkenleri kendiliğinden kullanır.

| Değişken | Ne işe yarar |
|---|---|
| `HTTPS_PROXY`, `HTTP_PROXY`, `https_proxy`, `http_proxy` | Dışarı giden isteklerin geçeceği çıkış |
| `NO_PROXY`, `no_proxy` | Çıkıştan geçmeyecek adresler: organizasyonunuzun Komuta'daki diğer servisleri ve veritabanları |
| `NODE_USE_ENV_PROXY` | Node.js'in yukarıdaki değişkenleri okumasını sağlar |
| `KOMUTA_EGRESS_PROXY_URL` | Çıkışın adresi ve servise özel parolası. **Komuta yönetiyor** etiketiyle görünür; değeri gösterilmez, düzenlenemez, silinemez, kopyalanamaz |

Bilmeniz gerekenler:

- **Aynı adlı kendi değişkenleriniz geçerli olmaz.** Anahtar açıkken bu adları Komuta yazar; kart, geçerli olmayan değişkenlerinizi listeler. Kendi `NO_PROXY` girdileriniz korunur ve Komuta'nın listesine eklenir.
- **Cluster içi istekler etkilenmez.** Diğer servislerinize ve Komuta'daki veritabanlarınıza giden bağlantılar çıkıştan geçmez.
- **Yalnızca proxy ayarını kullanan istemciler sabit adresten çıkar.** .NET, Go, Python, PHP (curl) ve Ruby istemcileri bu değişkenleri okur. Node.js'te 22.21 ve üstü ya da 24.5 ve üstü gerekir. Java gibi bu değişkenleri okumayan ortamlarda proxy'yi uygulamanızda ayrıca tanımlamanız gerekir.
- **Yalnızca HTTP ve HTTPS istekleri sabit adresten çıkar.** Dış bir veritabanına doğrudan bağlantı, SFTP ya da e-posta gibi başka protokoller proxy ayarını kullanmaz; bu bağlantılar cluster'ın olağan adreslerinden çıkmaya devam eder.
- **Açık portlar 80 ve 443'tür.** Başka bir porta ihtiyacınız varsa Komuta desteğine yazın; port organizasyonunuz için açılır. E-posta gönderim portları (25, 465, 587) açılmaz.
- **Özel ağ adreslerine çıkıştan gidilmez.** Çıkış yalnızca internetteki adreslere istek geçirir.
- **HTTPS isteklerinizin içeriği çıkışta açılmaz.** Şifreleme uygulamanızla karşı taraf arasında kalır.

### Çalıştığını doğrulayın

Servisin shell'inden, isteği yapanın adresini geri söyleyen bir adrese istek atın:

```bash
curl -s https://ifconfig.me
```

Dönen adres, sayfada gördüğünüz sabit adres olmalıdır. Adres doğruysa ama karşı taraf uygulamanızın kendi isteklerini hâlâ başka bir adresten görüyorsa, uygulamanızın HTTP istemcisi proxy ayarını kullanmıyordur.

---

## Proxy Parolasını Yenilemek

Her servisin çıkışta kendine ait bir parolası vardır. Sızdığını düşünüyorsanız kartta **Parolayı yenile** düğmesine basın. Servis yeni parolayla yeniden dağıtılır. Eski parola, kartta yazan saate kadar çalışmaya devam eder; bu yüzden hiçbir istek kesilmez. O saate kadar parola yeniden yenilenemez.

---

## Kapatmak ve Adresi Bırakmak

**Kapat** düğmesi organizasyonun çıkışını kapatır:

- Anahtarı açık bütün servislerin anahtarı kapatılır ve servisler proxy ayarları olmadan yeniden dağıtılır.
- Yenilenen pod'lar çalışmaya devam etsin diye çıkış birkaç dakika daha açık kalır.
- Komuta adresiniz **sizde kalır**; yeniden açtığınızda karşı taraftaki izin listesi çalışmaya devam eder. Adres sizde olduğu sürece ücreti de sürer.

**Adresi bırak** adresten kalıcı olarak vazgeçer:

- Aynı adresi geri alamazsınız. Adresi izin listesine eklemiş herkese yeni bir adres bildirmeniz gerekir.
- Adresin ücreti durur.
- Kullanımdaki adres bırakılamaz. Önce kendi sunucunuza geçin ya da çıkışı kapatın; kapattıysanız çıkışın kapanması için birkaç dakika bekleyin.

---

## Kendi Sunucunuzu Yönetmek

- **Sunucu bağlı değilse** anahtarı açık servislerin dışarı giden istekleri çıkışta reddedilir. İstekler başka bir adresten çıkmaz; böylece karşı taraf beklemediği bir adres görmez. Sunucu birkaç dakikadan uzun süre bağlanamazsa Komuta bildirim gönderir.
- **Ajanı güncellemek ya da sunucuyu değiştirmek için** yeni bir kurulum komutu oluşturup sunucuda çalıştırın. Komut ajanı ve kimliğini yeniler ve ajanı yeniden başlatır.
- **Ajan sunucunuzun iç ağına geçit vermez.** Özel ağ adreslerine giden istekleri kendisi de reddeder.
- **Sunucuyu ayırmak için** önce Komuta adresine geçin ya da çıkışı kapatın, sonra sayfada **Bu sunucunun bağlantısını kalıcı olarak kes** düğmesine basın. Ajanı sunucudan kaldırmak için sunucuda şunu çalıştırın:

```bash
sudo /usr/local/sbin/egress-agent-setup --uninstall
```

Komut ajanı durdurur ve kurulumun eklediği her şeyi kaldırır; sunucunuzda başka hiçbir şeye dokunmaz.

---

## Sık Karşılaşılan Durumlar

| Görünen | Anlamı | Ne yapılır |
|---|---|---|
| Serviste anahtar açılamıyor: "Ücretsiz planda sunulmuyor" | Servis ücretsiz planda | Servisi ücretli bir plana geçirin |
| Serviste "Organizasyon için çıkış seçin" | Organizasyon henüz Komuta adresi ya da kendi sunucusunu seçmedi | Seçimi **Hesap → Sabit çıkış IP'si** sayfasında yapın ya da bir organizasyon yöneticisinden isteyin |
| Anahtar açık ama son 24 saatte istek yok | Uygulama proxy ayarını kullanmıyor ya da hiç dışarı istek atmadı | Yukarıdaki doğrulama komutunu çalıştırın; gerekiyorsa uygulamada proxy'yi tanımlayın |
| "Kendi sunucum" seçilemiyor | Sunucu kurulmamış ya da şu an bağlı değil | Kurulum komutunu çalıştırın; kuruluysa ajanın çalıştığını kontrol edin: `systemctl status egress-agent` |
| "Komuta, organizasyonunuzun sabit çıkış IP'sini durdurdu" | Çıkış Komuta tarafından durdurulmuş; bu sürede ücret alınmaz | Komuta desteğine yazın |
| "Şu anda boş Komuta adresi yok" | Verilebilecek hazır bir adres kalmadı. Hazır olmayan bir adres size verilmez | Komuta desteğine yazın; yeni adres açıldığında aynı düğmeyle alırsınız. Kendi sunucunuz seçeneği bundan etkilenmez |
| "Organizasyonunuz için kullanılamıyor" | Özellik bu kurulumda organizasyonunuza sunulmuyor | Komuta desteğine yazın |

---

## Stack ve MCP

- **Stack:** bir servis, job ya da cron job için `network.staticEgress: true` yazarsanız Stack o servisin anahtarını açar; `false` kapatır. Alanı yazmazsanız konsoldaki ayar korunur. Organizasyonun çıkış seçimi manifestte yapılmaz; konsolda bir kez yapılır. Ayrıntılar: [Stack Manifest Referansı](stack-manifest-reference.md).
- **MCP:** asistanınız çıkışın durumunu okuyabilir, sizin onayınızla çıkışı ve servis anahtarını değiştirebilir, kendi sunucunuz için kurulum komutu oluşturabilir. Araçlar: [Komuta MCP](mcp-tools.md).

---

## Kendi Altyapınızdaki Komuta Kurulumları

Komuta'yı kendi altyapınıza kurduysanız özellik aynı sürümle gelir. Çıkışı kurulumunuzun yöneticisi kurar ve açar; açılmamış bir kurulumda sayfa "Organizasyonunuz için kullanılamıyor" der.

---

## İlgili Dokümanlar

- [Erişim ve Portlar](services-ports.md) — Servisin anahtarının bulunduğu sayfa.
- [Ortam Değişkenleri](services-environment-variables.md) — Komuta'nın yönettiği değişkenin göründüğü sayfa.
- [Faturalandırma](billing.md) — Ekstreler ve ödeme.
- [Bant Genişliği Planları](bandwidth-plans.md) — Servisin dışarıya veri gönderme hızı.
