
### new-hotspot-01

## config
edit file conf.js

- setCase : untuk mengatur input huruf besar(uppercase) atau huruf kecil(lowercase).
- defaultMode : mengatur tampilan utama login page, voucher atau member(user & password).

```javascript
var config = {

loginvc : "Masukkan Kode Voucher kemudian klik Connect.",
loginup : "Masukkan Username dan Password <br> kemudian klik Connect.",
voucherCode : "Kode Voucher",
setCase : "none", // lowercase, uppercase or none
defaultMode : "voucher", // voucher or member
theme : "default", // default, dark, lite

// status expire

url : "https://demo.mikhmon.online", // url server Mikhmon
SessionName : "demo", 

}
```
## login.html
sebelum tag ```</body>```
- autoplay : memulai ketika ada aksi
- loop : mengulang
```
<audio id="bgmusic" autoplay loop>
    <source src="music/Ramadhan-1.mp3" type="audio/mpeg">
</audio>
```

## folder music
```/music/Ramadhan-1.mp3```
