## Ringkasan

* [Apa itu Orange](#Orange)
* [Fitur Orange](#Fitur)
* [Lisensi](#Lisensi)
* [Tipe Data](#Tipe-Data)
* [Ekspor](#Ekspor)
* [Debugging](#Debugging)
* [Referensi](#Referensi)

### Orange
Orange adalah _toolkit_ visualisasi data, pembelajaran mesin (_machine learning_) dan penambangan data (_data mining_) yang bersifat _open source_. Fiturnya adalah pemrograman visual (_visual programming front-end_) untuk analisis data secara eksploratif dan visualisasi data yang interaktif.  
![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/33/Workflow-Orange3.png/800px-Workflow-Orange3.png)  
Komponen Orange dinamakan _widget_ dan merupakan pembentuk _workflow_ di Orange. _Visual programming_ dilakukan melalui _workflow_ di antarmuka dengan menghubungkan _widget_. Untuk pengguna yang berpengalaman dapat menggunakan Orange sebagai _library_ Python untuk manipulasi data dan alternatif widget.


<center>

[kembali ke atas 👆](#ringkasan)
</center>

### Fitur
Orange berisi antarmuka kanvas dimana pengguna dapat meletakkan _widget_ dan membuat _workflow_ analisis data.  
Secara umum bagian meja kerja Orange meliputi:  
![](https://github.com/ranggakd/Orange_Tutorial/wiki/image/fitur.png)
* __Canvas__: grafik _frond-end_ sebagai tempat _workflow_ analisis data
* __Kumpulan _Widget___:
    * __Data__: _widget_ untuk input data, filter data, _sampling_, imputasi dan seleksi fitur
    * __Visualize__: _widget_ untuk visualisasi secara umum (_box plot, histograms, scatter plot_) dan visualisasi data multivariat (_mosaic display, sieve diagram_)
    * __Model__: serangkaian _widget_ dari pembelajaran mesin _supervised_ untuk klasifikasi dan regresi
    * __Evaluate__: _widget_ untuk mengukur performa model yang terdiri dari _cross-validation, sampling-based procedures,_ dan _reliability estimation_
    * __Unsupervised__: _widget_ untuk pembelajaran mesin _unsupervised_ yang terdiri dari algoritma klustering (hierarkikal dan _K-Means_) dan teknik proyeksi data (_multidimensional scaling / MDS, principal component analysis / PCA, correspondence analysis_)
    * __Add-ons__:  
        * __Bioinformatics__:  _widget_ untuk analisis serangkaian gen, pengayaan dan akses ke _pathway libraries_
        * __Educational__: _widget_ untuk belajar konsep pembelajaran mesin
        * __Image Analytics__:  _widget_ untuk bekerja dengan gambar dan _ImageNet embeddings_
        * __Text Mining__:  _widget_ untuk pemrosesan bahasa (_natural language processing_ / NLP) dan penambangan teks
        * __Time Series__:  _widget_ untuk analisis dan pemodelan serangkaian waktu
        * dan yang lain-lain bisa dieksplor sesuai kebutuhan

<center>

[kembali ke atas 👆](#ringkasan)
</center>

### Lisensi
Orange adalah sebuah rangkaian perangkat lunak komprehensif berbasis komponen untuk _machine learning_ dan _data mining_, dikembangkan oleh Laboratory Bioinformatics, Faculty of Computer dan Information Science, University of Ljubljana, Slovenia bersama dengan komunitas _open source_ dengan lisensi 	GPLv3.

<center>

[kembali ke atas 👆](#ringkasan)
</center>

### Tipe Data
Tipe data yang didukung oleh Orange adalah Excel, file comma-tab-delimited (.xlsx, .csv, .tab), Google Spreadsheets, PostgreSQL dan basis data MSSQL. Add-ons Orange3-ImageAnalytics dapat mengimport gambar (.jpg, .tiff, .png) dan Orange3-Text dapat mengimport file teks (.txt, .docx, .pdf).

<center>

[kembali ke atas 👆](#ringkasan)
</center>

### Ekspor
Tidak dapat mengekspor _workflow_ Orange sebagai Python _script_.

<center>

[kembali ke atas 👆](#ringkasan)
</center>

### Debugging
Jika kamu menemui suatu kesulitan mengenai GUI (graphical user interface) Orange, kamu bisa menelusuri jawabannya melalui [Data Science Stack Exchange](https://datascience.stackexchange.com/questions/tagged/orange).  
Untuk pertanyaan mengenai bagian _scripting_ Python Orange bisa menelusuri melalui [Stack Overflow](https://stackoverflow.com/questions/tagged/orange).

<center>

[kembali ke atas 👆](#ringkasan)
</center>

### Referensi
Tautan | Informasi
--- | ---
[Download Orange](https://orange.biolab.si/download/) | Download software Orange disini  
[Youtube Orange](https://www.youtube.com/channel/UClKKWBe2SCAEyv7ZNGhIe4g) | Saluran Youtube pembelajaran Orange  
[Screenshot Orange](https://orange.biolab.si/screenshots/) | Apa saja yang bisa dilakukan Orange bisa kamu lihat disini  
[Dokumentasi Widget Orange](https://orange.biolab.si/widget-catalog/) | Pelajari widget Orange lebih lengkap disini  
[Contoh Workflow Orange](https://orange.biolab.si/workflows/) | Amati, coba dan eksplorasi berbagai workflow Orange disini  
[Dokumentasi Visual Programming Orange](https://orange-visual-programming.readthedocs.io/) | Dokumentasi lebih dalam mengenai bagaimana melakukan _visual programming_ di antarmuka kerja Orange  
[Github Orange](https://github.com/biolab/orange3) | Repository Github Orange  
[Dokumentasi Python3 Orange](https://docs.biolab.si//3/data-mining-library/) | Dokumentasi untuk pengguna berpengalaman yang menggunakan Orange dalam _script_ Python3  
[Dokumentasi Pengembangan GUI Orange](https://orange-development.readthedocs.io/) | Dokumentasi untuk pengguna berpengalaman mengenai GUI development dengan Python di Orange  
[Catatan Workshop Orange](http://file.biolab.si/notes/) | Direktori catatan kuliah umum / _workshop_ Orange di berbagai tempat di belahan dunia  

[Lanjut ke Tutorial Instalasi >](https://github.com/ranggakd/Orange_Tutorial/wiki/Instalasi)