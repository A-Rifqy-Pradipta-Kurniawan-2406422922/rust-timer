# Reflection

## Understanding How It Works

![First Image](./images/test1.png)

Pesan "Rifqy's Komputer: hey hey" muncul paling awal karena berada langsung di fungsi `main()` dan dieksekusi secara sinkronus. Setelah itu, pesan "Rifqy's Komputer: howdy!" muncul dari task `async` yang sudah di-`spawn`, tetapi task tersebut baru benar-benar dijalankan ketika `executor.run()` mulai memproses antrean task. Sesudah mencetak "howdy!", task masuk ke kondisi menunggu saat mencapai `TimerFuture::new(Duration::new(2, 0)).await`, sehingga eksekusi task tersebut dijeda selama sekitar 2 detik. Ketika timer selesai dan task di-wake kembali, executor melanjutkan task yang sama dan mencetak "Rifqy's Komputer: done!". Urutan ini menunjukkan bahwa task async dijadwalkan oleh executor, sementara kode sinkron di `main()` bisa selesai lebih dulu.
