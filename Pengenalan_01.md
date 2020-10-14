## Widget, Channel, Data Workflow, dan Load Data
- [Widget](#widget)
- [Channel](#channel)
- [Data Workflow](#data-workflow)
- [Load Data](#load-data)
- [Save Image](#save-image)
- [Tambahan](#tambahan)

### Widget
Widget adalah unit komputasional dari Orange. Widget memiliki beberapa fungsi, seperti:
- membaca data
- pemrosesan data
- visualisasi data
- melakukan klustering (_unsupervised learning_)
- membangun model prediksi (_supervised learning_)
-  dan masih banyak lagi

Widget terletak di sebelah panel kiri. Widget-widget akan dikelompokkan dalam satu kelompok yang memiliki satu kesamaan fungsional. Widget juga bisa didapatkan dari fitur Add-ons Orange.
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/fitur.png)

Saat bekerja di Orange kamu bisa meminimalkan view dengan menyembunyikan panel kiri dari widget. Hal ini bisa kamu lakukan dengan menekan `Ctrl + Shift + D` atau klik `View -> Expand Tool Dock` untuk memastikan tanda check hilang.

Ada beberapa cara untuk menambahkan widget ke dalam _canvas_ kerjamu, seperti berikut:  
1. Klik widget di panel kiri
2. Klik dan drag widget dari panel kiri ke dalam _canvas_
3. Klik kanan pada _canvas_ lalu search widget yang dibutuhkan lalu enter
4. Pilih widget yang ada lalu drag dari line-border widget (kiri atau kanan) ke dalam ruang canvas lain lalu search widget yang dibutuhkan lalu enter

Saran saya penggunaan yang terbaik adalah __(3)__ dan __(4)__ dengan panel kiri widget tertutup agar bisa berfokus dengan analisis di _canvas_. Untuk menghapus widget dari _canvas_ klik kiri widget lalu tekan `Backspace` atau klik kanan widget `Remove`.

Untuk dokumentasi penggunaan widget yang lebih lengkap bisa diakses melalui link [[ini|https://orange.biolab.si/widget-catalog/]].

### Channel  
Channel atau _communication channel_ adalah saluran dimana data akan disalurkan antar widget sebagai sarana widget saling berkomunikasi.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_channel.png)  
Widget terbagi menjadi tiga bagian berdasarkan pembagian channelnya, yakni:
- Input channel widget  
    memiliki input channel saja di sebelah kiri
- Output channel widget  
    memiliki output channel saja di sebelah kanan
- Input output channel widget  
    memiliki input dan output channel di sebelah kiri dan kanan

Setiap widget hanya mampu menerima data dari channel yang tersedia. Channel dibuat dengan manarik line-border widget asal dan menghubungkannya dengan line-border widget yang dituju. Perubahan dari satu widget akan diteruskan ke widget lain melalui channel secara otomatis. Di dalam channel terdapat satu atau lebih _link_ yang dapat diatur sesuai kebutuhan kita.

Untuk menghapus channel widget dari _canvas_ klik kanan channel `Remove`.

### Data Workflow
Data Workflow adalah kumpulan widget dan channel yang dirangkai sedemikian rupa untuk melakukan analisis data. Ada beberapa contoh data workflow di website Orange. Kalian juga bisa membuat data workflow sendiri sesuai kebutuhan analisis data kalian.

Contoh sederhana data workflow dalam visualisasi data, seperti berikut:
1. Kita gunakan widget File, Data Table dan Scatter Plot.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw1.png)  
2. Kita hubungkan File-Scatter Plot dan File-Data Table.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw2.png)  
3. Untuk melihat visualisasi klik pada Scatter Plot, sedangkan untuk melihat tabel dari data klik pada Data Table.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw3.png)  
4. Untuk visualisasi yang lebih interaktif antara Data Table dengan Scatter Plot hubungkan Data Table-Scatter Plot.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw4.png)  
Yang sebenarnya terjadi adalah kita menggunakan data di File sebagai acuan dan sebagian data yang kita pilih/seleksi di data table menjadi subset data dari File. Kamu bisa menemukan link yang menjelaskannya dengan klik kedua channel File-Scatter Plot dan Data Table-Scatter Plot.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw5.png)  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw6.png)  
5. Buka kedua jendela Data Table dan Scatter Plot dan lakukan seleksi pada Data Table. Maka secara real-time data yang ditunjuk akan terpetakan (diblok) di Scatter Plot.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw7.png)
6. Untuk visualisasi interaktif yang sama dapat terbentuk melalui data workflow yang lain. Kita hapus channel File-Scatter Plot dan tambah satu channel lagi pada Data Table-Scatter Plot seperti dibawah ini  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw8.png)  
Klik salah satu channel Data Table-Scatter Plot lalu ganti link menjadi berikut
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw9.png)  
Maka efek visualisasi interaktif yang didapatkan akan sama.  

