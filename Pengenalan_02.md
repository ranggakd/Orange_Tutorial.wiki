## Unsupervised Learning
Singkatnya _Unsupervised Learning_ adalah pembelajaran mesin yang dilakukan tanpa adanya kelas / label dengan mengelompokkan data yang dinilai terdekat satu sama lain. Untuk penjelasan lebih lanjut dapat dilihat pada [Medium berikut](https://medium.com/machine-learning-for-humans/unsupervised-learning-f45587588294).

- [Hierarchical Clustering](#hierarchical-clustering)
    - [Menggunakan Dataset Klasifikasi](#hierarchical-clustering-dataset-klasifikasi)
    - [Menggunakan Dataset Klustering](#hierarchical-clustering-dataset-klustering)
- [Partitional Clustering](#partitional-clustering)
    - [Menggunakan Dataset Klasifikasi](#partitional-clustering-dataset-klasifikasi)
    - [Menggunakan Dataset Klustering](#partitional-clustering-dataset-klustering)
- [Data Workflows](#data-workflows)

### Hierarchical Clustering
Hierarchical Clustering di Orange dapat diakomodasi dengan widget `Hierarchical Clustering`. Untuk penjelasan konsep Hierarchical Clustering dapat dilihat di [Medium berikut](https://towardsdatascience.com/understanding-the-concept-of-hierarchical-clustering-technique-c6e8243758ec). Untuk melakukan pengelempokkan data berdasarkan fitur yang dimilikinya, pertama kita harus mencari dataset. Dataset dapat berasal dari dataset yang memiliki kelas (diperuntukkan untuk klasifikasi / regresi dalam _supervised learning_) ataupun dataset yang tak memiliki kelas (diperuntukkan untuk klustering).

#### Hierarchical Clustering Dataset Klasifikasi
Disini kita menggunakan dataset default yakni iris.tab. Sebenarnya menggunakan dataset klasifikasi untuk melakukan klustering tidaklah wajar karena di awal dataset telah memiliki kelas yang mana harusnya kosong agar kita dapat mengelompokkannya berdasarkan fitur-fitur yang ada dan bukan berdasarkan dari kelas yang ada. Namun, disini kita akan belajar mengenai hasil klustering tidak selalu sesuai dengan jumlah prediksi kelas pada awalnya. Berikut urutannya:
1. Muat data dari widget `File` lalu cek info dengan menyalurkannya ke widget `Data Info`  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs1.png)  
Pada keterangan Targets didapatkan bahwa ada 3 kelas bertipe kategorikal. 
2. Lalu salurkan channel dari `File` ke `Distances`. Defaultnya akan menghitung jarak per baris data (rows). Metode yang disediakan berada di drop-down, kalian sesuaikan kebutuhan kalian. Di kasus ini saya memilih Cosine Similarity atau `Cosine`.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs2.png)  
3. Setelah itu salurkan channel `Distances` ke `Hierarchical Clustering`.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs3.png)  
Pada jendela widget `Hierarchical Clustering` saya, menampilkan info seperti dibawah.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs4.png)  
Dimulai dari pojok kiri kebawah.  
    - __Linkage__ adalah cara penggabungan di Hierarchical Clustering, kalian bisa menggantinya sesuai kebutuhan kalian (karena kalimat ini sering ku sampaikan maka akan kusingkat jadi custom kedepannya).  
    - __Annotation__ adalah tambahan keterangan pada dendrogram kita yang terletak pada daun atau ujung kanan. Dalam kasus ini saya menggunakan kolom iris sebagai keterangan tambahannya dan tentu bisa kalian custom.
    - __Pruning__ disini artinya kita memotong dendrogram sesuai kedalaman yang kita butuhkan saat data terlalu banyak dan dendrogram justru tak informatif sebagaimana harusnya.
    - __Selection__ adalah pemilihan clustering dari hierarchical itu sendiri. Pilihan manual untuk kalian pilih sendiri dengan klik kiri pada cabang dendrogram dan klik kiri + tekan `Ctrl` untuk menambah cabang lain yang kita hendaki setelah memilih satu. Pilihan Heigh ratio berdasarkan rasio panjang keseluruhan dari dendrogram itu sendiri. Bisa kalian pilih dengan menarik garis dari sumbu vertikal atas atau bawah dan sesuaikan kebutuhan kalian. Pilihan Top N adalah memilih jumlah clustering dengan jumlah N tertinggi dan bisa kalian custom.
    - __Zoom__ untuk menampilkan view dendrogram dengan tingkat kebesaran seberapa.
    - __Output__ disini hasil dari pemilihan clustering akan dikeluarkan sebagai kolom dan peran apa. Bisa kalian custom dan di kasus ini saya masukkan ke class variable.
4. Misal kita pilih sesuai skenario sebelumnya maka kita akan melihat 2 cluster (karena jarak segmen dendrogram terbesar). Lalu salurkan `Hierarchical Clustering` ke `Data Table`.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs5.png)  
Maka didapatkan hasil seperti berikut:  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs6.png)  
Dimulai dari pojok kiri kebawah.  
    - __Info__ berisikan informasi dataset setelah di clustering. Instances adalah banyak baris data, features adalah banyak fitur data, outcomes adalah banyak kolom kelas dan meta adalah banyak indeks data. Kita fokus pada outcomes. Tertera info mengatakan bahwa terdapat dua kelas.  
    - __Variable__ berisikan mengenai pilihan keterangan pada dataset sehingga memudahkan kita dalam memandang dataset setelah di clustering. Bisa di custom dan pada kasus saya di cek semua.  
    - __Selection__ menunjukkan seleksi pada data hasil clustering dan bisa di custom.  

    Jika kalian perhatikan, data __ke-100__ dan __ke-101__ berada dalam kelas cluster C2 (kolom Cluster) meskipun mereka berasal dari dua kelas berbeda di kolom iris. Ini menunjukkan paling tidak 2 hal. __Pertama__, data dengan kelas bawaan memiliki tiga label justru memiliki dua label saat di clustering. __Kedua__, informasi kedua kelas ini sebenarnya tak diharapkan dimana _unsupervised learning_ hanya akan menghasilkan satu kelas (kelompok) karena tidak adanya kelas di awal. Kolom kelas ditunjukkan oleh kolom dengan warna abu-abu tergelap dan kolom meta ditunjukkan dengan waarna abu-abu terang, dalam kasus ini kolom kelas yakni iris dan Cluster. 
5. Kita akan membuat clustering data ini dengan visualisasi yang lebih baik. Pertama salurkan channel `File` ke `Select Columns` dan remove channel antara `File` ke `Distances`.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs7.png)  
Lalu pastikan kita mengabaikan kolom iris dengan menaruhnya ke dalam `Available Variables` seperti berikut  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs8.png)  
Kemudian salurkan `Select Columns` ke `Distances` dan rapikan dengan klik icon abu-abu `#` pada pojok kiri bawah   
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs9.png)  
Dengan pilihan opsi yang tetap sama seperti sebelumnya, kita mendapatkan data clustering dengan visual yang lebih baik pada `Data Table` berdasarkan cluster yang terpilih sebelumnya. Kali ini kita hanya mendapatkan satu kelas diskrit berjumlah dua nilai.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcs10.png)  

