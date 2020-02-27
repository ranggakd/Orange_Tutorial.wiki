## Widget, Channel, Data Workflow, dan Load Data
- [Widget](#widget)
- [Channel](#channel)
- [Data Workflow](#data-workflow)
- [Load Data](#load-data)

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
1. Kita gunakan widget File, Data Table dan Scatter Plot  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw1.png)  
2. Kita hubungkan File ke Data Table dan Data Table ke Scatter Plot  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw2.png)  
3. Pastikan jendela Data Table dan Scatter Plot tetap terbuka, lalu pilih/seleksi data di Data Table dengan meng-klik maka secara otomatis data yang dipilih akan ditampilkan di Scatter Plot
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw3.png)  
4. Untuk visualisasi yang lebih baik hubungkan File dengan Scatter Plot. Sementara abaikan tanda warning. Hal tersebut dikarenakan ada masalah di link input channel Scatter Plot.
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw4.png)  
Untuk membenahinya maka kita klik channel File - Scatter Plot lalu ganti hubungan link Data - Data Subset menjadi Data - Data.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw5.png)  
Maksudnya adalah kita melakukan set data keseluruhan berdasarkan data di file.
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_01_dw6.png)  
Lalu klik channel Data Table - Scatter Plot dan ganti hubungan link 

### Load Data
ok lihat catetan dan video dan coba di spreadsheet