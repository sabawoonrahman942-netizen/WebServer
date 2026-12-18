# Java Web Server

Java'nın standart Socket API'si kullanılarak geliştirilen eğitim amaçlı basit HTTP sunucusudur. Framework kullanmadan istemci-sunucu iletişimini ve HTTP yanıtı oluşturmayı gösterir.

## Özellikler

- `ServerSocket` üzerinden istemci bağlantısı kabul etme
- HTTP istek satırını okuma ve konsola yazma
- UTF-8 kodlamasıyla dinamik HTML yanıtı üretme
- Her bağlantıyı try-with-resources ile kapatma

## Gereksinimler

- JDK 17 veya üzeri önerilir.
- Bir web tarayıcısı

## Kurulum ve çalıştırma

```bash
git clone https://github.com/sabawoonrahman942-netizen/WebServer.git
cd WebServer
javac -encoding UTF-8 -d out src/WebServer.java
java -cp out WebServer
```

Tarayıcıda [http://localhost:1989](http://localhost:1989) adresini açın. Sunucuyu durdurmak için terminalde Ctrl+C kullanabilirsiniz.

## Çalışma mantığı

1. Sunucu 1989 portunu dinler.
2. Bir istemci bağlandığında HTTP istek satırını okur.
3. `buildHtmlContent()` metodu HTML ve CSS içeriği hazırlar.
4. HTTP durum satırı, içerik türü, içerik uzunluğu ve HTML gövdesi istemciye gönderilir.
5. Bağlantı kapatılır ve yeni istemci beklenir.

Port numarası `src/WebServer.java` dosyasında `PORT` sabitiyle tanımlanır.

## Teknik sınıflar

| Sınıf | Görev |
| --- | --- |
| ServerSocket | Belirli bir portu dinler. |
| Socket | İstemci bağlantısını temsil eder. |
| BufferedReader | İstek satırını okur. |
| PrintWriter | HTTP yanıtını yazar. |
| StandardCharsets | UTF-8 kodlamasını belirler. |

## Sınırlar ve geliştirme fikirleri

Bu demo tam kapsamlı bir HTTP sunucusu değildir. İstekler sırayla işlenir ve aynı HTML içerik döndürülür. HTTPS, yönlendirme, 404 sayfası, çoklu istemci işleme, POST desteği ve kimlik doğrulama gibi özellikler geliştirme alanıdır. Üretim ortamında kullanılmamalıdır.

## Geliştirici

Fazl Rahman Sabawoon – Yazılım Mühendisliği
