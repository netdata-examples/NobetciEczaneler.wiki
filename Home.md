## **Nöbetçi Eczaneler Uygulaması Wiki Sayfasına Hoşgeldiniz!**

Burada uygulamayı nasıl kullanacağınıza dair içerikleri bulabileceksiniz.

Verilerinizi Netdata üzerinde tuttuktan sonra dilerseniz bu verileriniz üzerinde Ekleme/Silme/Güncelleme gibi işlemleri kolaylıkla ve Netdata'ya giriş yapmaksızın uygulamanız üzerinden yapabilirsiniz. Aşağıda genel olarak AccPo kullanımı anlatılmaktadır.
### AccPo Oluşturma
[Netdata](http://www.netdata.com) üzerinden giriş yaparak bir proje oluşturabilirsiniz. Projenizi oluşturduğunuzda aşağıdaki ekranla karşılaşacaksınız. Bu ekranda erişime aç sekmesini kullanarak projenizi dışarıdan erişime açabilirsiniz.
![](http://www.netdata.com/UserFilesCenter1/d34afffc-1ecf-4e28-b4e4-4ce746776e3a/ProjectsCenter1/bcdacb2b-4121-4aa5-a4d4-990899480e83/FileCenter/Nerede_Ne_Var_Erişime_Aç.jpg)

Projenizi dışarıdan erişime açtıktan sonra dışarıdan erişmek istediğiniz bölümleri bölüm isminin yanındaki mağaza iconuna tıklayarak erişme açabilirsiniz. Bölümü erişime açtıktan sonra bu Accpo ( Erişim Noktası)  sekmesine tıklayarak bu bölüm için bir Accpo ( Erişim Noktası) oluşturabilirsiniz

![enter image description here](http://www.netdata.com/UserFilesCenter1/d34afffc-1ecf-4e28-b4e4-4ce746776e3a/ProjectsCenter1/bcdacb2b-4121-4aa5-a4d4-990899480e83/FileCenter/Nerede_Ne_Var_B%C3%B6l%C3%BCm_Yay%C4%B1nla.jpg)

Accpo sekmesine tıkladığınızda Accpo oluştur butonuna tıklayarak Accpo oluşturma işlemine başlayabilirsiniz. Oluşturma işleminde sizden bu AccPo'yu ne için kullanacağınız sorulacaktır(Ekleme/Silme/Güncelleme) gibi seçimlerinizi yaptıktan sonra projeniz için bir API KEY otomatik olarak yaratılacaktır. Bu api key sayesinde verileriniz üzerinde istediğiniz işlemi gerçekleştirebilirsiniz.
![](http://www.netdata.com/UserFilesCenter1/d34afffc-1ecf-4e28-b4e4-4ce746776e3a/ProjectsCenter1/bcdacb2b-4121-4aa5-a4d4-990899480e83/FileCenter/Nerede_Ne_Var_Accpo_Oluştur.jpg)

### Veri Ekleme
```
POST /AccPo.asmx HTTP/1.1
Host: www.netdata.com
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/InsertRecord"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InsertRecord xmlns="http://tempuri.org/">
      <APIKey>APIKEY</APIKey>
      <InsertList>
        <AccPoKeyValuePair>
          <Key>dc_Plaka_Kodu</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
      </InsertList>
    </InsertRecord>
  </soap:Body>
</soap:Envelope>
```

Yukarıda örnek bir uygulama için AccPo oluşturduktan sonra veri eklemek istediğinizde kullanmanız gereken soap envelope kodu yer almaktadır. Farklı programlama dillerinde bu kodu dilediğiniz gibi kullanabilirsiniz. Bunun için tek yapmanız gereken projenizde bir AccPo oluşturmak ve uygulamanız üzerinden bir WebRequest oluşturmak.

### Veri Güncelleme
AccPo sayesinde ekleme yapabildiğiniz gibi güncelleme işlemlerinide yalnızca bir Request ile gerçekleştirebilirsiniz. Projeniz için bir AccPo oluşturduktan sonra aşağıdaki kod size verilecektir. Bu kod sayesinde ID parametresiyle belirlenen satırın bir sütununu değiştirebilirsiniz. Birden fazla sütunda değişiklik yapmak isterseniz tek yapmanız gereken dinamik bir request oluşturmak.
```
POST /AccPo.asmx HTTP/1.1
Host: www.netdata.com
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/UpdateRecord"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <UpdateRecord xmlns="http://tempuri.org/">
      <APIKey>string</APIKey>
      <IDNumber>string</IDNumber>
      <UpdateFieldName>string</UpdateFieldName>
      <UpdateFieldNewValue>string</UpdateFieldNewValue>
    </UpdateRecord>
  </soap:Body>
</soap:Envelope>
```
### Veri Silme
AccPo ile veri silmek ekleme ve güncelleme gibidir. Projeniz için bir AccPo oluşturmanız ve uygulamanız içerisinde aşağıdaki kod bloğunu bize request olarak göndermeniz yeterlidir.

```
POST /AccPo.asmx HTTP/1.1
Host: www.netdata.com
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/DeleteRecord"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <DeleteRecord xmlns="http://tempuri.org/">
      <APIKey>string</APIKey>
      <IDNumber>string</IDNumber>
    </DeleteRecord>
  </soap:Body>
</soap:Envelope>
```