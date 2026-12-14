# camtrap2026
Jurnal belajar FAR selama manage data hasil camera trap di Siranggas (November-Desember 2026)

Install program Rstudio dari https://posit.co/downloads, R dari https://cran.r-project.org/bin/windows/base/, dan RTools dari https://cran.r-project.org/bin/windows/Rtools/, lanjut buka program Rstudio

1. Buat project `File > New Project > New Directory`

2. Install packages yang diperlukan: camtrapR, exiftoolr, openxlsx, writexl, dplyr, tidyr dengan ketik
   ```r
   install.packages(c("camtrapR","exiftoolr","openxlsx","writexl","dplyr","tidyr","readxl"))
   ```
   `camtrapR`: untuk ekstraksi dan organisir metadata dari hasil kamera jebak  
   `exiftoolr`: untuk ekstraksi metadata foto/video
   `openxlsx`: untuk membuka file Excel  
   `writexl`: untuk ekspor data frame dari rstudio ke file Excel  
   `dplyr`: untuk mengolah dan manipulasi data (filter baris, pilih kolom, ngitung ringkasan, nggabungin tabel)  
   `tidyr`: untuk merapikan struktur tabel, memecah/nggabungin kolom  
   `readxl`: untuk membaca file Excel

     Setelah selesai mengetik setiap baris script, klik Run di sisi kanan atas layar atau Ctrl+Enter untuk menjalankan tugas
    ![Run](images/Run.png)

3. Bisa juga install dari toolbar `Tools > Install Packages` dan ketik tiap package yang dibutuhkan

4. Panggil packages yang akan diperlukan selama menulis script
   ```r
   library(camtrapR)  
   library(exiftoolr)
   library(openxlsx)
   library(writexl)
   library(dplyr)
   library(tidyr)
   library(readxl)
   library(tidyverse)
   library(lubridate)  
   ```

5. Panggil folder yang akan diekstrak metadata tiap filenya  
   ```r
   folder_path <- "F:/CT Pendataan Fauna SM. Siranggas/Oktober"
   file_list <- list.files(folder_path, pattern = "\\.AVI$", full.names = TRUE, recursive = TRUE, ignore.case = TRUE)
   list.files("F:/CT Pendataan Fauna SM. Siranggas/Oktober")
   ```
   Sesuaikan folder path dengan lokasi aktual di laptop masing-masing ya
   Klik kanan folder, pilih Copy path  
   ![Cara copy path file](images/Copy%20path%20file.png)
   
6. Mulai ekstraksi metadata tiap file  
   ```r
   exif_read(list.files("F:/CT Pendataan Fauna SM. Siranggas/November", full.names = TRUE, recursive = TRUE)[1])
   metadata_all <- exif_read(file_list)
   names(metadata_all)
   View(metadata_all)
   ```

7. Pilih kolom yang esensial  
   Ada banyak kolom kategori metadata. Pilih beberapa kolom yang penting untuk analisis seperti: Folder (menunjukkan unit camera trap/lokasinya), FileName (untuk nyocokin tiap video ntar), FileModifyDate (waktu kapan video direkam), dan Duration
   ```r
   metadata_clean <- metadata_all %>% mutate(Folder = basename(Directory))
   metadata_clean <- metadata_clean %>% select(Folder, FileName, FileModifyDate, Duration)
   ```

   Tapi, ada unit kamera yang settingan bawaannya berbeda, cara noticenya dari kolom `FileModifyDate` dan `FileCreateDate`
   ![Perbedaan settingan](images/Warning.png)

9. Pisahkan kolom tanggal dan waktu
   ```r
   metadata_clean <- metadata_clean %>% separate(col = FileModifyDate, into = c("Tanggal", "Waktu_Lengkap"), sep = " ", extra = "drop") %>% mutate(Tanggal = gsub(":", "-", Tanggal), Waktu = substr(Waktu_Lengkap, 1, 8)) %>% select(-Waktu_Lengkap)
   head(metadata_clean)
   View(metadata_clean)
   ```
  
10. Menambahkan sheet baru di file Excel yang sudah ada (kalau mau ngupdate data pengamatan)  
   ```r
   file_excel <- "F:/CT Pendataan Fauna SM. Siranggas/CT ACH 2026.xlsx"
   wb <- loadWorkbook(file_excel)
   new_sheet <- "Nov"
   addWorksheet(wb, sheetName = new_sheet)
   writeData(wb, sheet = new_sheet, x = metadata_clean)
   saveWorkbook(wb, file = file_excel, overwrite = TRUE)
   write_xlsx(metadata_clean, path = "F:/CT Pendataan Fauna SM. Siranggas/CT ACH 2026.xlsx")
   ```
   Sudah jadi sheet baru berisi kolom yang sudah disortir.

