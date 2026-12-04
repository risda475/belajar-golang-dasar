# BAB 2 – Struktur Dasar Program Golang

## Deskripsi
Pada bab ini, saya mempelajari struktur dasar program menggunakan bahasa pemrograman Go (Golang). Materi ini membahas bagian-bagian utama dalam penulisan kode Go, mulai dari deklarasi package, import package, hingga fungsi `main()` sebagai titik awal program dijalankan.

## Materi yang Dipelajari
- Mengenal struktur dasar program Golang.
- Memahami penggunaan `package main`.
- Memahami fungsi `import` untuk menggunakan package.
- Mengenal fungsi `main()` sebagai fungsi utama program.
- Menggunakan `fmt.Println()` untuk menampilkan output ke terminal.

## Praktik Coding

Pada praktik ini, saya membuat program sederhana untuk menampilkan teks ke terminal.

**Kode Program:**

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello,team")
}
```

## Penjelasan Kode
1. `package main` digunakan untuk menandakan bahwa program merupakan program utama yang dapat dijalankan.
2. `import "fmt"` digunakan untuk memanggil package `fmt` agar dapat menggunakan fungsi untuk menampilkan teks.
3. `func main()` merupakan fungsi utama yang pertama kali dijalankan ketika program dieksekusi.
4. `fmt.Println()` digunakan untuk menampilkan teks ke terminal.

## Cara Menjalankan Program

Jalankan perintah berikut melalui terminal:

```bash
go run main.go
```

**Hasil Output:**

```text
Hello,team
```

## Dokumentasi
- **Kode:** Berisi file program `main.go`.
- **Screenshoot:** Berisi dokumentasi hasil praktik program.

## Kesimpulan
Melalui materi BAB 2 ini, saya memahami struktur dasar program Golang dan fungsi dari setiap bagian kode. Saya juga berhasil membuat dan menjalankan program sederhana menggunakan perintah `go run main.go`.