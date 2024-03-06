# SIMPLE SEARCH
Simple search adalah metode yang simpel di mana setiap elemen dalam satu set data diuji secara berurutan untuk menemukan elemen yang dicari. Dalam ranah algoritma pencarian, pendekatan ini sering dikenal sebagai linear search. Konsepnya yakni membandingkan tiap elemen satu per satu dengan elemen yang dicari hingga elemen tersebut ditemukan atau seluruh data set telah diperiksa. simple search bisa diterapkan dalam pengembangan perangkat lunak dengan cara beragam, termasuk menggunakan perulangan (loop) atau menggunakan fungsi bawaan seperti `in`. Pendekatan ini sesuai untuk set data yang relatif kecil, walaupun mungkin kurang efisien untuk data yang sangat besar.
Contohnya, saat bermain tebak tebakan dengan teman, kamu sebagai penebak berusaha menebak yang dipilih temanmu dengan memberikan tebakan seefisien mungkin. Temanmu memberikan petunjuk apakah tebakanmu terlalu rendah, terlalu tinggi, atau sudah benar. Proses ini dapat disebut Simple Search karena hanya melibatkan penghapusan pilihan pada setiap tebakan.

# BINARY SEARCH
Binary Search adalah pendekatan pencarian yang lebih mendalam daripada Simple Search, terutama pada data yang telah diurutkan. Metode ini memanfaatkan urutan data untuk dengan cepat memperkecil area pencarian, mengurangi jumlah elemen yang perlu diperiksa.
Dalam Binary Search, langkah-langkahnya melibatkan pembagian set data menjadi dua bagian dan membandingkan elemen tengahnya dengan elemen yang dicari. Jika elemen tengah sama dengan elemen yang dicari, pencarian selesai. Jika elemen yang dicari lebih kecil dari elemen tengah, pencarian dilanjutkan hanya pada setengah kiri data. Sebaliknya, jika elemen yang dicari lebih besar, pencarian dilanjutkan pada setengah kanan. Proses ini diulangi secara rekursif atau dengan menggunakan perulangan hingga elemen yang dicari ditemukan. Keunggulan Binary Search terletak pada efisiensinya, terutama pada data besar dan terurut, karena setiap langkahnya mengurangi jumlah elemen yang harus diperiksa menjadi setengahnya. Namun, penting dicatat bahwa data sebelumnya harus diurutkan agar Binary Search dapat diterapkan dengan benar.

# PERBEDAAN SIMPLE SEARCH DAN BINARY SEARCH 
Simple Search dan Binary Search adalah dua metode pencarian yang berbeda. Simple Search melibatkan pemeriksaan linear satu per satu pada setiap elemen, sementara Binary Search memanfaatkan sifat data terurut dengan membagi set data menjadi dua bagian.
Perbedaan utama terletak pada efisiensi, di mana Binary Search lebih efisien karena mengurangi jumlah elemen yang harus diperiksa secara signifikan. Simple Search cocok untuk set data apa pun, sementara Binary Search hanya berlaku untuk data yang sudah diurutkan.
Simple Search memerlukan lebih banyak perbandingan dan dapat diterapkan pada data tidak terurut dengan implementasi yang lebih sederhana. Sebaliknya, Binary Search memerlukan lebih sedikit perbandingan, tetapi hanya sesuai untuk data yang sudah diurutkan dan memerlukan implementasi yang lebih kompleks.




