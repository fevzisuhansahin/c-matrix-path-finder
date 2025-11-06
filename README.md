# C ile Matriste Aynı Değerli Yolları Bulan Algoritma
*(Pathfinding Algorithm for Identical Values in a Matrix using C)*

---

### Açıklama / Description

**🇹🇷 Türkçe:**
Bu projede, kullanıcıdan aldığım bir matris üzerinde çalışan bir yol bulma algoritması geliştirdim. Programım, matrisin ilk sütununda başlayan ve yalnızca komşu hücrelerdeki aynı sayısal değerleri takip ederek ilerleyen yolları tespit eder. Amacım, bu kurallara uyarak matrisin son sütununa ulaşabilen "başarılı" yolları bulmak ve bu yolların uzunluklarını (kaç hücreden geçtiklerini) ekrana yazdırmaktır. Daha önce ziyaret ettiğim hücreleri takip etmek için ek bir `visited` matrisi kullandım.

**🇬🇧 English:**
In this project, I developed a pathfinding algorithm that operates on a matrix provided by the user. My program identifies paths that start in the first column and proceed by following only adjacent cells with the same numerical value. My goal was to find the "successful" paths that reach the last column of the matrix according to these rules and to print their lengths (the number of cells they traverse). I used an additional `visited` matrix to keep track of the cells I had already visited.

---

### Kullanılan Teknolojiler / Technologies Used

*   **C** (Programlama Dili)
*   `stdio.h` (C Standart Girdi/Çıktı Kütüphanesi)

---

### Kurulum ve Çalıştırma / Installation and Usage

Projemi yerel makinenizde çalıştırmak için aşağıdaki adımları takip edebilirsiniz.

1.  **Depoyu klonlayın:**
    ```bash
    git clone https://github.com/fevzisuhansahin/c-matrix-path-finder.git
    ```

2.  **Proje dizinine gidin:**
    ```bash
    cd c-matrix-path-finder
    ```

3.  **Kodu derleyin (GCC veya uyumlu bir C derleyicisi ile):**
    ```bash
    gcc main.c -o matrix_path_finder
    ```

4.  **Programı çalıştırın:**
    ```bash
    ./matrix_path_finder
    ```
5.  **Program sizden matrisin boyutlarını ve elemanlarını girmenizi isteyecektir.**

---

### Öğrenilenler & Amaç / What I Learned & Purpose

Bu projeyi, C dilinde daha karmaşık bir algoritma tasarlama ve uygulama becerimi geliştirmek amacıyla yazdım. Bu süreçte özellikle şu konularda kendimi geliştirdim:

*   **İki Boyutlu Dizi (Matris) Manipülasyonu:** Matrisler üzerinde gezinme, sınır kontrolleri (`(r-1)>=0` gibi) yapma ve hücre değerlerini etkin bir şekilde yönetme pratiği yaptım.
*   **Durum Takibi (State Tracking):** Bir yol bulma algoritmasında "ziyaret edilmiş" hücreleri takip etmenin ne kadar kritik olduğunu gördüm ve bunu `visited` adını verdiğim bir matrisle nasıl yöneteceğimi öğrendim.
*   **Karmaşık Algoritma Tasarımı:** Sıfırdan bir yol bulma mantığı kurdum. 8 yönlü komşu kontrolünü `if-else if` zinciriyle sistematik bir şekilde uyguladım.
*   **Paralel Dizi Kullanımı:** Yolların başlangıç koordinatları (`rows`, `columns`), anlık durumları (`durum`) ve uzunlukları (`uzunluk`) gibi birden çok bilgiyi, birbirleriyle senkronize çalışan paralel dizilerde nasıl tutacağımı öğrendim. Bu, birden çok nesnenin durumunu yönetmek için etkili bir yöntemdi.