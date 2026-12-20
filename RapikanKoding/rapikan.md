* Tema : Merapikan Kodingan 
* Kategori : Easy 
* Masalah : CSS dan Java Script Sering tercampur dalam kodingan karena beberapa masalah

***

**PENGENALAN**

Saya sering melihat kebanyakan kodingan dari beberapa AI itu dicampur dan dibuat seringkas mungkin yang dimana itu sebenarnya tidak salah namun kurang bagus untuk dilihat dan ditiru dalam dunia kerja, dikarenakan dibuhtuhkan kerapian dan kebersihan dalam mengolah suatu code, nilai plus dari hal itu seperti ketika ada yang eror dan ada apapun dapat dipisahkan dan menunjukkan akan seberapa propesional anda 

Maka dari itu disini saya akan memberikan tahu cara merapikan Code, mulai dari penyusunan folder dan file sampai pengolahan code 

CSS dan Java Script yang tercampur dalam html bisa disebut css internal atau js internal 
___

**CONTOH**

Contoh dari css dan java yang digabung dalam html 

`<!DOCTYPE html>`  
`<html lang="id">`  
`<head>`  
`  <meta charset="UTF-8" />`  
`  <title>Contoh Single File</title>`  
`  <style>`  

`    /* Internal CSS */`  
`    .kotak { padding: 16px; background: lightblue; }`  
`  </style>`  
`</head>`  
`<body>`  
`  <div class="kotak" id="pesan">Halo</div>`  
`  <button id="btn">Ubah</button>`  
`  <script>`  

`    // Internal JavaScript`  
`    document.getElementById("btn").addEventListener("click", () => {`  
`      document.getElementById("pesan").textContent = "Teks berubah!";`  
`    });`  
`  </script>`  
`</body>`  
`</html>`

dimana kejelakan nya adalah line menjadi panjang dan cache serta rawan konflik 

CSS internalnya 
 /* Internal CSS */`  

`    .kotak { padding: 16px; background: lightblue; }`  
`  </style>`  
`</head>`  
`<body>`  
`  <div class="kotak" id="pesan">Halo</div>`  
`  <button id="btn">Ubah</button>`  
`  <script>`  

JS internalnya 
// Internal JavaScript`  

`    document.getElementById("btn").addEventListener("click", () => {`  
`      document.getElementById("pesan").textContent = "Teks berubah!";`  
`    });`  

maka dari itu kita harus bisa mengolahnya
___

**PENYELESAIAN**


**Susun folder**

proyek/  (folder)

├── index.html (file.html)
├── css/(folder css)
│ └── style.css (file.css)
└── js/(folder java script)
   └── app.js (file.js)

*tambahkan folder dan file img jika dibutuhkan*

begini gambaran kasarnya : 

![alt text](img/image.png)

dimana ini adalah gambaran terstruktur dari folder Code, lalu isi manual 

___

**AI**

Ada kemungkinan kesalahan dari **user** yaitu **anda sendiri** dimana kalian hanya memberikan prompt yang terlalu sederhana dan tanpa penjelasan, mungkin seperti ini :

**Tolong buatkan saya web dengan tampilan seperti ini dan asetnya seperti ini**

*dimana itu tidak salah namun pemahaman ai biasanya akan memberikan hal yang paling sederhana dan termudah dengan cara menyatukan antara css dan java script menjadi satu di html*

**Perbaikan**
Ganti prompt dengan menyebut bahasa pemrograman dan menyebut untuk memisahkan file nya 

Contoh prompt : **Tolong buatkan saya web yang mirip seperti ini dan dimana sesuai ketentuan awal dan sesuai intruksi dimana menggunakan bahasa pemrograman (sebutkan misal : html/css/botstrap/javascript/python/dll) lalu pisahkan antara itu.**

 **_Dimana jika ada img nya bilang : tambahkan folder img dengan aset yang sudah saya kirim_.**

 **Setelah itu perikasa apakah sesuai plan folder yang awal tadi dan buat foldernya jika belum**

Biasanya AI akan memberikan file atau folder berupa zip dimana kalian harus mengekstraknya maka mintalah untuk mengirim Codenya saja :
**kirimkan Codenya secara langsung dan jangan file atau folder berupa .zip** 
_jangan lupa untuk membuat foldernya terlebih dahulu secara manual sebelum menempatkan kodenya_

___

**Disclaimer**

Ini adalah pemahaman awal sebelum masuk ke kodingan dimana harus memiliki pemahaman untuk mengatur kerapian

**Hal yang rapi akan membawa kemudahan**

Sekian terimakasih, jika ada kesalahan mohon dimaafkan 
___
