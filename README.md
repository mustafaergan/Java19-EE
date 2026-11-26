# Java EE Ders Örnekleri (Hibernate ve JSF)

Java EE eğitiminde yazılan iki örnek proje: Hibernate ile ORM ve veri sorgulama, JSF ile basit bir web sayfası. Her klasörün kendi `README.md` dosyasında konu anlatımı da vardır.

> **Not:** Bu depo 2017 yılında eğitim amaçlı yazıldı ve artık güncellenmiyor. Bağımlılıkları eskidir ve bilinen güvenlik açıkları içerir; üretimde kullanmayın.

## İçerik

| Klasör | Ne yapar |
|---|---|
| `Hibernate/` | `Okul`, `Mudur`, `Student` varlıkları üzerinden Hibernate eşlemeleri (`@OneToOne`, `@OneToMany`, `@JoinTable`), kayıt ekleme/okuma, Criteria API sorguları. Anlatım: [Hibernate/README.md](Hibernate/README.md) |
| `Hibernate/src/com/vektorel/okul/islem*` | Adım adım örnekler: `islem` doğrudan `Session` ile kayıt, `islem2`–`islem3` `Dao` sınıfı ve ilişkiler, `islem4` Criteria sorguları |
| `Hibernate/src/resources/trigger/` | Veritabanı tetikleyici, fonksiyon, prosedür ve döngü örneklerinin ekran görüntüleri |
| `JSF/` | JSF 2.1 ile managed bean değerini sayfada gösteren küçük bir web uygulaması. Servlet, HTTP ve JSF yaşam döngüsü anlatımı: [JSF/README.md](JSF/README.md) |

## Teknolojiler

- Java 8 (`Hibernate`), Java 6 (`JSF`)
- Hibernate 5.1, MySQL Connector 5.1, PostgreSQL JDBC 42.2
- JSF 2.1 (Mojarra), Servlet 2.5, JSP 2.1, JSTL 1.2
- Maven

## Çalıştırma

**Hibernate**

1. Bir MySQL veritabanı oluşturun (`hibernate.cfg.xml` içinde adı `hibernate`).
2. `Hibernate/src/resources/hibernate.cfg.xml` dosyasındaki bağlantı adresi, kullanıcı adı ve şifreyi kendi veritabanınıza göre değiştirin; dosyadaki değerler yer tutucudur.
3. Projeyi Eclipse ya da IntelliJ IDEA'da Maven projesi olarak açın. `pom.xml` kaynak klasörü olarak `src` kullanır; `hibernate.cfg.xml` dosyasının sınıf yolunun kökünde bulunması için `src/resources` klasörünü IDE'de kaynak (resource) klasörü olarak işaretleyin.
4. `islem*` paketlerindeki `main` sınıflarından birini çalıştırın. Tablolar `hbm2ddl.auto=update` ile kendiliğinden oluşur.

**JSF**

1. `cd JSF && mvn package` ile `war` dosyasını üretin.
2. Çıkan `war` dosyasını Tomcat gibi bir servlet konteynerine kurup `index.xhtml` sayfasını açın.

`JSF/src/main/webapp/WEB-INF/faces-config.xml` içindeki bean sınıf adı (`com.mustafaergan.otopark.Dede`) kaynak koddaki paketle (`otopark.Dede`) uyuşmuyor; sayfanın çalışması için bu ikisinin eşitlenmesi gerekir.