### Load Data
Load Data pada Orange mengakomodasi file seperti excel, file berekstensi tab dan csv, serta mendukung file seperti Google Spreadsheet. Saat kamu ingin melakukan load data untuk datamu terkadang Orange menempatkannya tidak sesuai dengan ekspektasimu. Misal terdapat file Google Spreadsheet seperti berikut  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld1.png)  
Kita berekspektasi bahwa kolom paling kanan yakni Popularitas adalah kelas (_dependent variable_) dari suatu data dengan tujuh fitur (_independent variable_) yakni Nama hingga Tanggal Lahir. Lalu kita akan melakukan load data tersebut di widget File dengan menyalin tautan berbagi Google Spreadsheet dan meletakkannya pada kolom URL sehingga terlihat seperti ini  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld2.png)  
Info menyatakan informasi singkat mengenai data kita. Berdasarkan data diatas, terdapat 4 baris data, 7 fitur/kolom tanpa nilai kosong, 1 atribut meta dan data tidak memiliki target kelas. Kolom type menyatakan tipe data apa, sedangkan role menyatakan data kolom tersebut digunakan sebagai apa didalam dataset.  
Untuk tipe lebih jelasnya di tabel:

Type | Type's Information
--- | ---
categorical (__C__) | tipe data kategorical dimana data tidak dapat diurutkan (tidak bertingkat)
numeric (__N__) | tipe data numerik (kontinyu atau diskrit) dimana data dapat diurutkan (bertingkat)
datetime (__T__) | tipe data waktu
string (__S__) | tipe data berupa teks

Untuk role lebih jelasnya di tabel:  

Role | Role's Information
--- | ---
class | Atribut label kelas
meta | Atribut meta data (indeks)
ignore | Atribut kolom yang diabaikan
weight | Atribut kolom bobot  

Informasi singkat mengenai dataset kita dapat kita tampilkan melalui widget `Data Info` seperti di bawah ini:  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld3.png)  

Ubah role kolom Popularitas agar sesuai dengan kehendak kita di awal bahwa kolom Popularitas adalah kelas dari data. Perubahan dilakukan melalui widget `Select Columns` lalu drag kolom mana yang kamu pindah ke tujuan sesuai ekspektasi kita.  
1. Contoh drag kolom variabel:  
Sebelum  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld4.png)  
Drag ke kolom Target Variable  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld5.jpg)  
Sesudah  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld6.png)  

2. Contoh dengan memindah variabel ke `Available Variables` (diabaikan sementara), lalu di pindahkan ke `Target Variable`:  
Sebelum  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld4.png)  
Klik Popularitas pada kolom Features lalu klik button < hingga seperti di bawah  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld5.png)  
Klik Popularitas pada kolom Available Variables lalu klik button > pada kolom Target Variable hingga seperti di bawah  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld6.png)  

Sekarang dataset kita telah sesuai ekspektasi kita seperti di awal.

### Save Image
Caranya sangat mudah, yakni gunakanlah widget yang menyajikan visualisasi data lalu temukan tombol save di pojok kiri bawah seperti gambar berikut:  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld7.png)  

### Tambahan
Ada beberapa tips untuk buat canvasmu lebih informatif seperti gambar dibawah:  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_ld8.png)  

[Lanjut ke Unsupervised Learning >](https://github.com/ranggakd/Orange_Tutorial/wiki/Pengenalan_02)