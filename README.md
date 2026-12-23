# Pengendali kipas otomatis dengan BD139 dan LM35

Saya merakit dan menguji prototipe ini di papan percobaan untuk memahami cara transistor mengendalikan kipas DC. Sensor LM35 menghasilkan tegangan yang berubah mengikuti suhu. Potensiometer membantu mengatur tegangan kendali.

## Komponen

| Komponen | Jumlah |
|---|---:|
| Transistor BD139 | 1 |
| Sensor suhu LM35 | 1 |
| Kipas DC 12 V | 1 |
| Potensiometer 10 kΩ | 1 |
| Resistor 330 Ω | 1 |
| Papan percobaan | 1 |
| Kabel penghubung | Secukupnya |
| Adaptor 12 V | 1 |

## Cara kerja

LM35 dan potensiometer memberikan tegangan kendali ke basis BD139. Resistor membatasi arus basis. Saat transistor menghantar, arus mengalir dari kolektor ke emitor sehingga kipas menyala.

### Posisi kaki BD139 dilihat dari sisi bertulisan

```text
Emitor   Kolektor   Basis
   |           |        |
  Kiri       Tengah   Kanan
```

### Sambungan kipas

```text
Positif kipas  -> +12V
Negatif kipas  -> Kolektor (BD139)
```

### Sambungan transistor

```text
Emitor -> Ground (-)
Kolektor -> Negatif kipas
Basis -> Resistor -> LM35 / Potensiometer
```

### Catu daya

```text
Positif adaptor -> Jalur daya merah
Negatif adaptor -> Jalur negatif biru
```

## Hasil percobaan

![Prototipe pengendali kipas](images/rangkaian.jpeg)

Pada percobaan ini, transistor berhasil menyalakan kipas. Saya juga menguji pengaruh perubahan tegangan melalui potensiometer dan mempelajari hubungan keluaran LM35 dengan suhu.

Lokasi video demonstrasi

```text
demo/demo.mp4
```

Lokasi bahan presentasi

```text
docs/presentation.pdf
```

## Pelajaran dan rencana pengembangan

Percobaan ini melatih saya membaca rangkaian analog dan memeriksa sambungan ketika kipas tidak bekerja sesuai harapan. Satu kabel yang salah posisi bisa membuat pemeriksaan berlangsung lama.

Pengembangan berikutnya mencakup kendali suhu otomatis penuh, pengaturan kecepatan dengan PWM, integrasi Arduino atau ESP32, dan tampilan suhu pada LCD.

## Struktur repositori

```text
Automatic-Fan-Controller/
│
├── README.md
│
├── images/
│   └── rangkaian.jpeg
│
├── docs/
│   └── presentation.pdf
│
└── demo/
    └── demo.mp4
```

**Aldy Putra Manurung**  
Mahasiswa Teknik Elektro, Institut Teknologi Del
