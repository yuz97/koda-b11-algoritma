# Algoritma Memindahkan teh dan kopi

1. Mulai
2. Ambil wadah terlebih dahulu sebelum memindahkan gelas A ke gelas B
3. Kemudian Gelas A berisi teh tumpah kedalam wadah
4. Ambil Gelas B yang berisi Kopi tumpah kedalam Gelas A
5. Teh yang ada dalam wadah tumpahkan ke Gelas B
6. Selesai

## Algoritma Menentukan Bilangan Ganjil dan Genap

1. Mulai
2. Untuk memisahkan bilangan ganjil dan genap jika pembagian habis dibagi dengan angka 2
3. masukkan angka pertama bagi dengan angka 2 maka akan menghasilkan nilai 0 berarti genap
4. jika habis dibagi 2 (sisa 0),disebut genap 2:2 = 1,sisa =0
5. jika angka pertama dibagi dengan angka 2 angka tidak habis dibagi 0 bernilai ganjil
6. jika tidak habis dibagi 2 (sisa 0),disebut genap 3:2 = 1.5,sisa= ada sisa 0.5
7. selesai

## Algoritma Hitung Luas dan Keliling Lingkaran

1. Mulai
2. Untuk menghitung luas gunakan rumus 3.14 kali jari-jari kali jari-jari atau dengan 22/7 dikali jari-jari dan dikalikan lagi jari-jari
3. jari-jari jadi bertindak sebagai masukan
4. masukan angka pada jari-jari contoh 7 maka yg digunakan "phi" dengan nilai 22/7,jika jari-jari selain 7 gunakan 3.14
5. 22/7 kali 7 kali 7 menghasilkan nilai 153.86
6. hasil yang didapatkan merupakan luas lingkaran
7. Untuk menghitung keliling gunakan rumus 2 kali 3.14 kali jari-jari kali 3
8. masukkan angka pada jari-jari contoh 3
9. jadi 2 kali 3.14 kali 3 menghasilkan nilai 18.84
10. hasil yang didapatkan merupakan keliling lingkaran
11. selesai

## Menentukan bilangan ganjil genap

## Deskriptif

1. Mulai
2. masukkan angka
3. jika angka modulus 2 sama dengan nol,maka tampilkan yg dihasilkan genap
4. jika angka modulus 2 tidak sama dengan nol,maka tampilkan yg dihasilkan ganjil
5. Selesai

## Flowchart

```mermaid

 flowchart TD
    START@{ shape: circle, label: "Start" }

    INPUT@{ shape: lean-r, label: "angka"}

    OPERATOR@{ shape: diamond, label: angka % 2 == 0 }



    GANJIL@{shape : lean-r, label :"GANJIL"}
    GENAP@{shape : lean-r,S label :"GENAP"}

    FINISH@{shape : dbl-circ, label: "Finish"}


START --> INPUT
INPUT --> OPERATOR
OPERATOR -- FALSE --> GANJIL
OPERATOR -- TRUE --> GENAP
GENAP --> FINISH
GANJIL --> FINISH






```
