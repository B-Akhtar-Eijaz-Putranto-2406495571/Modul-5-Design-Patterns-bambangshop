# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [✓] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [✓] Commit: `Create Subscriber model struct.`
    -   [✓] Commit: `Create Notification model struct.`
    -   [✓] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [✓] Commit: `Implement add function in Subscriber repository.`
    -   [✓] Commit: `Implement list_all function in Subscriber repository.`
    -   [✓] Commit: `Implement delete function in Subscriber repository.`
    -   [✓] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [✓] Commit: `Create Notification service struct skeleton.`
    -   [✓] Commit: `Implement subscribe function in Notification service.`
    -   [✓] Commit: `Implement subscribe function in Notification controller.`
    -   [✓] Commit: `Implement unsubscribe function in Notification service.`
    -   [✓] Commit: `Implement unsubscribe function in Notification controller.`
    -   [✓] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [✓] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [✓] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [✓] Commit: `Implement publish function in Program service and Program controller.`
    -   [✓] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [✓] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1
1. Di kasus bambangshop ini, menggunakan satu struct sudah cukup karena dalam pattern standar, inteface digunakan karena aplikasi mungkin memiliki berbagai class internal yang berbeda. Pada bambangshop semua subscriber pada dasarnya adlaah aplikasi eksternal (receiver app) yang memiliki fungsi yang sama yaitu menerima notifikasi, sehingga tidak diperlukan interface untuk membedakan jenis subscriber.

2.  Menggunakan DashMap sangat diperlukan untuk menyimpan kumpulan subscriber ini, karena dengan menggunakan url sebagai key, kita dapat dengan mudah mengakses, menambahkan, atau menghapus subscriber berdasarkan url mereka. Jika menggunakan Vec, kita harus melakukan iterasi untuk mencari subscriber yang sesuai, yang dapat menjadi tidak efisien terutama jika jumlah subscriber cukup besar. Dengan DashMap, operasi pencarian, penambahan, dan penghapusan dapat dilakukan dalam waktu konstan sehingga meningkatkan performa aplikasi secara keseluruhan.

3. Kita masih membutuhkan DashMap karena meskipun kita menggunakan Singleton Pattern untuk memastikan hanya ada satu instance dari repository, kita tetap perlu memastikan bahwa akses ke data di dalam repository tersebut aman ketika diakses oleh banyak thread secara bersamaan. DashMap menyediakan mekanisme untuk mengelola akses concurrent dengan cara yang efisien, sehingga kita tidak perlu khawatir tentang masalah sinkronisasi yang mungkin muncul jika kita hanya menggunakan struktur data biasa tanpa perlindungan thread.
#### Reflection Publisher-2
1. Memecah model menjadi tiga bagian terpisah membantu memisahkan tanggung jawab dengan lebih jelas. Ini juga berkaitan dengan prinsip Single Responsibility Principle, yaitu setiap class/file hanya mempunyai satu tanggung jawab. Dalam hal ini, model hanya berfungsi sebagai representasi data, repository bertanggung jawab untuk mengelola akses ke data (seperti penyimpanan dan pengambilan), sementara service menangani logika bisnis yang mengatur bagaimana data tersebut digunakan dan diproses. Dengan pemisahan ini, kita dapat memudahkan pemeliharaan kode dan melakukan pengujian yang lebih mudah karena setiap bagian memiliki tanggung jawabnya sendiri.

2. Jika kita hanya menggunakan model tanpa memisahkan repository dan service, maka setiap model akan memiliki tanggung jawab yang sangat besar, yaitu tidak hanya menyimpan data tetapi juga mengelola logika bisnis dan akses data. Hal ini akan membuat kode menjadi sangat kompleks dan sulit untuk dipelihara karena setiap perubahan pada logika bisnis atau cara data disimpan dapat mempengaruhi banyak bagian dari kode. Misalnya jika kita mengubah satu baris di model Subscriber, itu ada kemungkinan untuk membuat model lainnya ikut error.

3. Postman membantu kita dalam melakukan testing API secara lansgung. Kita bisa menembakkan request (GET, POST, DELETE, dll) ke backend dan melihat response yang diberikan dalam format JSON atau text tanpa perlu menunggu frontend selesai dibuat. Ada beberapa fitur di Postman yang bisa membantu ketika kita sedang mengerjakan project, seperti:
    -   **Environment**: kita bisa menyimpan variabel yang sering digunakan seperti URL, token, dll dalam environment sehingga kita tidak perlu mengetik ulang setiap kali ingin melakukan request.
    -   **Collection**: kita bisa mengelompokkan request yang berkaitan dalam satu collection sehingga lebih terorganisir dan mudah diakses.
    -   **Testing**: kita bisa menulis script untuk melakukan testing otomatis pada response yang diterima, seperti memeriksa status code, response time, atau isi dari response itu sendiri.
#### Reflection Publisher-3
1. Dalam kasus ini, kita menggunakan variasi Push Model. Ketika membuat sebuah objek Notifikasi yang berisi data lengkap, aplikasi utama akan push seluruh payload data tersebut secara langsung ke masing-masing subscriber melalui HTTP POST request dalam funsgi update(). Dengan cara ini, setiap subscriber akan menerima informasi lengkap tentang notifikasi yang terjadi tanpa perlu melakukan request tambahan untuk mendapatkan detailnya.

2. Kelebihan dan kekurangan jika menggunakan Pull Model antara lain:
    -   Kelebihan:
        -   Subscriber memiliki kontrol kapan mereka ingin mengambil data, sehingga dapat mengurangi beban pada server jika subscriber tidak membutuhkan data terbaru
        -   Lebih mudah untuk mengelola beban pada server karena hanya akan merespon ketika ada permintaan dari subscriber
    -   Kekurangan:
        -   Subscriber mungkin tidak mendapatkan informasi terbaru secara real-time karena mereka harus secara aktif melakukan request untuk mendapatkan data terbaru
        -   Dapat menyebabkan latensi dalam komunikasi antara publisher dan subscriber karena adanya delay antara saat notifikasi terjadi dan saat subscriber melakukan request untuk mendapatkan data tersebut

3. Jika kita tidak menggunakan multi-threading dalam proses notifikasi, maka setiap kali ada notifikasi yang harus dikirim ke subscriber, aplikasi utama akan terblokir sampai semua notifikasi tersebut berhasil dikirim. Hal ini berarti bahwa selama proses pengiriman notifikasi berlangsung, aplikasi tidak dapat merespon request lain atau melakukan operasi lain yang mungkin diperlukan. Akibatnya, jika ada banyak subscriber atau jika proses pengiriman notifikasi memakan waktu lama, maka aplikasi bisa menjadi sangat lambat atau bahkan tidak responsif, yang akan berdampak negatif pada pengalaman pengguna.