#### Hierarchical Clustering Dataset Klustering
Disini kita menggunakan [dataset clustering berekstensi csv](https://archive.ics.uci.edu/ml/machine-learning-databases/00292/Wholesale%20customers%20data.csv). Berikut urutannya:
1. Muat dataset kali ini dengan `CSV File Import`. Pilihlah lokasi file di direktorimu. Untuk mengeksplorasi, kalian dapat klik pada [Import Options](https://orange.biolab.si/widget-catalog/data/csvfileimport/) di pojok kiri bawah.  Lalu salurkan ke `Data Info`.
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus1.png)  
2. Lalu salurkan `CSV File Import` ke `Distances` dan pilih metode pencarian jarak yang kalian butuhkan.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus2.png)  
3. Salurkan channel `Distances` ke `Hierarchical Clustering`.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus3.png)  
Di kasus ini, __Linkage__ adalah Ward, __Selection__ adalah Top N=2 dan __Output__ diletakkan sebagai Class variable.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus4.png)  
4. Salurkan `Hierarchical Clustering` ke `Data Table` untuk melihat hasil pengelompokkan berdasarkan cluster.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus5.png)  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus6.png)  
5. Jika ingin visualisasi yang lebih baik bisa gunakan widget `Scatter Plot` dari `Hierarchical Clustering`. Di grafik hanya membatasi hubungan dua fitur atau kolom saja daripada hubungan keseluruhan fitur.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus7.png)  
Di widget ini kalin bisa melihat data hasil clustering dengan lebih baik. Kalian bisa menentukan sumbu X dan sumbu Y berdasarkan fitur atau kolom apa di `Axis x` dan `Axis y` berturut-turut seperti dibawah ini.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus8.png)  
Selain memilih sendiri secara manual, Orange menyediakan komputasi guna menentukan 2 hubungan fitur apa yang menunjukkan visualisasi terbaik yakni pada button `Find Informative Projections`. Klik tombol tersebut dan klik start.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus9.png)  
Jika kalian perhatikan hubungan fitur `Channel` dan `Region`, maka kalian akan mendapati bahwa mereka cukup terpisah dengan baik. Itulah mengapa penilaian mereka berada paling atas. Coba kita bandingkan dengan pemilihan terbawah seperti berikut.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus10.png)  
Terlihat bahwa pemisahan kedua cluster tak begitu baik dan sebagian besar berkumpul menjadi satu kesatuan.

