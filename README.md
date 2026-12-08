# Mockup Interaktif — BANUA Digital Talent Fellowship

Prototipe HTML statis berdasarkan `PRD_BANUA_DIGITAL_TALENT_FELLOWSHIP_v1.0.docx`.
Tanpa build tool atau server: **buka `index.html` langsung di browser** (desktop atau smartphone).

## Cara demo
- Tombol **Demo** (kanan bawah di desktop, ikon ⟳ di top bar pada mobile) untuk berpindah peran dan mengganti tahap aplikasi pendaftar.
- Halaman **Masuk** juga punya tombol masuk cepat per peran.
- Data demo disimpan di `localStorage`. Gunakan **Reset semua data demo** di panel Demo untuk mengembalikannya.

## Skenario lintas peran yang bisa dicoba
1. **Pengunjung → Pendaftar:** Daftar (coba email `aulia@contoh.id` untuk kasus email sudah terdaftar) → verifikasi → form 8 langkah → kirim → nomor aplikasi.
2. **Admin → Pendaftar:** Admin › Pendaftar › pilih "Aulia Rahmah" → set Eligible/Needs Revision → dashboard pendaftar ikut berubah.
3. **Reviewer → Admin:** Reviewer menilai KND-021 & KND-033 (deklarasi konflik kepentingan, rubrik 1–5, bukti wajib) → Admin › Seleksi: review jadi lengkap → putuskan semua kandidat → terbitkan hasil.
4. **Pendaftar (Selected) → Fellow:** terima offer → workspace fellow aktif.
5. **Fellow → Mentor → Mitra:** unggah deliverable v3 → Mentor memberi review → Mitra menguji & memberi feedback → feedback tampil di tab Review proyek.
6. **Mitra → Admin:** ajukan challenge → Admin melengkapi checklist governance → setujui & publikasikan → assign ke tim.
7. **Fellow → Admin:** aktifkan publikasi portofolio (dengan consent) → Admin › Tim & proyek › moderasi.
8. Semua aksi sensitif tercatat di **Admin › Audit log**.

## Struktur
```
index.html
assets/css/styles.css      design system mobile-first
assets/js/icons.js         ikon SVG inline
assets/js/data.js          data contoh + state demo (localStorage)
assets/js/ui.js            layout, peran & navigasi, sheet, toast
assets/js/pages-*.js       halaman per area (publik, pendaftar, fellow, staff, admin)
assets/js/app.js           router hash + event delegation
```

Semua nama, angka, dan mitra adalah **ilustratif** (sesuai PRD §16 / D-07), bukan target atau komitmen resmi.
