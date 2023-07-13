### Backend Yapma Aşamaları


***


**Backend İçin Olması Gerekenler**

* Token
* Authorization
* IP tespit
* Route Alımları
* Log Atımları
* Throw Yapısı
* Connection Kontrol Yapıları
* Data Request Yapı Belirtmeleri
* Data Send Yapı Belirtmeleri
* Classed Datas 
* TCP Yapısı / OSI Referans Modülü
* Encrypt ve Decrypt Yapıları

***

**Gelen Veri Yapısı**

`headers = {
  token : 'Encrypted Data Format' => {
    user-access-level, IP, oauth-expired-time : 30 seconds
  }
} `

`data = {
  ...
} `

**Giden Veri Yapısı**

`data = {
  status : true / false,
  check_data : IP
  given_error : 'Expired Time Error' / 'Access Error'
  ...
} `