### Partitional Clustering
Partitional Clustering di Orange dapat diakomodasi dengan widget `k-Means`. Untuk penjelasan konsep Partitional Clustering dapat dilihat di [Medium berikut](https://medium.com/sfu-cspmp/exploration-of-fundamental-clustering-algorithms-k-means-and-dbscan-eac7332cf74b). Untuk melakukan pengelempokkan data berdasarkan fitur yang dimilikinya, pertama kita harus mencari dataset. Dataset dapat berasal dari dataset yang memiliki kelas (diperuntukkan untuk klasifikasi / regresi dalam _supervised learning_) ataupun dataset yang tak memiliki kelas (diperuntukkan untuk klustering).

#### Partitional Clustering Dataset Klasifikasi
Disini kita menggunakan dataset default yakni iris.tab. Sama seperti hierarchical clustering, sebenarnya menggunakan dataset klasifikasi untuk melakukan klustering tidaklah wajar karena di awal dataset telah memiliki kelas yang mana harusnya kosong agar kita dapat mengelompokkannya berdasarkan fitur-fitur yang ada dan bukan berdasarkan dari kelas yang ada. Namun, disini kita akan belajar mengenai hasil klustering tidak selalu sesuai dengan jumlah prediksi kelas pada awalnya. Berikut urutannya:
1. Muat data dari widget `File` lalu cek info dengan menyalurkannya ke widget `Data Info`  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs1.png)  
Pada keterangan Targets didapatkan bahwa ada 3 kelas bertipe kategorikal. 
2. Lalu salurkan channel dari `File` ke `k-Means`. Disajikan jumlah kluster yang disediakan berupa `Fixed` (tetap) atau `From ... to ...` (jangkauan) yang dapat kalian sesuaikan kebutuhan. Di kasus ini saya memilih jangkauan dari jumlah K=2 hingga K=8. Selain itu kalian dapat melakukan kustomasi pada parameter `Initialization`. Dokumentasi lebih lengkap dapat kalian lihat pada [link ini](https://orange.biolab.si/widget-catalog/unsupervised/kmeans/).   
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs2.png)  
Berdasarkan `Silhouette Scores`, jumlah k pada k-Means terbaik untuk data iris adalah 2. Ini bertentangan dengan pengetahuan awal kita dengan jumlah label pada kelas iris yakni 3.  
3. Setelah itu salurkan channel `k-Means` ke `Data Table`. Secara otomatis, widget akan memilih jumlah k dengan posisi tertinggi dari widget sebelumnya.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs3.png)  
Jika kalian perhatikan, data __ke-57__ dan __ke-58__ berada dalam kelas iris yang sama (Iris-versicolor) meskipun mereka berasal dari dua kelas cluster yang berbeda. Warna yang direpresentasikan pada `Data Table` berdasarkan kelas iris bukan berasal dari cluster. Kelas cluster masih berada dalam kolom meta yang ditandai warna kolom abu-abu lebih terang daripada kolom iris. Dari `Info` juga dapat dilihat masih terdapat kelas dengan 3 nilai atau label dan 2 atribut meta atau sebagai indeks.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs4.png)  
4. Kita akan membuat clustering data ini dengan visualisasi yang lebih baik. Pertama remove channel `k-Means` ke `Data Table` dan salurkan channel `k-Means` ke dua `Select Columns` seperti berikut. Pastikan salah satu link channel menyalurkan `Centroids` dari widget `k-Means` ke `Select Columns`.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs5.png)  
Untuk link channel data, pastikan kita mengabaikan kolom iris dengan menaruhnya ke dalam `Available Variables` dan menaruh kolom Cluster pada `Target Variable` seperti berikut  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs6.png)  
Untuk link channel centroids, pastikan kita menaruh kolom Cluster pada `Target Variable` seperti berikut  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs7.png)  
Kemudian salurkan kedua `Select Columns` ke `Data Table` dan rapikan dengan klik icon abu-abu `#` pada pojok kiri bawah   
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs8.png)  
Dengan pilihan opsi yang tetap sama seperti sebelumnya, kita mendapatkan data clustering dengan visual yang lebih baik pada `Data Table` berdasarkan cluster yang terpilih sebelumnya. Kali ini kita hanya mendapatkan satu kelas diskrit berjumlah dua nilai / label dan tambahan tabel untuk melihat data masing-masing centroid.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs9.png)  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_pcs10.png)  