11. Lengkapi sheet dengan kolom lain sesuai sheet bulan sebelumnya  
    `Date_In (F)` dan `Date_Out (G)`: untuk mendapatkan `Active_Day`  
    Formula Active_Day =`(G2-F2)+1`  
    `Taxa`: bisa berupa dropdown Blank, Human, Mammal, Other  
    `CommonName`: berupa dropdown nama jenis satwa yang diperoleh  
    `Independent Event`: Sebentar, ini agak ribet

12. Pilih semua data (Ctrl+A), klik `Data > Filter`

13. Ubah format tanggal yyyy-mm-dd menjadi dd/mm/yyyy agar bisa disortir dari oldest to newest:
    Blok kolom Tanggal > Data > Text to Columns  

14. Sortir multikolom:  
    Klik salah satu cell  
    Home > Sort > Custom > isi dan add level  
    Urutkan data dengan urutan seperti ini:  
    `Date`: Oldest to Newest  
    `CommonName`: A to Z  
    `Folder`: A to Z  

15. Formula untuk mengisi kolom Independent Event:  
    `=IF(A2<>A1;1;IF(J2<>J1;1;IF((C2+E2)-(C1+E1)>1/24;1;0)))`  
    Cara baca: jika nama lokasi berbeda, maka IE; jika spesies berbeda, maka IE; jika selisih waktu dengan rekaman sebelumnya > 1 jam, maka IE; selain itu, bukan IE.  
    Tarik formula itu sampai baris data terakhir agar otomatis terisi.

16. Check re-check Independent Event di Rstud  
    ```r
    setwd("D://COP//Siranggas")  #salin path folder tempat penyimpanan file Excel hasil rekapan
    ct2026 <- read_excel("CT ACH 2026 Sep Okt.xlsx", sheet = "Nov")
    class(ct2026)
    ct2026
    ```
    
17. Kalau mau lihat ada berapa banyak rekaman yang Blank:  
    ```r
    subset(ct2026, `CommonName`== "Blank", select = `Date`)
    ```

18. Ada taksa apa aja yang terdeteksi IE-nya?  
    ```r
    unique(ct2026$CommonName)
    ```

19. Eliminasi hasil Blank dan Manusia  
    ```r
    tabel_spesies <- ct2026 %>% subset(`Taxa`=="Mammal") %>% group_by(CommonName) %>% summarise(n_video = n(), n_IE = sum(`Independent Event`))
    ct2026 %>% subset(`Taxa`=="Mammal") %>% group_by(`CommonName`) %>% summarise(n_video = n(), n_IE = sum(`Independent Event`))
    ```
    Melihat jenis satwa dengan perolehan IE di ambang atas dan bawah  
    ```r
    tabel_spesies %>% filter(n_IE==max(n_IE)) #tertinggi
    tabel_spesies %>% filter(n_IE==min(n_IE)) #terendah
    ```
    
20. Memunculkan data perolehan Independent Event dari tiap jenis satwa  
    ```r
    tabel_spesies %>% arrange(n_IE) #data kecil ke gede
    tabel_spesies %>% arrange(desc(n_IE)) #data gede ke kecil
    ```
    ![Tampilan output](images/Step%20no%2018.png)
    
21. Kalo pengen tau sebaran tiap spesies ada di camera trap mana aja
    ```r
    ie_semua <- ct2026 %>% filter(!is.na(CommonName), CommonName != "") %>% distinct(CommonName, Folder) %>% group_by(CommonName) %>% summarise(jumlah_station = n(), daftar_station = paste(sort(unique(Folder)), collapse = ", "), .groups = "drop") %>% arrange(CommonName)
    print(ie_semua)
    ```
    ![Tampilan output](images/Step%20no%2019.png)
    
22. Memunculkan data perolehan Independent Event di tiap camera trap
    ```r
    ie_lokasi <- ct2026 %>% filter(!is.na(CommonName),!(CommonName %in% c("Manusia", "Blank", ""))) %>% group_by(Folder) %>% summarise(n_video = n(), n_IE = sum(`Independent Event`, na.rm = TRUE), .groups = "drop") %>% arrange(desc(n_IE))
    print(ie_lokasi)
    ```
    ![Tampilan output](images/Step%20no%2020.png)
    
Selesai. Lanjut pindah data ke gsheet dan bikin laporan.
