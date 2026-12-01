# Algoritma Memindahkan teh dan kopi

1. Mulai
2. Ambil wadah terlebih dahulu sebelum memindahkan gelas A ke gelas B
3. Kemudian Gelas A berisi teh tumpah kedalam wadah
4. Ambil Gelas B yang berisi Kopi tumpah kedalam Gelas A
5. Teh yang ada dalam wadah tumpahkan ke Gelas B
6. Selesai

## Flowchart teh dan kopi

```mermaid
flowchart LR

START@{ shape : circle ,label : "Start" }
WADAH@{ shape : hex ,label : "Wadah" }
STEP1@{ shape : rect ,label : "A Ke C" }
STEP2@{ shape : rect ,label : "B ke A " }
STEP3@{ shape : rect ,label : "C ke B" }
FINISH@{ shape : dbl-circ ,label : "Finish" }


START-->WADAH
WADAH-->STEP1
STEP1-->STEP2
STEP2-->STEP3
STEP3-->FINISH

```

### Pseudocode teh dan kopi

```
DECLARE gelasA : STRING
DECLARE GelasB : STRING
DECLARE wadah : STRING

START

wadah <- ""
gelasA <- "teh"
gelasB <- "kopi"


wadah <- gelasA
gelasA <- gelasB
gelasB <- wadah


OUTPUT "isi gelas A kopi",gelasA
OUTPUT "isi gelas B teh",gelasB

END

```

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
3. jika angka modulus 2 sama dengan nol,maka tampilkan genap
4. jika tidak,maka tampilkan ganjil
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

## Deskriptif

1. Mulai
2. masukkan jari-jari
3. jika angka sama dengan 7,maka "phi" bernilai 22/7 kali jari-jari
4. jika tidak,maka "phi" bernilai 3.14 kali jari-jari
5. hasil hitung luas telah didapatkan
6. jika jari-jari bernilai 7,maka "phi" bernilai 22/7
7. selain itu ,maka "phi" bernilai 3.14
8. hasil keliling lingkaran telah didapatkan
9. Selesai

## Flowchart Hitung luas dan Keliling lingkaran

```mermaid

flowchart TD

    START@{ shape : circle, label : "Start" }
    INPUT@{ shape : lean-r, label : "r" }
    PROSES@{shape : diamond ,label : "r % 7 != 0" }
    OPERATOR@{ shape : rect, label : "Pi = 3.14" }
    OPERATOR2@{ shape :rect, label : "Pi = 22/7" }
    LUAS@{ shape : rect ,label : "luas =  Pi x r x r"}
    KELILING@{ shape : rect ,label : "keliling =  2 x Pi x 3"}

    HASIL@{ shape : lean-r, label : "luas,keliling" }
    FINISH@{ shape : dbl-circ, label : "finish" }

START-->INPUT
INPUT-->PROSES

PROSES--TRUE-->OPERATOR
PROSES--FALSE-->OPERATOR2

OPERATOR-->LUAS
OPERATOR2-->LUAS

LUAS-->KELILING

KELILING-->HASIL
HASIL-->FINISH


```

## Pseudocode

### bilangan Genap dan Ganjil

```
DECLARE angka : INTEGER
START
    INPUT angka
    OUTPUT masukkan angka

    IF angka MOD 2 == 0 THEN
        OUTPUT "Bilangan Genap"
    ELSE
        OUTPUT "Bilangan Ganjil"
    ENDIF

END
```

### Menghitung Luas dan Keliling Lingkaran

```
DECLARE r, luas, keliling : REAL

START

INPUT r

IF r MOD 7 = 0 THEN
    luas     ← (22 / 7) * r * r
    keliling ← 2 * (22 / 7) * r
ELSE
    luas     ← 3.14 * r * r
    keliling ← 2 * 3.14 * r
ENDIF

OUTPUT "Luas Lingkaran: ", luas
OUTPUT "Keliling Lingkaran: ", keliling
END

```
