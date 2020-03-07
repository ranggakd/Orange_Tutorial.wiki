## Unsupervised Learning
Singkatnya _Unsupervised Learning_ adalah pembelajaran mesin yang dilakukan tanpa adanya kelas / label dengan mengelompokkan data yang dinilai terdekat satu sama lain. Untuk penjelasan lebih lanjut dapat dilihat pada [Medium berikut](https://medium.com/machine-learning-for-humans/unsupervised-learning-f45587588294).

- [Hierarchical Clustering](#hierarchical-clustering)
    - [Menggunakan Dataset Klasifikasi](#hierarchical-clustering-dataset-klasifikasi)
    - [Menggunakan Dataset Klustering](#hierarchical-clustering-dataset-klustering)
- [Partitional Clustering](#partitional-clustering)
    - [Menggunakan Dataset Klasifikasi](#dataset-klasifikasi)
    - [Menggunakan Dataset Klustering](#dataset-klustering)

### Hierarchical Clustering
Hierarchical Clustering di Orange dapat diakomodasi dengan widget `Hierarchical Clustering`. Untuk penjelasan konsep Hierarchical Clustering dapat dilihat di [Medium berikut](https://towardsdatascience.com/understanding-the-concept-of-hierarchical-clustering-technique-c6e8243758ec). Untuk melakukan pengelempokkan data berdasarkan fitur yang dimilikinya, pertama-pertama kita harus mencari dataset. Dataset dapat berasal dari dataset yang memiliki kelas (diperuntukkan untuk klasifikasi / regresi dalam _supervised learning_) ataupun dataset yang tak memiliki kelas (diperuntukkan untuk klustering)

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


### Partitional Clustering