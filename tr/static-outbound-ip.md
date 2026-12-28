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

### İkinci sunucu

Tek sunucuyla, o sunucu kapalı ya da bağlantısı kopuk olduğu sürece servislerinizin dışarı giden istekleri başarısız olur. İkinci sunucu, ilki bağlı değilken kendiliğinden devreye girer; ilk sunucu yeniden bağlanınca istekler kendiliğinden ona döner.

1. **İkinci sunucu** bölümünde **İkinci sunucu ekle** düğmesine basın ve sunucuya bir ad verin.
2. Kurulum komutunu ilk sunucunuzdan **farklı bir makinede** çalıştırın; aynı makinede çalışırsa ilkinin yerini alır. Başka herhangi bir Linux sunucu (amd64 ya da arm64) yeterlidir; farklı bir yerde olması daha iyidir.

Bilmeniz gerekenler:

- **Kendi adresinden çıkar.** Sayfa bu adresi gösterir. Onu da izin listesine ekletin: eklenene kadar, yalnızca ilk adresinizi kabul eden taraf ikinci sunucudan çıkan istekleri reddeder.
- **Kendi ağına ulaşır.** Özel bir ağdaki veritabanına yalnızca o ağdaki sunucudan ulaşılır; her sunucu da yalnızca üzerinde izin verdiğiniz hedefleri geçirir.
- **Bir servis her zaman bu sunucudan çıkabilir**, yalnızca ilki yokken değil; bkz. [Servis Hangi Sunucudan Çıkar](#servis-hangi-sunucudan-çıkar).
- **Ek ücreti yoktur.** Kendi sunucunuzdan çıkmanın ücreti, kaç sunucu bağlarsanız bağlayın organizasyon için bir kez alınır.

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
| `JAVA_TOOL_OPTIONS` | JVM'in proxy ayarları; sizin ya da imajınızın oraya yazdığı değerin sonuna eklenir |
| `KOMUTA_EGRESS_PROXY_URL` | Çıkışın adresi ve servise özel parolası. **Komuta yönetiyor** etiketiyle görünür; değeri gösterilmez, düzenlenemez, silinemez, kopyalanamaz |

Bilmeniz gerekenler:

- **Aynı adlı kendi değişkenleriniz geçerli olmaz.** Anahtar açıkken bu adları Komuta yazar; kart, geçerli olmayan değişkenlerinizi listeler. Kendi `NO_PROXY` girdileriniz korunur ve Komuta'nın listesine eklenir; kendi `JAVA_TOOL_OPTIONS` değeriniz de geçerli kalır, proxy ayarları sonuna eklenir.
- **Cluster içi istekler etkilenmez.** Diğer servislerinize ve Komuta'daki veritabanlarınıza giden bağlantılar çıkıştan geçmez.
- **Yalnızca proxy ayarını kullanan istemciler sabit adresten çıkar.** .NET, Go, Python, PHP (curl) ve Ruby istemcileri bu değişkenleri okur. Node.js'te 22.21 ve üstü ya da 24.5 ve üstü gerekir.
- **Java bu değişkenleri okumaz; bu yüzden Komuta JVM'in kendi proxy ayarlarını yazar.** Ayarlar `JAVA_TOOL_OPTIONS` değişkenine, sizin ya da imajınızın oraya yazdığı değerin sonuna eklenir; Java'nın kendi HTTP istemcileri ve JVM'in proxy ayarlarına uyan kütüphaneler çıkışı değişiklik yapmadan kullanır. Bu ayarları dikkate almayan bir kütüphanede (sistem özelliklerini kullanacak şekilde kurulmamış Apache HttpClient gibi) proxy'yi uygulamada tanımlamanız gerekir. `JAVA_TOOL_OPTIONS` değişkenini gizli olarak saklıyorsanız Komuta ona ekleme yapamaz: düz değişken olarak saklayın ya da proxy'yi uygulamada tanımlayın. Kartında adres seçiminin kullanılamadığı yazan serviste Komuta bunu da yazmaz.
- **Kendiliğinden yalnızca HTTP ve HTTPS istekleri sabit adresten çıkar.** Veritabanı sürücüleri, SFTP ve diğer TCP bağlantıları proxy ayarını kullanmaz; bu hedefleri serviste kaydedersiniz, bkz. [Veritabanları ve Diğer TCP Bağlantıları](#veritabanları-ve-diğer-tcp-bağlantıları). E-posta taşınmaz.
- **Açık portlar 80 ve 443'tür.** Kendi sunucunuzdan çıkarken kaydettiğiniz hedef kendi portunda açıktır. Komuta adresinden çıkarken başka bir porttaki kayıtlı hedefi de, HTTP ya da HTTPS istekleri için başka bir portu da Komuta istek üzerine organizasyonunuz için açar: Komuta desteğine yazın. E-posta gönderim portları (25, 465, 587) açılmaz.
- **Özel ağ adreslerine Komuta adresinden gidilmez.** Komuta adresi yalnızca internetteki adreslere istek geçirir. Kendi sunucunuzdan, o sunucuda izin verdiğiniz hedeflere gidilir; bkz. [Kendi sunucunuzun ağındaki hedef](#kendi-sunucunuzun-ağındaki-hedef).
- **HTTPS isteklerinizin içeriği çıkışta açılmaz.** Şifreleme uygulamanızla karşı taraf arasında kalır.

### Çalıştığını doğrulayın

Servisin shell'inden, isteği yapanın adresini geri söyleyen bir adrese istek atın:

```bash
curl -s https://ifconfig.me
```

Dönen adres, sayfada gördüğünüz sabit adres olmalıdır. Adres doğruysa ama karşı taraf uygulamanızın kendi isteklerini hâlâ başka bir adresten görüyorsa, uygulamanızın HTTP istemcisi proxy ayarını kullanmıyordur.

Servis yalnızca listelediğiniz adresleri çıkıştan geçiriyorsa bu doğrulama sabit adresi ancak `ifconfig.me` listenizdeyse gösterir. Listede değilse, uygulamanız listedeki bir adrese istek attıktan sonra karttaki istek sayısına bakın.

---

## Sabit Adresten Hangi Çağrıların Çıkacağını Seçmek

Anahtar açıkken servisin internete yaptığı bütün HTTP ve HTTPS çağrıları sabit adresten çıkar. Buna yalnızca bazı hedefler ihtiyaç duyuyorsa, örneğin bankanın API'si, onları listeleyin; geri kalanı her zamanki yoldan gider.

1. Servisin **Sabit çıkış IP'si** kartını açın (**Yapılandırma → Erişim ve portlar → Ağ ve portlar**).
2. **Sabit adresten hangi çağrılar çıksın** başlığı altında **Yalnız listelediğim adresler**'i seçin.
3. Her satıra bir adres yazın.
4. **Kaydet**'e basın. Anahtar açıksa servis yeni ayarla yeniden dağıtılır. Kapalıysa seçim yalnızca kaydedilir, anahtarı açınca geçerli olur.

```text
api.bank.example
*.partner.example
203.0.113.10
gateway.partner.example:8443
```

| Yazdığınız | Kapsadığı |
|---|---|
| Bir alan adı: `api.bank.example` | O ad, 80 ve 443 portlarında |
| Bir joker: `*.partner.example` | `partner.example` altındaki her ad; `partner.example` adresinin kendisi hariç |
| Bir IP adresi: `203.0.113.10` | O adres; IPv6 adresi köşeli parantez içinde yazılır |
| Portlu: `gateway.partner.example:8443` | Yalnızca o port |

Bilmeniz gerekenler:

- **Bir servis için en fazla 64 adres.**
- **80 ve 443 dışındaki bir port**, ancak Komuta onu organizasyonunuz için açtıktan sonra çalışır; Komuta desteğine yazın.
- **Anahtar açıkken her pod aynı anda en çok 150 dış HTTP ve HTTPS bağlantısı taşır**; hangi yoldan çıktıkları fark etmez. Kart, servisinizin sayısını gösterir. Bu sayıya ulaşıldığında yaklaşık bir dakikadır boşta duran bir bağlantı yeni çağrıya yer açmak için kapatılır. Yeni çağrı yalnızca bağlantıların hepsi meşgulse reddedilir (HTTP 503).
- **Anahtar açıkken, listede olmayan uzak bir adrese tek seferde büyük bir indirme ya da yükleme daha yavaştır:** 50 ms uzaklıktaki bir sunucudan indirme yaklaşık 30, yükleme yaklaşık 60 Mbit/sn; 100 ms uzaklıktakinde (örneğin başka bir kıtada) bunun yaklaşık yarısı. Aynı anda sekiz büyük aktarım bu hızda gider; bir fazlası, biri bitene kadar birkaç Mbit/sn ile ilerler. Adres yakınlaştıkça fark küçülür; kısa çağrılar etkilenmez.
- **Kart adres seçiminin bu servis için kullanılamadığını söylüyorsa**, anahtar açıkken servisin bütün dış çağrıları sabit adresten çıkar.

---

## Veritabanları ve Diğer TCP Bağlantıları

Veritabanı sürücüleri proxy ayarlarını okumaz; bu yüzden dış bir veritabanına, bir SFTP sunucusuna ya da başka bir TCP servisine giden bağlantı kendiliğinden sabit adresten çıkmaz. Bu hedefleri serviste kaydedersiniz; Komuta da oraya giden bağlantıları olduğu gibi çıkıştan geçirir.

Aynı santraldeki doğrudan hat gibi düşünün: uygulama her zaman aradığı adı arar, karşı taraf yine şirketin tek numarasını görür.

1. Servisin **Sabit çıkış IP'si** kartını açın (**Yapılandırma → Erişim ve portlar → Ağ ve portlar**).
2. **Veritabanları ve diğer TCP bağlantıları** başlığı altında her satıra bir hedef yazın: sunucunun adı ya da IP adresi, iki nokta ve port.
3. **Kaydet**'e basın. Anahtar açıksa servis yeni listeyle yeniden dağıtılır. Kapalıysa liste yalnızca kaydedilir, anahtarı açınca geçerli olur.

```text
db.partner.example:5432
192.168.0.224:1433
```

### Uygulama nereye bağlanır

| Kaydettiğiniz | Bağlantı dizesine yazacağınız |
|---|---|
| Bir ad: `db.partner.example:5432` | Önceki ad ve port. Hiçbir şey değişmez. |
| Bir IP adresi: `192.168.0.224:1433` | Kartın o adres için gösterdiği ad, `ip-192-168-0-224.egress.internal`, ve aynı port. |

Adrese bir ad verilir, çünkü bağlantının servisin içinde çıkışa yönlendirilmesi gerekir ve yalnızca bir ad başka yere yönlendirilebilir. Bu ad yalnızca o servisin içinde geçerlidir; başka hedef ekleyip çıkardığınızda değişmez. Kartta adı kopyalayan bir düğme vardır.

Şifreleme uygulamanızla sunucu arasında kalır; yolda hiçbir şey açılmaz. Uygulamanız sunucunun sertifikasını doğruluyorsa ve kartın gösterdiği adla bağlanıyorsanız, sürücüye sertifikadaki adı söyleyin:

- **SQL Server:** `HostNameInCertificate=<sertifikadaki ad>` ya da `TrustServerCertificate=True`.
- **PostgreSQL:** `sslmode=verify-ca`.

Kendi adıyla kaydettiğiniz hedefte bunlara gerek yoktur: sertifika önceki adla doğrulanır. Böyle bir ayarı olmayan sürücülerde (örneğin FreeTDS) yol da budur: hedefi adresiyle değil, sertifikasındaki adla kaydedin.

### Kendi sunucunuzun ağındaki hedef

Özel bir ağdaki veritabanına (`10.x` ya da `192.168.x` gibi bir adres) yalnızca organizasyonunuz **kendi sunucunuzdan** çıkıyorsa ve o sunucu aynı ağdaysa ulaşılır. Komuta adresi internettedir, o ağa giremez; böyle bir adres eklediğinizde kart bunu söyler.

Sunucunuz kendi ağını yalnızca sizin orada izin verdiğiniz hedefler için açar. Kart her hedefin komutunu gösterir; bağladığınız her sunucuda bir kez çalıştırın:

```bash
sudo /usr/local/sbin/egress-agent-setup --allow 192.168.0.224:1433
```

- Hemen geçerli olur; ajan yeniden başlamaz, açık bağlantılar kesilmez.
- Yalnızca sizin ağınızın bildiği bir ad da kaydedilebilir. Ad sunucunuzda çözülür; aynı komutla, adres yerine adı yazarak izin verin.
- İnternetteki bir hedef için komut gerekmez.
- **İkinci bir sunucunuz varsa komutu hedefe ulaşabilen her sunucuda çalıştırın.** Her sunucu neye izin vereceğine kendisi karar verir. Servisin çıktığı sunucu bağlı değilken bağlantıları diğer sunucudan çıkar; o sunucu hedefe ulaşamıyorsa ya da hedefe izin vermemişse, ilki yeniden bağlanana kadar bağlantılar kurulamaz. Kart, komutun hangi sunucuda çalıştırılacağını söyler.
- IPv6 adresi, kartın gösterdiği gibi tırnak içinde yazılır: `--allow '[fd00::10]:5432'`.
- Neyin açık olduğunu görmek ya da birini kapatmak için:

```bash
sudo /usr/local/sbin/egress-agent-setup --list-allowed
```

```bash
sudo /usr/local/sbin/egress-agent-setup --disallow 192.168.0.224:1433
```

Sunucu `--allow` seçeneğini tanımadığını söylerse ajanı bu özellikten önceki sürümdedir: organizasyon sayfasının o sunucu için gösterdiği güncelleme komutunu çalıştırın (bkz. [Kendi Sunucunuzu Yönetmek](#kendi-sunucunuzu-yönetmek)), sonra komutu yeniden çalıştırın.

### Bilmeniz gerekenler

- **Bir servis için en fazla 16 hedef**, her port için ayrı satır.
- **Bağlantılar korunur.** Sessiz kalan bağlantı kapatılmaz; sürücünün bağlantı havuzu bugünkü gibi çalışır. Bir hedefi listeden çıkardığınızda ona açık olan bağlantılar kapatılır.
- **Havuzlarınızı sınırların içinde tutun.** Her pod, kayıtlı hedeflere aynı anda, hepsi birlikte en fazla 100 bağlantı taşır. Bu yerlerin 25'i yalnız bu bağlantılara ayrılıdır; böylece biriken HTTP istekleri uygulamanızı veritabanından koparmaz. Karşılığında, hedefi olan bir servisin pod'u aynı anda 25 HTTP isteği daha az taşır: 150 yerine 125. Bir servisin bütün pod'ları birlikte varsayılan olarak 400 bağlantı tutabilir; kart, servisinizin sayısını gösterir. Bunlar servisin HTTP isteklerinden ayrı sayılır: bağlantı havuzu onların yerini almaz, sınırına ulaşmış HTTP istekleri de havuzun yeni bağlantı açmasını engellemez. Kopya sayısı çarpı havuz boyutu bunun altında kalmalı. Kuruluşunuzun bütün servisleri birlikte varsayılan olarak 1.000 bağlantı tutabilir; HTTP istekleri de bu bağlantılar da buna dahildir, yani her servisin havuzu bu toplama sayılır. Kart, kuruluşunuzun sayısını gösterir. Daha fazlası gerekiyorsa Komuta desteğine yazın.
- **SQL Server:** sunucuyu portuyla yazın (`Server=ad,1433`). Adlandırılmış örnek (`SERVER\INSTANCE`) çalışmaz, çünkü portunu bulmak UDP ister.
- **Uygulamayı başka adreslere yönlendiren sistemler için değildir:** MongoDB replica set, Redis Cluster ve Kafka. UDP taşınmaz.
- **E-posta portları (25, 465, 587) taşınmaz.**
- **Komuta adresinden çıkarken 80 ve 443 dışındaki port Komuta'nın onayını ister.** Adres Komuta'ya aittir; bu yüzden Komuta, veritabanı ve diğer TCP hedeflerini orada her organizasyon için istek üzerine açar. O zamana kadar böyle bir hedef eklenemez; kart bunu listenin üstünde söyler. Komuta desteğine yazın, ulaşmanız gereken sunucuyu ve portu belirtin. Listede zaten duran böyle bir hedef yerinde kalır ve **Henüz taşınmıyor** diye işaretlenir: ona hiçbir bağlantı geçmez. Kendi sunucunuzdan çıkarken onay gerekmez.
- **Port, uygulamanızın kendi dinlediği bir port olamaz.** İkisi servisin içinde aynı portu paylaşamaz. Kendi portu olmayan bir servis 80 portunu dinleyecek şekilde dağıtılır; bu yüzden böyle bir servise 80 portlu hedef eklenemez.
- **Servisin içinde kayıtlı ad her portta çıkışa götürür.** O ada giden HTTP ve HTTPS istekleri de sabit adresten çıkar. O adın kaydetmediğiniz bir portuna bağlantı reddedilir.
- **IP adresiyle kaydettiğiniz hedefe HTTP isteği de gönderebilirsiniz.** Adresi ya da kartın gösterdiği adı, kaydettiğiniz portla yazın; istek sabit adresten çıkar.
- **Reddedilen bağlantının nedeni servisin loglarında yazar:** hedef kayıtlı değildir ya da kendi sunucunuz ona izin vermemiştir. Satır, çalıştırılacak komutu da söyler.

---

## Servis Hangi Sunucudan Çıkar

Organizasyonunuzun kendi iki sunucusu varsa, siz başka türlü seçmedikçe her servis ilkinden çıkar. Her sunucu kendi adresinden çıkar ve kendi ağına ulaşır; karşı tarafın izin verdiği adrese sahip olanı ya da veritabanınızla aynı ağda olanı seçin.

1. Servisin **Sabit çıkış IP'si** kartını açın.
2. **Bu servis hangi sunucudan çıksın** başlığı altında **İlk sunucunuz** ya da **İkinci sunucunuz** seçeneğini işaretleyin ve **Kaydet**'e basın.

Bilmeniz gerekenler:

- **Kaydetmek servisi yeniden dağıtmaz.** Yeni bağlantılar yaklaşık bir dakika içinde seçtiğiniz sunucudan çıkar; açık olan bağlantılar kapanana kadar oldukları yerde kalır.
- **Seçtiğiniz sunucu bağlı değilken** servisin çağrıları diğer sunucudan, o sunucunun adresiyle çıkar.
- İkinci sunucunuzdan çıkacak şekilde ayarlanmış bir serviste, o sunucu bağlı değilken **anahtar açılamaz**.
- Seçim yalnızca organizasyonunuz kendi sunucularından çıkıyorsa ve iki sunucusu varsa görünür.

---

## Proxy Parolasını Yenilemek

Her servisin çıkışta kendine ait bir parolası vardır. Sızdığını düşünüyorsanız kartta **Parolayı yenile** düğmesine basın. Servis yeni parolayla yeniden dağıtılır. Eski parola, kartta yazan saate kadar çalışmaya devam eder; bu yüzden hiçbir istek kesilmez. O saate kadar parola yeniden yenilenemez.

Sızmış bir parolayı o saati beklemeden durdurmak için, servisin yeni sürümü bütün pod'ların yerini aldıktan sonra **Eski parolayı bitir** düğmesine basın. Çıkış eski parolayı yaklaşık bir dakika içinde reddetmeye başlar; servis yeniden dağıtılmaz. Hâlâ eski parolayla çalışan pod'ların istekleri başarısız olur; bu yüzden yeniden dağıtım sürerken basmayın.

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

- **Sunucu bağlı değilse** ve ikinci sunucunuz yoksa, anahtarı açık servislerin dışarı giden istekleri çıkışta reddedilir. İstekler başka bir adresten çıkmaz; böylece karşı taraf beklemediği bir adres görmez. İkinci sunucunuz varsa istekler, ilki yeniden bağlanana kadar ondan çıkar. Bir sunucu birkaç dakikadan uzun süre bağlanamazsa Komuta bildirim gönderir.
- **Ajanı güncellemek için** sayfada sunucunun bölümüne bakın: ajan sürümünü gösterir; sürüm güncel değilse **Bu sunucudaki ajanı güncelleyin** başlığıyla bir güncelleme komutu verir. Komutu sunucuda çalıştırın. Ajanı yeniler, sunucunun ayarlarını korur; bağlantı birkaç saniye kesilir.
- **Başka bir makineye geçmek için** yeni bir kurulum komutu oluşturup o makinede çalıştırın. Komut ajanı yeni bir kimlikle kurar; eski makinenin bağlantısı çalışmaz olur.
- **Ajan sunucunuzun iç ağına geçit vermez.** Özel ağ adreslerine giden istekleri kendisi de reddeder; sunucuda `--allow` ile açtığınız hedefler bunun dışındadır.
- **İkinci sunucuyu ayırmak için** kendi bölümündeki **Bu sunucunun bağlantısını kalıcı olarak kes** düğmesine basın. İlki bağlı olmadığı için servisleriniz ondan çıkarken ya da anahtarı açık bir servis ondan çıkacak şekilde ayarlıyken ayrılamaz; önce o servisleri ilk sunucunuza ayarlayın. Sonrasında, ilk sunucunuz bağlı değilken yerine geçecek bir sunucu kalmaz.
- **İlk sunucuyu ayırmak için** önce Komuta adresine geçin ya da çıkışı kapatın, sonra sayfada **Bu sunucunun bağlantısını kalıcı olarak kes** düğmesine basın. Ajanı bir sunucudan kaldırmak için sunucuda şunu çalıştırın:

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
| Veritabanı bağlantısı reddediliyor | Hedef serviste kayıtlı değil ya da kendi sunucunuz ona izin vermemiş | Karttaki listeye bakın; kendi sunucunuzda kartın gösterdiği komutu çalıştırın. Hangisi olduğu servisin loglarında yazar |
| Hedef, portu Komuta adresinden açık olmadığı için eklenemiyor ya da **Henüz taşınmıyor** diye işaretli | Organizasyon bir Komuta adresinden çıkıyor; orada 80 ve 443 dışındaki portu Komuta bir organizasyon için istek üzerine açar | Sunucuyu ve portu belirterek Komuta desteğine yazın; ya da kendi sunucunuzu bağlayıp **Kendi sunucumu kullan**'ı seçin, onda onay gerekmez |
| Listeye özel bir adres eklenemiyor | Organizasyon bir Komuta adresinden çıkıyor; bu adres özel ağa ulaşamaz | O ağdaki bir sunucuyu bağlayın ve **Kendi sunucumu kullan**'ı seçin |
| Hedef, portu kullanımda olduğu için eklenemiyor | Uygulamanız o portu kendisi dinliyor | Uygulamanızın dinlediği portu değiştirin ya da karşı taraftan başka bir port isteyin |
| Karşı taraf istekleri ara sıra reddediyor | Servisleriniz bir süre ikinci sunucunuzdan çıktı ve onun adresi karşı tarafın izin listesinde yok | İkinci sunucunun adresini de izin listesine ekletin; sayfa adresi gösterir |
| Anahtar açılamıyor: ikinci sunucu bağlı değil | Servis ikinci sunucunuzdan çıkacak şekilde ayarlı ve o sunucu şu an bağlı değil | Ajanın o sunucuda çalıştığını kontrol edin ya da servisi ilk sunucunuzdan çıkacak şekilde ayarlayın |
| İkinci sunucunun bağlantısı kesilemiyor | Servisleriniz şu an ondan çıkıyor ya da bir servis ondan çıkacak şekilde ayarlı | İlk sunucu yeniden bağlanana kadar bekleyin ve o servisleri ilk sunucunuza ayarlayın |
| Servisin içinden istekler HTTP 503 ile başarısız oluyor | Pod'un bütün dış bağlantıları meşgul | Uygulamanızın kullanmadığı bağlantıları kapatın ya da kopya sayısını artırın; kart bir pod'un sınırını gösterir |
| "Kendi sunucum" seçilemiyor | Sunucu kurulmamış ya da şu an bağlı değil | Kurulum komutunu çalıştırın; kuruluysa ajanın çalıştığını kontrol edin: `systemctl status egress-agent` |
| "Komuta, organizasyonunuzun sabit çıkış IP'sini durdurdu" | Çıkış Komuta tarafından durdurulmuş; bu sürede ücret alınmaz | Komuta desteğine yazın |
| "Şu anda boş Komuta adresi yok" | Verilebilecek hazır bir adres kalmadı. Hazır olmayan bir adres size verilmez | Komuta desteğine yazın; yeni adres açıldığında aynı düğmeyle alırsınız. Kendi sunucunuz seçeneği bundan etkilenmez |
| "Organizasyonunuz için kullanılamıyor" | Özellik bu kurulumda organizasyonunuza sunulmuyor | Komuta desteğine yazın |

---

## Stack ve MCP

- **Stack:** bir servis, job ya da cron job için `network.staticEgress: true` yazarsanız Stack o servisin anahtarını açar; `false` kapatır. Alanı yazmazsanız konsoldaki ayar korunur. Organizasyonun çıkış seçimi manifestte yapılmaz; konsolda bir kez yapılır. Sabit adresten hangi çağrıların çıkacağı, veritabanı ve diğer TCP hedefleri ve servisin çıktığı sunucu da manifestte yazılmaz; servisin kartında tutulur. Ayrıntılar: [Stack Manifest Referansı](stack-manifest-reference.md).
- **MCP:** asistanınız çıkışın durumunu okuyabilir; sizin onayınızla çıkışı, servisin anahtarını, sabit adresten hangi çağrıların çıkacağını, veritabanı ve diğer TCP hedeflerini ve servisin çıktığı sunucuyu değiştirebilir. İlk ya da ikinci sunucunuz için kurulum komutu da oluşturabilir. Kurulum, güncelleme ve izin komutlarını sunucunuzda kendisi çalıştırmaz; siz çalıştırırsınız. Araçlar: [Komuta MCP](mcp-tools.md).

---

## Kendi Altyapınızdaki Komuta Kurulumları

Komuta'yı kendi altyapınıza kurduysanız özellik aynı sürümle gelir. Çıkışı kurulumunuzun yöneticisi kurar ve açar; açılmamış bir kurulumda sayfa "Organizasyonunuz için kullanılamıyor" der.

---

## İlgili Dokümanlar

- [Erişim ve Portlar](services-ports.md) — Servisin anahtarının bulunduğu sayfa.
- [Ortam Değişkenleri](services-environment-variables.md) — Komuta'nın yönettiği değişkenin göründüğü sayfa.
- [Faturalandırma](billing.md) — Ekstreler ve ödeme.
- [Bant Genişliği Planları](bandwidth-plans.md) — Servisin dışarıya veri gönderme hızı.