#### Partitional Clustering Dataset Klustering
Disini kita menggunakan [dataset clustering berekstensi csv](https://archive.ics.uci.edu/ml/machine-learning-databases/00292/Wholesale%20customers%20data.csv). Berikut urutannya:
1. Muat dataset kali ini dengan `CSV File Import`. Pilihlah lokasi file di direktorimu. Untuk mengeksplorasi, kalian dapat klik pada [Import Options](https://orange.biolab.si/widget-catalog/data/csvfileimport/) di pojok kiri bawah.  Lalu salurkan ke `Data Info`.
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus1.png)  
2. Lalu salurkan `CSV File Import` ke `Distances` dan pilih metode pencarian jarak yang kalian butuhkan.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus2.png)  
3. Salurkan channel `Distances` ke `Hierarchical Clustering`.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus3.png)  
Di kasus ini, __Linkage__ adalah Ward, __Selection__ adalah Top N=2 dan __Output__ diletakkan sebagai Class variable.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus4.png)  
4. Salurkan `Hierarchical Clustering` ke `Data Table` untuk melihat hasil pengelompokkan berdasarkan cluster.  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus5.png)  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/pengenalan_02_hcus6.png)  


### Data Workflows
- [Hierarchical Clustering Dataset Klasifikasi](https://github.com/ranggakd/Orange_Tutorial/blob/master/Pengenalan/HierarchicalClustering-SupervisedData.ows)
- [Hierarchical Clustering Dataset Klustering](https://github.com/ranggakd/Orange_Tutorial/blob/master/Pengenalan/HierarchicalClustering-UnsupervisedData.ows)
- [Partitional Clustering Dataset Klasifikasi](https://github.com/ranggakd/Orange_Tutorial/blob/master/Pengenalan/PartitionalClustering-SupervisedData.ows)
- [Partitional Clustering Dataset Klustering](https://github.com/ranggakd/Orange_Tutorial/Pengenalan/)

Setelah mencoba semua tutorial Data Workflow diatas, kalian dapat mengeksplorasi sendiri link dan widget lainnya untuk Unsupervised Learning.  

[Lanjut ke Supervised Learning >](https://github.com/ranggakd/Orange_Tutorial/wiki/Pengenalan_03)