# Reflection

## Understanding How It Works

![First Image](./images/test1.png)

Pesan "Rifqy's Komputer: hey hey" muncul paling awal karena berada langsung di fungsi `main()` dan dieksekusi secara sinkronus. Setelah itu, pesan "Rifqy's Komputer: howdy!" muncul dari task `async` yang sudah di-`spawn`, tetapi task tersebut baru benar-benar dijalankan ketika `executor.run()` mulai memproses antrean task. Sesudah mencetak "howdy!", task masuk ke kondisi menunggu saat mencapai `TimerFuture::new(Duration::new(2, 0)).await`, sehingga eksekusi task tersebut dijeda selama sekitar 2 detik. Ketika timer selesai dan task di-wake kembali, executor melanjutkan task yang sama dan mencetak "Rifqy's Komputer: done!". Urutan ini menunjukkan bahwa task async dijadwalkan oleh executor, sementara kode sinkron di `main()` bisa selesai lebih dulu.

## Multiple Spawn and Removing Drop

![Second Image](./images/multiple-spawner.png)

Saat task di-`spawn` menjadi tiga, urutan output yang terlihat adalah `hey hey` lebih dulu, kemudian semua `howdy!`, `howdy!2`, `howdy!3`, dan setelah jeda timer baru muncul `done!`, `done!2`, `done!3`. Hal ini terjadi karena ketiga task async dimulai hampir bersamaan, lalu masing-masing mencapai titik `await` yang menunggu timer 2 detik. Executor akan melanjutkan task-task itu saat timer mereka selesai, sehingga pesan `done` muncul setelah fase `howdy` selesai.

![Third Image](./images/remove-drop-hang.png)

Ketika `drop(spawner)` dihapus, program tetap mengeksekusi task yang ada, tetapi executor tidak pernah mendapat sinyal bahwa pengiriman task sudah selesai. Akibatnya, setelah semua output tercetak, executor tetap menunggu task baru di channel dan program terlihat menggantung (harus dihentikan manual dengan `Ctrl + C`). Sebaliknya, jika `drop(spawner)` dipakai, channel pengirim tertutup dan executor dapat keluar dengan normal setelah antrean task habis.
