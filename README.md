# 💻 praktikum-laravel-5  

> Proyek Website Sekolah - Praktikum Pemrograman Berbasis Web  
> **Nama:** Ihsan Fadillah  
> **NPM:** 4523210053
> **Mata Kuliah:** Praktikum PBW  

---

## 🧾 Praktikum 5: Website SMP Mentari Ceria  

Proyek ini dibuat untuk memenuhi tugas **Praktikum Laravel Pertemuan 5**.  
Aplikasi yang dibangun bernama **SMP Mentari Ceria**, yaitu website sekolah sederhana berbasis **Laravel 12** dengan fitur utama **informasi kegiatan sekolah** dan **buku tamu digital**.  
Tujuan praktikum ini adalah untuk memahami penerapan framework Laravel dalam membangun aplikasi web dinamis yang dapat mengelola data dan menampilkan informasi secara interaktif.

---

## 🧾 Deskripsi & Fitur  

Praktikum ini mencakup implementasi lanjutan dari Laravel dengan fokus pada pengelolaan data dan interaksi pengguna, meliputi:  

- **Halaman Home:** Menampilkan daftar kegiatan sekolah menggunakan card design.  
- **Buku Tamu Digital:** Formulir untuk pengunjung yang ingin meninggalkan pesan dan kesan.  
- **Validasi Form:** Mengecek input nama, email, dan pesan agar sesuai format.  
- **Operasi CRUD Sederhana:** Menyimpan, menampilkan, dan membaca data pesan tamu dari database.  
- **Desain Responsif:** Tampilan dibuat dengan Tailwind CSS agar menyesuaikan berbagai perangkat.  
- **Notifikasi Feedback:** Pesan sukses/error setelah form dikirim.  

---

## 📸 Screenshoot  

> Halaman Home - Daftar Kegiatan Sekolah  
<img width="1920" height="1023" alt="image" src="https://github.com/user-attachments/assets/17c81e87-81e6-44bb-97e8-eac6e5ea6dc6" />

> Halaman Buku Tamu Digital  
<img width="1920" height="1021" alt="image" src="https://github.com/user-attachments/assets/a3bdd21b-87d0-4e9e-9f55-f6acdd8e468b" />

> Mengisi Form Buku Tamu  
<img width="1920" height="949" alt="image" src="https://github.com/user-attachments/assets/e20fa2d2-f152-49a5-9cfd-dfed867017c4" />

> Pesan Tersimpan dan Ditampilkan di Halaman  
<img width="1920" height="1019" alt="image" src="https://github.com/user-attachments/assets/084f7109-8f97-4890-bde5-c055ce011b4b" />

> Struktur Folder Project  
📦smpmentari
 ┣ 📂.git
 ┃ ┣ 📂hooks
 ┃ ┃ ┣ 📜applypatch-msg.sample
 ┃ ┃ ┣ 📜commit-msg.sample
 ┃ ┃ ┣ 📜fsmonitor-watchman.sample
 ┃ ┃ ┣ 📜post-update.sample
 ┃ ┃ ┣ 📜pre-applypatch.sample
 ┃ ┃ ┣ 📜pre-commit.sample
 ┃ ┃ ┣ 📜pre-merge-commit.sample
 ┃ ┃ ┣ 📜pre-push.sample
 ┃ ┃ ┣ 📜pre-rebase.sample
 ┃ ┃ ┣ 📜pre-receive.sample
 ┃ ┃ ┣ 📜prepare-commit-msg.sample
 ┃ ┃ ┣ 📜push-to-checkout.sample
 ┃ ┃ ┣ 📜sendemail-validate.sample
 ┃ ┃ ┗ 📜update.sample
 ┃ ┣ 📂info
 ┃ ┃ ┗ 📜exclude
 ┃ ┣ 📂logs
 ┃ ┃ ┣ 📂refs
 ┃ ┃ ┃ ┣ 📂heads
 ┃ ┃ ┃ ┃ ┗ 📜main
 ┃ ┃ ┃ ┗ 📂remotes
 ┃ ┃ ┃ ┃ ┗ 📂origin
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HEAD
 ┃ ┃ ┃ ┃ ┃ ┗ 📜main
 ┃ ┃ ┗ 📜HEAD
 ┃ ┣ 📂objects
 ┃ ┃ ┣ 📂4e
 ┃ ┃ ┃ ┗ 📜0f2a2c8314df83c9b51dd8b4ea8d3a2bfd71c0
 ┃ ┃ ┣ 📂a1
 ┃ ┃ ┃ ┗ 📜1f36a454551880e7e3fb076b5c4137580e1277
 ┃ ┃ ┣ 📂ec
 ┃ ┃ ┃ ┗ 📜d892ca78fc80ee58af5ee86cf13625c1e0b67b
 ┃ ┃ ┣ 📂info
 ┃ ┃ ┗ 📂pack
 ┃ ┃ ┃ ┣ 📜pack-f596fa4cfe32f4d7cb8b252526ac78c8f31613cb.idx
 ┃ ┃ ┃ ┣ 📜pack-f596fa4cfe32f4d7cb8b252526ac78c8f31613cb.pack
 ┃ ┃ ┃ ┗ 📜pack-f596fa4cfe32f4d7cb8b252526ac78c8f31613cb.rev
 ┃ ┣ 📂refs
 ┃ ┃ ┣ 📂heads
 ┃ ┃ ┃ ┗ 📜main
 ┃ ┃ ┣ 📂remotes
 ┃ ┃ ┃ ┗ 📂origin
 ┃ ┃ ┃ ┃ ┣ 📜HEAD
 ┃ ┃ ┃ ┃ ┗ 📜main
 ┃ ┃ ┗ 📂tags
 ┃ ┣ 📜COMMIT_EDITMSG
 ┃ ┣ 📜config
 ┃ ┣ 📜description
 ┃ ┣ 📜HEAD
 ┃ ┣ 📜index
 ┃ ┗ 📜packed-refs
 ┣ 📂app
 ┃ ┣ 📂Http
 ┃ ┃ ┣ 📂Controllers
 ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┣ 📜AuthenticatedSessionController.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfirmablePasswordController.php
 ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationNotificationController.php
 ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationPromptController.php
 ┃ ┃ ┃ ┃ ┣ 📜NewPasswordController.php
 ┃ ┃ ┃ ┃ ┣ 📜PasswordController.php
 ┃ ┃ ┃ ┃ ┣ 📜PasswordResetLinkController.php
 ┃ ┃ ┃ ┃ ┣ 📜RegisteredUserController.php
 ┃ ┃ ┃ ┃ ┗ 📜VerifyEmailController.php
 ┃ ┃ ┃ ┣ 📜Controller.php
 ┃ ┃ ┃ ┣ 📜DashboardController.php
 ┃ ┃ ┃ ┣ 📜KegiatanController.php
 ┃ ┃ ┃ ┣ 📜PageController.php
 ┃ ┃ ┃ ┣ 📜PesanTamuController.php
 ┃ ┃ ┃ ┣ 📜ProfileController.php
 ┃ ┃ ┃ ┗ 📜SettingController.php
 ┃ ┃ ┗ 📂Requests
 ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┗ 📜LoginRequest.php
 ┃ ┃ ┃ ┗ 📜ProfileUpdateRequest.php
 ┃ ┣ 📂Models
 ┃ ┃ ┣ 📜Kegiatan.php
 ┃ ┃ ┣ 📜PesanTamu.php
 ┃ ┃ ┣ 📜Setting.php
 ┃ ┃ ┗ 📜User.php
 ┃ ┣ 📂Providers
 ┃ ┃ ┗ 📜AppServiceProvider.php
 ┃ ┗ 📂View
 ┃ ┃ ┗ 📂Components
 ┃ ┃ ┃ ┣ 📜AppLayout.php
 ┃ ┃ ┃ ┗ 📜GuestLayout.php
 ┣ 📂bootstrap
 ┃ ┣ 📂cache
 ┃ ┃ ┣ 📜.gitignore
 ┃ ┃ ┣ 📜packages.php
 ┃ ┃ ┗ 📜services.php
 ┃ ┣ 📜app.php
 ┃ ┗ 📜providers.php
 ┣ 📂config
 ┃ ┣ 📜app.php
 ┃ ┣ 📜auth.php
 ┃ ┣ 📜cache.php
 ┃ ┣ 📜database.php
 ┃ ┣ 📜filesystems.php
 ┃ ┣ 📜logging.php
 ┃ ┣ 📜mail.php
 ┃ ┣ 📜queue.php
 ┃ ┣ 📜services.php
 ┃ ┗ 📜session.php
 ┣ 📂database
 ┃ ┣ 📂factories
 ┃ ┃ ┗ 📜UserFactory.php
 ┃ ┣ 📂migrations
 ┃ ┃ ┣ 📜0001_01_01_000000_create_users_table.php
 ┃ ┃ ┣ 📜0001_01_01_000001_create_cache_table.php
 ┃ ┃ ┣ 📜0001_01_01_000002_create_jobs_table.php
 ┃ ┃ ┣ 📜2025_10_08_015415_create_pesan_tamus_table.php
 ┃ ┃ ┣ 📜2025_10_08_074526_create_kegiatans_table.php
 ┃ ┃ ┗ 📜2025_10_08_082348_create_settings_table.php
 ┃ ┣ 📂seeders
 ┃ ┃ ┗ 📜DatabaseSeeder.php
 ┃ ┣ 📜.gitignore
 ┃ ┗ 📜database.sqlite
 ┣ 📂docs
 ┃ ┣ 📜CHANGELOG.md
 ┃ ┣ 📜COMMIT_d8f937d.md
 ┃ ┣ 📜COMPARISON.md
 ┃ ┣ 📜FEATURE_ADDITIONS.md
 ┃ ┣ 📜README.md
 ┃ ┣ 📜SETTINGS_FLOW.md
 ┃ ┗ 📜TESTING_DOCUMENTATION.md
 ┣ 📂node_modules
 ┃ ┣ 📂.bin
 ┃ ┃ ┣ 📜autoprefixer
 ┃ ┃ ┣ 📜autoprefixer.cmd
 ┃ ┃ ┣ 📜autoprefixer.ps1
 ┃ ┃ ┣ 📜baseline-browser-mapping
 ┃ ┃ ┣ 📜baseline-browser-mapping.cmd
 ┃ ┃ ┣ 📜baseline-browser-mapping.ps1
 ┃ ┃ ┣ 📜browserslist
 ┃ ┃ ┣ 📜browserslist.cmd
 ┃ ┃ ┣ 📜browserslist.ps1
 ┃ ┃ ┣ 📜clean-orphaned-assets
 ┃ ┃ ┣ 📜clean-orphaned-assets.cmd
 ┃ ┃ ┣ 📜clean-orphaned-assets.ps1
 ┃ ┃ ┣ 📜conc
 ┃ ┃ ┣ 📜conc.cmd
 ┃ ┃ ┣ 📜conc.ps1
 ┃ ┃ ┣ 📜concurrently
 ┃ ┃ ┣ 📜concurrently.cmd
 ┃ ┃ ┣ 📜concurrently.ps1
 ┃ ┃ ┣ 📜cssesc
 ┃ ┃ ┣ 📜cssesc.cmd
 ┃ ┃ ┣ 📜cssesc.ps1
 ┃ ┃ ┣ 📜esbuild
 ┃ ┃ ┣ 📜esbuild.cmd
 ┃ ┃ ┣ 📜esbuild.ps1
 ┃ ┃ ┣ 📜glob
 ┃ ┃ ┣ 📜glob.cmd
 ┃ ┃ ┣ 📜glob.ps1
 ┃ ┃ ┣ 📜jiti
 ┃ ┃ ┣ 📜jiti.cmd
 ┃ ┃ ┣ 📜jiti.ps1
 ┃ ┃ ┣ 📜mini-svg-data-uri
 ┃ ┃ ┣ 📜mini-svg-data-uri.cmd
 ┃ ┃ ┣ 📜mini-svg-data-uri.ps1
 ┃ ┃ ┣ 📜nanoid
 ┃ ┃ ┣ 📜nanoid.cmd
 ┃ ┃ ┣ 📜nanoid.ps1
 ┃ ┃ ┣ 📜node-which
 ┃ ┃ ┣ 📜node-which.cmd
 ┃ ┃ ┣ 📜node-which.ps1
 ┃ ┃ ┣ 📜resolve
 ┃ ┃ ┣ 📜resolve.cmd
 ┃ ┃ ┣ 📜resolve.ps1
 ┃ ┃ ┣ 📜rollup
 ┃ ┃ ┣ 📜rollup.cmd
 ┃ ┃ ┣ 📜rollup.ps1
 ┃ ┃ ┣ 📜sucrase
 ┃ ┃ ┣ 📜sucrase-node
 ┃ ┃ ┣ 📜sucrase-node.cmd
 ┃ ┃ ┣ 📜sucrase-node.ps1
 ┃ ┃ ┣ 📜sucrase.cmd
 ┃ ┃ ┣ 📜sucrase.ps1
 ┃ ┃ ┣ 📜tailwind
 ┃ ┃ ┣ 📜tailwind.cmd
 ┃ ┃ ┣ 📜tailwind.ps1
 ┃ ┃ ┣ 📜tailwindcss
 ┃ ┃ ┣ 📜tailwindcss.cmd
 ┃ ┃ ┣ 📜tailwindcss.ps1
 ┃ ┃ ┣ 📜tree-kill
 ┃ ┃ ┣ 📜tree-kill.cmd
 ┃ ┃ ┣ 📜tree-kill.ps1
 ┃ ┃ ┣ 📜update-browserslist-db
 ┃ ┃ ┣ 📜update-browserslist-db.cmd
 ┃ ┃ ┣ 📜update-browserslist-db.ps1
 ┃ ┃ ┣ 📜vite
 ┃ ┃ ┣ 📜vite.cmd
 ┃ ┃ ┗ 📜vite.ps1
 ┃ ┣ 📂.vite
 ┃ ┃ ┗ 📂deps
 ┃ ┃ ┃ ┣ 📜alpinejs.js
 ┃ ┃ ┃ ┣ 📜alpinejs.js.map
 ┃ ┃ ┃ ┣ 📜axios.js
 ┃ ┃ ┃ ┣ 📜axios.js.map
 ┃ ┃ ┃ ┣ 📜chunk-PZ5AY32C.js
 ┃ ┃ ┃ ┣ 📜chunk-PZ5AY32C.js.map
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜_metadata.json
 ┃ ┣ 📂.vite-temp
 ┃ ┣ 📂@alloc
 ┃ ┃ ┗ 📂quick-lru
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜license
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂@esbuild
 ┃ ┃ ┗ 📂win32-x64
 ┃ ┃ ┃ ┣ 📜esbuild.exe
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂@isaacs
 ┃ ┃ ┣ 📂cliui
 ┃ ┃ ┃ ┣ 📂build
 ┃ ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┃ ┗ 📜index.d.cts
 ┃ ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┃ ┣ 📂ansi-regex
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜license
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┃ ┃ ┃ ┣ 📂ansi-styles
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜license
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┃ ┃ ┃ ┣ 📂emoji-regex
 ┃ ┃ ┃ ┃ ┃ ┣ 📂es2015
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RGI_Emoji.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RGI_Emoji.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜text.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜text.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE-MIT.txt
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RGI_Emoji.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RGI_Emoji.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜text.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜text.js
 ┃ ┃ ┃ ┃ ┣ 📂string-width
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜license
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┃ ┃ ┃ ┣ 📂strip-ansi
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜license
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┃ ┃ ┃ ┗ 📂wrap-ansi
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜license
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┃ ┃ ┣ 📜index.mjs
 ┃ ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂fs-minipass
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂@jridgewell
 ┃ ┃ ┣ 📂gen-mapping
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜set-array.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜types.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.mjs
 ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.mjs.map
 ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.umd.js
 ┃ ┃ ┃ ┃ ┗ 📜gen-mapping.umd.js.map
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.ts
 ┃ ┃ ┃ ┃ ┣ 📜set-array.ts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.ts
 ┃ ┃ ┃ ┃ ┗ 📜types.ts
 ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜gen-mapping.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜set-array.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜set-array.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜set-array.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜set-array.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜types.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜types.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜types.d.mts
 ┃ ┃ ┃ ┃ ┗ 📜types.d.mts.map
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂remapping
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📜remapping.mjs
 ┃ ┃ ┃ ┃ ┣ 📜remapping.mjs.map
 ┃ ┃ ┃ ┃ ┣ 📜remapping.umd.js
 ┃ ┃ ┃ ┃ ┗ 📜remapping.umd.js.map
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜build-source-map-tree.ts
 ┃ ┃ ┃ ┃ ┣ 📜remapping.ts
 ┃ ┃ ┃ ┃ ┣ 📜source-map-tree.ts
 ┃ ┃ ┃ ┃ ┣ 📜source-map.ts
 ┃ ┃ ┃ ┃ ┗ 📜types.ts
 ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┣ 📜build-source-map-tree.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜build-source-map-tree.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜build-source-map-tree.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜build-source-map-tree.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜remapping.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜remapping.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜remapping.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜remapping.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜source-map-tree.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜source-map-tree.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜source-map-tree.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜source-map-tree.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜source-map.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜source-map.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜source-map.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜source-map.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜types.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜types.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜types.d.mts
 ┃ ┃ ┃ ┃ ┗ 📜types.d.mts.map
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂resolve-uri
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┃ ┗ 📜resolve-uri.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜resolve-uri.mjs
 ┃ ┃ ┃ ┃ ┣ 📜resolve-uri.mjs.map
 ┃ ┃ ┃ ┃ ┣ 📜resolve-uri.umd.js
 ┃ ┃ ┃ ┃ ┗ 📜resolve-uri.umd.js.map
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂sourcemap-codec
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-codec.mjs
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-codec.mjs.map
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-codec.umd.js
 ┃ ┃ ┃ ┃ ┗ 📜sourcemap-codec.umd.js.map
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜scopes.ts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-codec.ts
 ┃ ┃ ┃ ┃ ┣ 📜strings.ts
 ┃ ┃ ┃ ┃ ┗ 📜vlq.ts
 ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┣ 📜scopes.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜scopes.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜scopes.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜scopes.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-codec.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-codec.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-codec.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-codec.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜strings.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜strings.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜strings.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜strings.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜vlq.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜vlq.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜vlq.d.mts
 ┃ ┃ ┃ ┃ ┗ 📜vlq.d.mts.map
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂trace-mapping
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📜trace-mapping.mjs
 ┃ ┃ ┃ ┃ ┣ 📜trace-mapping.mjs.map
 ┃ ┃ ┃ ┃ ┣ 📜trace-mapping.umd.js
 ┃ ┃ ┃ ┃ ┗ 📜trace-mapping.umd.js.map
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜binary-search.ts
 ┃ ┃ ┃ ┃ ┣ 📜by-source.ts
 ┃ ┃ ┃ ┃ ┣ 📜flatten-map.ts
 ┃ ┃ ┃ ┃ ┣ 📜resolve.ts
 ┃ ┃ ┃ ┃ ┣ 📜sort.ts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.ts
 ┃ ┃ ┃ ┃ ┣ 📜strip-filename.ts
 ┃ ┃ ┃ ┃ ┣ 📜trace-mapping.ts
 ┃ ┃ ┃ ┃ ┗ 📜types.ts
 ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┣ 📜binary-search.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜binary-search.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜binary-search.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜binary-search.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜by-source.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜by-source.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜by-source.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜by-source.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜flatten-map.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜flatten-map.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜flatten-map.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜flatten-map.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜resolve.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜resolve.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜resolve.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜resolve.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜sort.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜sort.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜sort.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜sort.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜sourcemap-segment.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-filename.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜strip-filename.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-filename.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜strip-filename.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜trace-mapping.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜trace-mapping.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜trace-mapping.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜trace-mapping.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜types.d.cts
 ┃ ┃ ┃ ┃ ┣ 📜types.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜types.d.mts
 ┃ ┃ ┃ ┃ ┗ 📜types.d.mts.map
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂@nodelib
 ┃ ┃ ┣ 📂fs.scandir
 ┃ ┃ ┃ ┣ 📂out
 ┃ ┃ ┃ ┃ ┣ 📂adapters
 ┃ ┃ ┃ ┃ ┃ ┣ 📜fs.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜fs.js
 ┃ ┃ ┃ ┃ ┣ 📂providers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜common.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜common.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜sync.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📂utils
 ┃ ┃ ┃ ┃ ┃ ┣ 📜fs.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜fs.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜constants.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜settings.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜settings.js
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂fs.stat
 ┃ ┃ ┃ ┣ 📂out
 ┃ ┃ ┃ ┃ ┣ 📂adapters
 ┃ ┃ ┃ ┃ ┃ ┣ 📜fs.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜fs.js
 ┃ ┃ ┃ ┃ ┣ 📂providers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜sync.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜settings.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜settings.js
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂fs.walk
 ┃ ┃ ┃ ┣ 📂out
 ┃ ┃ ┃ ┃ ┣ 📂providers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜stream.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜stream.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜sync.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┃ ┃ ┣ 📂readers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜common.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜common.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜reader.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜reader.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜sync.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜settings.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜settings.js
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂@pkgjs
 ┃ ┃ ┗ 📂parseargs
 ┃ ┃ ┃ ┣ 📂examples
 ┃ ┃ ┃ ┃ ┣ 📜is-default-value.js
 ┃ ┃ ┃ ┃ ┣ 📜limit-long-syntax.js
 ┃ ┃ ┃ ┃ ┣ 📜negate.js
 ┃ ┃ ┃ ┃ ┣ 📜no-repeated-options.js
 ┃ ┃ ┃ ┃ ┣ 📜ordered-options.mjs
 ┃ ┃ ┃ ┃ ┗ 📜simple-hard-coded.js
 ┃ ┃ ┃ ┣ 📂internal
 ┃ ┃ ┃ ┃ ┣ 📜errors.js
 ┃ ┃ ┃ ┃ ┣ 📜primordials.js
 ┃ ┃ ┃ ┃ ┣ 📜util.js
 ┃ ┃ ┃ ┃ ┗ 📜validators.js
 ┃ ┃ ┃ ┣ 📜.editorconfig
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┣ 📂@rollup
 ┃ ┃ ┣ 📂rollup-win32-x64-gnu
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜rollup.win32-x64-gnu.node
 ┃ ┃ ┗ 📂rollup-win32-x64-msvc
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜rollup.win32-x64-msvc.node
 ┃ ┣ 📂@tailwindcss
 ┃ ┃ ┣ 📂forms
 ┃ ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┃ ┣ 📂ISSUE_TEMPLATE
 ┃ ┃ ┃ ┃ ┃ ┣ 📜1.bug_report.yml
 ┃ ┃ ┃ ┃ ┃ ┗ 📜config.yml
 ┃ ┃ ┃ ┃ ┗ 📂workflows
 ┃ ┃ ┃ ┃ ┃ ┣ 📜prepare-release.yml
 ┃ ┃ ┃ ┃ ┃ ┣ 📜release-insiders.yml
 ┃ ┃ ┃ ┃ ┃ ┗ 📜release.yml
 ┃ ┃ ┃ ┣ 📂scripts
 ┃ ┃ ┃ ┃ ┣ 📜release-channel.js
 ┃ ┃ ┃ ┃ ┗ 📜release-notes.js
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜index.html
 ┃ ┃ ┃ ┣ 📜kitchen-sink.html
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜tailwind.config.js
 ┃ ┃ ┣ 📂node
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📜esm-cache.loader.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜esm-cache.loader.mjs
 ┃ ┃ ┃ ┃ ┣ 📜index.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.mjs
 ┃ ┃ ┃ ┃ ┣ 📜require-cache.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜require-cache.js
 ┃ ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┃ ┗ 📂tailwindcss
 ┃ ┃ ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chunk-G32FJCSR.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chunk-HTB5LLOP.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chunk-MC3TVECV.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors-b_6i0Oi7.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default-theme.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default-theme.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default-theme.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default-theme.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatten-color-palette.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatten-color-palette.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatten-color-palette.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatten-color-palette.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lib.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lib.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lib.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lib.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜resolve-config-BIFUA2FY.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜resolve-config-QUZ9b-Gn.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜types-WlZgYgM8.d.mts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.css
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┣ 📜preflight.css
 ┃ ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┃ ┣ 📜theme.css
 ┃ ┃ ┃ ┃ ┃ ┗ 📜utilities.css
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂oxide
 ┃ ┃ ┃ ┣ 📂scripts
 ┃ ┃ ┃ ┃ ┗ 📜install.js
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📂oxide-win32-x64-msvc
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜tailwindcss-oxide.win32-x64-msvc.node
 ┃ ┃ ┗ 📂vite
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📜index.d.mts
 ┃ ┃ ┃ ┃ ┗ 📜index.mjs
 ┃ ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┃ ┗ 📂tailwindcss
 ┃ ┃ ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chunk-G32FJCSR.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chunk-HTB5LLOP.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chunk-MC3TVECV.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors-b_6i0Oi7.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜colors.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default-theme.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default-theme.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default-theme.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default-theme.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatten-color-palette.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatten-color-palette.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatten-color-palette.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatten-color-palette.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lib.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lib.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lib.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lib.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.mjs
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜resolve-config-BIFUA2FY.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜resolve-config-QUZ9b-Gn.d.mts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜types-WlZgYgM8.d.mts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.css
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┣ 📜preflight.css
 ┃ ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┃ ┣ 📜theme.css
 ┃ ┃ ┃ ┃ ┃ ┗ 📜utilities.css
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂@types
 ┃ ┃ ┗ 📂estree
 ┃ ┃ ┃ ┣ 📜flow.d.ts
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂@vue
 ┃ ┃ ┣ 📂reactivity
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📜reactivity.cjs.js
 ┃ ┃ ┃ ┃ ┣ 📜reactivity.cjs.prod.js
 ┃ ┃ ┃ ┃ ┣ 📜reactivity.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜reactivity.esm-browser.js
 ┃ ┃ ┃ ┃ ┣ 📜reactivity.esm-browser.prod.js
 ┃ ┃ ┃ ┃ ┣ 📜reactivity.esm-bundler.js
 ┃ ┃ ┃ ┃ ┣ 📜reactivity.global.js
 ┃ ┃ ┃ ┃ ┗ 📜reactivity.global.prod.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂shared
 ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┣ 📜shared.cjs.js
 ┃ ┃ ┃ ┃ ┣ 📜shared.cjs.prod.js
 ┃ ┃ ┃ ┃ ┣ 📜shared.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜shared.esm-bundler.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂alpinejs
 ┃ ┃ ┣ 📂builds
 ┃ ┃ ┃ ┣ 📜cdn.js
 ┃ ┃ ┃ ┗ 📜module.js
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜cdn.js
 ┃ ┃ ┃ ┣ 📜cdn.min.js
 ┃ ┃ ┃ ┣ 📜module.cjs.js
 ┃ ┃ ┃ ┣ 📜module.esm.js
 ┃ ┃ ┃ ┗ 📜module.esm.min.js
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂directives
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜x-bind.js
 ┃ ┃ ┃ ┃ ┣ 📜x-cloak.js
 ┃ ┃ ┃ ┃ ┣ 📜x-data.js
 ┃ ┃ ┃ ┃ ┣ 📜x-effect.js
 ┃ ┃ ┃ ┃ ┣ 📜x-for.js
 ┃ ┃ ┃ ┃ ┣ 📜x-html.js
 ┃ ┃ ┃ ┃ ┣ 📜x-id.js
 ┃ ┃ ┃ ┃ ┣ 📜x-if.js
 ┃ ┃ ┃ ┃ ┣ 📜x-ignore.js
 ┃ ┃ ┃ ┃ ┣ 📜x-init.js
 ┃ ┃ ┃ ┃ ┣ 📜x-model.js
 ┃ ┃ ┃ ┃ ┣ 📜x-modelable.js
 ┃ ┃ ┃ ┃ ┣ 📜x-on.js
 ┃ ┃ ┃ ┃ ┣ 📜x-ref.js
 ┃ ┃ ┃ ┃ ┣ 📜x-show.js
 ┃ ┃ ┃ ┃ ┣ 📜x-teleport.js
 ┃ ┃ ┃ ┃ ┣ 📜x-text.js
 ┃ ┃ ┃ ┃ ┗ 📜x-transition.js
 ┃ ┃ ┃ ┣ 📂magics
 ┃ ┃ ┃ ┃ ┣ 📜$data.js
 ┃ ┃ ┃ ┃ ┣ 📜$dispatch.js
 ┃ ┃ ┃ ┃ ┣ 📜$el.js
 ┃ ┃ ┃ ┃ ┣ 📜$id.js
 ┃ ┃ ┃ ┃ ┣ 📜$nextTick.js
 ┃ ┃ ┃ ┃ ┣ 📜$refs.js
 ┃ ┃ ┃ ┃ ┣ 📜$root.js
 ┃ ┃ ┃ ┃ ┣ 📜$store.js
 ┃ ┃ ┃ ┃ ┣ 📜$watch.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📂utils
 ┃ ┃ ┃ ┃ ┣ 📜bind.js
 ┃ ┃ ┃ ┃ ┣ 📜classes.js
 ┃ ┃ ┃ ┃ ┣ 📜debounce.js
 ┃ ┃ ┃ ┃ ┣ 📜dispatch.js
 ┃ ┃ ┃ ┃ ┣ 📜error.js
 ┃ ┃ ┃ ┃ ┣ 📜on.js
 ┃ ┃ ┃ ┃ ┣ 📜once.js
 ┃ ┃ ┃ ┃ ┣ 📜styles.js
 ┃ ┃ ┃ ┃ ┣ 📜throttle.js
 ┃ ┃ ┃ ┃ ┣ 📜walk.js
 ┃ ┃ ┃ ┃ ┗ 📜warn.js
 ┃ ┃ ┃ ┣ 📜alpine.js
 ┃ ┃ ┃ ┣ 📜binds.js
 ┃ ┃ ┃ ┣ 📜clone.js
 ┃ ┃ ┃ ┣ 📜datas.js
 ┃ ┃ ┃ ┣ 📜directives.js
 ┃ ┃ ┃ ┣ 📜entangle.js
 ┃ ┃ ┃ ┣ 📜evaluator.js
 ┃ ┃ ┃ ┣ 📜ids.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜interceptor.js
 ┃ ┃ ┃ ┣ 📜lifecycle.js
 ┃ ┃ ┃ ┣ 📜magics.js
 ┃ ┃ ┃ ┣ 📜mutation.js
 ┃ ┃ ┃ ┣ 📜nextTick.js
 ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┣ 📜reactivity.js
 ┃ ┃ ┃ ┣ 📜scheduler.js
 ┃ ┃ ┃ ┣ 📜scope.js
 ┃ ┃ ┃ ┗ 📜store.js
 ┃ ┃ ┗ 📜package.json
 ┃ ┣ 📂ansi-regex
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂ansi-styles
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂any-promise
 ┃ ┃ ┣ 📂register
 ┃ ┃ ┃ ┣ 📜bluebird.d.ts
 ┃ ┃ ┃ ┣ 📜bluebird.js
 ┃ ┃ ┃ ┣ 📜es6-promise.d.ts
 ┃ ┃ ┃ ┣ 📜es6-promise.js
 ┃ ┃ ┃ ┣ 📜lie.d.ts
 ┃ ┃ ┃ ┣ 📜lie.js
 ┃ ┃ ┃ ┣ 📜native-promise-only.d.ts
 ┃ ┃ ┃ ┣ 📜native-promise-only.js
 ┃ ┃ ┃ ┣ 📜pinkie.d.ts
 ┃ ┃ ┃ ┣ 📜pinkie.js
 ┃ ┃ ┃ ┣ 📜promise.d.ts
 ┃ ┃ ┃ ┣ 📜promise.js
 ┃ ┃ ┃ ┣ 📜q.d.ts
 ┃ ┃ ┃ ┣ 📜q.js
 ┃ ┃ ┃ ┣ 📜rsvp.d.ts
 ┃ ┃ ┃ ┣ 📜rsvp.js
 ┃ ┃ ┃ ┣ 📜vow.d.ts
 ┃ ┃ ┃ ┣ 📜vow.js
 ┃ ┃ ┃ ┣ 📜when.d.ts
 ┃ ┃ ┃ ┗ 📜when.js
 ┃ ┃ ┣ 📜.jshintrc
 ┃ ┃ ┣ 📜.npmignore
 ┃ ┃ ┣ 📜implementation.d.ts
 ┃ ┃ ┣ 📜implementation.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜loader.js
 ┃ ┃ ┣ 📜optional.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜register-shim.js
 ┃ ┃ ┣ 📜register.d.ts
 ┃ ┃ ┗ 📜register.js
 ┃ ┣ 📂anymatch
 ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┗ 📂picomatch
 ┃ ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜picomatch.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂arg
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂asynckit
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜abort.js
 ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┣ 📜defer.js
 ┃ ┃ ┃ ┣ 📜iterate.js
 ┃ ┃ ┃ ┣ 📜readable_asynckit.js
 ┃ ┃ ┃ ┣ 📜readable_parallel.js
 ┃ ┃ ┃ ┣ 📜readable_serial.js
 ┃ ┃ ┃ ┣ 📜readable_serial_ordered.js
 ┃ ┃ ┃ ┣ 📜state.js
 ┃ ┃ ┃ ┣ 📜streamify.js
 ┃ ┃ ┃ ┗ 📜terminator.js
 ┃ ┃ ┣ 📜bench.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜parallel.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜serial.js
 ┃ ┃ ┣ 📜serialOrdered.js
 ┃ ┃ ┗ 📜stream.js
 ┃ ┣ 📂autoprefixer
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┗ 📜autoprefixer
 ┃ ┃ ┣ 📂data
 ┃ ┃ ┃ ┗ 📜prefixes.js
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📂hacks
 ┃ ┃ ┃ ┃ ┣ 📜align-content.js
 ┃ ┃ ┃ ┃ ┣ 📜align-items.js
 ┃ ┃ ┃ ┃ ┣ 📜align-self.js
 ┃ ┃ ┃ ┃ ┣ 📜animation.js
 ┃ ┃ ┃ ┃ ┣ 📜appearance.js
 ┃ ┃ ┃ ┃ ┣ 📜autofill.js
 ┃ ┃ ┃ ┃ ┣ 📜backdrop-filter.js
 ┃ ┃ ┃ ┃ ┣ 📜background-clip.js
 ┃ ┃ ┃ ┃ ┣ 📜background-size.js
 ┃ ┃ ┃ ┃ ┣ 📜block-logical.js
 ┃ ┃ ┃ ┃ ┣ 📜border-image.js
 ┃ ┃ ┃ ┃ ┣ 📜border-radius.js
 ┃ ┃ ┃ ┃ ┣ 📜break-props.js
 ┃ ┃ ┃ ┃ ┣ 📜cross-fade.js
 ┃ ┃ ┃ ┃ ┣ 📜display-flex.js
 ┃ ┃ ┃ ┃ ┣ 📜display-grid.js
 ┃ ┃ ┃ ┃ ┣ 📜file-selector-button.js
 ┃ ┃ ┃ ┃ ┣ 📜filter-value.js
 ┃ ┃ ┃ ┃ ┣ 📜filter.js
 ┃ ┃ ┃ ┃ ┣ 📜flex-basis.js
 ┃ ┃ ┃ ┃ ┣ 📜flex-direction.js
 ┃ ┃ ┃ ┃ ┣ 📜flex-flow.js
 ┃ ┃ ┃ ┃ ┣ 📜flex-grow.js
 ┃ ┃ ┃ ┃ ┣ 📜flex-shrink.js
 ┃ ┃ ┃ ┃ ┣ 📜flex-spec.js
 ┃ ┃ ┃ ┃ ┣ 📜flex-wrap.js
 ┃ ┃ ┃ ┃ ┣ 📜flex.js
 ┃ ┃ ┃ ┃ ┣ 📜fullscreen.js
 ┃ ┃ ┃ ┃ ┣ 📜gradient.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-area.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-column-align.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-end.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-row-align.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-row-column.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-rows-columns.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-start.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-template-areas.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-template.js
 ┃ ┃ ┃ ┃ ┣ 📜grid-utils.js
 ┃ ┃ ┃ ┃ ┣ 📜image-rendering.js
 ┃ ┃ ┃ ┃ ┣ 📜image-set.js
 ┃ ┃ ┃ ┃ ┣ 📜inline-logical.js
 ┃ ┃ ┃ ┃ ┣ 📜intrinsic.js
 ┃ ┃ ┃ ┃ ┣ 📜justify-content.js
 ┃ ┃ ┃ ┃ ┣ 📜mask-border.js
 ┃ ┃ ┃ ┃ ┣ 📜mask-composite.js
 ┃ ┃ ┃ ┃ ┣ 📜order.js
 ┃ ┃ ┃ ┃ ┣ 📜overscroll-behavior.js
 ┃ ┃ ┃ ┃ ┣ 📜pixelated.js
 ┃ ┃ ┃ ┃ ┣ 📜place-self.js
 ┃ ┃ ┃ ┃ ┣ 📜placeholder-shown.js
 ┃ ┃ ┃ ┃ ┣ 📜placeholder.js
 ┃ ┃ ┃ ┃ ┣ 📜print-color-adjust.js
 ┃ ┃ ┃ ┃ ┣ 📜text-decoration-skip-ink.js
 ┃ ┃ ┃ ┃ ┣ 📜text-decoration.js
 ┃ ┃ ┃ ┃ ┣ 📜text-emphasis-position.js
 ┃ ┃ ┃ ┃ ┣ 📜transform-decl.js
 ┃ ┃ ┃ ┃ ┣ 📜user-select.js
 ┃ ┃ ┃ ┃ ┗ 📜writing-mode.js
 ┃ ┃ ┃ ┣ 📜at-rule.js
 ┃ ┃ ┃ ┣ 📜autoprefixer.d.ts
 ┃ ┃ ┃ ┣ 📜autoprefixer.js
 ┃ ┃ ┃ ┣ 📜brackets.js
 ┃ ┃ ┃ ┣ 📜browsers.js
 ┃ ┃ ┃ ┣ 📜declaration.js
 ┃ ┃ ┃ ┣ 📜info.js
 ┃ ┃ ┃ ┣ 📜old-selector.js
 ┃ ┃ ┃ ┣ 📜old-value.js
 ┃ ┃ ┃ ┣ 📜prefixer.js
 ┃ ┃ ┃ ┣ 📜prefixes.js
 ┃ ┃ ┃ ┣ 📜processor.js
 ┃ ┃ ┃ ┣ 📜resolution.js
 ┃ ┃ ┃ ┣ 📜selector.js
 ┃ ┃ ┃ ┣ 📜supports.js
 ┃ ┃ ┃ ┣ 📜transition.js
 ┃ ┃ ┃ ┣ 📜utils.js
 ┃ ┃ ┃ ┣ 📜value.js
 ┃ ┃ ┃ ┗ 📜vendor.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂axios
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂browser
 ┃ ┃ ┃ ┃ ┣ 📜axios.cjs
 ┃ ┃ ┃ ┃ ┗ 📜axios.cjs.map
 ┃ ┃ ┃ ┣ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜axios.js
 ┃ ┃ ┃ ┃ ┣ 📜axios.js.map
 ┃ ┃ ┃ ┃ ┣ 📜axios.min.js
 ┃ ┃ ┃ ┃ ┗ 📜axios.min.js.map
 ┃ ┃ ┃ ┣ 📂node
 ┃ ┃ ┃ ┃ ┣ 📜axios.cjs
 ┃ ┃ ┃ ┃ ┗ 📜axios.cjs.map
 ┃ ┃ ┃ ┣ 📜axios.js
 ┃ ┃ ┃ ┣ 📜axios.js.map
 ┃ ┃ ┃ ┣ 📜axios.min.js
 ┃ ┃ ┃ ┗ 📜axios.min.js.map
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📂adapters
 ┃ ┃ ┃ ┃ ┣ 📜adapters.js
 ┃ ┃ ┃ ┃ ┣ 📜fetch.js
 ┃ ┃ ┃ ┃ ┣ 📜http.js
 ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┗ 📜xhr.js
 ┃ ┃ ┃ ┣ 📂cancel
 ┃ ┃ ┃ ┃ ┣ 📜CanceledError.js
 ┃ ┃ ┃ ┃ ┣ 📜CancelToken.js
 ┃ ┃ ┃ ┃ ┗ 📜isCancel.js
 ┃ ┃ ┃ ┣ 📂core
 ┃ ┃ ┃ ┃ ┣ 📜Axios.js
 ┃ ┃ ┃ ┃ ┣ 📜AxiosError.js
 ┃ ┃ ┃ ┃ ┣ 📜AxiosHeaders.js
 ┃ ┃ ┃ ┃ ┣ 📜buildFullPath.js
 ┃ ┃ ┃ ┃ ┣ 📜dispatchRequest.js
 ┃ ┃ ┃ ┃ ┣ 📜InterceptorManager.js
 ┃ ┃ ┃ ┃ ┣ 📜mergeConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┣ 📜settle.js
 ┃ ┃ ┃ ┃ ┗ 📜transformData.js
 ┃ ┃ ┃ ┣ 📂defaults
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜transitional.js
 ┃ ┃ ┃ ┣ 📂env
 ┃ ┃ ┃ ┃ ┣ 📂classes
 ┃ ┃ ┃ ┃ ┃ ┗ 📜FormData.js
 ┃ ┃ ┃ ┃ ┣ 📜data.js
 ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┃ ┣ 📂helpers
 ┃ ┃ ┃ ┃ ┣ 📜AxiosTransformStream.js
 ┃ ┃ ┃ ┃ ┣ 📜AxiosURLSearchParams.js
 ┃ ┃ ┃ ┃ ┣ 📜bind.js
 ┃ ┃ ┃ ┃ ┣ 📜buildURL.js
 ┃ ┃ ┃ ┃ ┣ 📜callbackify.js
 ┃ ┃ ┃ ┃ ┣ 📜combineURLs.js
 ┃ ┃ ┃ ┃ ┣ 📜composeSignals.js
 ┃ ┃ ┃ ┃ ┣ 📜cookies.js
 ┃ ┃ ┃ ┃ ┣ 📜deprecatedMethod.js
 ┃ ┃ ┃ ┃ ┣ 📜estimateDataURLDecodedBytes.js
 ┃ ┃ ┃ ┃ ┣ 📜formDataToJSON.js
 ┃ ┃ ┃ ┃ ┣ 📜formDataToStream.js
 ┃ ┃ ┃ ┃ ┣ 📜fromDataURI.js
 ┃ ┃ ┃ ┃ ┣ 📜HttpStatusCode.js
 ┃ ┃ ┃ ┃ ┣ 📜isAbsoluteURL.js
 ┃ ┃ ┃ ┃ ┣ 📜isAxiosError.js
 ┃ ┃ ┃ ┃ ┣ 📜isURLSameOrigin.js
 ┃ ┃ ┃ ┃ ┣ 📜null.js
 ┃ ┃ ┃ ┃ ┣ 📜parseHeaders.js
 ┃ ┃ ┃ ┃ ┣ 📜parseProtocol.js
 ┃ ┃ ┃ ┃ ┣ 📜progressEventReducer.js
 ┃ ┃ ┃ ┃ ┣ 📜readBlob.js
 ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┣ 📜resolveConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜speedometer.js
 ┃ ┃ ┃ ┃ ┣ 📜spread.js
 ┃ ┃ ┃ ┃ ┣ 📜throttle.js
 ┃ ┃ ┃ ┃ ┣ 📜toFormData.js
 ┃ ┃ ┃ ┃ ┣ 📜toURLEncodedForm.js
 ┃ ┃ ┃ ┃ ┣ 📜trackStream.js
 ┃ ┃ ┃ ┃ ┣ 📜validator.js
 ┃ ┃ ┃ ┃ ┗ 📜ZlibHeaderTransformStream.js
 ┃ ┃ ┃ ┣ 📂platform
 ┃ ┃ ┃ ┃ ┣ 📂browser
 ┃ ┃ ┃ ┃ ┃ ┣ 📂classes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Blob.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FormData.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜URLSearchParams.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📂common
 ┃ ┃ ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┃ ┃ ┣ 📂node
 ┃ ┃ ┃ ┃ ┃ ┣ 📂classes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FormData.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜URLSearchParams.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📜axios.js
 ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.cts
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜MIGRATION_GUIDE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂balanced-match
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂baseline-browser-mapping
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂binary-extensions
 ┃ ┃ ┣ 📜binary-extensions.json
 ┃ ┃ ┣ 📜binary-extensions.json.d.ts
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂brace-expansion
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂braces
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜compile.js
 ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┣ 📜expand.js
 ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┣ 📜stringify.js
 ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂browserslist
 ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┣ 📜error.d.ts
 ┃ ┃ ┣ 📜error.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜node.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂call-bind-apply-helpers
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜actualApply.d.ts
 ┃ ┃ ┣ 📜actualApply.js
 ┃ ┃ ┣ 📜applyBind.d.ts
 ┃ ┃ ┣ 📜applyBind.js
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜functionApply.d.ts
 ┃ ┃ ┣ 📜functionApply.js
 ┃ ┃ ┣ 📜functionCall.d.ts
 ┃ ┃ ┣ 📜functionCall.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜reflectApply.d.ts
 ┃ ┃ ┣ 📜reflectApply.js
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂camelcase-css
 ┃ ┃ ┣ 📜index-es5.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂caniuse-lite
 ┃ ┃ ┣ 📂data
 ┃ ┃ ┃ ┣ 📂features
 ┃ ┃ ┃ ┃ ┣ 📜aac.js
 ┃ ┃ ┃ ┃ ┣ 📜abortcontroller.js
 ┃ ┃ ┃ ┃ ┣ 📜ac3-ec3.js
 ┃ ┃ ┃ ┃ ┣ 📜accelerometer.js
 ┃ ┃ ┃ ┃ ┣ 📜addeventlistener.js
 ┃ ┃ ┃ ┃ ┣ 📜alternate-stylesheet.js
 ┃ ┃ ┃ ┃ ┣ 📜ambient-light.js
 ┃ ┃ ┃ ┃ ┣ 📜apng.js
 ┃ ┃ ┃ ┃ ┣ 📜array-find-index.js
 ┃ ┃ ┃ ┃ ┣ 📜array-find.js
 ┃ ┃ ┃ ┃ ┣ 📜array-flat.js
 ┃ ┃ ┃ ┃ ┣ 📜array-includes.js
 ┃ ┃ ┃ ┃ ┣ 📜arrow-functions.js
 ┃ ┃ ┃ ┃ ┣ 📜asmjs.js
 ┃ ┃ ┃ ┃ ┣ 📜async-clipboard.js
 ┃ ┃ ┃ ┃ ┣ 📜async-functions.js
 ┃ ┃ ┃ ┃ ┣ 📜atob-btoa.js
 ┃ ┃ ┃ ┃ ┣ 📜audio-api.js
 ┃ ┃ ┃ ┃ ┣ 📜audio.js
 ┃ ┃ ┃ ┃ ┣ 📜audiotracks.js
 ┃ ┃ ┃ ┃ ┣ 📜autofocus.js
 ┃ ┃ ┃ ┃ ┣ 📜auxclick.js
 ┃ ┃ ┃ ┃ ┣ 📜av1.js
 ┃ ┃ ┃ ┃ ┣ 📜avif.js
 ┃ ┃ ┃ ┃ ┣ 📜background-attachment.js
 ┃ ┃ ┃ ┃ ┣ 📜background-clip-text.js
 ┃ ┃ ┃ ┃ ┣ 📜background-img-opts.js
 ┃ ┃ ┃ ┃ ┣ 📜background-position-x-y.js
 ┃ ┃ ┃ ┃ ┣ 📜background-repeat-round-space.js
 ┃ ┃ ┃ ┃ ┣ 📜background-sync.js
 ┃ ┃ ┃ ┃ ┣ 📜battery-status.js
 ┃ ┃ ┃ ┃ ┣ 📜beacon.js
 ┃ ┃ ┃ ┃ ┣ 📜beforeafterprint.js
 ┃ ┃ ┃ ┃ ┣ 📜bigint.js
 ┃ ┃ ┃ ┃ ┣ 📜blobbuilder.js
 ┃ ┃ ┃ ┃ ┣ 📜bloburls.js
 ┃ ┃ ┃ ┃ ┣ 📜border-image.js
 ┃ ┃ ┃ ┃ ┣ 📜border-radius.js
 ┃ ┃ ┃ ┃ ┣ 📜broadcastchannel.js
 ┃ ┃ ┃ ┃ ┣ 📜brotli.js
 ┃ ┃ ┃ ┃ ┣ 📜calc.js
 ┃ ┃ ┃ ┃ ┣ 📜canvas-blending.js
 ┃ ┃ ┃ ┃ ┣ 📜canvas-text.js
 ┃ ┃ ┃ ┃ ┣ 📜canvas.js
 ┃ ┃ ┃ ┃ ┣ 📜ch-unit.js
 ┃ ┃ ┃ ┃ ┣ 📜chacha20-poly1305.js
 ┃ ┃ ┃ ┃ ┣ 📜channel-messaging.js
 ┃ ┃ ┃ ┃ ┣ 📜childnode-remove.js
 ┃ ┃ ┃ ┃ ┣ 📜classlist.js
 ┃ ┃ ┃ ┃ ┣ 📜client-hints-dpr-width-viewport.js
 ┃ ┃ ┃ ┃ ┣ 📜clipboard.js
 ┃ ┃ ┃ ┃ ┣ 📜colr-v1.js
 ┃ ┃ ┃ ┃ ┣ 📜colr.js
 ┃ ┃ ┃ ┃ ┣ 📜comparedocumentposition.js
 ┃ ┃ ┃ ┃ ┣ 📜console-basic.js
 ┃ ┃ ┃ ┃ ┣ 📜console-time.js
 ┃ ┃ ┃ ┃ ┣ 📜const.js
 ┃ ┃ ┃ ┃ ┣ 📜constraint-validation.js
 ┃ ┃ ┃ ┃ ┣ 📜contenteditable.js
 ┃ ┃ ┃ ┃ ┣ 📜contentsecuritypolicy.js
 ┃ ┃ ┃ ┃ ┣ 📜contentsecuritypolicy2.js
 ┃ ┃ ┃ ┃ ┣ 📜cookie-store-api.js
 ┃ ┃ ┃ ┃ ┣ 📜cors.js
 ┃ ┃ ┃ ┃ ┣ 📜createimagebitmap.js
 ┃ ┃ ┃ ┃ ┣ 📜credential-management.js
 ┃ ┃ ┃ ┃ ┣ 📜cross-document-view-transitions.js
 ┃ ┃ ┃ ┃ ┣ 📜cryptography.js
 ┃ ┃ ┃ ┃ ┣ 📜css-all.js
 ┃ ┃ ┃ ┃ ┣ 📜css-anchor-positioning.js
 ┃ ┃ ┃ ┃ ┣ 📜css-animation.js
 ┃ ┃ ┃ ┃ ┣ 📜css-any-link.js
 ┃ ┃ ┃ ┃ ┣ 📜css-appearance.js
 ┃ ┃ ┃ ┃ ┣ 📜css-at-counter-style.js
 ┃ ┃ ┃ ┃ ┣ 📜css-autofill.js
 ┃ ┃ ┃ ┃ ┣ 📜css-backdrop-filter.js
 ┃ ┃ ┃ ┃ ┣ 📜css-background-offsets.js
 ┃ ┃ ┃ ┃ ┣ 📜css-backgroundblendmode.js
 ┃ ┃ ┃ ┃ ┣ 📜css-boxdecorationbreak.js
 ┃ ┃ ┃ ┃ ┣ 📜css-boxshadow.js
 ┃ ┃ ┃ ┃ ┣ 📜css-canvas.js
 ┃ ┃ ┃ ┃ ┣ 📜css-caret-color.js
 ┃ ┃ ┃ ┃ ┣ 📜css-cascade-layers.js
 ┃ ┃ ┃ ┃ ┣ 📜css-cascade-scope.js
 ┃ ┃ ┃ ┃ ┣ 📜css-case-insensitive.js
 ┃ ┃ ┃ ┃ ┣ 📜css-clip-path.js
 ┃ ┃ ┃ ┃ ┣ 📜css-color-adjust.js
 ┃ ┃ ┃ ┃ ┣ 📜css-color-function.js
 ┃ ┃ ┃ ┃ ┣ 📜css-conic-gradients.js
 ┃ ┃ ┃ ┃ ┣ 📜css-container-queries-style.js
 ┃ ┃ ┃ ┃ ┣ 📜css-container-queries.js
 ┃ ┃ ┃ ┃ ┣ 📜css-container-query-units.js
 ┃ ┃ ┃ ┃ ┣ 📜css-containment.js
 ┃ ┃ ┃ ┃ ┣ 📜css-content-visibility.js
 ┃ ┃ ┃ ┃ ┣ 📜css-counters.js
 ┃ ┃ ┃ ┃ ┣ 📜css-crisp-edges.js
 ┃ ┃ ┃ ┃ ┣ 📜css-cross-fade.js
 ┃ ┃ ┃ ┃ ┣ 📜css-default-pseudo.js
 ┃ ┃ ┃ ┃ ┣ 📜css-descendant-gtgt.js
 ┃ ┃ ┃ ┃ ┣ 📜css-deviceadaptation.js
 ┃ ┃ ┃ ┃ ┣ 📜css-dir-pseudo.js
 ┃ ┃ ┃ ┃ ┣ 📜css-display-contents.js
 ┃ ┃ ┃ ┃ ┣ 📜css-element-function.js
 ┃ ┃ ┃ ┃ ┣ 📜css-env-function.js
 ┃ ┃ ┃ ┃ ┣ 📜css-exclusions.js
 ┃ ┃ ┃ ┃ ┣ 📜css-featurequeries.js
 ┃ ┃ ┃ ┃ ┣ 📜css-file-selector-button.js
 ┃ ┃ ┃ ┃ ┣ 📜css-filter-function.js
 ┃ ┃ ┃ ┃ ┣ 📜css-filters.js
 ┃ ┃ ┃ ┃ ┣ 📜css-first-letter.js
 ┃ ┃ ┃ ┃ ┣ 📜css-first-line.js
 ┃ ┃ ┃ ┃ ┣ 📜css-fixed.js
 ┃ ┃ ┃ ┃ ┣ 📜css-focus-visible.js
 ┃ ┃ ┃ ┃ ┣ 📜css-focus-within.js
 ┃ ┃ ┃ ┃ ┣ 📜css-font-palette.js
 ┃ ┃ ┃ ┃ ┣ 📜css-font-rendering-controls.js
 ┃ ┃ ┃ ┃ ┣ 📜css-font-stretch.js
 ┃ ┃ ┃ ┃ ┣ 📜css-gencontent.js
 ┃ ┃ ┃ ┃ ┣ 📜css-gradients.js
 ┃ ┃ ┃ ┃ ┣ 📜css-grid-animation.js
 ┃ ┃ ┃ ┃ ┣ 📜css-grid.js
 ┃ ┃ ┃ ┃ ┣ 📜css-hanging-punctuation.js
 ┃ ┃ ┃ ┃ ┣ 📜css-has.js
 ┃ ┃ ┃ ┃ ┣ 📜css-hyphens.js
 ┃ ┃ ┃ ┃ ┣ 📜css-if.js
 ┃ ┃ ┃ ┃ ┣ 📜css-image-orientation.js
 ┃ ┃ ┃ ┃ ┣ 📜css-image-set.js
 ┃ ┃ ┃ ┃ ┣ 📜css-in-out-of-range.js
 ┃ ┃ ┃ ┃ ┣ 📜css-indeterminate-pseudo.js
 ┃ ┃ ┃ ┃ ┣ 📜css-initial-letter.js
 ┃ ┃ ┃ ┃ ┣ 📜css-initial-value.js
 ┃ ┃ ┃ ┃ ┣ 📜css-lch-lab.js
 ┃ ┃ ┃ ┃ ┣ 📜css-letter-spacing.js
 ┃ ┃ ┃ ┃ ┣ 📜css-line-clamp.js
 ┃ ┃ ┃ ┃ ┣ 📜css-logical-props.js
 ┃ ┃ ┃ ┃ ┣ 📜css-marker-pseudo.js
 ┃ ┃ ┃ ┃ ┣ 📜css-masks.js
 ┃ ┃ ┃ ┃ ┣ 📜css-matches-pseudo.js
 ┃ ┃ ┃ ┃ ┣ 📜css-math-functions.js
 ┃ ┃ ┃ ┃ ┣ 📜css-media-interaction.js
 ┃ ┃ ┃ ┃ ┣ 📜css-media-range-syntax.js
 ┃ ┃ ┃ ┃ ┣ 📜css-media-resolution.js
 ┃ ┃ ┃ ┃ ┣ 📜css-media-scripting.js
 ┃ ┃ ┃ ┃ ┣ 📜css-mediaqueries.js
 ┃ ┃ ┃ ┃ ┣ 📜css-mixblendmode.js
 ┃ ┃ ┃ ┃ ┣ 📜css-module-scripts.js
 ┃ ┃ ┃ ┃ ┣ 📜css-motion-paths.js
 ┃ ┃ ┃ ┃ ┣ 📜css-namespaces.js
 ┃ ┃ ┃ ┃ ┣ 📜css-nesting.js
 ┃ ┃ ┃ ┃ ┣ 📜css-not-sel-list.js
 ┃ ┃ ┃ ┃ ┣ 📜css-nth-child-of.js
 ┃ ┃ ┃ ┃ ┣ 📜css-opacity.js
 ┃ ┃ ┃ ┃ ┣ 📜css-optional-pseudo.js
 ┃ ┃ ┃ ┃ ┣ 📜css-overflow-anchor.js
 ┃ ┃ ┃ ┃ ┣ 📜css-overflow-overlay.js
 ┃ ┃ ┃ ┃ ┣ 📜css-overflow.js
 ┃ ┃ ┃ ┃ ┣ 📜css-overscroll-behavior.js
 ┃ ┃ ┃ ┃ ┣ 📜css-page-break.js
 ┃ ┃ ┃ ┃ ┣ 📜css-paged-media.js
 ┃ ┃ ┃ ┃ ┣ 📜css-paint-api.js
 ┃ ┃ ┃ ┃ ┣ 📜css-placeholder-shown.js
 ┃ ┃ ┃ ┃ ┣ 📜css-placeholder.js
 ┃ ┃ ┃ ┃ ┣ 📜css-print-color-adjust.js
 ┃ ┃ ┃ ┃ ┣ 📜css-read-only-write.js
 ┃ ┃ ┃ ┃ ┣ 📜css-rebeccapurple.js
 ┃ ┃ ┃ ┃ ┣ 📜css-reflections.js
 ┃ ┃ ┃ ┃ ┣ 📜css-regions.js
 ┃ ┃ ┃ ┃ ┣ 📜css-relative-colors.js
 ┃ ┃ ┃ ┃ ┣ 📜css-repeating-gradients.js
 ┃ ┃ ┃ ┃ ┣ 📜css-resize.js
 ┃ ┃ ┃ ┃ ┣ 📜css-revert-value.js
 ┃ ┃ ┃ ┃ ┣ 📜css-rrggbbaa.js
 ┃ ┃ ┃ ┃ ┣ 📜css-scroll-behavior.js
 ┃ ┃ ┃ ┃ ┣ 📜css-scrollbar.js
 ┃ ┃ ┃ ┃ ┣ 📜css-sel2.js
 ┃ ┃ ┃ ┃ ┣ 📜css-sel3.js
 ┃ ┃ ┃ ┃ ┣ 📜css-selection.js
 ┃ ┃ ┃ ┃ ┣ 📜css-shapes.js
 ┃ ┃ ┃ ┃ ┣ 📜css-snappoints.js
 ┃ ┃ ┃ ┃ ┣ 📜css-sticky.js
 ┃ ┃ ┃ ┃ ┣ 📜css-subgrid.js
 ┃ ┃ ┃ ┃ ┣ 📜css-supports-api.js
 ┃ ┃ ┃ ┃ ┣ 📜css-table.js
 ┃ ┃ ┃ ┃ ┣ 📜css-text-align-last.js
 ┃ ┃ ┃ ┃ ┣ 📜css-text-box-trim.js
 ┃ ┃ ┃ ┃ ┣ 📜css-text-indent.js
 ┃ ┃ ┃ ┃ ┣ 📜css-text-justify.js
 ┃ ┃ ┃ ┃ ┣ 📜css-text-orientation.js
 ┃ ┃ ┃ ┃ ┣ 📜css-text-spacing.js
 ┃ ┃ ┃ ┃ ┣ 📜css-text-wrap-balance.js
 ┃ ┃ ┃ ┃ ┣ 📜css-textshadow.js
 ┃ ┃ ┃ ┃ ┣ 📜css-touch-action.js
 ┃ ┃ ┃ ┃ ┣ 📜css-transitions.js
 ┃ ┃ ┃ ┃ ┣ 📜css-unicode-bidi.js
 ┃ ┃ ┃ ┃ ┣ 📜css-unset-value.js
 ┃ ┃ ┃ ┃ ┣ 📜css-variables.js
 ┃ ┃ ┃ ┃ ┣ 📜css-when-else.js
 ┃ ┃ ┃ ┃ ┣ 📜css-widows-orphans.js
 ┃ ┃ ┃ ┃ ┣ 📜css-width-stretch.js
 ┃ ┃ ┃ ┃ ┣ 📜css-writing-mode.js
 ┃ ┃ ┃ ┃ ┣ 📜css-zoom.js
 ┃ ┃ ┃ ┃ ┣ 📜css3-attr.js
 ┃ ┃ ┃ ┃ ┣ 📜css3-boxsizing.js
 ┃ ┃ ┃ ┃ ┣ 📜css3-colors.js
 ┃ ┃ ┃ ┃ ┣ 📜css3-cursors-grab.js
 ┃ ┃ ┃ ┃ ┣ 📜css3-cursors-newer.js
 ┃ ┃ ┃ ┃ ┣ 📜css3-cursors.js
 ┃ ┃ ┃ ┃ ┣ 📜css3-tabsize.js
 ┃ ┃ ┃ ┃ ┣ 📜currentcolor.js
 ┃ ┃ ┃ ┃ ┣ 📜custom-elements.js
 ┃ ┃ ┃ ┃ ┣ 📜custom-elementsv1.js
 ┃ ┃ ┃ ┃ ┣ 📜customevent.js
 ┃ ┃ ┃ ┃ ┣ 📜datalist.js
 ┃ ┃ ┃ ┃ ┣ 📜dataset.js
 ┃ ┃ ┃ ┃ ┣ 📜datauri.js
 ┃ ┃ ┃ ┃ ┣ 📜date-tolocaledatestring.js
 ┃ ┃ ┃ ┃ ┣ 📜declarative-shadow-dom.js
 ┃ ┃ ┃ ┃ ┣ 📜decorators.js
 ┃ ┃ ┃ ┃ ┣ 📜details.js
 ┃ ┃ ┃ ┃ ┣ 📜deviceorientation.js
 ┃ ┃ ┃ ┃ ┣ 📜devicepixelratio.js
 ┃ ┃ ┃ ┃ ┣ 📜dialog.js
 ┃ ┃ ┃ ┃ ┣ 📜dispatchevent.js
 ┃ ┃ ┃ ┃ ┣ 📜dnssec.js
 ┃ ┃ ┃ ┃ ┣ 📜do-not-track.js
 ┃ ┃ ┃ ┃ ┣ 📜document-currentscript.js
 ┃ ┃ ┃ ┃ ┣ 📜document-evaluate-xpath.js
 ┃ ┃ ┃ ┃ ┣ 📜document-execcommand.js
 ┃ ┃ ┃ ┃ ┣ 📜document-policy.js
 ┃ ┃ ┃ ┃ ┣ 📜document-scrollingelement.js
 ┃ ┃ ┃ ┃ ┣ 📜documenthead.js
 ┃ ┃ ┃ ┃ ┣ 📜dom-manip-convenience.js
 ┃ ┃ ┃ ┃ ┣ 📜dom-range.js
 ┃ ┃ ┃ ┃ ┣ 📜domcontentloaded.js
 ┃ ┃ ┃ ┃ ┣ 📜dommatrix.js
 ┃ ┃ ┃ ┃ ┣ 📜download.js
 ┃ ┃ ┃ ┃ ┣ 📜dragndrop.js
 ┃ ┃ ┃ ┃ ┣ 📜element-closest.js
 ┃ ┃ ┃ ┃ ┣ 📜element-from-point.js
 ┃ ┃ ┃ ┃ ┣ 📜element-scroll-methods.js
 ┃ ┃ ┃ ┃ ┣ 📜eme.js
 ┃ ┃ ┃ ┃ ┣ 📜eot.js
 ┃ ┃ ┃ ┃ ┣ 📜es5.js
 ┃ ┃ ┃ ┃ ┣ 📜es6-class.js
 ┃ ┃ ┃ ┃ ┣ 📜es6-generators.js
 ┃ ┃ ┃ ┃ ┣ 📜es6-module-dynamic-import.js
 ┃ ┃ ┃ ┃ ┣ 📜es6-module.js
 ┃ ┃ ┃ ┃ ┣ 📜es6-number.js
 ┃ ┃ ┃ ┃ ┣ 📜es6-string-includes.js
 ┃ ┃ ┃ ┃ ┣ 📜es6.js
 ┃ ┃ ┃ ┃ ┣ 📜eventsource.js
 ┃ ┃ ┃ ┃ ┣ 📜extended-system-fonts.js
 ┃ ┃ ┃ ┃ ┣ 📜feature-policy.js
 ┃ ┃ ┃ ┃ ┣ 📜fetch.js
 ┃ ┃ ┃ ┃ ┣ 📜fieldset-disabled.js
 ┃ ┃ ┃ ┃ ┣ 📜fileapi.js
 ┃ ┃ ┃ ┃ ┣ 📜filereader.js
 ┃ ┃ ┃ ┃ ┣ 📜filereadersync.js
 ┃ ┃ ┃ ┃ ┣ 📜filesystem.js
 ┃ ┃ ┃ ┃ ┣ 📜flac.js
 ┃ ┃ ┃ ┃ ┣ 📜flexbox-gap.js
 ┃ ┃ ┃ ┃ ┣ 📜flexbox.js
 ┃ ┃ ┃ ┃ ┣ 📜flow-root.js
 ┃ ┃ ┃ ┃ ┣ 📜focusin-focusout-events.js
 ┃ ┃ ┃ ┃ ┣ 📜font-family-system-ui.js
 ┃ ┃ ┃ ┃ ┣ 📜font-feature.js
 ┃ ┃ ┃ ┃ ┣ 📜font-kerning.js
 ┃ ┃ ┃ ┃ ┣ 📜font-loading.js
 ┃ ┃ ┃ ┃ ┣ 📜font-size-adjust.js
 ┃ ┃ ┃ ┃ ┣ 📜font-smooth.js
 ┃ ┃ ┃ ┃ ┣ 📜font-unicode-range.js
 ┃ ┃ ┃ ┃ ┣ 📜font-variant-alternates.js
 ┃ ┃ ┃ ┃ ┣ 📜font-variant-numeric.js
 ┃ ┃ ┃ ┃ ┣ 📜fontface.js
 ┃ ┃ ┃ ┃ ┣ 📜form-attribute.js
 ┃ ┃ ┃ ┃ ┣ 📜form-submit-attributes.js
 ┃ ┃ ┃ ┃ ┣ 📜form-validation.js
 ┃ ┃ ┃ ┃ ┣ 📜forms.js
 ┃ ┃ ┃ ┃ ┣ 📜fullscreen.js
 ┃ ┃ ┃ ┃ ┣ 📜gamepad.js
 ┃ ┃ ┃ ┃ ┣ 📜geolocation.js
 ┃ ┃ ┃ ┃ ┣ 📜getboundingclientrect.js
 ┃ ┃ ┃ ┃ ┣ 📜getcomputedstyle.js
 ┃ ┃ ┃ ┃ ┣ 📜getelementsbyclassname.js
 ┃ ┃ ┃ ┃ ┣ 📜getrandomvalues.js
 ┃ ┃ ┃ ┃ ┣ 📜gyroscope.js
 ┃ ┃ ┃ ┃ ┣ 📜hardwareconcurrency.js
 ┃ ┃ ┃ ┃ ┣ 📜hashchange.js
 ┃ ┃ ┃ ┃ ┣ 📜heif.js
 ┃ ┃ ┃ ┃ ┣ 📜hevc.js
 ┃ ┃ ┃ ┃ ┣ 📜hidden.js
 ┃ ┃ ┃ ┃ ┣ 📜high-resolution-time.js
 ┃ ┃ ┃ ┃ ┣ 📜history.js
 ┃ ┃ ┃ ┃ ┣ 📜html-media-capture.js
 ┃ ┃ ┃ ┃ ┣ 📜html5semantic.js
 ┃ ┃ ┃ ┃ ┣ 📜http-live-streaming.js
 ┃ ┃ ┃ ┃ ┣ 📜http2.js
 ┃ ┃ ┃ ┃ ┣ 📜http3.js
 ┃ ┃ ┃ ┃ ┣ 📜iframe-sandbox.js
 ┃ ┃ ┃ ┃ ┣ 📜iframe-seamless.js
 ┃ ┃ ┃ ┃ ┣ 📜iframe-srcdoc.js
 ┃ ┃ ┃ ┃ ┣ 📜imagecapture.js
 ┃ ┃ ┃ ┃ ┣ 📜ime.js
 ┃ ┃ ┃ ┃ ┣ 📜img-naturalwidth-naturalheight.js
 ┃ ┃ ┃ ┃ ┣ 📜import-maps.js
 ┃ ┃ ┃ ┃ ┣ 📜imports.js
 ┃ ┃ ┃ ┃ ┣ 📜indeterminate-checkbox.js
 ┃ ┃ ┃ ┃ ┣ 📜indexeddb.js
 ┃ ┃ ┃ ┃ ┣ 📜indexeddb2.js
 ┃ ┃ ┃ ┃ ┣ 📜inline-block.js
 ┃ ┃ ┃ ┃ ┣ 📜innertext.js
 ┃ ┃ ┃ ┃ ┣ 📜input-autocomplete-onoff.js
 ┃ ┃ ┃ ┃ ┣ 📜input-color.js
 ┃ ┃ ┃ ┃ ┣ 📜input-datetime.js
 ┃ ┃ ┃ ┃ ┣ 📜input-email-tel-url.js
 ┃ ┃ ┃ ┃ ┣ 📜input-event.js
 ┃ ┃ ┃ ┃ ┣ 📜input-file-accept.js
 ┃ ┃ ┃ ┃ ┣ 📜input-file-directory.js
 ┃ ┃ ┃ ┃ ┣ 📜input-file-multiple.js
 ┃ ┃ ┃ ┃ ┣ 📜input-inputmode.js
 ┃ ┃ ┃ ┃ ┣ 📜input-minlength.js
 ┃ ┃ ┃ ┃ ┣ 📜input-number.js
 ┃ ┃ ┃ ┃ ┣ 📜input-pattern.js
 ┃ ┃ ┃ ┃ ┣ 📜input-placeholder.js
 ┃ ┃ ┃ ┃ ┣ 📜input-range.js
 ┃ ┃ ┃ ┃ ┣ 📜input-search.js
 ┃ ┃ ┃ ┃ ┣ 📜input-selection.js
 ┃ ┃ ┃ ┃ ┣ 📜insert-adjacent.js
 ┃ ┃ ┃ ┃ ┣ 📜insertadjacenthtml.js
 ┃ ┃ ┃ ┃ ┣ 📜internationalization.js
 ┃ ┃ ┃ ┃ ┣ 📜intersectionobserver-v2.js
 ┃ ┃ ┃ ┃ ┣ 📜intersectionobserver.js
 ┃ ┃ ┃ ┃ ┣ 📜intl-pluralrules.js
 ┃ ┃ ┃ ┃ ┣ 📜intrinsic-width.js
 ┃ ┃ ┃ ┃ ┣ 📜jpeg2000.js
 ┃ ┃ ┃ ┃ ┣ 📜jpegxl.js
 ┃ ┃ ┃ ┃ ┣ 📜jpegxr.js
 ┃ ┃ ┃ ┃ ┣ 📜js-regexp-lookbehind.js
 ┃ ┃ ┃ ┃ ┣ 📜json.js
 ┃ ┃ ┃ ┃ ┣ 📜justify-content-space-evenly.js
 ┃ ┃ ┃ ┃ ┣ 📜kerning-pairs-ligatures.js
 ┃ ┃ ┃ ┃ ┣ 📜keyboardevent-charcode.js
 ┃ ┃ ┃ ┃ ┣ 📜keyboardevent-code.js
 ┃ ┃ ┃ ┃ ┣ 📜keyboardevent-getmodifierstate.js
 ┃ ┃ ┃ ┃ ┣ 📜keyboardevent-key.js
 ┃ ┃ ┃ ┃ ┣ 📜keyboardevent-location.js
 ┃ ┃ ┃ ┃ ┣ 📜keyboardevent-which.js
 ┃ ┃ ┃ ┃ ┣ 📜lazyload.js
 ┃ ┃ ┃ ┃ ┣ 📜let.js
 ┃ ┃ ┃ ┃ ┣ 📜link-icon-png.js
 ┃ ┃ ┃ ┃ ┣ 📜link-icon-svg.js
 ┃ ┃ ┃ ┃ ┣ 📜link-rel-dns-prefetch.js
 ┃ ┃ ┃ ┃ ┣ 📜link-rel-modulepreload.js
 ┃ ┃ ┃ ┃ ┣ 📜link-rel-preconnect.js
 ┃ ┃ ┃ ┃ ┣ 📜link-rel-prefetch.js
 ┃ ┃ ┃ ┃ ┣ 📜link-rel-preload.js
 ┃ ┃ ┃ ┃ ┣ 📜link-rel-prerender.js
 ┃ ┃ ┃ ┃ ┣ 📜loading-lazy-attr.js
 ┃ ┃ ┃ ┃ ┣ 📜localecompare.js
 ┃ ┃ ┃ ┃ ┣ 📜magnetometer.js
 ┃ ┃ ┃ ┃ ┣ 📜matchesselector.js
 ┃ ┃ ┃ ┃ ┣ 📜matchmedia.js
 ┃ ┃ ┃ ┃ ┣ 📜mathml.js
 ┃ ┃ ┃ ┃ ┣ 📜maxlength.js
 ┃ ┃ ┃ ┃ ┣ 📜mdn-css-backdrop-pseudo-element.js
 ┃ ┃ ┃ ┃ ┣ 📜mdn-css-unicode-bidi-isolate-override.js
 ┃ ┃ ┃ ┃ ┣ 📜mdn-css-unicode-bidi-isolate.js
 ┃ ┃ ┃ ┃ ┣ 📜mdn-css-unicode-bidi-plaintext.js
 ┃ ┃ ┃ ┃ ┣ 📜mdn-text-decoration-color.js
 ┃ ┃ ┃ ┃ ┣ 📜mdn-text-decoration-line.js
 ┃ ┃ ┃ ┃ ┣ 📜mdn-text-decoration-shorthand.js
 ┃ ┃ ┃ ┃ ┣ 📜mdn-text-decoration-style.js
 ┃ ┃ ┃ ┃ ┣ 📜media-fragments.js
 ┃ ┃ ┃ ┃ ┣ 📜mediacapture-fromelement.js
 ┃ ┃ ┃ ┃ ┣ 📜mediarecorder.js
 ┃ ┃ ┃ ┃ ┣ 📜mediasource.js
 ┃ ┃ ┃ ┃ ┣ 📜menu.js
 ┃ ┃ ┃ ┃ ┣ 📜meta-theme-color.js
 ┃ ┃ ┃ ┃ ┣ 📜meter.js
 ┃ ┃ ┃ ┃ ┣ 📜midi.js
 ┃ ┃ ┃ ┃ ┣ 📜minmaxwh.js
 ┃ ┃ ┃ ┃ ┣ 📜mp3.js
 ┃ ┃ ┃ ┃ ┣ 📜mpeg-dash.js
 ┃ ┃ ┃ ┃ ┣ 📜mpeg4.js
 ┃ ┃ ┃ ┃ ┣ 📜multibackgrounds.js
 ┃ ┃ ┃ ┃ ┣ 📜multicolumn.js
 ┃ ┃ ┃ ┃ ┣ 📜mutation-events.js
 ┃ ┃ ┃ ┃ ┣ 📜mutationobserver.js
 ┃ ┃ ┃ ┃ ┣ 📜namevalue-storage.js
 ┃ ┃ ┃ ┃ ┣ 📜native-filesystem-api.js
 ┃ ┃ ┃ ┃ ┣ 📜nav-timing.js
 ┃ ┃ ┃ ┃ ┣ 📜netinfo.js
 ┃ ┃ ┃ ┃ ┣ 📜notifications.js
 ┃ ┃ ┃ ┃ ┣ 📜object-entries.js
 ┃ ┃ ┃ ┃ ┣ 📜object-fit.js
 ┃ ┃ ┃ ┃ ┣ 📜object-observe.js
 ┃ ┃ ┃ ┃ ┣ 📜object-values.js
 ┃ ┃ ┃ ┃ ┣ 📜objectrtc.js
 ┃ ┃ ┃ ┃ ┣ 📜offline-apps.js
 ┃ ┃ ┃ ┃ ┣ 📜offscreencanvas.js
 ┃ ┃ ┃ ┃ ┣ 📜ogg-vorbis.js
 ┃ ┃ ┃ ┃ ┣ 📜ogv.js
 ┃ ┃ ┃ ┃ ┣ 📜ol-reversed.js
 ┃ ┃ ┃ ┃ ┣ 📜once-event-listener.js
 ┃ ┃ ┃ ┃ ┣ 📜online-status.js
 ┃ ┃ ┃ ┃ ┣ 📜opus.js
 ┃ ┃ ┃ ┃ ┣ 📜orientation-sensor.js
 ┃ ┃ ┃ ┃ ┣ 📜outline.js
 ┃ ┃ ┃ ┃ ┣ 📜pad-start-end.js
 ┃ ┃ ┃ ┃ ┣ 📜page-transition-events.js
 ┃ ┃ ┃ ┃ ┣ 📜pagevisibility.js
 ┃ ┃ ┃ ┃ ┣ 📜passive-event-listener.js
 ┃ ┃ ┃ ┃ ┣ 📜passkeys.js
 ┃ ┃ ┃ ┃ ┣ 📜passwordrules.js
 ┃ ┃ ┃ ┃ ┣ 📜path2d.js
 ┃ ┃ ┃ ┃ ┣ 📜payment-request.js
 ┃ ┃ ┃ ┃ ┣ 📜pdf-viewer.js
 ┃ ┃ ┃ ┃ ┣ 📜permissions-api.js
 ┃ ┃ ┃ ┃ ┣ 📜permissions-policy.js
 ┃ ┃ ┃ ┃ ┣ 📜picture-in-picture.js
 ┃ ┃ ┃ ┃ ┣ 📜picture.js
 ┃ ┃ ┃ ┃ ┣ 📜ping.js
 ┃ ┃ ┃ ┃ ┣ 📜png-alpha.js
 ┃ ┃ ┃ ┃ ┣ 📜pointer-events.js
 ┃ ┃ ┃ ┃ ┣ 📜pointer.js
 ┃ ┃ ┃ ┃ ┣ 📜pointerlock.js
 ┃ ┃ ┃ ┃ ┣ 📜portals.js
 ┃ ┃ ┃ ┃ ┣ 📜prefers-color-scheme.js
 ┃ ┃ ┃ ┃ ┣ 📜prefers-reduced-motion.js
 ┃ ┃ ┃ ┃ ┣ 📜progress.js
 ┃ ┃ ┃ ┃ ┣ 📜promise-finally.js
 ┃ ┃ ┃ ┃ ┣ 📜promises.js
 ┃ ┃ ┃ ┃ ┣ 📜proximity.js
 ┃ ┃ ┃ ┃ ┣ 📜proxy.js
 ┃ ┃ ┃ ┃ ┣ 📜publickeypinning.js
 ┃ ┃ ┃ ┃ ┣ 📜push-api.js
 ┃ ┃ ┃ ┃ ┣ 📜queryselector.js
 ┃ ┃ ┃ ┃ ┣ 📜readonly-attr.js
 ┃ ┃ ┃ ┃ ┣ 📜referrer-policy.js
 ┃ ┃ ┃ ┃ ┣ 📜registerprotocolhandler.js
 ┃ ┃ ┃ ┃ ┣ 📜rel-noopener.js
 ┃ ┃ ┃ ┃ ┣ 📜rel-noreferrer.js
 ┃ ┃ ┃ ┃ ┣ 📜rellist.js
 ┃ ┃ ┃ ┃ ┣ 📜rem.js
 ┃ ┃ ┃ ┃ ┣ 📜requestanimationframe.js
 ┃ ┃ ┃ ┃ ┣ 📜requestidlecallback.js
 ┃ ┃ ┃ ┃ ┣ 📜resizeobserver.js
 ┃ ┃ ┃ ┃ ┣ 📜resource-timing.js
 ┃ ┃ ┃ ┃ ┣ 📜rest-parameters.js
 ┃ ┃ ┃ ┃ ┣ 📜rtcpeerconnection.js
 ┃ ┃ ┃ ┃ ┣ 📜ruby.js
 ┃ ┃ ┃ ┃ ┣ 📜run-in.js
 ┃ ┃ ┃ ┃ ┣ 📜same-site-cookie-attribute.js
 ┃ ┃ ┃ ┃ ┣ 📜screen-orientation.js
 ┃ ┃ ┃ ┃ ┣ 📜script-async.js
 ┃ ┃ ┃ ┃ ┣ 📜script-defer.js
 ┃ ┃ ┃ ┃ ┣ 📜scrollintoview.js
 ┃ ┃ ┃ ┃ ┣ 📜scrollintoviewifneeded.js
 ┃ ┃ ┃ ┃ ┣ 📜sdch.js
 ┃ ┃ ┃ ┃ ┣ 📜selection-api.js
 ┃ ┃ ┃ ┃ ┣ 📜selectlist.js
 ┃ ┃ ┃ ┃ ┣ 📜server-timing.js
 ┃ ┃ ┃ ┃ ┣ 📜serviceworkers.js
 ┃ ┃ ┃ ┃ ┣ 📜setimmediate.js
 ┃ ┃ ┃ ┃ ┣ 📜shadowdom.js
 ┃ ┃ ┃ ┃ ┣ 📜shadowdomv1.js
 ┃ ┃ ┃ ┃ ┣ 📜sharedarraybuffer.js
 ┃ ┃ ┃ ┃ ┣ 📜sharedworkers.js
 ┃ ┃ ┃ ┃ ┣ 📜sni.js
 ┃ ┃ ┃ ┃ ┣ 📜spdy.js
 ┃ ┃ ┃ ┃ ┣ 📜speech-recognition.js
 ┃ ┃ ┃ ┃ ┣ 📜speech-synthesis.js
 ┃ ┃ ┃ ┃ ┣ 📜spellcheck-attribute.js
 ┃ ┃ ┃ ┃ ┣ 📜sql-storage.js
 ┃ ┃ ┃ ┃ ┣ 📜srcset.js
 ┃ ┃ ┃ ┃ ┣ 📜stream.js
 ┃ ┃ ┃ ┃ ┣ 📜streams.js
 ┃ ┃ ┃ ┃ ┣ 📜stricttransportsecurity.js
 ┃ ┃ ┃ ┃ ┣ 📜style-scoped.js
 ┃ ┃ ┃ ┃ ┣ 📜subresource-bundling.js
 ┃ ┃ ┃ ┃ ┣ 📜subresource-integrity.js
 ┃ ┃ ┃ ┃ ┣ 📜svg-css.js
 ┃ ┃ ┃ ┃ ┣ 📜svg-filters.js
 ┃ ┃ ┃ ┃ ┣ 📜svg-fonts.js
 ┃ ┃ ┃ ┃ ┣ 📜svg-fragment.js
 ┃ ┃ ┃ ┃ ┣ 📜svg-html.js
 ┃ ┃ ┃ ┃ ┣ 📜svg-html5.js
 ┃ ┃ ┃ ┃ ┣ 📜svg-img.js
 ┃ ┃ ┃ ┃ ┣ 📜svg-smil.js
 ┃ ┃ ┃ ┃ ┣ 📜svg.js
 ┃ ┃ ┃ ┃ ┣ 📜sxg.js
 ┃ ┃ ┃ ┃ ┣ 📜tabindex-attr.js
 ┃ ┃ ┃ ┃ ┣ 📜template-literals.js
 ┃ ┃ ┃ ┃ ┣ 📜template.js
 ┃ ┃ ┃ ┃ ┣ 📜temporal.js
 ┃ ┃ ┃ ┃ ┣ 📜testfeat.js
 ┃ ┃ ┃ ┃ ┣ 📜text-decoration.js
 ┃ ┃ ┃ ┃ ┣ 📜text-emphasis.js
 ┃ ┃ ┃ ┃ ┣ 📜text-overflow.js
 ┃ ┃ ┃ ┃ ┣ 📜text-size-adjust.js
 ┃ ┃ ┃ ┃ ┣ 📜text-stroke.js
 ┃ ┃ ┃ ┃ ┣ 📜textcontent.js
 ┃ ┃ ┃ ┃ ┣ 📜textencoder.js
 ┃ ┃ ┃ ┃ ┣ 📜tls1-1.js
 ┃ ┃ ┃ ┃ ┣ 📜tls1-2.js
 ┃ ┃ ┃ ┃ ┣ 📜tls1-3.js
 ┃ ┃ ┃ ┃ ┣ 📜touch.js
 ┃ ┃ ┃ ┃ ┣ 📜transforms2d.js
 ┃ ┃ ┃ ┃ ┣ 📜transforms3d.js
 ┃ ┃ ┃ ┃ ┣ 📜trusted-types.js
 ┃ ┃ ┃ ┃ ┣ 📜ttf.js
 ┃ ┃ ┃ ┃ ┣ 📜typedarrays.js
 ┃ ┃ ┃ ┃ ┣ 📜u2f.js
 ┃ ┃ ┃ ┃ ┣ 📜unhandledrejection.js
 ┃ ┃ ┃ ┃ ┣ 📜upgradeinsecurerequests.js
 ┃ ┃ ┃ ┃ ┣ 📜url-scroll-to-text-fragment.js
 ┃ ┃ ┃ ┃ ┣ 📜url.js
 ┃ ┃ ┃ ┃ ┣ 📜urlsearchparams.js
 ┃ ┃ ┃ ┃ ┣ 📜use-strict.js
 ┃ ┃ ┃ ┃ ┣ 📜user-select-none.js
 ┃ ┃ ┃ ┃ ┣ 📜user-timing.js
 ┃ ┃ ┃ ┃ ┣ 📜variable-fonts.js
 ┃ ┃ ┃ ┃ ┣ 📜vector-effect.js
 ┃ ┃ ┃ ┃ ┣ 📜vibration.js
 ┃ ┃ ┃ ┃ ┣ 📜video.js
 ┃ ┃ ┃ ┃ ┣ 📜videotracks.js
 ┃ ┃ ┃ ┃ ┣ 📜view-transitions.js
 ┃ ┃ ┃ ┃ ┣ 📜viewport-unit-variants.js
 ┃ ┃ ┃ ┃ ┣ 📜viewport-units.js
 ┃ ┃ ┃ ┃ ┣ 📜wai-aria.js
 ┃ ┃ ┃ ┃ ┣ 📜wake-lock.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-bigint.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-bulk-memory.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-extended-const.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-gc.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-multi-memory.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-multi-value.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-mutable-globals.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-nontrapping-fptoint.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-reference-types.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-relaxed-simd.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-signext.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-simd.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-tail-calls.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm-threads.js
 ┃ ┃ ┃ ┃ ┣ 📜wasm.js
 ┃ ┃ ┃ ┃ ┣ 📜wav.js
 ┃ ┃ ┃ ┃ ┣ 📜wbr-element.js
 ┃ ┃ ┃ ┃ ┣ 📜web-animation.js
 ┃ ┃ ┃ ┃ ┣ 📜web-app-manifest.js
 ┃ ┃ ┃ ┃ ┣ 📜web-bluetooth.js
 ┃ ┃ ┃ ┃ ┣ 📜web-serial.js
 ┃ ┃ ┃ ┃ ┣ 📜web-share.js
 ┃ ┃ ┃ ┃ ┣ 📜webauthn.js
 ┃ ┃ ┃ ┃ ┣ 📜webcodecs.js
 ┃ ┃ ┃ ┃ ┣ 📜webgl.js
 ┃ ┃ ┃ ┃ ┣ 📜webgl2.js
 ┃ ┃ ┃ ┃ ┣ 📜webgpu.js
 ┃ ┃ ┃ ┃ ┣ 📜webhid.js
 ┃ ┃ ┃ ┃ ┣ 📜webkit-user-drag.js
 ┃ ┃ ┃ ┃ ┣ 📜webm.js
 ┃ ┃ ┃ ┃ ┣ 📜webnfc.js
 ┃ ┃ ┃ ┃ ┣ 📜webp.js
 ┃ ┃ ┃ ┃ ┣ 📜websockets.js
 ┃ ┃ ┃ ┃ ┣ 📜webtransport.js
 ┃ ┃ ┃ ┃ ┣ 📜webusb.js
 ┃ ┃ ┃ ┃ ┣ 📜webvr.js
 ┃ ┃ ┃ ┃ ┣ 📜webvtt.js
 ┃ ┃ ┃ ┃ ┣ 📜webworkers.js
 ┃ ┃ ┃ ┃ ┣ 📜webxr.js
 ┃ ┃ ┃ ┃ ┣ 📜will-change.js
 ┃ ┃ ┃ ┃ ┣ 📜woff.js
 ┃ ┃ ┃ ┃ ┣ 📜woff2.js
 ┃ ┃ ┃ ┃ ┣ 📜word-break.js
 ┃ ┃ ┃ ┃ ┣ 📜wordwrap.js
 ┃ ┃ ┃ ┃ ┣ 📜x-doc-messaging.js
 ┃ ┃ ┃ ┃ ┣ 📜x-frame-options.js
 ┃ ┃ ┃ ┃ ┣ 📜xhr2.js
 ┃ ┃ ┃ ┃ ┣ 📜xhtml.js
 ┃ ┃ ┃ ┃ ┣ 📜xhtmlsmil.js
 ┃ ┃ ┃ ┃ ┣ 📜xml-serializer.js
 ┃ ┃ ┃ ┃ ┗ 📜zstd.js
 ┃ ┃ ┃ ┣ 📂regions
 ┃ ┃ ┃ ┃ ┣ 📜AD.js
 ┃ ┃ ┃ ┃ ┣ 📜AE.js
 ┃ ┃ ┃ ┃ ┣ 📜AF.js
 ┃ ┃ ┃ ┃ ┣ 📜AG.js
 ┃ ┃ ┃ ┃ ┣ 📜AI.js
 ┃ ┃ ┃ ┃ ┣ 📜AL.js
 ┃ ┃ ┃ ┃ ┣ 📜alt-af.js
 ┃ ┃ ┃ ┃ ┣ 📜alt-an.js
 ┃ ┃ ┃ ┃ ┣ 📜alt-as.js
 ┃ ┃ ┃ ┃ ┣ 📜alt-eu.js
 ┃ ┃ ┃ ┃ ┣ 📜alt-na.js
 ┃ ┃ ┃ ┃ ┣ 📜alt-oc.js
 ┃ ┃ ┃ ┃ ┣ 📜alt-sa.js
 ┃ ┃ ┃ ┃ ┣ 📜alt-ww.js
 ┃ ┃ ┃ ┃ ┣ 📜AM.js
 ┃ ┃ ┃ ┃ ┣ 📜AO.js
 ┃ ┃ ┃ ┃ ┣ 📜AR.js
 ┃ ┃ ┃ ┃ ┣ 📜AS.js
 ┃ ┃ ┃ ┃ ┣ 📜AT.js
 ┃ ┃ ┃ ┃ ┣ 📜AU.js
 ┃ ┃ ┃ ┃ ┣ 📜AW.js
 ┃ ┃ ┃ ┃ ┣ 📜AX.js
 ┃ ┃ ┃ ┃ ┣ 📜AZ.js
 ┃ ┃ ┃ ┃ ┣ 📜BA.js
 ┃ ┃ ┃ ┃ ┣ 📜BB.js
 ┃ ┃ ┃ ┃ ┣ 📜BD.js
 ┃ ┃ ┃ ┃ ┣ 📜BE.js
 ┃ ┃ ┃ ┃ ┣ 📜BF.js
 ┃ ┃ ┃ ┃ ┣ 📜BG.js
 ┃ ┃ ┃ ┃ ┣ 📜BH.js
 ┃ ┃ ┃ ┃ ┣ 📜BI.js
 ┃ ┃ ┃ ┃ ┣ 📜BJ.js
 ┃ ┃ ┃ ┃ ┣ 📜BM.js
 ┃ ┃ ┃ ┃ ┣ 📜BN.js
 ┃ ┃ ┃ ┃ ┣ 📜BO.js
 ┃ ┃ ┃ ┃ ┣ 📜BR.js
 ┃ ┃ ┃ ┃ ┣ 📜BS.js
 ┃ ┃ ┃ ┃ ┣ 📜BT.js
 ┃ ┃ ┃ ┃ ┣ 📜BW.js
 ┃ ┃ ┃ ┃ ┣ 📜BY.js
 ┃ ┃ ┃ ┃ ┣ 📜BZ.js
 ┃ ┃ ┃ ┃ ┣ 📜CA.js
 ┃ ┃ ┃ ┃ ┣ 📜CD.js
 ┃ ┃ ┃ ┃ ┣ 📜CF.js
 ┃ ┃ ┃ ┃ ┣ 📜CG.js
 ┃ ┃ ┃ ┃ ┣ 📜CH.js
 ┃ ┃ ┃ ┃ ┣ 📜CI.js
 ┃ ┃ ┃ ┃ ┣ 📜CK.js
 ┃ ┃ ┃ ┃ ┣ 📜CL.js
 ┃ ┃ ┃ ┃ ┣ 📜CM.js
 ┃ ┃ ┃ ┃ ┣ 📜CN.js
 ┃ ┃ ┃ ┃ ┣ 📜CO.js
 ┃ ┃ ┃ ┃ ┣ 📜CR.js
 ┃ ┃ ┃ ┃ ┣ 📜CU.js
 ┃ ┃ ┃ ┃ ┣ 📜CV.js
 ┃ ┃ ┃ ┃ ┣ 📜CX.js
 ┃ ┃ ┃ ┃ ┣ 📜CY.js
 ┃ ┃ ┃ ┃ ┣ 📜CZ.js
 ┃ ┃ ┃ ┃ ┣ 📜DE.js
 ┃ ┃ ┃ ┃ ┣ 📜DJ.js
 ┃ ┃ ┃ ┃ ┣ 📜DK.js
 ┃ ┃ ┃ ┃ ┣ 📜DM.js
 ┃ ┃ ┃ ┃ ┣ 📜DO.js
 ┃ ┃ ┃ ┃ ┣ 📜DZ.js
 ┃ ┃ ┃ ┃ ┣ 📜EC.js
 ┃ ┃ ┃ ┃ ┣ 📜EE.js
 ┃ ┃ ┃ ┃ ┣ 📜EG.js
 ┃ ┃ ┃ ┃ ┣ 📜ER.js
 ┃ ┃ ┃ ┃ ┣ 📜ES.js
 ┃ ┃ ┃ ┃ ┣ 📜ET.js
 ┃ ┃ ┃ ┃ ┣ 📜FI.js
 ┃ ┃ ┃ ┃ ┣ 📜FJ.js
 ┃ ┃ ┃ ┃ ┣ 📜FK.js
 ┃ ┃ ┃ ┃ ┣ 📜FM.js
 ┃ ┃ ┃ ┃ ┣ 📜FO.js
 ┃ ┃ ┃ ┃ ┣ 📜FR.js
 ┃ ┃ ┃ ┃ ┣ 📜GA.js
 ┃ ┃ ┃ ┃ ┣ 📜GB.js
 ┃ ┃ ┃ ┃ ┣ 📜GD.js
 ┃ ┃ ┃ ┃ ┣ 📜GE.js
 ┃ ┃ ┃ ┃ ┣ 📜GF.js
 ┃ ┃ ┃ ┃ ┣ 📜GG.js
 ┃ ┃ ┃ ┃ ┣ 📜GH.js
 ┃ ┃ ┃ ┃ ┣ 📜GI.js
 ┃ ┃ ┃ ┃ ┣ 📜GL.js
 ┃ ┃ ┃ ┃ ┣ 📜GM.js
 ┃ ┃ ┃ ┃ ┣ 📜GN.js
 ┃ ┃ ┃ ┃ ┣ 📜GP.js
 ┃ ┃ ┃ ┃ ┣ 📜GQ.js
 ┃ ┃ ┃ ┃ ┣ 📜GR.js
 ┃ ┃ ┃ ┃ ┣ 📜GT.js
 ┃ ┃ ┃ ┃ ┣ 📜GU.js
 ┃ ┃ ┃ ┃ ┣ 📜GW.js
 ┃ ┃ ┃ ┃ ┣ 📜GY.js
 ┃ ┃ ┃ ┃ ┣ 📜HK.js
 ┃ ┃ ┃ ┃ ┣ 📜HN.js
 ┃ ┃ ┃ ┃ ┣ 📜HR.js
 ┃ ┃ ┃ ┃ ┣ 📜HT.js
 ┃ ┃ ┃ ┃ ┣ 📜HU.js
 ┃ ┃ ┃ ┃ ┣ 📜ID.js
 ┃ ┃ ┃ ┃ ┣ 📜IE.js
 ┃ ┃ ┃ ┃ ┣ 📜IL.js
 ┃ ┃ ┃ ┃ ┣ 📜IM.js
 ┃ ┃ ┃ ┃ ┣ 📜IN.js
 ┃ ┃ ┃ ┃ ┣ 📜IQ.js
 ┃ ┃ ┃ ┃ ┣ 📜IR.js
 ┃ ┃ ┃ ┃ ┣ 📜IS.js
 ┃ ┃ ┃ ┃ ┣ 📜IT.js
 ┃ ┃ ┃ ┃ ┣ 📜JE.js
 ┃ ┃ ┃ ┃ ┣ 📜JM.js
 ┃ ┃ ┃ ┃ ┣ 📜JO.js
 ┃ ┃ ┃ ┃ ┣ 📜JP.js
 ┃ ┃ ┃ ┃ ┣ 📜KE.js
 ┃ ┃ ┃ ┃ ┣ 📜KG.js
 ┃ ┃ ┃ ┃ ┣ 📜KH.js
 ┃ ┃ ┃ ┃ ┣ 📜KI.js
 ┃ ┃ ┃ ┃ ┣ 📜KM.js
 ┃ ┃ ┃ ┃ ┣ 📜KN.js
 ┃ ┃ ┃ ┃ ┣ 📜KP.js
 ┃ ┃ ┃ ┃ ┣ 📜KR.js
 ┃ ┃ ┃ ┃ ┣ 📜KW.js
 ┃ ┃ ┃ ┃ ┣ 📜KY.js
 ┃ ┃ ┃ ┃ ┣ 📜KZ.js
 ┃ ┃ ┃ ┃ ┣ 📜LA.js
 ┃ ┃ ┃ ┃ ┣ 📜LB.js
 ┃ ┃ ┃ ┃ ┣ 📜LC.js
 ┃ ┃ ┃ ┃ ┣ 📜LI.js
 ┃ ┃ ┃ ┃ ┣ 📜LK.js
 ┃ ┃ ┃ ┃ ┣ 📜LR.js
 ┃ ┃ ┃ ┃ ┣ 📜LS.js
 ┃ ┃ ┃ ┃ ┣ 📜LT.js
 ┃ ┃ ┃ ┃ ┣ 📜LU.js
 ┃ ┃ ┃ ┃ ┣ 📜LV.js
 ┃ ┃ ┃ ┃ ┣ 📜LY.js
 ┃ ┃ ┃ ┃ ┣ 📜MA.js
 ┃ ┃ ┃ ┃ ┣ 📜MC.js
 ┃ ┃ ┃ ┃ ┣ 📜MD.js
 ┃ ┃ ┃ ┃ ┣ 📜ME.js
 ┃ ┃ ┃ ┃ ┣ 📜MG.js
 ┃ ┃ ┃ ┃ ┣ 📜MH.js
 ┃ ┃ ┃ ┃ ┣ 📜MK.js
 ┃ ┃ ┃ ┃ ┣ 📜ML.js
 ┃ ┃ ┃ ┃ ┣ 📜MM.js
 ┃ ┃ ┃ ┃ ┣ 📜MN.js
 ┃ ┃ ┃ ┃ ┣ 📜MO.js
 ┃ ┃ ┃ ┃ ┣ 📜MP.js
 ┃ ┃ ┃ ┃ ┣ 📜MQ.js
 ┃ ┃ ┃ ┃ ┣ 📜MR.js
 ┃ ┃ ┃ ┃ ┣ 📜MS.js
 ┃ ┃ ┃ ┃ ┣ 📜MT.js
 ┃ ┃ ┃ ┃ ┣ 📜MU.js
 ┃ ┃ ┃ ┃ ┣ 📜MV.js
 ┃ ┃ ┃ ┃ ┣ 📜MW.js
 ┃ ┃ ┃ ┃ ┣ 📜MX.js
 ┃ ┃ ┃ ┃ ┣ 📜MY.js
 ┃ ┃ ┃ ┃ ┣ 📜MZ.js
 ┃ ┃ ┃ ┃ ┣ 📜NA.js
 ┃ ┃ ┃ ┃ ┣ 📜NC.js
 ┃ ┃ ┃ ┃ ┣ 📜NE.js
 ┃ ┃ ┃ ┃ ┣ 📜NF.js
 ┃ ┃ ┃ ┃ ┣ 📜NG.js
 ┃ ┃ ┃ ┃ ┣ 📜NI.js
 ┃ ┃ ┃ ┃ ┣ 📜NL.js
 ┃ ┃ ┃ ┃ ┣ 📜NO.js
 ┃ ┃ ┃ ┃ ┣ 📜NP.js
 ┃ ┃ ┃ ┃ ┣ 📜NR.js
 ┃ ┃ ┃ ┃ ┣ 📜NU.js
 ┃ ┃ ┃ ┃ ┣ 📜NZ.js
 ┃ ┃ ┃ ┃ ┣ 📜OM.js
 ┃ ┃ ┃ ┃ ┣ 📜PA.js
 ┃ ┃ ┃ ┃ ┣ 📜PE.js
 ┃ ┃ ┃ ┃ ┣ 📜PF.js
 ┃ ┃ ┃ ┃ ┣ 📜PG.js
 ┃ ┃ ┃ ┃ ┣ 📜PH.js
 ┃ ┃ ┃ ┃ ┣ 📜PK.js
 ┃ ┃ ┃ ┃ ┣ 📜PL.js
 ┃ ┃ ┃ ┃ ┣ 📜PM.js
 ┃ ┃ ┃ ┃ ┣ 📜PN.js
 ┃ ┃ ┃ ┃ ┣ 📜PR.js
 ┃ ┃ ┃ ┃ ┣ 📜PS.js
 ┃ ┃ ┃ ┃ ┣ 📜PT.js
 ┃ ┃ ┃ ┃ ┣ 📜PW.js
 ┃ ┃ ┃ ┃ ┣ 📜PY.js
 ┃ ┃ ┃ ┃ ┣ 📜QA.js
 ┃ ┃ ┃ ┃ ┣ 📜RE.js
 ┃ ┃ ┃ ┃ ┣ 📜RO.js
 ┃ ┃ ┃ ┃ ┣ 📜RS.js
 ┃ ┃ ┃ ┃ ┣ 📜RU.js
 ┃ ┃ ┃ ┃ ┣ 📜RW.js
 ┃ ┃ ┃ ┃ ┣ 📜SA.js
 ┃ ┃ ┃ ┃ ┣ 📜SB.js
 ┃ ┃ ┃ ┃ ┣ 📜SC.js
 ┃ ┃ ┃ ┃ ┣ 📜SD.js
 ┃ ┃ ┃ ┃ ┣ 📜SE.js
 ┃ ┃ ┃ ┃ ┣ 📜SG.js
 ┃ ┃ ┃ ┃ ┣ 📜SH.js
 ┃ ┃ ┃ ┃ ┣ 📜SI.js
 ┃ ┃ ┃ ┃ ┣ 📜SK.js
 ┃ ┃ ┃ ┃ ┣ 📜SL.js
 ┃ ┃ ┃ ┃ ┣ 📜SM.js
 ┃ ┃ ┃ ┃ ┣ 📜SN.js
 ┃ ┃ ┃ ┃ ┣ 📜SO.js
 ┃ ┃ ┃ ┃ ┣ 📜SR.js
 ┃ ┃ ┃ ┃ ┣ 📜ST.js
 ┃ ┃ ┃ ┃ ┣ 📜SV.js
 ┃ ┃ ┃ ┃ ┣ 📜SY.js
 ┃ ┃ ┃ ┃ ┣ 📜SZ.js
 ┃ ┃ ┃ ┃ ┣ 📜TC.js
 ┃ ┃ ┃ ┃ ┣ 📜TD.js
 ┃ ┃ ┃ ┃ ┣ 📜TG.js
 ┃ ┃ ┃ ┃ ┣ 📜TH.js
 ┃ ┃ ┃ ┃ ┣ 📜TJ.js
 ┃ ┃ ┃ ┃ ┣ 📜TL.js
 ┃ ┃ ┃ ┃ ┣ 📜TM.js
 ┃ ┃ ┃ ┃ ┣ 📜TN.js
 ┃ ┃ ┃ ┃ ┣ 📜TO.js
 ┃ ┃ ┃ ┃ ┣ 📜TR.js
 ┃ ┃ ┃ ┃ ┣ 📜TT.js
 ┃ ┃ ┃ ┃ ┣ 📜TV.js
 ┃ ┃ ┃ ┃ ┣ 📜TW.js
 ┃ ┃ ┃ ┃ ┣ 📜TZ.js
 ┃ ┃ ┃ ┃ ┣ 📜UA.js
 ┃ ┃ ┃ ┃ ┣ 📜UG.js
 ┃ ┃ ┃ ┃ ┣ 📜US.js
 ┃ ┃ ┃ ┃ ┣ 📜UY.js
 ┃ ┃ ┃ ┃ ┣ 📜UZ.js
 ┃ ┃ ┃ ┃ ┣ 📜VA.js
 ┃ ┃ ┃ ┃ ┣ 📜VC.js
 ┃ ┃ ┃ ┃ ┣ 📜VE.js
 ┃ ┃ ┃ ┃ ┣ 📜VG.js
 ┃ ┃ ┃ ┃ ┣ 📜VI.js
 ┃ ┃ ┃ ┃ ┣ 📜VN.js
 ┃ ┃ ┃ ┃ ┣ 📜VU.js
 ┃ ┃ ┃ ┃ ┣ 📜WF.js
 ┃ ┃ ┃ ┃ ┣ 📜WS.js
 ┃ ┃ ┃ ┃ ┣ 📜YE.js
 ┃ ┃ ┃ ┃ ┣ 📜YT.js
 ┃ ┃ ┃ ┃ ┣ 📜ZA.js
 ┃ ┃ ┃ ┃ ┣ 📜ZM.js
 ┃ ┃ ┃ ┃ ┗ 📜ZW.js
 ┃ ┃ ┃ ┣ 📜agents.js
 ┃ ┃ ┃ ┣ 📜browsers.js
 ┃ ┃ ┃ ┣ 📜browserVersions.js
 ┃ ┃ ┃ ┗ 📜features.js
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📜statuses.js
 ┃ ┃ ┃ ┃ ┗ 📜supported.js
 ┃ ┃ ┃ ┗ 📂unpacker
 ┃ ┃ ┃ ┃ ┣ 📜agents.js
 ┃ ┃ ┃ ┃ ┣ 📜browsers.js
 ┃ ┃ ┃ ┃ ┣ 📜browserVersions.js
 ┃ ┃ ┃ ┃ ┣ 📜feature.js
 ┃ ┃ ┃ ┃ ┣ 📜features.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜region.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂chalk
 ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┗ 📂supports-color
 ┃ ┃ ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜license
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┃ ┣ 📂source
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜templates.js
 ┃ ┃ ┃ ┗ 📜util.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂chokidar
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┣ 📜fsevents-handler.js
 ┃ ┃ ┃ ┗ 📜nodefs-handler.js
 ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┗ 📂glob-parent
 ┃ ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┗ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂chownr
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂cliui
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜string-utils.js
 ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┗ 📜index.d.cts
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.mjs
 ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂color-convert
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜conversions.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜route.js
 ┃ ┣ 📂color-name
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂combined-stream
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┗ 📜combined_stream.js
 ┃ ┃ ┣ 📜License
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜Readme.md
 ┃ ┃ ┗ 📜yarn.lock
 ┃ ┣ 📂commander
 ┃ ┃ ┣ 📂typings
 ┃ ┃ ┃ ┗ 📜index.d.ts
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜Readme.md
 ┃ ┣ 📂concurrently
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┣ 📜concurrently.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜concurrently.js
 ┃ ┃ ┃ ┃ ┣ 📜read-package.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜read-package.js
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂command-parser
 ┃ ┃ ┃ ┃ ┃ ┣ 📜command-parser.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜command-parser.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expand-arguments.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expand-arguments.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expand-shortcut.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expand-shortcut.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expand-wildcard.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expand-wildcard.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜strip-quotes.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜strip-quotes.js
 ┃ ┃ ┃ ┃ ┣ 📂flow-control
 ┃ ┃ ┃ ┃ ┃ ┣ 📜flow-controller.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜flow-controller.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜input-handler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜input-handler.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜kill-on-signal.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜kill-on-signal.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜kill-others.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜kill-others.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜log-error.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜log-error.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜log-exit.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜log-exit.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜log-output.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜log-output.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜log-timings.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜log-timings.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜logger-padding.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜logger-padding.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜output-error-handler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜output-error-handler.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜restart-process.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜restart-process.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜teardown.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜teardown.js
 ┃ ┃ ┃ ┃ ┣ 📜assert.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜assert.js
 ┃ ┃ ┃ ┃ ┣ 📜command.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜command.js
 ┃ ┃ ┃ ┃ ┣ 📜completion-listener.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜completion-listener.js
 ┃ ┃ ┃ ┃ ┣ 📜concurrently.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜concurrently.js
 ┃ ┃ ┃ ┃ ┣ 📜date-format.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜date-format.js
 ┃ ┃ ┃ ┃ ┣ 📜defaults.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜defaults.js
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜jsonc.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜jsonc.js
 ┃ ┃ ┃ ┃ ┣ 📜logger.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜logger.js
 ┃ ┃ ┃ ┃ ┣ 📜observables.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜observables.js
 ┃ ┃ ┃ ┃ ┣ 📜output-writer.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜output-writer.js
 ┃ ┃ ┃ ┃ ┣ 📜prefix-color-selector.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜prefix-color-selector.js
 ┃ ┃ ┃ ┃ ┣ 📜spawn.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜spawn.js
 ┃ ┃ ┃ ┃ ┣ 📜utils.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┃ ┗ 📜tsconfig.tsbuildinfo
 ┃ ┃ ┣ 📂docs
 ┃ ┃ ┃ ┣ 📂cli
 ┃ ┃ ┃ ┃ ┣ 📜configuration.md
 ┃ ┃ ┃ ┃ ┣ 📜input-handling.md
 ┃ ┃ ┃ ┃ ┣ 📜output-control.md
 ┃ ┃ ┃ ┃ ┣ 📜passthrough-arguments.md
 ┃ ┃ ┃ ┃ ┣ 📜prefixing.md
 ┃ ┃ ┃ ┃ ┣ 📜restarting.md
 ┃ ┃ ┃ ┃ ┣ 📜shortcuts.md
 ┃ ┃ ┃ ┃ ┣ 📜success.md
 ┃ ┃ ┃ ┃ ┗ 📜terminating.md
 ┃ ┃ ┃ ┣ 📜demo.gif
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📜index.d.mts
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜index.mjs
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂cross-spawn
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┣ 📜escape.js
 ┃ ┃ ┃ ┃ ┣ 📜readShebang.js
 ┃ ┃ ┃ ┃ ┗ 📜resolveCommand.js
 ┃ ┃ ┃ ┣ 📜enoent.js
 ┃ ┃ ┃ ┗ 📜parse.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂cssesc
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┗ 📜cssesc
 ┃ ┃ ┣ 📂man
 ┃ ┃ ┃ ┗ 📜cssesc.1
 ┃ ┃ ┣ 📜cssesc.js
 ┃ ┃ ┣ 📜LICENSE-MIT.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂delayed-stream
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┗ 📜delayed_stream.js
 ┃ ┃ ┣ 📜.npmignore
 ┃ ┃ ┣ 📜License
 ┃ ┃ ┣ 📜Makefile
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜Readme.md
 ┃ ┣ 📂detect-libc
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜detect-libc.js
 ┃ ┃ ┃ ┣ 📜elf.js
 ┃ ┃ ┃ ┣ 📜filesystem.js
 ┃ ┃ ┃ ┗ 📜process.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂didyoumean
 ┃ ┃ ┣ 📜didYouMean-1.2.1.js
 ┃ ┃ ┣ 📜didYouMean-1.2.1.min.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂dlv
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜dlv.es.js
 ┃ ┃ ┃ ┣ 📜dlv.es.js.map
 ┃ ┃ ┃ ┣ 📜dlv.js
 ┃ ┃ ┃ ┣ 📜dlv.js.map
 ┃ ┃ ┃ ┣ 📜dlv.umd.js
 ┃ ┃ ┃ ┗ 📜dlv.umd.js.map
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂dunder-proto
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┣ 📜get.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜set.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜get.d.ts
 ┃ ┃ ┣ 📜get.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜set.d.ts
 ┃ ┃ ┣ 📜set.js
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂eastasianwidth
 ┃ ┃ ┣ 📜eastasianwidth.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂electron-to-chromium
 ┃ ┃ ┣ 📜chromium-versions.js
 ┃ ┃ ┣ 📜chromium-versions.json
 ┃ ┃ ┣ 📜full-chromium-versions.js
 ┃ ┃ ┣ 📜full-chromium-versions.json
 ┃ ┃ ┣ 📜full-versions.js
 ┃ ┃ ┣ 📜full-versions.json
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜versions.js
 ┃ ┃ ┗ 📜versions.json
 ┃ ┣ 📂emoji-regex
 ┃ ┃ ┣ 📂es2015
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜text.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE-MIT.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜text.js
 ┃ ┣ 📂enhanced-resolve
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┣ 📜entrypoints.js
 ┃ ┃ ┃ ┃ ┣ 📜identifier.js
 ┃ ┃ ┃ ┃ ┣ 📜memoize.js
 ┃ ┃ ┃ ┃ ┣ 📜module-browser.js
 ┃ ┃ ┃ ┃ ┣ 📜path.js
 ┃ ┃ ┃ ┃ ┗ 📜process-browser.js
 ┃ ┃ ┃ ┣ 📜AliasFieldPlugin.js
 ┃ ┃ ┃ ┣ 📜AliasPlugin.js
 ┃ ┃ ┃ ┣ 📜AppendPlugin.js
 ┃ ┃ ┃ ┣ 📜CachedInputFileSystem.js
 ┃ ┃ ┃ ┣ 📜CloneBasenamePlugin.js
 ┃ ┃ ┃ ┣ 📜ConditionalPlugin.js
 ┃ ┃ ┃ ┣ 📜createInnerContext.js
 ┃ ┃ ┃ ┣ 📜DescriptionFilePlugin.js
 ┃ ┃ ┃ ┣ 📜DescriptionFileUtils.js
 ┃ ┃ ┃ ┣ 📜DirectoryExistsPlugin.js
 ┃ ┃ ┃ ┣ 📜ExportsFieldPlugin.js
 ┃ ┃ ┃ ┣ 📜ExtensionAliasPlugin.js
 ┃ ┃ ┃ ┣ 📜FileExistsPlugin.js
 ┃ ┃ ┃ ┣ 📜forEachBail.js
 ┃ ┃ ┃ ┣ 📜getInnerRequest.js
 ┃ ┃ ┃ ┣ 📜getPaths.js
 ┃ ┃ ┃ ┣ 📜ImportsFieldPlugin.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜JoinRequestPartPlugin.js
 ┃ ┃ ┃ ┣ 📜JoinRequestPlugin.js
 ┃ ┃ ┃ ┣ 📜LogInfoPlugin.js
 ┃ ┃ ┃ ┣ 📜MainFieldPlugin.js
 ┃ ┃ ┃ ┣ 📜ModulesInHierachicDirectoriesPlugin.js
 ┃ ┃ ┃ ┣ 📜ModulesInHierarchicalDirectoriesPlugin.js
 ┃ ┃ ┃ ┣ 📜ModulesInRootPlugin.js
 ┃ ┃ ┃ ┣ 📜NextPlugin.js
 ┃ ┃ ┃ ┣ 📜ParsePlugin.js
 ┃ ┃ ┃ ┣ 📜PnpPlugin.js
 ┃ ┃ ┃ ┣ 📜Resolver.js
 ┃ ┃ ┃ ┣ 📜ResolverFactory.js
 ┃ ┃ ┃ ┣ 📜RestrictionsPlugin.js
 ┃ ┃ ┃ ┣ 📜ResultPlugin.js
 ┃ ┃ ┃ ┣ 📜RootsPlugin.js
 ┃ ┃ ┃ ┣ 📜SelfReferencePlugin.js
 ┃ ┃ ┃ ┣ 📜SymlinkPlugin.js
 ┃ ┃ ┃ ┣ 📜SyncAsyncFileSystemDecorator.js
 ┃ ┃ ┃ ┣ 📜TryNextPlugin.js
 ┃ ┃ ┃ ┣ 📜UnsafeCachePlugin.js
 ┃ ┃ ┃ ┗ 📜UseFilePlugin.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜types.d.ts
 ┃ ┣ 📂es-define-property
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂es-errors
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜eval.d.ts
 ┃ ┃ ┣ 📜eval.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜range.d.ts
 ┃ ┃ ┣ 📜range.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜ref.d.ts
 ┃ ┃ ┣ 📜ref.js
 ┃ ┃ ┣ 📜syntax.d.ts
 ┃ ┃ ┣ 📜syntax.js
 ┃ ┃ ┣ 📜tsconfig.json
 ┃ ┃ ┣ 📜type.d.ts
 ┃ ┃ ┣ 📜type.js
 ┃ ┃ ┣ 📜uri.d.ts
 ┃ ┃ ┗ 📜uri.js
 ┃ ┣ 📂es-object-atoms
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜isObject.d.ts
 ┃ ┃ ┣ 📜isObject.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜RequireObjectCoercible.d.ts
 ┃ ┃ ┣ 📜RequireObjectCoercible.js
 ┃ ┃ ┣ 📜ToObject.d.ts
 ┃ ┃ ┣ 📜ToObject.js
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂es-set-tostringtag
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂esbuild
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┗ 📜esbuild
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜main.d.ts
 ┃ ┃ ┃ ┗ 📜main.js
 ┃ ┃ ┣ 📜install.js
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂escalade
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜index.mjs
 ┃ ┃ ┣ 📂sync
 ┃ ┃ ┃ ┣ 📜index.d.mts
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜index.mjs
 ┃ ┃ ┣ 📜index.d.mts
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂fast-glob
 ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┗ 📂glob-parent
 ┃ ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂out
 ┃ ┃ ┃ ┣ 📂managers
 ┃ ┃ ┃ ┃ ┣ 📜tasks.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜tasks.js
 ┃ ┃ ┃ ┣ 📂providers
 ┃ ┃ ┃ ┃ ┣ 📂filters
 ┃ ┃ ┃ ┃ ┃ ┣ 📜deep.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜deep.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜entry.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜entry.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜error.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜error.js
 ┃ ┃ ┃ ┃ ┣ 📂matchers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜matcher.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜matcher.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜partial.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜partial.js
 ┃ ┃ ┃ ┃ ┣ 📂transformers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜entry.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜entry.js
 ┃ ┃ ┃ ┃ ┣ 📜async.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┣ 📜provider.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜provider.js
 ┃ ┃ ┃ ┃ ┣ 📜stream.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜stream.js
 ┃ ┃ ┃ ┃ ┣ 📜sync.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┃ ┣ 📂readers
 ┃ ┃ ┃ ┃ ┣ 📜async.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┣ 📜reader.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜reader.js
 ┃ ┃ ┃ ┃ ┣ 📜stream.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜stream.js
 ┃ ┃ ┃ ┃ ┣ 📜sync.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📂utils
 ┃ ┃ ┃ ┃ ┣ 📜array.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜array.js
 ┃ ┃ ┃ ┃ ┣ 📜errno.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜errno.js
 ┃ ┃ ┃ ┃ ┣ 📜fs.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜fs.js
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜path.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜path.js
 ┃ ┃ ┃ ┃ ┣ 📜pattern.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜pattern.js
 ┃ ┃ ┃ ┃ ┣ 📜stream.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜stream.js
 ┃ ┃ ┃ ┃ ┣ 📜string.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜string.js
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜settings.d.ts
 ┃ ┃ ┃ ┗ 📜settings.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂fastq
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┣ 📂workflows
 ┃ ┃ ┃ ┃ ┗ 📜ci.yml
 ┃ ┃ ┃ ┗ 📜dependabot.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┣ 📜example.ts
 ┃ ┃ ┃ ┣ 📜promise.js
 ┃ ┃ ┃ ┣ 📜test.js
 ┃ ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┃ ┣ 📜bench.js
 ┃ ┃ ┣ 📜example.js
 ┃ ┃ ┣ 📜example.mjs
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜queue.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┣ 📂fdir
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┣ 📜index.d.cts
 ┃ ┃ ┃ ┣ 📜index.d.mts
 ┃ ┃ ┃ ┗ 📜index.mjs
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂fill-range
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂follow-redirects
 ┃ ┃ ┣ 📜debug.js
 ┃ ┃ ┣ 📜http.js
 ┃ ┃ ┣ 📜https.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂foreground-child
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜all-signals.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜all-signals.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜all-signals.js
 ┃ ┃ ┃ ┃ ┣ 📜all-signals.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜proxy-signals.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜proxy-signals.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜proxy-signals.js
 ┃ ┃ ┃ ┃ ┣ 📜proxy-signals.js.map
 ┃ ┃ ┃ ┃ ┣ 📜watchdog.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜watchdog.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜watchdog.js
 ┃ ┃ ┃ ┃ ┗ 📜watchdog.js.map
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜all-signals.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜all-signals.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜all-signals.js
 ┃ ┃ ┃ ┃ ┣ 📜all-signals.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜proxy-signals.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜proxy-signals.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜proxy-signals.js
 ┃ ┃ ┃ ┃ ┣ 📜proxy-signals.js.map
 ┃ ┃ ┃ ┃ ┣ 📜watchdog.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜watchdog.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜watchdog.js
 ┃ ┃ ┃ ┃ ┗ 📜watchdog.js.map
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂form-data
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┃ ┣ 📜form_data.js
 ┃ ┃ ┃ ┗ 📜populate.js
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜License
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂fraction.js
 ┃ ┃ ┣ 📜bigfraction.js
 ┃ ┃ ┣ 📜fraction.cjs
 ┃ ┃ ┣ 📜fraction.d.ts
 ┃ ┃ ┣ 📜fraction.js
 ┃ ┃ ┣ 📜fraction.min.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂function-bind
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┣ 📜FUNDING.yml
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜implementation.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂get-caller-file
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂get-intrinsic
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜GetIntrinsic.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂get-proto
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜Object.getPrototypeOf.d.ts
 ┃ ┃ ┣ 📜Object.getPrototypeOf.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜Reflect.getPrototypeOf.d.ts
 ┃ ┃ ┣ 📜Reflect.getPrototypeOf.js
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂glob
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜glob.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜glob.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜glob.js
 ┃ ┃ ┃ ┃ ┣ 📜glob.js.map
 ┃ ┃ ┃ ┃ ┣ 📜has-magic.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜has-magic.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜has-magic.js
 ┃ ┃ ┃ ┃ ┣ 📜has-magic.js.map
 ┃ ┃ ┃ ┃ ┣ 📜ignore.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜ignore.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜ignore.js
 ┃ ┃ ┃ ┃ ┣ 📜ignore.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜pattern.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜pattern.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜pattern.js
 ┃ ┃ ┃ ┃ ┣ 📜pattern.js.map
 ┃ ┃ ┃ ┃ ┣ 📜processor.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜processor.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜processor.js
 ┃ ┃ ┃ ┃ ┣ 📜processor.js.map
 ┃ ┃ ┃ ┃ ┣ 📜walker.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜walker.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜walker.js
 ┃ ┃ ┃ ┃ ┗ 📜walker.js.map
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜bin.d.mts
 ┃ ┃ ┃ ┃ ┣ 📜bin.d.mts.map
 ┃ ┃ ┃ ┃ ┣ 📜bin.mjs
 ┃ ┃ ┃ ┃ ┣ 📜bin.mjs.map
 ┃ ┃ ┃ ┃ ┣ 📜glob.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜glob.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜glob.js
 ┃ ┃ ┃ ┃ ┣ 📜glob.js.map
 ┃ ┃ ┃ ┃ ┣ 📜has-magic.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜has-magic.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜has-magic.js
 ┃ ┃ ┃ ┃ ┣ 📜has-magic.js.map
 ┃ ┃ ┃ ┃ ┣ 📜ignore.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜ignore.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜ignore.js
 ┃ ┃ ┃ ┃ ┣ 📜ignore.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜pattern.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜pattern.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜pattern.js
 ┃ ┃ ┃ ┃ ┣ 📜pattern.js.map
 ┃ ┃ ┃ ┃ ┣ 📜processor.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜processor.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜processor.js
 ┃ ┃ ┃ ┃ ┣ 📜processor.js.map
 ┃ ┃ ┃ ┃ ┣ 📜walker.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜walker.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜walker.js
 ┃ ┃ ┃ ┃ ┗ 📜walker.js.map
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂glob-parent
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂gopd
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜gOPD.d.ts
 ┃ ┃ ┣ 📜gOPD.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂graceful-fs
 ┃ ┃ ┣ 📜clone.js
 ┃ ┃ ┣ 📜graceful-fs.js
 ┃ ┃ ┣ 📜legacy-streams.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜polyfills.js
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂has-flag
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂has-symbols
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┣ 📂shams
 ┃ ┃ ┃ ┃ ┣ 📜core-js.js
 ┃ ┃ ┃ ┃ ┗ 📜get-own-property-symbols.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜tests.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜shams.d.ts
 ┃ ┃ ┣ 📜shams.js
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂has-tostringtag
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┣ 📂shams
 ┃ ┃ ┃ ┃ ┣ 📜core-js.js
 ┃ ┃ ┃ ┃ ┗ 📜get-own-property-symbols.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜tests.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜shams.d.ts
 ┃ ┃ ┣ 📜shams.js
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂hasown
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂is-binary-path
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂is-core-module
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜core.json
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂is-extglob
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂is-fullwidth-code-point
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂is-glob
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂is-number
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂isexe
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜basic.js
 ┃ ┃ ┣ 📜.npmignore
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜mode.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜windows.js
 ┃ ┣ 📂jackspeak
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜parse-args-cjs.cjs.map
 ┃ ┃ ┃ ┃ ┣ 📜parse-args-cjs.d.cts.map
 ┃ ┃ ┃ ┃ ┣ 📜parse-args.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜parse-args.js
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜parse-args.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜parse-args.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜parse-args.js
 ┃ ┃ ┃ ┃ ┗ 📜parse-args.js.map
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂jiti
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜babel.cjs
 ┃ ┃ ┃ ┗ 📜jiti.cjs
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜jiti-cli.mjs
 ┃ ┃ ┃ ┣ 📜jiti-hooks.mjs
 ┃ ┃ ┃ ┣ 📜jiti-native.mjs
 ┃ ┃ ┃ ┣ 📜jiti-register.d.mts
 ┃ ┃ ┃ ┣ 📜jiti-register.mjs
 ┃ ┃ ┃ ┣ 📜jiti.cjs
 ┃ ┃ ┃ ┣ 📜jiti.d.cts
 ┃ ┃ ┃ ┣ 📜jiti.d.mts
 ┃ ┃ ┃ ┣ 📜jiti.mjs
 ┃ ┃ ┃ ┗ 📜types.d.ts
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂laravel-vite-plugin
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┗ 📜clean.js
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜dev-server-index.html
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📂inertia-helpers
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂lightningcss
 ┃ ┃ ┣ 📂node
 ┃ ┃ ┃ ┣ 📜ast.d.ts
 ┃ ┃ ┃ ┣ 📜ast.js.flow
 ┃ ┃ ┃ ┣ 📜browserslistToTargets.js
 ┃ ┃ ┃ ┣ 📜composeVisitors.js
 ┃ ┃ ┃ ┣ 📜flags.js
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜index.js.flow
 ┃ ┃ ┃ ┣ 📜index.mjs
 ┃ ┃ ┃ ┣ 📜targets.d.ts
 ┃ ┃ ┃ ┗ 📜targets.js.flow
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂lightningcss-win32-x64-msvc
 ┃ ┣ 📂lilconfig
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂lines-and-columns
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂lru-cache
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.min.js
 ┃ ┃ ┃ ┃ ┣ 📜index.min.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.min.js
 ┃ ┃ ┃ ┃ ┣ 📜index.min.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂magic-string
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜magic-string.cjs.d.ts
 ┃ ┃ ┃ ┣ 📜magic-string.cjs.js
 ┃ ┃ ┃ ┣ 📜magic-string.cjs.js.map
 ┃ ┃ ┃ ┣ 📜magic-string.es.d.mts
 ┃ ┃ ┃ ┣ 📜magic-string.es.mjs
 ┃ ┃ ┃ ┣ 📜magic-string.es.mjs.map
 ┃ ┃ ┃ ┣ 📜magic-string.umd.js
 ┃ ┃ ┃ ┗ 📜magic-string.umd.js.map
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂math-intrinsics
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂constants
 ┃ ┃ ┃ ┣ 📜maxArrayLength.d.ts
 ┃ ┃ ┃ ┣ 📜maxArrayLength.js
 ┃ ┃ ┃ ┣ 📜maxSafeInteger.d.ts
 ┃ ┃ ┃ ┣ 📜maxSafeInteger.js
 ┃ ┃ ┃ ┣ 📜maxValue.d.ts
 ┃ ┃ ┃ ┗ 📜maxValue.js
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜abs.d.ts
 ┃ ┃ ┣ 📜abs.js
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜floor.d.ts
 ┃ ┃ ┣ 📜floor.js
 ┃ ┃ ┣ 📜isFinite.d.ts
 ┃ ┃ ┣ 📜isFinite.js
 ┃ ┃ ┣ 📜isInteger.d.ts
 ┃ ┃ ┣ 📜isInteger.js
 ┃ ┃ ┣ 📜isNaN.d.ts
 ┃ ┃ ┣ 📜isNaN.js
 ┃ ┃ ┣ 📜isNegativeZero.d.ts
 ┃ ┃ ┣ 📜isNegativeZero.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜max.d.ts
 ┃ ┃ ┣ 📜max.js
 ┃ ┃ ┣ 📜min.d.ts
 ┃ ┃ ┣ 📜min.js
 ┃ ┃ ┣ 📜mod.d.ts
 ┃ ┃ ┣ 📜mod.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜pow.d.ts
 ┃ ┃ ┣ 📜pow.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜round.d.ts
 ┃ ┃ ┣ 📜round.js
 ┃ ┃ ┣ 📜sign.d.ts
 ┃ ┃ ┣ 📜sign.js
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂merge2
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂micromatch
 ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┗ 📂picomatch
 ┃ ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜picomatch.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂mime-db
 ┃ ┃ ┣ 📜db.json
 ┃ ┃ ┣ 📜HISTORY.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂mime-types
 ┃ ┃ ┣ 📜HISTORY.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂mini-svg-data-uri
 ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜index.test-d.ts
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜shorter-css-color-names.js
 ┃ ┣ 📂minimatch
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜assert-valid-pattern.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜assert-valid-pattern.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜assert-valid-pattern.js
 ┃ ┃ ┃ ┃ ┣ 📜assert-valid-pattern.js.map
 ┃ ┃ ┃ ┃ ┣ 📜ast.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜ast.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜ast.js
 ┃ ┃ ┃ ┃ ┣ 📜ast.js.map
 ┃ ┃ ┃ ┃ ┣ 📜brace-expressions.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜brace-expressions.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜brace-expressions.js
 ┃ ┃ ┃ ┃ ┣ 📜brace-expressions.js.map
 ┃ ┃ ┃ ┃ ┣ 📜escape.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜escape.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜escape.js
 ┃ ┃ ┃ ┃ ┣ 📜escape.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜unescape.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜unescape.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜unescape.js
 ┃ ┃ ┃ ┃ ┗ 📜unescape.js.map
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜assert-valid-pattern.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜assert-valid-pattern.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜assert-valid-pattern.js
 ┃ ┃ ┃ ┃ ┣ 📜assert-valid-pattern.js.map
 ┃ ┃ ┃ ┃ ┣ 📜ast.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜ast.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜ast.js
 ┃ ┃ ┃ ┃ ┣ 📜ast.js.map
 ┃ ┃ ┃ ┃ ┣ 📜brace-expressions.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜brace-expressions.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜brace-expressions.js
 ┃ ┃ ┃ ┃ ┣ 📜brace-expressions.js.map
 ┃ ┃ ┃ ┃ ┣ 📜escape.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜escape.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜escape.js
 ┃ ┃ ┃ ┃ ┣ 📜escape.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜unescape.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜unescape.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜unescape.js
 ┃ ┃ ┃ ┃ ┗ 📜unescape.js.map
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂minipass
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂minizlib
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜constants.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜constants.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┃ ┣ 📜constants.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜constants.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜constants.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┃ ┣ 📜constants.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂mz
 ┃ ┃ ┣ 📜child_process.js
 ┃ ┃ ┣ 📜crypto.js
 ┃ ┃ ┣ 📜dns.js
 ┃ ┃ ┣ 📜fs.js
 ┃ ┃ ┣ 📜HISTORY.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜readline.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜zlib.js
 ┃ ┣ 📂nanoid
 ┃ ┃ ┣ 📂async
 ┃ ┃ ┃ ┣ 📜index.browser.cjs
 ┃ ┃ ┃ ┣ 📜index.browser.js
 ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜index.native.js
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┗ 📜nanoid.cjs
 ┃ ┃ ┣ 📂non-secure
 ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📂url-alphabet
 ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜index.browser.cjs
 ┃ ┃ ┣ 📜index.browser.js
 ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┣ 📜index.d.cts
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜nanoid.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂node-releases
 ┃ ┃ ┣ 📂data
 ┃ ┃ ┃ ┣ 📂processed
 ┃ ┃ ┃ ┃ ┗ 📜envs.json
 ┃ ┃ ┃ ┗ 📂release-schedule
 ┃ ┃ ┃ ┃ ┗ 📜release-schedule.json
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂normalize-path
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂normalize-range
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂object-assign
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂object-hash
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┗ 📜object_hash.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.markdown
 ┃ ┣ 📂package-json-from-dist
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂path-key
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂path-parse
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂path-scurry
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂picocolors
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜picocolors.browser.js
 ┃ ┃ ┣ 📜picocolors.d.ts
 ┃ ┃ ┣ 📜picocolors.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜types.d.ts
 ┃ ┣ 📂picomatch
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┣ 📜picomatch.js
 ┃ ┃ ┃ ┣ 📜scan.js
 ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜posix.js
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂pify
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂pirates
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂postcss
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜at-rule.d.ts
 ┃ ┃ ┃ ┣ 📜at-rule.js
 ┃ ┃ ┃ ┣ 📜comment.d.ts
 ┃ ┃ ┃ ┣ 📜comment.js
 ┃ ┃ ┃ ┣ 📜container.d.ts
 ┃ ┃ ┃ ┣ 📜container.js
 ┃ ┃ ┃ ┣ 📜css-syntax-error.d.ts
 ┃ ┃ ┃ ┣ 📜css-syntax-error.js
 ┃ ┃ ┃ ┣ 📜declaration.d.ts
 ┃ ┃ ┃ ┣ 📜declaration.js
 ┃ ┃ ┃ ┣ 📜document.d.ts
 ┃ ┃ ┃ ┣ 📜document.js
 ┃ ┃ ┃ ┣ 📜fromJSON.d.ts
 ┃ ┃ ┃ ┣ 📜fromJSON.js
 ┃ ┃ ┃ ┣ 📜input.d.ts
 ┃ ┃ ┃ ┣ 📜input.js
 ┃ ┃ ┃ ┣ 📜lazy-result.d.ts
 ┃ ┃ ┃ ┣ 📜lazy-result.js
 ┃ ┃ ┃ ┣ 📜list.d.ts
 ┃ ┃ ┃ ┣ 📜list.js
 ┃ ┃ ┃ ┣ 📜map-generator.js
 ┃ ┃ ┃ ┣ 📜no-work-result.d.ts
 ┃ ┃ ┃ ┣ 📜no-work-result.js
 ┃ ┃ ┃ ┣ 📜node.d.ts
 ┃ ┃ ┃ ┣ 📜node.js
 ┃ ┃ ┃ ┣ 📜parse.d.ts
 ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┣ 📜parser.js
 ┃ ┃ ┃ ┣ 📜postcss.d.mts
 ┃ ┃ ┃ ┣ 📜postcss.d.ts
 ┃ ┃ ┃ ┣ 📜postcss.js
 ┃ ┃ ┃ ┣ 📜postcss.mjs
 ┃ ┃ ┃ ┣ 📜previous-map.d.ts
 ┃ ┃ ┃ ┣ 📜previous-map.js
 ┃ ┃ ┃ ┣ 📜processor.d.ts
 ┃ ┃ ┃ ┣ 📜processor.js
 ┃ ┃ ┃ ┣ 📜result.d.ts
 ┃ ┃ ┃ ┣ 📜result.js
 ┃ ┃ ┃ ┣ 📜root.d.ts
 ┃ ┃ ┃ ┣ 📜root.js
 ┃ ┃ ┃ ┣ 📜rule.d.ts
 ┃ ┃ ┃ ┣ 📜rule.js
 ┃ ┃ ┃ ┣ 📜stringifier.d.ts
 ┃ ┃ ┃ ┣ 📜stringifier.js
 ┃ ┃ ┃ ┣ 📜stringify.d.ts
 ┃ ┃ ┃ ┣ 📜stringify.js
 ┃ ┃ ┃ ┣ 📜symbols.js
 ┃ ┃ ┃ ┣ 📜terminal-highlight.js
 ┃ ┃ ┃ ┣ 📜tokenize.js
 ┃ ┃ ┃ ┣ 📜warn-once.js
 ┃ ┃ ┃ ┣ 📜warning.d.ts
 ┃ ┃ ┃ ┗ 📜warning.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂postcss-import
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜assign-layer-names.js
 ┃ ┃ ┃ ┣ 📜data-url.js
 ┃ ┃ ┃ ┣ 📜join-layer.js
 ┃ ┃ ┃ ┣ 📜join-media.js
 ┃ ┃ ┃ ┣ 📜load-content.js
 ┃ ┃ ┃ ┣ 📜parse-statements.js
 ┃ ┃ ┃ ┣ 📜process-content.js
 ┃ ┃ ┃ ┗ 📜resolve-id.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂postcss-js
 ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜index.mjs
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜objectifier.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜parser.js
 ┃ ┃ ┣ 📜process-result.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜sync.js
 ┃ ┣ 📂postcss-load-config
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜options.js
 ┃ ┃ ┃ ┣ 📜plugins.js
 ┃ ┃ ┃ ┗ 📜req.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂postcss-nested
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂postcss-selector-parser
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂selectors
 ┃ ┃ ┃ ┃ ┣ 📜attribute.js
 ┃ ┃ ┃ ┃ ┣ 📜className.js
 ┃ ┃ ┃ ┃ ┣ 📜combinator.js
 ┃ ┃ ┃ ┃ ┣ 📜comment.js
 ┃ ┃ ┃ ┃ ┣ 📜constructors.js
 ┃ ┃ ┃ ┃ ┣ 📜container.js
 ┃ ┃ ┃ ┃ ┣ 📜guards.js
 ┃ ┃ ┃ ┃ ┣ 📜id.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜namespace.js
 ┃ ┃ ┃ ┃ ┣ 📜nesting.js
 ┃ ┃ ┃ ┃ ┣ 📜node.js
 ┃ ┃ ┃ ┃ ┣ 📜pseudo.js
 ┃ ┃ ┃ ┃ ┣ 📜root.js
 ┃ ┃ ┃ ┃ ┣ 📜selector.js
 ┃ ┃ ┃ ┃ ┣ 📜string.js
 ┃ ┃ ┃ ┃ ┣ 📜tag.js
 ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┗ 📜universal.js
 ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┣ 📜ensureObject.js
 ┃ ┃ ┃ ┃ ┣ 📜getProp.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜stripComments.js
 ┃ ┃ ┃ ┃ ┗ 📜unesc.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜parser.js
 ┃ ┃ ┃ ┣ 📜processor.js
 ┃ ┃ ┃ ┣ 📜sortAscending.js
 ┃ ┃ ┃ ┣ 📜tokenize.js
 ┃ ┃ ┃ ┗ 📜tokenTypes.js
 ┃ ┃ ┣ 📜API.md
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜LICENSE-MIT
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜postcss-selector-parser.d.ts
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂postcss-value-parser
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┣ 📜stringify.js
 ┃ ┃ ┃ ┣ 📜unit.js
 ┃ ┃ ┃ ┗ 📜walk.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂proxy-from-env
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.travis.yml
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜test.js
 ┃ ┣ 📂queue-microtask
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂read-cache
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂readdirp
 ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┗ 📂picomatch
 ┃ ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜picomatch.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂require-directory
 ┃ ┃ ┣ 📜.jshintrc
 ┃ ┃ ┣ 📜.npmignore
 ┃ ┃ ┣ 📜.travis.yml
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.markdown
 ┃ ┣ 📂resolve
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┗ 📜resolve
 ┃ ┃ ┣ 📂example
 ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┣ 📜caller.js
 ┃ ┃ ┃ ┣ 📜core.js
 ┃ ┃ ┃ ┣ 📜core.json
 ┃ ┃ ┃ ┣ 📜homedir.js
 ┃ ┃ ┃ ┣ 📜is-core.js
 ┃ ┃ ┃ ┣ 📜node-modules-paths.js
 ┃ ┃ ┃ ┣ 📜normalize-options.js
 ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┣ 📂dotdot
 ┃ ┃ ┃ ┃ ┣ 📂abc
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📂module_dir
 ┃ ┃ ┃ ┃ ┣ 📂xmodules
 ┃ ┃ ┃ ┃ ┃ ┗ 📂aaa
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📂ymodules
 ┃ ┃ ┃ ┃ ┃ ┗ 📂aaa
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📂zmodules
 ┃ ┃ ┃ ┃ ┃ ┗ 📂bbb
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜main.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┣ 📂node_path
 ┃ ┃ ┃ ┃ ┣ 📂x
 ┃ ┃ ┃ ┃ ┃ ┣ 📂aaa
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📂ccc
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📂y
 ┃ ┃ ┃ ┃ ┃ ┣ 📂bbb
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📂ccc
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📂pathfilter
 ┃ ┃ ┃ ┃ ┗ 📂deep_ref
 ┃ ┃ ┃ ┃ ┃ ┗ 📜main.js
 ┃ ┃ ┃ ┣ 📂precedence
 ┃ ┃ ┃ ┃ ┣ 📂aaa
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜main.js
 ┃ ┃ ┃ ┃ ┣ 📂bbb
 ┃ ┃ ┃ ┃ ┃ ┗ 📜main.js
 ┃ ┃ ┃ ┃ ┣ 📜aaa.js
 ┃ ┃ ┃ ┃ ┗ 📜bbb.js
 ┃ ┃ ┃ ┣ 📂resolver
 ┃ ┃ ┃ ┃ ┣ 📂baz
 ┃ ┃ ┃ ┃ ┃ ┣ 📜doom.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜quux.js
 ┃ ┃ ┃ ┃ ┣ 📂browser_field
 ┃ ┃ ┃ ┃ ┃ ┣ 📜a.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜b.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📂dot_main
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📂dot_slash_main
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📂false_main
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📂incorrect_main
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📂invalid_main
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📂multirepo
 ┃ ┃ ┃ ┃ ┃ ┣ 📂packages
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂package-a
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂package-b
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lerna.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📂nested_symlinks
 ┃ ┃ ┃ ┃ ┃ ┗ 📂mylib
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜sync.js
 ┃ ┃ ┃ ┃ ┣ 📂other_path
 ┃ ┃ ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜other-lib.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜root.js
 ┃ ┃ ┃ ┃ ┣ 📂quux
 ┃ ┃ ┃ ┃ ┃ ┗ 📂foo
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📂same_names
 ┃ ┃ ┃ ┃ ┃ ┣ 📂foo
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜foo.js
 ┃ ┃ ┃ ┃ ┣ 📂symlinked
 ┃ ┃ ┃ ┃ ┃ ┣ 📂package
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bar.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📂_
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜foo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂symlink_target
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜.gitkeep
 ┃ ┃ ┃ ┃ ┣ 📂without_basedir
 ┃ ┃ ┃ ┃ ┃ ┗ 📜main.js
 ┃ ┃ ┃ ┃ ┣ 📜cup.coffee
 ┃ ┃ ┃ ┃ ┣ 📜foo.js
 ┃ ┃ ┃ ┃ ┣ 📜mug.coffee
 ┃ ┃ ┃ ┃ ┗ 📜mug.js
 ┃ ┃ ┃ ┣ 📂shadowed_core
 ┃ ┃ ┃ ┃ ┗ 📂node_modules
 ┃ ┃ ┃ ┃ ┃ ┗ 📂util
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📜core.js
 ┃ ┃ ┃ ┣ 📜dotdot.js
 ┃ ┃ ┃ ┣ 📜faulty_basedir.js
 ┃ ┃ ┃ ┣ 📜filter.js
 ┃ ┃ ┃ ┣ 📜filter_sync.js
 ┃ ┃ ┃ ┣ 📜home_paths.js
 ┃ ┃ ┃ ┣ 📜home_paths_sync.js
 ┃ ┃ ┃ ┣ 📜mock.js
 ┃ ┃ ┃ ┣ 📜mock_sync.js
 ┃ ┃ ┃ ┣ 📜module_dir.js
 ┃ ┃ ┃ ┣ 📜node-modules-paths.js
 ┃ ┃ ┃ ┣ 📜node_path.js
 ┃ ┃ ┃ ┣ 📜nonstring.js
 ┃ ┃ ┃ ┣ 📜pathfilter.js
 ┃ ┃ ┃ ┣ 📜precedence.js
 ┃ ┃ ┃ ┣ 📜resolver.js
 ┃ ┃ ┃ ┣ 📜resolver_sync.js
 ┃ ┃ ┃ ┣ 📜shadowed_core.js
 ┃ ┃ ┃ ┣ 📜subdirs.js
 ┃ ┃ ┃ ┗ 📜symlinks.js
 ┃ ┃ ┣ 📜.editorconfig
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜readme.markdown
 ┃ ┃ ┣ 📜SECURITY.md
 ┃ ┃ ┗ 📜sync.js
 ┃ ┣ 📂reusify
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┣ 📂workflows
 ┃ ┃ ┃ ┃ ┗ 📜ci.yml
 ┃ ┃ ┃ ┗ 📜dependabot.yml
 ┃ ┃ ┣ 📂benchmarks
 ┃ ┃ ┃ ┣ 📜createNoCodeFunction.js
 ┃ ┃ ┃ ┣ 📜fib.js
 ┃ ┃ ┃ ┗ 📜reuseNoCodeFunction.js
 ┃ ┃ ┣ 📜eslint.config.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜reusify.d.ts
 ┃ ┃ ┣ 📜reusify.js
 ┃ ┃ ┣ 📜SECURITY.md
 ┃ ┃ ┣ 📜test.js
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂rollup
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┗ 📜rollup
 ┃ ┃ ┃ ┣ 📂es
 ┃ ┃ ┃ ┃ ┣ 📂shared
 ┃ ┃ ┃ ┃ ┃ ┣ 📜node-entry.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜parseAst.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜watch.js
 ┃ ┃ ┃ ┃ ┣ 📜getLogFilter.js
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜parseAst.js
 ┃ ┃ ┃ ┃ ┗ 📜rollup.js
 ┃ ┃ ┃ ┣ 📂shared
 ┃ ┃ ┃ ┃ ┣ 📜fsevents-importer.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜loadConfigFile.js
 ┃ ┃ ┃ ┃ ┣ 📜parseAst.js
 ┃ ┃ ┃ ┃ ┣ 📜rollup.js
 ┃ ┃ ┃ ┃ ┣ 📜watch-cli.js
 ┃ ┃ ┃ ┃ ┗ 📜watch.js
 ┃ ┃ ┃ ┣ 📜getLogFilter.d.ts
 ┃ ┃ ┃ ┣ 📜getLogFilter.js
 ┃ ┃ ┃ ┣ 📜loadConfigFile.d.ts
 ┃ ┃ ┃ ┣ 📜loadConfigFile.js
 ┃ ┃ ┃ ┣ 📜native.js
 ┃ ┃ ┃ ┣ 📜parseAst.d.ts
 ┃ ┃ ┃ ┣ 📜parseAst.js
 ┃ ┃ ┃ ┣ 📜rollup.d.ts
 ┃ ┃ ┃ ┗ 📜rollup.js
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂run-parallel
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂rxjs
 ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂bundles
 ┃ ┃ ┃ ┃ ┣ 📜rxjs.umd.js
 ┃ ┃ ┃ ┃ ┣ 📜rxjs.umd.js.map
 ┃ ┃ ┃ ┃ ┣ 📜rxjs.umd.min.js
 ┃ ┃ ┃ ┃ ┗ 📜rxjs.umd.min.js.map
 ┃ ┃ ┃ ┣ 📂cjs
 ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂fetch
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂internal
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜types.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂observable
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂dom
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WebSocketSubject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WebSocketSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜from.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜from.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜never.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜never.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜of.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜of.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜range.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜range.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜using.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜using.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zip.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜count.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜count.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜every.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜every.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜find.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜find.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜first.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜first.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜last.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜last.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜map.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜map.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜max.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜max.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜min.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜min.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜share.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜share.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜single.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜single.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜take.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜take.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜window.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜window.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zipWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂scheduled
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleReadableStreamLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜scheduleReadableStreamLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂scheduler
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜VirtualTimeScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VirtualTimeScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂symbol
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜observable.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜args.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜args.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜not.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜not.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜workarounds.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜workarounds.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜config.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜config.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Observable.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Observable.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scheduler.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscription.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscription.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜types.js.map
 ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂webSocket
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┣ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂fetch
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂internal
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜types.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂observable
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂dom
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WebSocketSubject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WebSocketSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜from.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜from.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜never.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜never.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜of.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜of.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜range.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜range.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜using.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜using.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zip.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜count.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜count.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜every.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜every.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜find.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜find.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜first.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜first.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜last.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜last.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜map.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜map.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜max.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜max.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜min.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜min.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜share.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜share.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜single.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜single.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜take.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜take.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜window.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜window.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zipWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂scheduled
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleReadableStreamLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜scheduleReadableStreamLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂scheduler
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜VirtualTimeScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VirtualTimeScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂symbol
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜observable.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜args.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜args.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜not.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜not.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜workarounds.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜workarounds.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜config.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜config.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Observable.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Observable.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scheduler.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscription.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscription.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜umd.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜umd.js.map
 ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂webSocket
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┣ 📂esm5
 ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂fetch
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂internal
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜types.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂observable
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂dom
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WebSocketSubject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WebSocketSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜from.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜from.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜never.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜never.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜of.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜of.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜range.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜range.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜using.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜using.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zip.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜count.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜count.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜every.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜every.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜find.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜find.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜first.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜first.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜last.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜last.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜map.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜map.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜max.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜max.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜min.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜min.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜share.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜share.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜single.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜single.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜take.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜take.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜window.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜window.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipWith.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zipWith.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂scheduled
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleReadableStreamLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜scheduleReadableStreamLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂scheduler
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜VirtualTimeScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VirtualTimeScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂symbol
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜observable.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜args.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜args.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜not.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜not.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.js.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜workarounds.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜workarounds.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜config.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜config.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Observable.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Observable.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scheduler.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scheduler.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subject.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subject.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscription.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscription.js.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜types.js.map
 ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📂webSocket
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js.map
 ┃ ┃ ┃ ┗ 📂types
 ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📂fetch
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📂internal
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜types.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜types.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂observable
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂dom
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WebSocketSubject.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WebSocketSubject.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜from.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜from.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜never.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜never.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜of.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜of.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜range.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜range.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜using.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜using.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zip.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜count.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜count.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜every.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜every.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜find.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜find.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜first.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜first.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜last.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜last.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜map.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜map.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜max.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜max.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜min.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜min.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜race.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜share.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜share.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜single.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜single.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜take.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜take.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜window.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜window.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zipWith.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zipWith.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂scheduled
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleReadableStreamLike.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜scheduleReadableStreamLike.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂scheduler
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜async.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜VirtualTimeScheduler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VirtualTimeScheduler.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂symbol
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜observable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestScheduler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestScheduler.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜args.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜args.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜not.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜not.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜workarounds.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜workarounds.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜config.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜config.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Observable.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Observable.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scheduler.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scheduler.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subject.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subject.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscription.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscription.d.ts.map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜types.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜types.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📂webSocket
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜index.d.ts.map
 ┃ ┃ ┣ 📂fetch
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┃ ┃ ┣ 📂fetch
 ┃ ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┃ ┃ ┣ 📂internal
 ┃ ┃ ┃ ┃ ┣ 📂ajax
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ajax.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AjaxResponse.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜errors.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getXHRResponse.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜types.ts
 ┃ ┃ ┃ ┃ ┣ 📂observable
 ┃ ┃ ┃ ┃ ┃ ┣ 📂dom
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrames.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fetch.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜webSocket.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WebSocketSubject.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallback.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜bindCallbackInternals.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜bindNodeCallback.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜connectable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectableObservable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜defer.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜empty.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜forkJoin.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜from.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEvent.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜fromEventPattern.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜fromSubscribable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜generate.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜iif.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜innerFrom.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜interval.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜never.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜of.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNext.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜pairs.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜race.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜range.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜throwError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜timer.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜using.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜zip.ts
 ┃ ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┃ ┣ 📜audit.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜auditTime.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜buffer.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferCount.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferTime.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferToggle.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜bufferWhen.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜catchError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜combineAll.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatest.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestAll.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜combineLatestWith.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜concat.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜concatAll.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMap.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜concatMapTo.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜concatWith.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜connect.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜count.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜debounce.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜debounceTime.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜defaultIfEmpty.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜delay.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜delayWhen.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dematerialize.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜distinct.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilChanged.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜distinctUntilKeyChanged.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜elementAt.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜endWith.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜every.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaust.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustAll.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜exhaustMap.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expand.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜filter.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜finalize.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜find.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜findIndex.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜first.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜flatMap.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜groupBy.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ignoreElements.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isEmpty.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜joinAllInternals.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜last.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜map.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mapTo.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜materialize.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜max.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜merge.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeAll.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeInternals.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMap.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeMapTo.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeScan.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mergeWith.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜min.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜multicast.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜observeOn.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜onErrorResumeNextWith.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatorSubscriber.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜pairwise.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜partition.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜pluck.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜publish.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜publishBehavior.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜publishLast.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜publishReplay.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜race.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜raceWith.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜reduce.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜refCount.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜repeat.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜repeatWhen.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜retry.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜retryWhen.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜sample.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜sampleTime.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scanInternals.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜sequenceEqual.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜share.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜shareReplay.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜single.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜skip.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜skipLast.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜skipUntil.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜skipWhile.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜startWith.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeOn.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜switchAll.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMap.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜switchMapTo.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜switchScan.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜take.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜takeLast.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜takeUntil.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜takeWhile.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜tap.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜throttle.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜throttleTime.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜throwIfEmpty.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜timeInterval.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜timeout.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutWith.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜timestamp.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜toArray.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜window.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜windowCount.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜windowTime.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜windowToggle.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜windowWhen.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜withLatestFrom.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜zip.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜zipAll.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜zipWith.ts
 ┃ ┃ ┃ ┃ ┣ 📂scheduled
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleArray.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleAsyncIterable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduled.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleIterable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scheduleObservable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜schedulePromise.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜scheduleReadableStreamLike.ts
 ┃ ┃ ┃ ┃ ┣ 📂scheduler
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrame.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameAction.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜animationFrameProvider.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnimationFrameScheduler.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜asap.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapAction.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsapScheduler.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜async.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncAction.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AsyncScheduler.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dateTimestampProvider.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜immediateProvider.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜intervalProvider.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜performanceTimestampProvider.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜queue.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueAction.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueScheduler.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜timeoutProvider.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜timerHandle.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VirtualTimeScheduler.ts
 ┃ ┃ ┃ ┃ ┣ 📂symbol
 ┃ ┃ ┃ ┃ ┃ ┣ 📜iterator.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜observable.ts
 ┃ ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ColdObservable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HotObservable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLog.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriptionLoggable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMessage.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestScheduler.ts
 ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┣ 📜applyMixins.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜args.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜argsArgArrayOrObject.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜argsOrArgArray.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentOutOfRangeError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜arrRemove.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜createErrorClass.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜createObject.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜errorContext.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜executeSchedule.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜identity.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Immediate.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isArrayLike.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncIterable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isDate.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isFunction.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isInteropObservable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isIterable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isObservable.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isPromise.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isReadableStreamLike.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isScheduler.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lift.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mapOneOrManyArgs.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜noop.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜not.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotFoundError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectUnsubscribedError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜pipe.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜reportUnhandledError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SequenceError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜subscribeToArray.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜throwUnobservableError.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsubscriptionError.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜workarounds.ts
 ┃ ┃ ┃ ┃ ┣ 📜AnyCatcher.ts
 ┃ ┃ ┃ ┃ ┣ 📜AsyncSubject.ts
 ┃ ┃ ┃ ┃ ┣ 📜BehaviorSubject.ts
 ┃ ┃ ┃ ┃ ┣ 📜config.ts
 ┃ ┃ ┃ ┃ ┣ 📜firstValueFrom.ts
 ┃ ┃ ┃ ┃ ┣ 📜lastValueFrom.ts
 ┃ ┃ ┃ ┃ ┣ 📜Notification.ts
 ┃ ┃ ┃ ┃ ┣ 📜NotificationFactories.ts
 ┃ ┃ ┃ ┃ ┣ 📜Observable.ts
 ┃ ┃ ┃ ┃ ┣ 📜Operator.ts
 ┃ ┃ ┃ ┃ ┣ 📜ReplaySubject.ts
 ┃ ┃ ┃ ┃ ┣ 📜Scheduler.ts
 ┃ ┃ ┃ ┃ ┣ 📜Subject.ts
 ┃ ┃ ┃ ┃ ┣ 📜Subscriber.ts
 ┃ ┃ ┃ ┃ ┣ 📜Subscription.ts
 ┃ ┃ ┃ ┃ ┣ 📜types.ts
 ┃ ┃ ┃ ┃ ┗ 📜umd.ts
 ┃ ┃ ┃ ┣ 📂operators
 ┃ ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┃ ┃ ┣ 📂webSocket
 ┃ ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┃ ┃ ┣ 📜index.ts
 ┃ ┃ ┃ ┣ 📜Rx.global.js
 ┃ ┃ ┃ ┣ 📜tsconfig.base.json
 ┃ ┃ ┃ ┣ 📜tsconfig.cjs.json
 ┃ ┃ ┃ ┣ 📜tsconfig.cjs.spec.json
 ┃ ┃ ┃ ┣ 📜tsconfig.esm.json
 ┃ ┃ ┃ ┣ 📜tsconfig.esm5.json
 ┃ ┃ ┃ ┣ 📜tsconfig.esm5.rollup.json
 ┃ ┃ ┃ ┣ 📜tsconfig.types.json
 ┃ ┃ ┃ ┗ 📜tsconfig.types.spec.json
 ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📂webSocket
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜CODE_OF_CONDUCT.md
 ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┣ 📂shebang-command
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂shebang-regex
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂shell-quote
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┣ 📜comment.js
 ┃ ┃ ┃ ┣ 📜env.js
 ┃ ┃ ┃ ┣ 📜env_fn.js
 ┃ ┃ ┃ ┣ 📜op.js
 ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┣ 📜quote.js
 ┃ ┃ ┃ ┗ 📜set.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┣ 📜print.py
 ┃ ┃ ┣ 📜quote.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜security.md
 ┃ ┣ 📂signal-exit
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂cjs
 ┃ ┃ ┃ ┃ ┣ 📜browser.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜browser.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┃ ┃ ┣ 📜browser.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜signals.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜signals.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜signals.js
 ┃ ┃ ┃ ┃ ┗ 📜signals.js.map
 ┃ ┃ ┃ ┗ 📂mjs
 ┃ ┃ ┃ ┃ ┣ 📜browser.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜browser.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┃ ┃ ┣ 📜browser.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜signals.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜signals.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜signals.js
 ┃ ┃ ┃ ┃ ┗ 📜signals.js.map
 ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂source-map-js
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜array-set.js
 ┃ ┃ ┃ ┣ 📜base64-vlq.js
 ┃ ┃ ┃ ┣ 📜base64.js
 ┃ ┃ ┃ ┣ 📜binary-search.js
 ┃ ┃ ┃ ┣ 📜mapping-list.js
 ┃ ┃ ┃ ┣ 📜quick-sort.js
 ┃ ┃ ┃ ┣ 📜source-map-consumer.d.ts
 ┃ ┃ ┃ ┣ 📜source-map-consumer.js
 ┃ ┃ ┃ ┣ 📜source-map-generator.d.ts
 ┃ ┃ ┃ ┣ 📜source-map-generator.js
 ┃ ┃ ┃ ┣ 📜source-node.d.ts
 ┃ ┃ ┃ ┣ 📜source-node.js
 ┃ ┃ ┃ ┗ 📜util.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜source-map.d.ts
 ┃ ┃ ┗ 📜source-map.js
 ┃ ┣ 📂string-width
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂string-width-cjs
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂strip-ansi
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂strip-ansi-cjs
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂sucrase
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┣ 📜sucrase
 ┃ ┃ ┃ ┗ 📜sucrase-node
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📂parser
 ┃ ┃ ┃ ┃ ┃ ┣ 📂plugins
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜xhtml.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flow.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜typescript.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📂tokenizer
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜keywords.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜readWord.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜readWordTree.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜state.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📂traverser
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜base.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expression.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lval.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜statement.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜util.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜charcodes.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identifier.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜whitespace.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📂transformers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CJSImportTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ESMImportTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FlowTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜JestHoistTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜JSXTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NumericSeparatorTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OptionalCatchBindingTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OptionalChainingNullishTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReactDisplayNameTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReactHotLoaderTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RootTransformer.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Transformer.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TypeScriptTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┣ 📜elideImportEquals.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜formatTokens.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getClassInfo.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getDeclarationInfo.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getIdentifierNames.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getImportExportSpecifierInfo.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getJSXPragmaInfo.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getNonTypeIdentifiers.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getTSImportedNames.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncOperation.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isExportFrom.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isIdentifier.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜removeMaybeImportAttributes.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜shouldElideDefaultExport.js
 ┃ ┃ ┃ ┃ ┣ 📜CJSImportProcessor.js
 ┃ ┃ ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┃ ┃ ┣ 📜computeSourceMap.js
 ┃ ┃ ┃ ┃ ┣ 📜HelperManager.js
 ┃ ┃ ┃ ┃ ┣ 📜identifyShadowedGlobals.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜NameManager.js
 ┃ ┃ ┃ ┃ ┣ 📜Options-gen-types.js
 ┃ ┃ ┃ ┃ ┣ 📜Options.js
 ┃ ┃ ┃ ┃ ┣ 📜register.js
 ┃ ┃ ┃ ┃ ┗ 📜TokenProcessor.js
 ┃ ┃ ┃ ┣ 📂parser
 ┃ ┃ ┃ ┃ ┣ 📂plugins
 ┃ ┃ ┃ ┃ ┃ ┣ 📂jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜xhtml.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜flow.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜typescript.js
 ┃ ┃ ┃ ┃ ┣ 📂tokenizer
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜keywords.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜readWord.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜readWordTree.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜state.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜types.js
 ┃ ┃ ┃ ┃ ┣ 📂traverser
 ┃ ┃ ┃ ┃ ┃ ┣ 📜base.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expression.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lval.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜statement.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜util.js
 ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┣ 📜charcodes.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜identifier.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜whitespace.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📂transformers
 ┃ ┃ ┃ ┃ ┣ 📜CJSImportTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜ESMImportTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜FlowTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜JestHoistTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜JSXTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜NumericSeparatorTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜OptionalCatchBindingTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜OptionalChainingNullishTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜ReactDisplayNameTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜ReactHotLoaderTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜RootTransformer.js
 ┃ ┃ ┃ ┃ ┣ 📜Transformer.js
 ┃ ┃ ┃ ┃ ┗ 📜TypeScriptTransformer.js
 ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┣ 📂parser
 ┃ ┃ ┃ ┃ ┃ ┣ 📂plugins
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜xhtml.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜flow.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜types.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜typescript.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📂tokenizer
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜keywords.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜readWord.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜readWordTree.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜state.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜types.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📂traverser
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜base.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜expression.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lval.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜statement.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜util.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜charcodes.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜identifier.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜whitespace.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📂transformers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CJSImportTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ESMImportTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FlowTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜JestHoistTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜JSXTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NumericSeparatorTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OptionalCatchBindingTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OptionalChainingNullishTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReactDisplayNameTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReactHotLoaderTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RootTransformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Transformer.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TypeScriptTransformer.d.ts
 ┃ ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┃ ┣ 📜elideImportEquals.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜formatTokens.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getClassInfo.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getDeclarationInfo.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getIdentifierNames.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getImportExportSpecifierInfo.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getJSXPragmaInfo.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getNonTypeIdentifiers.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜getTSImportedNames.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isAsyncOperation.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isExportFrom.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜isIdentifier.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜removeMaybeImportAttributes.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜shouldElideDefaultExport.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜CJSImportProcessor.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜cli.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜computeSourceMap.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜HelperManager.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜identifyShadowedGlobals.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜NameManager.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜Options-gen-types.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜Options.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜register.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜TokenProcessor.d.ts
 ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┣ 📜elideImportEquals.js
 ┃ ┃ ┃ ┃ ┣ 📜formatTokens.js
 ┃ ┃ ┃ ┃ ┣ 📜getClassInfo.js
 ┃ ┃ ┃ ┃ ┣ 📜getDeclarationInfo.js
 ┃ ┃ ┃ ┃ ┣ 📜getIdentifierNames.js
 ┃ ┃ ┃ ┃ ┣ 📜getImportExportSpecifierInfo.js
 ┃ ┃ ┃ ┃ ┣ 📜getJSXPragmaInfo.js
 ┃ ┃ ┃ ┃ ┣ 📜getNonTypeIdentifiers.js
 ┃ ┃ ┃ ┃ ┣ 📜getTSImportedNames.js
 ┃ ┃ ┃ ┃ ┣ 📜isAsyncOperation.js
 ┃ ┃ ┃ ┃ ┣ 📜isExportFrom.js
 ┃ ┃ ┃ ┃ ┣ 📜isIdentifier.js
 ┃ ┃ ┃ ┃ ┣ 📜removeMaybeImportAttributes.js
 ┃ ┃ ┃ ┃ ┗ 📜shouldElideDefaultExport.js
 ┃ ┃ ┃ ┣ 📜CJSImportProcessor.js
 ┃ ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┃ ┣ 📜computeSourceMap.js
 ┃ ┃ ┃ ┣ 📜HelperManager.js
 ┃ ┃ ┃ ┣ 📜identifyShadowedGlobals.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜NameManager.js
 ┃ ┃ ┃ ┣ 📜Options-gen-types.js
 ┃ ┃ ┃ ┣ 📜Options.js
 ┃ ┃ ┃ ┣ 📜register.js
 ┃ ┃ ┃ ┗ 📜TokenProcessor.js
 ┃ ┃ ┣ 📂register
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜js.js
 ┃ ┃ ┃ ┣ 📜jsx.js
 ┃ ┃ ┃ ┣ 📜ts-legacy-module-interop.js
 ┃ ┃ ┃ ┣ 📜ts.js
 ┃ ┃ ┃ ┣ 📜tsx-legacy-module-interop.js
 ┃ ┃ ┃ ┗ 📜tsx.js
 ┃ ┃ ┣ 📂ts-node-plugin
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂supports-color
 ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂supports-preserve-symlinks-flag
 ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┣ 📂test
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📜.eslintrc
 ┃ ┃ ┣ 📜.nycrc
 ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂tailwindcss
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📂cli
 ┃ ┃ ┃ ┃ ┣ 📂build
 ┃ ┃ ┃ ┃ ┃ ┣ 📜deps.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜utils.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜watching.js
 ┃ ┃ ┃ ┃ ┣ 📂help
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📂init
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📂css
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┗ 📜preflight.css
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📜cacheInvalidation.js
 ┃ ┃ ┃ ┃ ┣ 📜collapseAdjacentRules.js
 ┃ ┃ ┃ ┃ ┣ 📜collapseDuplicateDeclarations.js
 ┃ ┃ ┃ ┃ ┣ 📜content.js
 ┃ ┃ ┃ ┃ ┣ 📜defaultExtractor.js
 ┃ ┃ ┃ ┃ ┣ 📜evaluateTailwindFunctions.js
 ┃ ┃ ┃ ┃ ┣ 📜expandApplyAtRules.js
 ┃ ┃ ┃ ┃ ┣ 📜expandTailwindAtRules.js
 ┃ ┃ ┃ ┃ ┣ 📜findAtConfigPath.js
 ┃ ┃ ┃ ┃ ┣ 📜generateRules.js
 ┃ ┃ ┃ ┃ ┣ 📜getModuleDependencies.js
 ┃ ┃ ┃ ┃ ┣ 📜load-config.js
 ┃ ┃ ┃ ┃ ┣ 📜normalizeTailwindDirectives.js
 ┃ ┃ ┃ ┃ ┣ 📜offsets.js
 ┃ ┃ ┃ ┃ ┣ 📜partitionApplyAtRules.js
 ┃ ┃ ┃ ┃ ┣ 📜regex.js
 ┃ ┃ ┃ ┃ ┣ 📜remap-bitfield.js
 ┃ ┃ ┃ ┃ ┣ 📜resolveDefaultsAtRules.js
 ┃ ┃ ┃ ┃ ┣ 📜setupContextUtils.js
 ┃ ┃ ┃ ┃ ┣ 📜setupTrackingContext.js
 ┃ ┃ ┃ ┃ ┣ 📜sharedState.js
 ┃ ┃ ┃ ┃ ┗ 📜substituteScreenAtRules.js
 ┃ ┃ ┃ ┣ 📂postcss-plugins
 ┃ ┃ ┃ ┃ ┗ 📂nesting
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┃ ┣ 📂public
 ┃ ┃ ┃ ┃ ┣ 📜colors.js
 ┃ ┃ ┃ ┃ ┣ 📜create-plugin.js
 ┃ ┃ ┃ ┃ ┣ 📜default-config.js
 ┃ ┃ ┃ ┃ ┣ 📜default-theme.js
 ┃ ┃ ┃ ┃ ┣ 📜load-config.js
 ┃ ┃ ┃ ┃ ┗ 📜resolve-config.js
 ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┣ 📜applyImportantSelector.js
 ┃ ┃ ┃ ┃ ┣ 📜bigSign.js
 ┃ ┃ ┃ ┃ ┣ 📜buildMediaQuery.js
 ┃ ┃ ┃ ┃ ┣ 📜cloneDeep.js
 ┃ ┃ ┃ ┃ ┣ 📜cloneNodes.js
 ┃ ┃ ┃ ┃ ┣ 📜color.js
 ┃ ┃ ┃ ┃ ┣ 📜colorNames.js
 ┃ ┃ ┃ ┃ ┣ 📜configurePlugins.js
 ┃ ┃ ┃ ┃ ┣ 📜createPlugin.js
 ┃ ┃ ┃ ┃ ┣ 📜createUtilityPlugin.js
 ┃ ┃ ┃ ┃ ┣ 📜dataTypes.js
 ┃ ┃ ┃ ┃ ┣ 📜defaults.js
 ┃ ┃ ┃ ┃ ┣ 📜escapeClassName.js
 ┃ ┃ ┃ ┃ ┣ 📜escapeCommas.js
 ┃ ┃ ┃ ┃ ┣ 📜flattenColorPalette.js
 ┃ ┃ ┃ ┃ ┣ 📜formatVariantSelector.js
 ┃ ┃ ┃ ┃ ┣ 📜getAllConfigs.js
 ┃ ┃ ┃ ┃ ┣ 📜hashConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜isKeyframeRule.js
 ┃ ┃ ┃ ┃ ┣ 📜isPlainObject.js
 ┃ ┃ ┃ ┃ ┣ 📜isSyntacticallyValidPropertyValue.js
 ┃ ┃ ┃ ┃ ┣ 📜log.js
 ┃ ┃ ┃ ┃ ┣ 📜nameClass.js
 ┃ ┃ ┃ ┃ ┣ 📜negateValue.js
 ┃ ┃ ┃ ┃ ┣ 📜normalizeConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜normalizeScreens.js
 ┃ ┃ ┃ ┃ ┣ 📜parseAnimationValue.js
 ┃ ┃ ┃ ┃ ┣ 📜parseBoxShadowValue.js
 ┃ ┃ ┃ ┃ ┣ 📜parseDependency.js
 ┃ ┃ ┃ ┃ ┣ 📜parseGlob.js
 ┃ ┃ ┃ ┃ ┣ 📜parseObjectStyles.js
 ┃ ┃ ┃ ┃ ┣ 📜pluginUtils.js
 ┃ ┃ ┃ ┃ ┣ 📜prefixSelector.js
 ┃ ┃ ┃ ┃ ┣ 📜pseudoElements.js
 ┃ ┃ ┃ ┃ ┣ 📜removeAlphaVariables.js
 ┃ ┃ ┃ ┃ ┣ 📜resolveConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜resolveConfigPath.js
 ┃ ┃ ┃ ┃ ┣ 📜responsive.js
 ┃ ┃ ┃ ┃ ┣ 📜splitAtTopLevelOnly.js
 ┃ ┃ ┃ ┃ ┣ 📜tap.js
 ┃ ┃ ┃ ┃ ┣ 📜toColorValue.js
 ┃ ┃ ┃ ┃ ┣ 📜toPath.js
 ┃ ┃ ┃ ┃ ┣ 📜transformThemeValue.js
 ┃ ┃ ┃ ┃ ┣ 📜validateConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜validateFormalSyntax.js
 ┃ ┃ ┃ ┃ ┗ 📜withAlphaVariable.js
 ┃ ┃ ┃ ┣ 📂value-parser
 ┃ ┃ ┃ ┃ ┣ 📜index.d.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┣ 📜stringify.js
 ┃ ┃ ┃ ┃ ┣ 📜unit.js
 ┃ ┃ ┃ ┃ ┗ 📜walk.js
 ┃ ┃ ┃ ┣ 📜cli-peer-dependencies.js
 ┃ ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┃ ┣ 📜corePluginList.js
 ┃ ┃ ┃ ┣ 📜corePlugins.js
 ┃ ┃ ┃ ┣ 📜featureFlags.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┗ 📜processTailwindFeatures.js
 ┃ ┃ ┣ 📂nesting
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┣ 📂.bin
 ┃ ┃ ┃ ┃ ┣ 📜jiti
 ┃ ┃ ┃ ┃ ┣ 📜jiti.cmd
 ┃ ┃ ┃ ┃ ┗ 📜jiti.ps1
 ┃ ┃ ┃ ┗ 📂jiti
 ┃ ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┃ ┗ 📜jiti.js
 ┃ ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┃ ┣ 📂plugins
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜babel-plugin-transform-import-meta.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜import-meta-env.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜babel.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜babel.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜jiti.d.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜jiti.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜types.d.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜utils.d.ts
 ┃ ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┗ 📜register.js
 ┃ ┃ ┣ 📂peers
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📂scripts
 ┃ ┃ ┃ ┣ 📜create-plugin-list.js
 ┃ ┃ ┃ ┣ 📜generate-types.js
 ┃ ┃ ┃ ┣ 📜release-channel.js
 ┃ ┃ ┃ ┣ 📜release-notes.js
 ┃ ┃ ┃ ┗ 📜type-utils.js
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂cli
 ┃ ┃ ┃ ┃ ┣ 📂build
 ┃ ┃ ┃ ┃ ┃ ┣ 📜deps.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜utils.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜watching.js
 ┃ ┃ ┃ ┃ ┣ 📂help
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📂init
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┣ 📂css
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┗ 📜preflight.css
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📜cacheInvalidation.js
 ┃ ┃ ┃ ┃ ┣ 📜collapseAdjacentRules.js
 ┃ ┃ ┃ ┃ ┣ 📜collapseDuplicateDeclarations.js
 ┃ ┃ ┃ ┃ ┣ 📜content.js
 ┃ ┃ ┃ ┃ ┣ 📜defaultExtractor.js
 ┃ ┃ ┃ ┃ ┣ 📜evaluateTailwindFunctions.js
 ┃ ┃ ┃ ┃ ┣ 📜expandApplyAtRules.js
 ┃ ┃ ┃ ┃ ┣ 📜expandTailwindAtRules.js
 ┃ ┃ ┃ ┃ ┣ 📜findAtConfigPath.js
 ┃ ┃ ┃ ┃ ┣ 📜generateRules.js
 ┃ ┃ ┃ ┃ ┣ 📜getModuleDependencies.js
 ┃ ┃ ┃ ┃ ┣ 📜load-config.ts
 ┃ ┃ ┃ ┃ ┣ 📜normalizeTailwindDirectives.js
 ┃ ┃ ┃ ┃ ┣ 📜offsets.js
 ┃ ┃ ┃ ┃ ┣ 📜partitionApplyAtRules.js
 ┃ ┃ ┃ ┃ ┣ 📜regex.js
 ┃ ┃ ┃ ┃ ┣ 📜remap-bitfield.js
 ┃ ┃ ┃ ┃ ┣ 📜resolveDefaultsAtRules.js
 ┃ ┃ ┃ ┃ ┣ 📜setupContextUtils.js
 ┃ ┃ ┃ ┃ ┣ 📜setupTrackingContext.js
 ┃ ┃ ┃ ┃ ┣ 📜sharedState.js
 ┃ ┃ ┃ ┃ ┗ 📜substituteScreenAtRules.js
 ┃ ┃ ┃ ┣ 📂postcss-plugins
 ┃ ┃ ┃ ┃ ┗ 📂nesting
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┃ ┣ 📂public
 ┃ ┃ ┃ ┃ ┣ 📜colors.js
 ┃ ┃ ┃ ┃ ┣ 📜create-plugin.js
 ┃ ┃ ┃ ┃ ┣ 📜default-config.js
 ┃ ┃ ┃ ┃ ┣ 📜default-theme.js
 ┃ ┃ ┃ ┃ ┣ 📜load-config.js
 ┃ ┃ ┃ ┃ ┗ 📜resolve-config.js
 ┃ ┃ ┃ ┣ 📂util
 ┃ ┃ ┃ ┃ ┣ 📜applyImportantSelector.js
 ┃ ┃ ┃ ┃ ┣ 📜bigSign.js
 ┃ ┃ ┃ ┃ ┣ 📜buildMediaQuery.js
 ┃ ┃ ┃ ┃ ┣ 📜cloneDeep.js
 ┃ ┃ ┃ ┃ ┣ 📜cloneNodes.js
 ┃ ┃ ┃ ┃ ┣ 📜color.js
 ┃ ┃ ┃ ┃ ┣ 📜colorNames.js
 ┃ ┃ ┃ ┃ ┣ 📜configurePlugins.js
 ┃ ┃ ┃ ┃ ┣ 📜createPlugin.js
 ┃ ┃ ┃ ┃ ┣ 📜createUtilityPlugin.js
 ┃ ┃ ┃ ┃ ┣ 📜dataTypes.js
 ┃ ┃ ┃ ┃ ┣ 📜defaults.js
 ┃ ┃ ┃ ┃ ┣ 📜escapeClassName.js
 ┃ ┃ ┃ ┃ ┣ 📜escapeCommas.js
 ┃ ┃ ┃ ┃ ┣ 📜flattenColorPalette.js
 ┃ ┃ ┃ ┃ ┣ 📜formatVariantSelector.js
 ┃ ┃ ┃ ┃ ┣ 📜getAllConfigs.js
 ┃ ┃ ┃ ┃ ┣ 📜hashConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜isKeyframeRule.js
 ┃ ┃ ┃ ┃ ┣ 📜isPlainObject.js
 ┃ ┃ ┃ ┃ ┣ 📜isSyntacticallyValidPropertyValue.js
 ┃ ┃ ┃ ┃ ┣ 📜log.js
 ┃ ┃ ┃ ┃ ┣ 📜nameClass.js
 ┃ ┃ ┃ ┃ ┣ 📜negateValue.js
 ┃ ┃ ┃ ┃ ┣ 📜normalizeConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜normalizeScreens.js
 ┃ ┃ ┃ ┃ ┣ 📜parseAnimationValue.js
 ┃ ┃ ┃ ┃ ┣ 📜parseBoxShadowValue.js
 ┃ ┃ ┃ ┃ ┣ 📜parseDependency.js
 ┃ ┃ ┃ ┃ ┣ 📜parseGlob.js
 ┃ ┃ ┃ ┃ ┣ 📜parseObjectStyles.js
 ┃ ┃ ┃ ┃ ┣ 📜pluginUtils.js
 ┃ ┃ ┃ ┃ ┣ 📜prefixSelector.js
 ┃ ┃ ┃ ┃ ┣ 📜pseudoElements.js
 ┃ ┃ ┃ ┃ ┣ 📜removeAlphaVariables.js
 ┃ ┃ ┃ ┃ ┣ 📜resolveConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜resolveConfigPath.js
 ┃ ┃ ┃ ┃ ┣ 📜responsive.js
 ┃ ┃ ┃ ┃ ┣ 📜splitAtTopLevelOnly.js
 ┃ ┃ ┃ ┃ ┣ 📜tap.js
 ┃ ┃ ┃ ┃ ┣ 📜toColorValue.js
 ┃ ┃ ┃ ┃ ┣ 📜toPath.js
 ┃ ┃ ┃ ┃ ┣ 📜transformThemeValue.js
 ┃ ┃ ┃ ┃ ┣ 📜validateConfig.js
 ┃ ┃ ┃ ┃ ┣ 📜validateFormalSyntax.js
 ┃ ┃ ┃ ┃ ┗ 📜withAlphaVariable.js
 ┃ ┃ ┃ ┣ 📂value-parser
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┣ 📜stringify.js
 ┃ ┃ ┃ ┃ ┣ 📜unit.js
 ┃ ┃ ┃ ┃ ┗ 📜walk.js
 ┃ ┃ ┃ ┣ 📜cli-peer-dependencies.js
 ┃ ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┃ ┣ 📜corePluginList.js
 ┃ ┃ ┃ ┣ 📜corePlugins.js
 ┃ ┃ ┃ ┣ 📜featureFlags.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┃ ┗ 📜processTailwindFeatures.js
 ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┣ 📜.npmignore
 ┃ ┃ ┃ ┣ 📜.prettierrc.json
 ┃ ┃ ┃ ┣ 📜config.full.js
 ┃ ┃ ┃ ┣ 📜config.simple.js
 ┃ ┃ ┃ ┣ 📜postcss.config.cjs
 ┃ ┃ ┃ ┣ 📜postcss.config.js
 ┃ ┃ ┃ ┣ 📜tailwind.config.cjs
 ┃ ┃ ┃ ┣ 📜tailwind.config.js
 ┃ ┃ ┃ ┗ 📜tailwind.config.ts
 ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┣ 📂generated
 ┃ ┃ ┃ ┃ ┣ 📜.gitkeep
 ┃ ┃ ┃ ┃ ┣ 📜colors.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜corePluginList.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜default-theme.d.ts
 ┃ ┃ ┃ ┣ 📜config.d.ts
 ┃ ┃ ┃ ┗ 📜index.d.ts
 ┃ ┃ ┣ 📜base.css
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜colors.d.ts
 ┃ ┃ ┣ 📜colors.js
 ┃ ┃ ┣ 📜components.css
 ┃ ┃ ┣ 📜defaultConfig.d.ts
 ┃ ┃ ┣ 📜defaultConfig.js
 ┃ ┃ ┣ 📜defaultTheme.d.ts
 ┃ ┃ ┣ 📜defaultTheme.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜loadConfig.d.ts
 ┃ ┃ ┣ 📜loadConfig.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜plugin.d.ts
 ┃ ┃ ┣ 📜plugin.js
 ┃ ┃ ┣ 📜prettier.config.js
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜resolveConfig.d.ts
 ┃ ┃ ┣ 📜resolveConfig.js
 ┃ ┃ ┣ 📜screens.css
 ┃ ┃ ┣ 📜tailwind.css
 ┃ ┃ ┣ 📜utilities.css
 ┃ ┃ ┗ 📜variants.css
 ┃ ┣ 📂tapable
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜AsyncParallelBailHook.js
 ┃ ┃ ┃ ┣ 📜AsyncParallelHook.js
 ┃ ┃ ┃ ┣ 📜AsyncSeriesBailHook.js
 ┃ ┃ ┃ ┣ 📜AsyncSeriesHook.js
 ┃ ┃ ┃ ┣ 📜AsyncSeriesLoopHook.js
 ┃ ┃ ┃ ┣ 📜AsyncSeriesWaterfallHook.js
 ┃ ┃ ┃ ┣ 📜Hook.js
 ┃ ┃ ┃ ┣ 📜HookCodeFactory.js
 ┃ ┃ ┃ ┣ 📜HookMap.js
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜MultiHook.js
 ┃ ┃ ┃ ┣ 📜SyncBailHook.js
 ┃ ┃ ┃ ┣ 📜SyncHook.js
 ┃ ┃ ┃ ┣ 📜SyncLoopHook.js
 ┃ ┃ ┃ ┣ 📜SyncWaterfallHook.js
 ┃ ┃ ┃ ┗ 📜util-browser.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜tapable.d.ts
 ┃ ┣ 📂tar
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜create.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜create.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜create.js
 ┃ ┃ ┃ ┃ ┣ 📜create.js.map
 ┃ ┃ ┃ ┃ ┣ 📜cwd-error.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜cwd-error.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜cwd-error.js
 ┃ ┃ ┃ ┃ ┣ 📜cwd-error.js.map
 ┃ ┃ ┃ ┃ ┣ 📜extract.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜extract.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜extract.js
 ┃ ┃ ┃ ┃ ┣ 📜extract.js.map
 ┃ ┃ ┃ ┃ ┣ 📜get-write-flag.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜get-write-flag.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜get-write-flag.js
 ┃ ┃ ┃ ┃ ┣ 📜get-write-flag.js.map
 ┃ ┃ ┃ ┃ ┣ 📜header.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜header.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜header.js
 ┃ ┃ ┃ ┃ ┣ 📜header.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜large-numbers.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜large-numbers.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜large-numbers.js
 ┃ ┃ ┃ ┃ ┣ 📜large-numbers.js.map
 ┃ ┃ ┃ ┃ ┣ 📜list.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜list.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜list.js
 ┃ ┃ ┃ ┃ ┣ 📜list.js.map
 ┃ ┃ ┃ ┃ ┣ 📜make-command.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜make-command.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜make-command.js
 ┃ ┃ ┃ ┃ ┣ 📜make-command.js.map
 ┃ ┃ ┃ ┃ ┣ 📜mkdir.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜mkdir.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜mkdir.js
 ┃ ┃ ┃ ┃ ┣ 📜mkdir.js.map
 ┃ ┃ ┃ ┃ ┣ 📜mode-fix.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜mode-fix.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜mode-fix.js
 ┃ ┃ ┃ ┃ ┣ 📜mode-fix.js.map
 ┃ ┃ ┃ ┃ ┣ 📜normalize-unicode.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜normalize-unicode.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜normalize-unicode.js
 ┃ ┃ ┃ ┃ ┣ 📜normalize-unicode.js.map
 ┃ ┃ ┃ ┃ ┣ 📜normalize-windows-path.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜normalize-windows-path.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜normalize-windows-path.js
 ┃ ┃ ┃ ┃ ┣ 📜normalize-windows-path.js.map
 ┃ ┃ ┃ ┃ ┣ 📜options.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜options.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜options.js
 ┃ ┃ ┃ ┃ ┣ 📜options.js.map
 ┃ ┃ ┃ ┃ ┣ 📜pack.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜pack.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜pack.js
 ┃ ┃ ┃ ┃ ┣ 📜pack.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜parse.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜parse.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┃ ┣ 📜parse.js.map
 ┃ ┃ ┃ ┃ ┣ 📜path-reservations.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜path-reservations.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜path-reservations.js
 ┃ ┃ ┃ ┃ ┣ 📜path-reservations.js.map
 ┃ ┃ ┃ ┃ ┣ 📜pax.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜pax.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜pax.js
 ┃ ┃ ┃ ┃ ┣ 📜pax.js.map
 ┃ ┃ ┃ ┃ ┣ 📜read-entry.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜read-entry.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜read-entry.js
 ┃ ┃ ┃ ┃ ┣ 📜read-entry.js.map
 ┃ ┃ ┃ ┃ ┣ 📜replace.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜replace.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜replace.js
 ┃ ┃ ┃ ┃ ┣ 📜replace.js.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-absolute-path.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜strip-absolute-path.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-absolute-path.js
 ┃ ┃ ┃ ┃ ┣ 📜strip-absolute-path.js.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-trailing-slashes.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜strip-trailing-slashes.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-trailing-slashes.js
 ┃ ┃ ┃ ┃ ┣ 📜strip-trailing-slashes.js.map
 ┃ ┃ ┃ ┃ ┣ 📜symlink-error.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜symlink-error.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜symlink-error.js
 ┃ ┃ ┃ ┃ ┣ 📜symlink-error.js.map
 ┃ ┃ ┃ ┃ ┣ 📜types.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜types.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┣ 📜types.js.map
 ┃ ┃ ┃ ┃ ┣ 📜unpack.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜unpack.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜unpack.js
 ┃ ┃ ┃ ┃ ┣ 📜unpack.js.map
 ┃ ┃ ┃ ┃ ┣ 📜update.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜update.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜update.js
 ┃ ┃ ┃ ┃ ┣ 📜update.js.map
 ┃ ┃ ┃ ┃ ┣ 📜warn-method.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜warn-method.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜warn-method.js
 ┃ ┃ ┃ ┃ ┣ 📜warn-method.js.map
 ┃ ┃ ┃ ┃ ┣ 📜winchars.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜winchars.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜winchars.js
 ┃ ┃ ┃ ┃ ┣ 📜winchars.js.map
 ┃ ┃ ┃ ┃ ┣ 📜write-entry.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜write-entry.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜write-entry.js
 ┃ ┃ ┃ ┃ ┗ 📜write-entry.js.map
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜create.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜create.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜create.js
 ┃ ┃ ┃ ┃ ┣ 📜create.js.map
 ┃ ┃ ┃ ┃ ┣ 📜cwd-error.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜cwd-error.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜cwd-error.js
 ┃ ┃ ┃ ┃ ┣ 📜cwd-error.js.map
 ┃ ┃ ┃ ┃ ┣ 📜extract.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜extract.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜extract.js
 ┃ ┃ ┃ ┃ ┣ 📜extract.js.map
 ┃ ┃ ┃ ┃ ┣ 📜get-write-flag.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜get-write-flag.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜get-write-flag.js
 ┃ ┃ ┃ ┃ ┣ 📜get-write-flag.js.map
 ┃ ┃ ┃ ┃ ┣ 📜header.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜header.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜header.js
 ┃ ┃ ┃ ┃ ┣ 📜header.js.map
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┣ 📜large-numbers.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜large-numbers.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜large-numbers.js
 ┃ ┃ ┃ ┃ ┣ 📜large-numbers.js.map
 ┃ ┃ ┃ ┃ ┣ 📜list.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜list.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜list.js
 ┃ ┃ ┃ ┃ ┣ 📜list.js.map
 ┃ ┃ ┃ ┃ ┣ 📜make-command.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜make-command.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜make-command.js
 ┃ ┃ ┃ ┃ ┣ 📜make-command.js.map
 ┃ ┃ ┃ ┃ ┣ 📜mkdir.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜mkdir.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜mkdir.js
 ┃ ┃ ┃ ┃ ┣ 📜mkdir.js.map
 ┃ ┃ ┃ ┃ ┣ 📜mode-fix.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜mode-fix.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜mode-fix.js
 ┃ ┃ ┃ ┃ ┣ 📜mode-fix.js.map
 ┃ ┃ ┃ ┃ ┣ 📜normalize-unicode.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜normalize-unicode.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜normalize-unicode.js
 ┃ ┃ ┃ ┃ ┣ 📜normalize-unicode.js.map
 ┃ ┃ ┃ ┃ ┣ 📜normalize-windows-path.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜normalize-windows-path.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜normalize-windows-path.js
 ┃ ┃ ┃ ┃ ┣ 📜normalize-windows-path.js.map
 ┃ ┃ ┃ ┃ ┣ 📜options.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜options.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜options.js
 ┃ ┃ ┃ ┃ ┣ 📜options.js.map
 ┃ ┃ ┃ ┃ ┣ 📜pack.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜pack.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜pack.js
 ┃ ┃ ┃ ┃ ┣ 📜pack.js.map
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┣ 📜parse.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜parse.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┃ ┣ 📜parse.js.map
 ┃ ┃ ┃ ┃ ┣ 📜path-reservations.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜path-reservations.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜path-reservations.js
 ┃ ┃ ┃ ┃ ┣ 📜path-reservations.js.map
 ┃ ┃ ┃ ┃ ┣ 📜pax.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜pax.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜pax.js
 ┃ ┃ ┃ ┃ ┣ 📜pax.js.map
 ┃ ┃ ┃ ┃ ┣ 📜read-entry.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜read-entry.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜read-entry.js
 ┃ ┃ ┃ ┃ ┣ 📜read-entry.js.map
 ┃ ┃ ┃ ┃ ┣ 📜replace.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜replace.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜replace.js
 ┃ ┃ ┃ ┃ ┣ 📜replace.js.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-absolute-path.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜strip-absolute-path.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-absolute-path.js
 ┃ ┃ ┃ ┃ ┣ 📜strip-absolute-path.js.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-trailing-slashes.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜strip-trailing-slashes.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜strip-trailing-slashes.js
 ┃ ┃ ┃ ┃ ┣ 📜strip-trailing-slashes.js.map
 ┃ ┃ ┃ ┃ ┣ 📜symlink-error.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜symlink-error.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜symlink-error.js
 ┃ ┃ ┃ ┃ ┣ 📜symlink-error.js.map
 ┃ ┃ ┃ ┃ ┣ 📜types.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜types.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┃ ┣ 📜types.js.map
 ┃ ┃ ┃ ┃ ┣ 📜unpack.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜unpack.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜unpack.js
 ┃ ┃ ┃ ┃ ┣ 📜unpack.js.map
 ┃ ┃ ┃ ┃ ┣ 📜update.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜update.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜update.js
 ┃ ┃ ┃ ┃ ┣ 📜update.js.map
 ┃ ┃ ┃ ┃ ┣ 📜warn-method.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜warn-method.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜warn-method.js
 ┃ ┃ ┃ ┃ ┣ 📜warn-method.js.map
 ┃ ┃ ┃ ┃ ┣ 📜winchars.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜winchars.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜winchars.js
 ┃ ┃ ┃ ┃ ┣ 📜winchars.js.map
 ┃ ┃ ┃ ┃ ┣ 📜write-entry.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜write-entry.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜write-entry.js
 ┃ ┃ ┃ ┃ ┗ 📜write-entry.js.map
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂thenify
 ┃ ┃ ┣ 📜History.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂thenify-all
 ┃ ┃ ┣ 📜History.md
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂tinyglobby
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┣ 📜index.d.cts
 ┃ ┃ ┃ ┣ 📜index.d.mts
 ┃ ┃ ┃ ┗ 📜index.mjs
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂to-regex-range
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂tree-kill
 ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂ts-interface-checker
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┣ 📜types.d.ts
 ┃ ┃ ┃ ┣ 📜types.js
 ┃ ┃ ┃ ┣ 📜util.d.ts
 ┃ ┃ ┃ ┗ 📜util.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂tslib
 ┃ ┃ ┣ 📂modules
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜CopyrightNotice.txt
 ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜SECURITY.md
 ┃ ┃ ┣ 📜tslib.d.ts
 ┃ ┃ ┣ 📜tslib.es6.html
 ┃ ┃ ┣ 📜tslib.es6.js
 ┃ ┃ ┣ 📜tslib.es6.mjs
 ┃ ┃ ┣ 📜tslib.html
 ┃ ┃ ┗ 📜tslib.js
 ┃ ┣ 📂update-browserslist-db
 ┃ ┃ ┣ 📜check-npm-version.js
 ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜utils.js
 ┃ ┣ 📂util-deprecate
 ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┣ 📜History.md
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜node.js
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂vite
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┣ 📜openChrome.js
 ┃ ┃ ┃ ┗ 📜vite.js
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂client
 ┃ ┃ ┃ ┃ ┣ 📜client.mjs
 ┃ ┃ ┃ ┃ ┗ 📜env.mjs
 ┃ ┃ ┃ ┗ 📂node
 ┃ ┃ ┃ ┃ ┣ 📂chunks
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-BcOQquCi.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-BuoK8Wda.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-CCSnTAeo.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-Chhhsdoe.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-CwrJo3zV.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-D6Kf1CgD.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-DAJvlA4P.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-DrqJEUj9.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-iA2HHN2w.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-ifi-OWiW.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜dep-lCKrEJQm.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜dep-SmwnYDP9.js
 ┃ ┃ ┃ ┃ ┣ 📜cli.js
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜module-runner.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜module-runner.js
 ┃ ┃ ┃ ┃ ┗ 📜moduleRunnerTransport-BWUZBVLX.d.ts
 ┃ ┃ ┣ 📂misc
 ┃ ┃ ┃ ┣ 📜false.js
 ┃ ┃ ┃ ┗ 📜true.js
 ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┣ 📂internal
 ┃ ┃ ┃ ┃ ┣ 📜cssPreprocessorOptions.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜lightningcssOptions.d.ts
 ┃ ┃ ┃ ┃ ┗ 📜terserOptions.d.ts
 ┃ ┃ ┃ ┣ 📜customEvent.d.ts
 ┃ ┃ ┃ ┣ 📜hmrPayload.d.ts
 ┃ ┃ ┃ ┣ 📜hot.d.ts
 ┃ ┃ ┃ ┣ 📜import-meta.d.ts
 ┃ ┃ ┃ ┣ 📜importGlob.d.ts
 ┃ ┃ ┃ ┣ 📜importMeta.d.ts
 ┃ ┃ ┃ ┣ 📜metadata.d.ts
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜client.d.ts
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂vite-plugin-full-reload
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┃ ┣ 📜index.d.cts
 ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📂node_modules
 ┃ ┃ ┃ ┗ 📂picomatch
 ┃ ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┃ ┣ 📜constants.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜parse.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜picomatch.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜scan.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜utils.js
 ┃ ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂which
 ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┗ 📜node-which
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┗ 📜which.js
 ┃ ┣ 📂wrap-ansi
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂wrap-ansi-cjs
 ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┣ 📜license
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂y18n
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📂platform-shims
 ┃ ┃ ┃ ┃ ┃ ┗ 📜node.js
 ┃ ┃ ┃ ┃ ┣ 📜cjs.js
 ┃ ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┃ ┗ 📜index.cjs
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜index.mjs
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂yallist
 ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┣ 📂commonjs
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┃ ┗ 📂esm
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┣ 📜index.d.ts.map
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜index.js.map
 ┃ ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂yargs
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📂typings
 ┃ ┃ ┃ ┃ ┃ ┣ 📜common-types.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜yargs-parser-types.js
 ┃ ┃ ┃ ┃ ┣ 📂utils
 ┃ ┃ ┃ ┃ ┃ ┣ 📜apply-extends.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜is-promise.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜levenshtein.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜maybe-async-result.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜obj-filter.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜process-argv.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜set-blocking.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜which-module.js
 ┃ ┃ ┃ ┃ ┣ 📜argsert.js
 ┃ ┃ ┃ ┃ ┣ 📜command.js
 ┃ ┃ ┃ ┃ ┣ 📜completion-templates.js
 ┃ ┃ ┃ ┃ ┣ 📜completion.js
 ┃ ┃ ┃ ┃ ┣ 📜middleware.js
 ┃ ┃ ┃ ┃ ┣ 📜parse-command.js
 ┃ ┃ ┃ ┃ ┣ 📜usage.js
 ┃ ┃ ┃ ┃ ┣ 📜validation.js
 ┃ ┃ ┃ ┃ ┣ 📜yargs-factory.js
 ┃ ┃ ┃ ┃ ┗ 📜yerror.js
 ┃ ┃ ┃ ┗ 📜index.cjs
 ┃ ┃ ┣ 📂helpers
 ┃ ┃ ┃ ┣ 📜helpers.mjs
 ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┗ 📜package.json
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┗ 📂platform-shims
 ┃ ┃ ┃ ┃ ┣ 📜browser.mjs
 ┃ ┃ ┃ ┃ ┗ 📜esm.mjs
 ┃ ┃ ┣ 📂locales
 ┃ ┃ ┃ ┣ 📜be.json
 ┃ ┃ ┃ ┣ 📜cs.json
 ┃ ┃ ┃ ┣ 📜de.json
 ┃ ┃ ┃ ┣ 📜en.json
 ┃ ┃ ┃ ┣ 📜es.json
 ┃ ┃ ┃ ┣ 📜fi.json
 ┃ ┃ ┃ ┣ 📜fr.json
 ┃ ┃ ┃ ┣ 📜hi.json
 ┃ ┃ ┃ ┣ 📜hu.json
 ┃ ┃ ┃ ┣ 📜id.json
 ┃ ┃ ┃ ┣ 📜it.json
 ┃ ┃ ┃ ┣ 📜ja.json
 ┃ ┃ ┃ ┣ 📜ko.json
 ┃ ┃ ┃ ┣ 📜nb.json
 ┃ ┃ ┃ ┣ 📜nl.json
 ┃ ┃ ┃ ┣ 📜nn.json
 ┃ ┃ ┃ ┣ 📜pirate.json
 ┃ ┃ ┃ ┣ 📜pl.json
 ┃ ┃ ┃ ┣ 📜pt.json
 ┃ ┃ ┃ ┣ 📜pt_BR.json
 ┃ ┃ ┃ ┣ 📜ru.json
 ┃ ┃ ┃ ┣ 📜th.json
 ┃ ┃ ┃ ┣ 📜tr.json
 ┃ ┃ ┃ ┣ 📜uk_UA.json
 ┃ ┃ ┃ ┣ 📜uz.json
 ┃ ┃ ┃ ┣ 📜zh_CN.json
 ┃ ┃ ┃ ┗ 📜zh_TW.json
 ┃ ┃ ┣ 📜browser.d.ts
 ┃ ┃ ┣ 📜browser.mjs
 ┃ ┃ ┣ 📜index.cjs
 ┃ ┃ ┣ 📜index.mjs
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┣ 📜yargs
 ┃ ┃ ┗ 📜yargs.mjs
 ┃ ┣ 📂yargs-parser
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📜index.js
 ┃ ┃ ┃ ┃ ┣ 📜string-utils.js
 ┃ ┃ ┃ ┃ ┣ 📜tokenize-arg-string.js
 ┃ ┃ ┃ ┃ ┣ 📜yargs-parser-types.js
 ┃ ┃ ┃ ┃ ┗ 📜yargs-parser.js
 ┃ ┃ ┃ ┗ 📜index.cjs
 ┃ ┃ ┣ 📜browser.js
 ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┗ 📜README.md
 ┃ ┗ 📜.package-lock.json
 ┣ 📂public
 ┃ ┣ 📂build
 ┃ ┃ ┣ 📂assets
 ┃ ┃ ┃ ┣ 📜app-CXDpL9bK.js
 ┃ ┃ ┃ ┗ 📜app-DPgkW6Dx.css
 ┃ ┃ ┗ 📜manifest.json
 ┃ ┣ 📜.htaccess
 ┃ ┣ 📜favicon.ico
 ┃ ┣ 📜hot
 ┃ ┣ 📜index.php
 ┃ ┗ 📜robots.txt
 ┣ 📂resources
 ┃ ┣ 📂css
 ┃ ┃ ┗ 📜app.css
 ┃ ┣ 📂js
 ┃ ┃ ┣ 📜app.js
 ┃ ┃ ┗ 📜bootstrap.js
 ┃ ┗ 📂views
 ┃ ┃ ┣ 📂admin
 ┃ ┃ ┃ ┣ 📂bukutamu
 ┃ ┃ ┃ ┃ ┗ 📜index.blade.php
 ┃ ┃ ┃ ┗ 📂settings
 ┃ ┃ ┃ ┃ ┗ 📜index.blade.php
 ┃ ┃ ┣ 📂auth
 ┃ ┃ ┃ ┣ 📜confirm-password.blade.php
 ┃ ┃ ┃ ┣ 📜forgot-password.blade.php
 ┃ ┃ ┃ ┣ 📜login.blade.php
 ┃ ┃ ┃ ┣ 📜register.blade.php
 ┃ ┃ ┃ ┣ 📜reset-password.blade.php
 ┃ ┃ ┃ ┗ 📜verify-email.blade.php
 ┃ ┃ ┣ 📂bukutamu
 ┃ ┃ ┃ ┗ 📜index.blade.php
 ┃ ┃ ┣ 📂components
 ┃ ┃ ┃ ┣ 📜application-logo.blade.php
 ┃ ┃ ┃ ┣ 📜auth-session-status.blade.php
 ┃ ┃ ┃ ┣ 📜danger-button.blade.php
 ┃ ┃ ┃ ┣ 📜dropdown-link.blade.php
 ┃ ┃ ┃ ┣ 📜dropdown.blade.php
 ┃ ┃ ┃ ┣ 📜input-error.blade.php
 ┃ ┃ ┃ ┣ 📜input-label.blade.php
 ┃ ┃ ┃ ┣ 📜modal.blade.php
 ┃ ┃ ┃ ┣ 📜nav-link.blade.php
 ┃ ┃ ┃ ┣ 📜primary-button.blade.php
 ┃ ┃ ┃ ┣ 📜responsive-nav-link.blade.php
 ┃ ┃ ┃ ┣ 📜secondary-button.blade.php
 ┃ ┃ ┃ ┗ 📜text-input.blade.php
 ┃ ┃ ┣ 📂kegiatan
 ┃ ┃ ┃ ┣ 📜create.blade.php
 ┃ ┃ ┃ ┣ 📜edit.blade.php
 ┃ ┃ ┃ ┗ 📜index.blade.php
 ┃ ┃ ┣ 📂layouts
 ┃ ┃ ┃ ┣ 📂partials
 ┃ ┃ ┃ ┃ ┣ 📜footer.blade.php
 ┃ ┃ ┃ ┃ ┗ 📜header.blade.php
 ┃ ┃ ┃ ┣ 📜admin.blade.php
 ┃ ┃ ┃ ┣ 📜app.blade.php
 ┃ ┃ ┃ ┣ 📜guest.blade.php
 ┃ ┃ ┃ ┗ 📜navigation.blade.php
 ┃ ┃ ┣ 📂profile
 ┃ ┃ ┃ ┣ 📂partials
 ┃ ┃ ┃ ┃ ┣ 📜delete-user-form.blade.php
 ┃ ┃ ┃ ┃ ┣ 📜update-password-form.blade.php
 ┃ ┃ ┃ ┃ ┗ 📜update-profile-information-form.blade.php
 ┃ ┃ ┃ ┗ 📜edit.blade.php
 ┃ ┃ ┣ 📜dashboard.blade.php
 ┃ ┃ ┣ 📜home.blade.php
 ┃ ┃ ┗ 📜welcome.blade.php
 ┣ 📂routes
 ┃ ┣ 📜auth.php
 ┃ ┣ 📜console.php
 ┃ ┗ 📜web.php
 ┣ 📂storage
 ┃ ┣ 📂app
 ┃ ┃ ┣ 📂private
 ┃ ┃ ┃ ┗ 📜.gitignore
 ┃ ┃ ┣ 📂public
 ┃ ┃ ┃ ┗ 📜.gitignore
 ┃ ┃ ┗ 📜.gitignore
 ┃ ┣ 📂framework
 ┃ ┃ ┣ 📂cache
 ┃ ┃ ┃ ┣ 📂data
 ┃ ┃ ┃ ┃ ┗ 📜.gitignore
 ┃ ┃ ┃ ┗ 📜.gitignore
 ┃ ┃ ┣ 📂sessions
 ┃ ┃ ┃ ┗ 📜.gitignore
 ┃ ┃ ┣ 📂testing
 ┃ ┃ ┃ ┗ 📜.gitignore
 ┃ ┃ ┣ 📂views
 ┃ ┃ ┃ ┣ 📜.gitignore
 ┃ ┃ ┃ ┣ 📜193c66a3777cd0e8f716e86b0fb201fa.php
 ┃ ┃ ┃ ┣ 📜275126b8c09a7437a0d966c4a9cb72b0.php
 ┃ ┃ ┃ ┣ 📜2811787faca630254abac019ca2553b7.php
 ┃ ┃ ┃ ┣ 📜31d6d21d5d6c7f134606acbc1974bec7.php
 ┃ ┃ ┃ ┣ 📜46640988cbbd41591e50e4b096064480.php
 ┃ ┃ ┃ ┣ 📜518b9772b73263f58bd612b55a16a03c.php
 ┃ ┃ ┃ ┣ 📜599cdeb2e84e2d8bdb94be0e68e019cb.php
 ┃ ┃ ┃ ┣ 📜763b4f346b09d5672e96892eefab4085.php
 ┃ ┃ ┃ ┣ 📜7e580267c05c8313dbbce9365a3ad589.php
 ┃ ┃ ┃ ┣ 📜8db8b9ec530b947f60476b6db09508e3.php
 ┃ ┃ ┃ ┣ 📜bf8d68eb9fb7195b0cad854ed187b721.php
 ┃ ┃ ┃ ┣ 📜d6ac5e3fffd066deaa213e071bb4aa39.php
 ┃ ┃ ┃ ┣ 📜e22b8816e61430d69e576851b383c567.php
 ┃ ┃ ┃ ┣ 📜e65d4fc95069403d497f8f1d73043344.php
 ┃ ┃ ┃ ┗ 📜f27ecea34d9e9dd1531cf56cba303338.php
 ┃ ┃ ┗ 📜.gitignore
 ┃ ┗ 📂logs
 ┃ ┃ ┗ 📜.gitignore
 ┣ 📂tests
 ┃ ┣ 📂Feature
 ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┣ 📜AuthenticationTest.php
 ┃ ┃ ┃ ┣ 📜EmailVerificationTest.php
 ┃ ┃ ┃ ┣ 📜PasswordConfirmationTest.php
 ┃ ┃ ┃ ┣ 📜PasswordResetTest.php
 ┃ ┃ ┃ ┣ 📜PasswordUpdateTest.php
 ┃ ┃ ┃ ┗ 📜RegistrationTest.php
 ┃ ┃ ┣ 📜ExampleTest.php
 ┃ ┃ ┣ 📜PesanTamuTest.php
 ┃ ┃ ┗ 📜ProfileTest.php
 ┃ ┣ 📂Unit
 ┃ ┃ ┣ 📜ExampleTest.php
 ┃ ┃ ┗ 📜PesanTamuTest.php
 ┃ ┣ 📜Pest.php
 ┃ ┣ 📜TestCase.php
 ┃ ┣ 📜TEST_EXAMPLES.md
 ┃ ┗ 📜TEST_SUMMARY.md
 ┣ 📂vendor
 ┃ ┣ 📂bin
 ┃ ┃ ┣ 📜carbon
 ┃ ┃ ┣ 📜carbon.bat
 ┃ ┃ ┣ 📜paratest
 ┃ ┃ ┣ 📜paratest.bat
 ┃ ┃ ┣ 📜paratest_for_phpstorm
 ┃ ┃ ┣ 📜paratest_for_phpstorm.bat
 ┃ ┃ ┣ 📜patch-type-declarations
 ┃ ┃ ┣ 📜patch-type-declarations.bat
 ┃ ┃ ┣ 📜pest
 ┃ ┃ ┣ 📜pest.bat
 ┃ ┃ ┣ 📜php-parse
 ┃ ┃ ┣ 📜php-parse.bat
 ┃ ┃ ┣ 📜phpunit
 ┃ ┃ ┣ 📜phpunit.bat
 ┃ ┃ ┣ 📜pint
 ┃ ┃ ┣ 📜pint.bat
 ┃ ┃ ┣ 📜psysh
 ┃ ┃ ┣ 📜psysh.bat
 ┃ ┃ ┣ 📜sail
 ┃ ┃ ┣ 📜sail.bat
 ┃ ┃ ┣ 📜var-dump-server
 ┃ ┃ ┣ 📜var-dump-server.bat
 ┃ ┃ ┣ 📜yaml-lint
 ┃ ┃ ┗ 📜yaml-lint.bat
 ┃ ┣ 📂brianium
 ┃ ┃ ┗ 📂paratest
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┣ 📜paratest
 ┃ ┃ ┃ ┃ ┣ 📜paratest_for_phpstorm
 ┃ ┃ ┃ ┃ ┗ 📜phpunit-wrapper.php
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Coverage
 ┃ ┃ ┃ ┃ ┃ ┗ 📜CoverageMerger.php
 ┃ ┃ ┃ ┃ ┣ 📂JUnit
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LogMerger.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MessageType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCase.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCaseWithMessage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuite.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Writer.php
 ┃ ┃ ┃ ┃ ┣ 📂TestDox
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestDoxResultsMerger.php
 ┃ ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PhpstormHelper.php
 ┃ ┃ ┃ ┃ ┣ 📂WrapperRunner
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ApplicationForWrapperWorker.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProgressPrinterOutput.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResultPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SuiteLoader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WorkerCrashedException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WrapperRunner.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WrapperWorker.php
 ┃ ┃ ┃ ┃ ┣ 📜Options.php
 ┃ ┃ ┃ ┃ ┣ 📜ParaTestCommand.php
 ┃ ┃ ┃ ┃ ┗ 📜RunnerInterface.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜renovate.json
 ┃ ┣ 📂brick
 ┃ ┃ ┗ 📂math
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DivisionByZeroException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IntegerOverflowException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MathException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NegativeNumberException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NumberFormatException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RoundingNecessaryException.php
 ┃ ┃ ┃ ┃ ┣ 📂Internal
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Calculator
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BcMathCalculator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GmpCalculator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NativeCalculator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Calculator.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜CalculatorRegistry.php
 ┃ ┃ ┃ ┃ ┣ 📜BigDecimal.php
 ┃ ┃ ┃ ┃ ┣ 📜BigInteger.php
 ┃ ┃ ┃ ┃ ┣ 📜BigNumber.php
 ┃ ┃ ┃ ┃ ┣ 📜BigRational.php
 ┃ ┃ ┃ ┃ ┗ 📜RoundingMode.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜phpstan.neon
 ┃ ┣ 📂carbonphp
 ┃ ┃ ┗ 📂carbon-doctrine-types
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂Carbon
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Doctrine
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonDoctrineType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonImmutableType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonTypeConverter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTimeDefaultPrecision.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTimeImmutableType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DateTimeType.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂composer
 ┃ ┃ ┣ 📜autoload_classmap.php
 ┃ ┃ ┣ 📜autoload_files.php
 ┃ ┃ ┣ 📜autoload_namespaces.php
 ┃ ┃ ┣ 📜autoload_psr4.php
 ┃ ┃ ┣ 📜autoload_real.php
 ┃ ┃ ┣ 📜autoload_static.php
 ┃ ┃ ┣ 📜ClassLoader.php
 ┃ ┃ ┣ 📜installed.json
 ┃ ┃ ┣ 📜installed.php
 ┃ ┃ ┣ 📜InstalledVersions.php
 ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┗ 📜platform_check.php
 ┃ ┣ 📂dflydev
 ┃ ┃ ┗ 📂dot-access-data
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DataException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPathException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜MissingPathException.php
 ┃ ┃ ┃ ┃ ┣ 📜Data.php
 ┃ ┃ ┃ ┃ ┣ 📜DataInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜Util.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂doctrine
 ┃ ┃ ┣ 📂deprecations
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂PHPUnit
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyDeprecations.php
 ┃ ┃ ┃ ┃ ┗ 📜Deprecation.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂inflector
 ┃ ┃ ┃ ┣ 📂docs
 ┃ ┃ ┃ ┃ ┗ 📂en
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.rst
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Rules
 ┃ ┃ ┃ ┃ ┃ ┣ 📂English
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inflectible.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uninflected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Esperanto
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inflectible.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uninflected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂French
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inflectible.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uninflected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Italian
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inflectible.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uninflected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂NorwegianBokmal
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inflectible.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uninflected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Portuguese
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inflectible.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uninflected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Spanish
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inflectible.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uninflected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Turkish
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inflectible.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uninflected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Pattern.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Patterns.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Ruleset.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Substitution.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Substitutions.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Transformation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Transformations.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Word.php
 ┃ ┃ ┃ ┃ ┣ 📜CachedWordInflector.php
 ┃ ┃ ┃ ┃ ┣ 📜GenericLanguageInflectorFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜Inflector.php
 ┃ ┃ ┃ ┃ ┣ 📜InflectorFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜Language.php
 ┃ ┃ ┃ ┃ ┣ 📜LanguageInflectorFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜NoopWordInflector.php
 ┃ ┃ ┃ ┃ ┣ 📜RulesetInflector.php
 ┃ ┃ ┃ ┃ ┗ 📜WordInflector.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂lexer
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜AbstractLexer.php
 ┃ ┃ ┃ ┃ ┗ 📜Token.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜UPGRADE.md
 ┃ ┣ 📂dragonmantank
 ┃ ┃ ┗ 📂cron-expression
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂Cron
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractField.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CronExpression.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DayOfMonthField.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DayOfWeekField.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FieldFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FieldFactoryInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FieldInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HoursField.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MinutesField.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜MonthField.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂egulias
 ┃ ┃ ┗ 📂email-validator
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┣ 📂CommentStrategy
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommentStrategy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DomainComment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LocalComment.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Comment.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomainLiteral.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomainPart.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DoubleQuote.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FoldingWhiteSpace.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IDLeftPart.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IDRightPart.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LocalPart.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PartParser.php
 ┃ ┃ ┃ ┃ ┣ 📂Result
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Reason
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AtextAfterCFWS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CharNotAllowed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommaInDomain.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommentsInIDRight.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsecutiveAt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsecutiveDot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CRLFAtTheEnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CRLFX2.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CRNoLF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DetailedReason.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DomainAcceptsNoMail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DomainHyphened.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DomainTooLong.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DotAtEnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DotAtStart.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyReason.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionFound.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectingATEXT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectingCTEXT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectingDomainLiteralClose.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectingDTEXT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LabelTooLong.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LocalOrReservedDomain.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoDNSRecord.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoDomainPart.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoLocalPart.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Reason.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RFCWarnings.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SpoofEmail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnableToGetDNSRecord.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnclosedComment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnclosedQuotedString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnOpenedComment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnusualElements.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidEmail.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MultipleErrors.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Result.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SpoofEmail.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidEmail.php
 ┃ ┃ ┃ ┃ ┣ 📂Validation
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜EmptyValidationList.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Extra
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SpoofCheckValidation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DNSCheckValidation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DNSGetRecordWrapper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DNSRecords.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailValidation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MessageIDValidation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MultipleValidationWithAnd.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoRFCWarningsValidation.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RFCValidation.php
 ┃ ┃ ┃ ┃ ┣ 📂Warning
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AddressLiteral.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CFWSNearAt.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CFWSWithFWS.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Comment.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DeprecatedComment.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomainLiteral.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailTooLong.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IPV6BadChar.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IPV6ColonEnd.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IPV6ColonStart.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IPV6Deprecated.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IPV6DoubleColon.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IPV6GroupCount.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IPV6MaxGroups.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LocalTooLong.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoDNSMXRecord.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObsoleteDTEXT.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜QuotedPart.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜QuotedString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TLD.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Warning.php
 ┃ ┃ ┃ ┃ ┣ 📜EmailLexer.php
 ┃ ┃ ┃ ┃ ┣ 📜EmailParser.php
 ┃ ┃ ┃ ┃ ┣ 📜EmailValidator.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageIDParser.php
 ┃ ┃ ┃ ┃ ┗ 📜Parser.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜CONTRIBUTING.md
 ┃ ┃ ┃ ┗ 📜LICENSE
 ┃ ┣ 📂fakerphp
 ┃ ┃ ┗ 📂faker
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Faker
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Calculator
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Ean.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Iban.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Isbn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Luhn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TCNo.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Container
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Container.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContainerBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContainerException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContainerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NotInContainerException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Core
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Barcode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Blood.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Coordinates.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Number.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Uuid.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Version.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Extension
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AddressExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BarcodeExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BloodExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColorExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompanyExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CountryExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTimeExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Extension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionNotFound.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GeneratorAwareExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GeneratorAwareExtensionTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Helper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NumberExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PersonExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumberExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VersionExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Guesser
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Name.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ORM
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂CakePHP
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColumnTypeGuesser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityPopulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Populator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Doctrine
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜backward-compatibility.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColumnTypeGuesser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityPopulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Populator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Mandango
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColumnTypeGuesser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityPopulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Populator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Propel
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColumnTypeGuesser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityPopulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Populator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Propel2
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColumnTypeGuesser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityPopulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Populator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Spot
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColumnTypeGuesser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityPopulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Populator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Provider
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ar_EG
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ar_JO
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ar_SA
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂at_AT
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂bg_BG
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂bn_BD
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Utils.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂cs_CZ
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂da_DK
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂de_AT
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂de_CH
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂de_DE
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂el_CY
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂el_GR
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_AU
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_CA
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_GB
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_HK
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_IN
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_NG
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_NZ
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_PH
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_SG
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_UG
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_US
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂en_ZA
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂es_AR
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂es_ES
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂es_PE
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂es_VE
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂et_EE
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂fa_IR
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂fi_FI
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂fr_BE
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂fr_CA
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂fr_CH
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂fr_FR
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂he_IL
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂hr_HR
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂hu_HU
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂hy_AM
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂id_ID
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂is_IS
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂it_CH
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂it_IT
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ja_JP
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ka_GE
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂kk_KZ
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ko_KR
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂lt_LT
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂lv_LV
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂me_ME
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂mn_MN
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ms_MY
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Miscellaneous.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂nb_NO
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ne_NP
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂nl_BE
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂nl_NL
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂pl_PL
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LicensePlate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂pt_BR
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜check_digit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂pt_PT
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ro_MD
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ro_RO
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ru_RU
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂sk_SK
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂sl_SI
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂sr_Cyrl_RS
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂sr_Latn_RS
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂sr_RS
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂sv_SE
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Municipality.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂th_TH
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂tr_TR
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂uk_UA
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂vi_VN
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂zh_CN
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂zh_TW
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Barcode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Base.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Biased.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Company.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlLorem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Image.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Internet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Lorem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Medical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Miscellaneous.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Payment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Person.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhoneNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UserAgent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Uuid.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChanceGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Documentor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Generator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UniqueGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidGenerator.php
 ┃ ┃ ┃ ┃ ┗ 📜autoload.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜rector-migrate.php
 ┃ ┣ 📂fidry
 ┃ ┃ ┗ 📂cpu-core-counter
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┣ 📜diagnose.php
 ┃ ┃ ┃ ┃ ┣ 📜execute.php
 ┃ ┃ ┃ ┃ ┗ 📜trace.php
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Executor
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessExecutor.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ProcOpenExecutor.php
 ┃ ┃ ┃ ┃ ┣ 📂Finder
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CmiCmdletLogicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CmiCmdletPhysicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CpuCoreFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CpuInfoFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DummyCpuCoreFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EnvVariableFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FinderRegistry.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HwLogicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HwPhysicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LscpuLogicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LscpuPhysicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NProcessorFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NProcFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NullCpuCoreFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OnlyInPowerShellFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OnlyOnOSFamilyFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcOpenBasedFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SkipOnOSFamilyFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WindowsRegistryLogicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WmicLogicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WmicPhysicalFinder.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜_NProcessorFinder.php
 ┃ ┃ ┃ ┃ ┣ 📜CpuCoreCounter.php
 ┃ ┃ ┃ ┃ ┣ 📜Diagnoser.php
 ┃ ┃ ┃ ┃ ┣ 📜NumberOfCpuCoreNotFound.php
 ┃ ┃ ┃ ┃ ┗ 📜ParallelisationResult.php
 ┃ ┃ ┃ ┣ 📜.envrc
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂filp
 ┃ ┃ ┗ 📂whoops
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂Whoops
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Formatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Frame.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FrameCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Inspector.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Handler
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallbackHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Handler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandlerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonResponseHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PlainTextHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrettyPageHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜XmlResponseHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Inspector
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InspectorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InspectorFactoryInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InspectorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜prism.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜whoops.base.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜clipboard.min.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜prism.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜whoops.base.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zepto.min.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜env_details.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜frames_container.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜frames_description.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜frame_code.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜frame_list.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜header.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜header_outer.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜layout.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜panel_details.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜panel_details_outer.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜panel_left.html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜panel_left_outer.html.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlDumperOutput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Misc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SystemFacade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TemplateHelper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Run.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RunInterface.php
 ┃ ┃ ┃ ┣ 📜.mailmap
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┣ 📂fruitcake
 ┃ ┃ ┗ 📂php-cors
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┗ 📜InvalidOptionException.php
 ┃ ┃ ┃ ┃ ┗ 📜CorsService.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂graham-campbell
 ┃ ┃ ┗ 📂result-type
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜Error.php
 ┃ ┃ ┃ ┃ ┣ 📜Result.php
 ┃ ┃ ┃ ┃ ┗ 📜Success.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE
 ┃ ┣ 📂guzzlehttp
 ┃ ┃ ┣ 📂guzzle
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Cookie
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CookieJar.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CookieJarInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileCookieJar.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SessionCookieJar.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SetCookie.php
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BadResponseException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClientException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GuzzleException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ServerException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TooManyRedirectsException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TransferException.php
 ┃ ┃ ┃ ┃ ┣ 📂Handler
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CurlFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CurlFactoryInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CurlHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CurlMultiHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EasyHandle.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HeaderProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MockHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Proxy.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StreamHandler.php
 ┃ ┃ ┃ ┃ ┣ 📜BodySummarizer.php
 ┃ ┃ ┃ ┃ ┣ 📜BodySummarizerInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Client.php
 ┃ ┃ ┃ ┃ ┣ 📜ClientInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ClientTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜functions.php
 ┃ ┃ ┃ ┃ ┣ 📜functions_include.php
 ┃ ┃ ┃ ┃ ┣ 📜HandlerStack.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageFormatter.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageFormatterInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Middleware.php
 ┃ ┃ ┃ ┃ ┣ 📜Pool.php
 ┃ ┃ ┃ ┃ ┣ 📜PrepareBodyMiddleware.php
 ┃ ┃ ┃ ┃ ┣ 📜RedirectMiddleware.php
 ┃ ┃ ┃ ┃ ┣ 📜RequestOptions.php
 ┃ ┃ ┃ ┃ ┣ 📜RetryMiddleware.php
 ┃ ┃ ┃ ┃ ┣ 📜TransferStats.php
 ┃ ┃ ┃ ┃ ┗ 📜Utils.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜package-lock.json
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜UPGRADING.md
 ┃ ┃ ┣ 📂promises
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜AggregateException.php
 ┃ ┃ ┃ ┃ ┣ 📜CancellationException.php
 ┃ ┃ ┃ ┃ ┣ 📜Coroutine.php
 ┃ ┃ ┃ ┃ ┣ 📜Create.php
 ┃ ┃ ┃ ┃ ┣ 📜Each.php
 ┃ ┃ ┃ ┃ ┣ 📜EachPromise.php
 ┃ ┃ ┃ ┃ ┣ 📜FulfilledPromise.php
 ┃ ┃ ┃ ┃ ┣ 📜Is.php
 ┃ ┃ ┃ ┃ ┣ 📜Promise.php
 ┃ ┃ ┃ ┃ ┣ 📜PromiseInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜PromisorInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜RejectedPromise.php
 ┃ ┃ ┃ ┃ ┣ 📜RejectionException.php
 ┃ ┃ ┃ ┃ ┣ 📜TaskQueue.php
 ┃ ┃ ┃ ┃ ┣ 📜TaskQueueInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜Utils.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂psr7
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┗ 📜MalformedUriException.php
 ┃ ┃ ┃ ┃ ┣ 📜AppendStream.php
 ┃ ┃ ┃ ┃ ┣ 📜BufferStream.php
 ┃ ┃ ┃ ┃ ┣ 📜CachingStream.php
 ┃ ┃ ┃ ┃ ┣ 📜DroppingStream.php
 ┃ ┃ ┃ ┃ ┣ 📜FnStream.php
 ┃ ┃ ┃ ┃ ┣ 📜Header.php
 ┃ ┃ ┃ ┃ ┣ 📜HttpFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜InflateStream.php
 ┃ ┃ ┃ ┃ ┣ 📜LazyOpenStream.php
 ┃ ┃ ┃ ┃ ┣ 📜LimitStream.php
 ┃ ┃ ┃ ┃ ┣ 📜Message.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜MimeType.php
 ┃ ┃ ┃ ┃ ┣ 📜MultipartStream.php
 ┃ ┃ ┃ ┃ ┣ 📜NoSeekStream.php
 ┃ ┃ ┃ ┃ ┣ 📜PumpStream.php
 ┃ ┃ ┃ ┃ ┣ 📜Query.php
 ┃ ┃ ┃ ┃ ┣ 📜Request.php
 ┃ ┃ ┃ ┃ ┣ 📜Response.php
 ┃ ┃ ┃ ┃ ┣ 📜Rfc7230.php
 ┃ ┃ ┃ ┃ ┣ 📜ServerRequest.php
 ┃ ┃ ┃ ┃ ┣ 📜Stream.php
 ┃ ┃ ┃ ┃ ┣ 📜StreamDecoratorTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜StreamWrapper.php
 ┃ ┃ ┃ ┃ ┣ 📜UploadedFile.php
 ┃ ┃ ┃ ┃ ┣ 📜Uri.php
 ┃ ┃ ┃ ┃ ┣ 📜UriComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜UriNormalizer.php
 ┃ ┃ ┃ ┃ ┣ 📜UriResolver.php
 ┃ ┃ ┃ ┃ ┗ 📜Utils.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂uri-template
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📜UriTemplate.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂hamcrest
 ┃ ┃ ┗ 📂hamcrest-php
 ┃ ┃ ┃ ┣ 📂generator
 ┃ ┃ ┃ ┃ ┣ 📂parts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜file_header.txt
 ┃ ┃ ┃ ┃ ┃ ┣ 📜functions_footer.txt
 ┃ ┃ ┃ ┃ ┃ ┣ 📜functions_header.txt
 ┃ ┃ ┃ ┃ ┃ ┣ 📜functions_imports.txt
 ┃ ┃ ┃ ┃ ┃ ┣ 📜matchers_footer.txt
 ┃ ┃ ┃ ┃ ┃ ┣ 📜matchers_header.txt
 ┃ ┃ ┃ ┃ ┃ ┗ 📜matchers_imports.txt
 ┃ ┃ ┃ ┃ ┣ 📜FactoryCall.php
 ┃ ┃ ┃ ┃ ┣ 📜FactoryClass.php
 ┃ ┃ ┃ ┃ ┣ 📜FactoryFile.php
 ┃ ┃ ┃ ┃ ┣ 📜FactoryGenerator.php
 ┃ ┃ ┃ ┃ ┣ 📜FactoryMethod.php
 ┃ ┃ ┃ ┃ ┣ 📜FactoryParameter.php
 ┃ ┃ ┃ ┃ ┣ 📜GlobalFunctionFile.php
 ┃ ┃ ┃ ┃ ┣ 📜run.php
 ┃ ┃ ┃ ┃ ┗ 📜StaticMethodFile.php
 ┃ ┃ ┃ ┣ 📂hamcrest
 ┃ ┃ ┃ ┃ ┣ 📂Hamcrest
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Arrays
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsArray.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsArrayContaining.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsArrayContainingInAnyOrder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsArrayContainingInOrder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsArrayContainingKey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsArrayContainingKeyValuePair.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsArrayWithSize.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MatchingOnce.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SeriesMatchingOnce.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Collection
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEmptyTraversable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IsTraversableWithSize.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Core
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AllOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CombinableMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DescribedAs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Every.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasToString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Is.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsAnything.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsCollectionContaining.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsIdentical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsInstanceOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsNot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsNull.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsSame.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsTypeOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Set.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShortcutCombination.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Internal
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SelfDescribingValue.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Number
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsCloseTo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜OrderingComparison.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Text
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEmptyString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEqualIgnoringCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEqualIgnoringWhiteSpace.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MatchesPattern.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringContains.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringContainsIgnoringCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringContainsInOrder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringEndsWith.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringStartsWith.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SubstringMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Type
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsArray.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsBoolean.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsCallable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsDouble.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsInteger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsNumeric.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsObject.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsResource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsScalar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IsString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Xml
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HasXPath.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AssertionError.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BaseDescription.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BaseMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Description.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DiagnosingMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FeatureMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Matcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MatcherAssert.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Matchers.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NullDescription.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SelfDescribing.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StringDescription.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TypeSafeDiagnosingMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TypeSafeMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Util.php
 ┃ ┃ ┃ ┃ ┗ 📜Hamcrest.php
 ┃ ┃ ┃ ┣ 📜.gitattributes
 ┃ ┃ ┃ ┣ 📜.gitignore
 ┃ ┃ ┃ ┣ 📜CHANGES.txt
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜CONTRIBUTING.md
 ┃ ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂jean85
 ┃ ┃ ┗ 📂pretty-package-versions
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProvidedPackageException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplacedPackageException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VersionMissingExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜PrettyVersions.php
 ┃ ┃ ┃ ┃ ┗ 📜Version.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜rector.php
 ┃ ┣ 📂laravel
 ┃ ┃ ┣ 📂breeze
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InstallCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InstallsApiStack.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InstallsBladeStack.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InstallsInertiaStacks.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜InstallsLivewireStack.php
 ┃ ┃ ┃ ┃ ┗ 📜BreezeServiceProvider.php
 ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┣ 📂api
 ┃ ┃ ┃ ┃ ┃ ┣ 📂app
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Http
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Controllers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticatedSessionController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationNotificationController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NewPasswordController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetLinkController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RegisteredUserController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyEmailController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜EnsureEmailIsVerified.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Requests
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LoginRequest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Providers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AppServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂config
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cors.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜sanctum.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂pest-tests
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RegistrationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExampleTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Unit
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExampleTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Pest.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂routes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜api.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜web.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📂tests
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RegistrationTest.php
 ┃ ┃ ┃ ┃ ┣ 📂default
 ┃ ┃ ┃ ┃ ┃ ┣ 📂app
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Http
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Controllers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticatedSessionController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfirmablePasswordController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationNotificationController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationPromptController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NewPasswordController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetLinkController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RegisteredUserController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyEmailController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Requests
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LoginRequest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileUpdateRequest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂View
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AppLayout.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GuestLayout.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂pest-tests
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordConfirmationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordUpdateTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RegistrationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExampleTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Unit
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExampleTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Pest.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜app.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜app.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜confirm-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forgot-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜login.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜register.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reset-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜verify-email.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜application-logo.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auth-session-status.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜danger-button.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dropdown-link.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dropdown.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜input-error.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜input-label.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜modal.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nav-link.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜primary-button.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜responsive-nav-link.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜secondary-button.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜text-input.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂layouts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜app.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜guest.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜navigation.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂profile
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂partials
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delete-user-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜update-password-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜update-profile-information-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜edit.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜dashboard.blade.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂routes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜web.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂tests
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordConfirmationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordUpdateTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RegistrationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileTest.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜postcss.config.js
 ┃ ┃ ┃ ┃ ┃ ┣ 📜tailwind.config.js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜vite.config.js
 ┃ ┃ ┃ ┃ ┣ 📂inertia-common
 ┃ ┃ ┃ ┃ ┃ ┣ 📂app
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Http
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Controllers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticatedSessionController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfirmablePasswordController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationNotificationController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationPromptController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NewPasswordController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetLinkController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RegisteredUserController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyEmailController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HandleInertiaRequests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Providers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AppServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂pest-tests
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PasswordUpdateTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileTest.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂routes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜web.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂tests
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PasswordUpdateTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileTest.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜.prettierrc
 ┃ ┃ ┃ ┃ ┃ ┣ 📜jsconfig.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜tailwind.config.js
 ┃ ┃ ┃ ┃ ┣ 📂inertia-react
 ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApplicationLogo.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Checkbox.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DangerButton.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dropdown.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InputError.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InputLabel.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Modal.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NavLink.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrimaryButton.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponsiveNavLink.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SecondaryButton.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TextInput.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Layouts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticatedLayout.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GuestLayout.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Pages
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfirmPassword.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForgotPassword.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Login.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Register.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResetPassword.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyEmail.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Profile
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Partials
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeleteUserForm.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UpdatePasswordForm.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UpdateProfileInformationForm.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Edit.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dashboard.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Welcome.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜app.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ssr.jsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜app.blade.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜.eslintrc.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜vite.config.js
 ┃ ┃ ┃ ┃ ┣ 📂inertia-react-ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApplicationLogo.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Checkbox.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DangerButton.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dropdown.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InputError.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InputLabel.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Modal.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NavLink.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrimaryButton.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponsiveNavLink.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SecondaryButton.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TextInput.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Layouts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticatedLayout.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GuestLayout.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Pages
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfirmPassword.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForgotPassword.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Login.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Register.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResetPassword.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyEmail.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Profile
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Partials
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeleteUserForm.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UpdatePasswordForm.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UpdateProfileInformationForm.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Edit.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dashboard.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Welcome.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜global.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜vite-env.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜app.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ssr.tsx
 ┃ ┃ ┃ ┃ ┃ ┣ 📜.eslintrc.json
 ┃ ┃ ┃ ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┃ ┃ ┃ ┣ 📂inertia-vue
 ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApplicationLogo.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Checkbox.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DangerButton.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dropdown.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DropdownLink.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InputError.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InputLabel.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Modal.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NavLink.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrimaryButton.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponsiveNavLink.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SecondaryButton.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TextInput.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Layouts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticatedLayout.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GuestLayout.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Pages
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfirmPassword.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForgotPassword.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Login.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Register.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResetPassword.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyEmail.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Profile
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Partials
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeleteUserForm.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UpdatePasswordForm.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UpdateProfileInformationForm.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Edit.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dashboard.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Welcome.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜app.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ssr.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜app.blade.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜.eslintrc.cjs
 ┃ ┃ ┃ ┃ ┃ ┗ 📜vite.config.js
 ┃ ┃ ┃ ┃ ┣ 📂inertia-vue-ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApplicationLogo.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Checkbox.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DangerButton.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dropdown.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DropdownLink.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InputError.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InputLabel.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Modal.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NavLink.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrimaryButton.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponsiveNavLink.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SecondaryButton.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TextInput.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Layouts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticatedLayout.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GuestLayout.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Pages
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfirmPassword.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForgotPassword.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Login.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Register.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResetPassword.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyEmail.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Profile
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Partials
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeleteUserForm.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UpdatePasswordForm.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UpdateProfileInformationForm.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Edit.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dashboard.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Welcome.vue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂types
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜global.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜index.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜vite-env.d.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜app.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ssr.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜.eslintrc.cjs
 ┃ ┃ ┃ ┃ ┃ ┗ 📜tsconfig.json
 ┃ ┃ ┃ ┃ ┣ 📂livewire
 ┃ ┃ ┃ ┃ ┃ ┗ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂livewire
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂layout
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜navigation.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂pages
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜confirm-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forgot-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜login.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜register.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reset-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜verify-email.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂profile
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delete-user-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜update-password-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜update-profile-information-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂welcome
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜navigation.blade.php
 ┃ ┃ ┃ ┃ ┣ 📂livewire-common
 ┃ ┃ ┃ ┃ ┃ ┣ 📂app
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Livewire
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Actions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Logout.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Forms
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LoginForm.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂pest-tests
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordConfirmationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordUpdateTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RegistrationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExampleTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Unit
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExampleTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Pest.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜action-message.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂layouts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜app.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜guest.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dashboard.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜profile.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜welcome.blade.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂routes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜web.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📂tests
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordConfirmationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordUpdateTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RegistrationTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProfileTest.php
 ┃ ┃ ┃ ┃ ┗ 📂livewire-functional
 ┃ ┃ ┃ ┃ ┃ ┗ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂livewire
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂layout
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜navigation.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂pages
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜confirm-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜forgot-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜login.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜register.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜reset-password.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜verify-email.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂profile
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜delete-user-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜update-password-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜update-profile-information-form.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂welcome
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜navigation.blade.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂framework
 ┃ ┃ ┃ ┣ 📂config
 ┃ ┃ ┃ ┃ ┣ 📜app.php
 ┃ ┃ ┃ ┃ ┣ 📜auth.php
 ┃ ┃ ┃ ┃ ┣ 📜broadcasting.php
 ┃ ┃ ┃ ┃ ┣ 📜cache.php
 ┃ ┃ ┃ ┃ ┣ 📜concurrency.php
 ┃ ┃ ┃ ┃ ┣ 📜cors.php
 ┃ ┃ ┃ ┃ ┣ 📜database.php
 ┃ ┃ ┃ ┃ ┣ 📜filesystems.php
 ┃ ┃ ┃ ┃ ┣ 📜hashing.php
 ┃ ┃ ┃ ┃ ┣ 📜logging.php
 ┃ ┃ ┃ ┃ ┣ 📜mail.php
 ┃ ┃ ┃ ┃ ┣ 📜queue.php
 ┃ ┃ ┃ ┃ ┣ 📜services.php
 ┃ ┃ ┃ ┃ ┣ 📜session.php
 ┃ ┃ ┃ ┃ ┗ 📜view.php
 ┃ ┃ ┃ ┣ 📂config-stubs
 ┃ ┃ ┃ ┃ ┗ 📜app.php
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂Illuminate
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Access
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GateEvaluated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthorizationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Gate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandlesAuthorization.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Response.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂make
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂layouts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜app.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ClearResetsCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Attempting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Authenticated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CurrentDeviceLogout.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Failed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Lockout.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Login.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Logout.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OtherDeviceLogout.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordReset.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetLinkSent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Registered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Validated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Verified.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Listeners
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SendEmailVerificationNotification.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Authenticate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticateWithBasicAuth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Authorize.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsureEmailIsVerified.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedirectIfAuthenticated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RequirePassword.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Notifications
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResetPassword.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyEmail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Passwords
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheTokenRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CanResetPassword.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseTokenRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordBroker.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordBrokerManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordResetServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TokenRepositoryInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Authenticatable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CreatesUserProviders.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseUserProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EloquentUserProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GenericUser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GuardHelpers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MustVerifyEmail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Recaller.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestGuard.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SessionGuard.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TokenGuard.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Broadcasting
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Broadcasters
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AblyBroadcaster.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Broadcaster.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogBroadcaster.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullBroadcaster.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PusherBroadcaster.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisBroadcaster.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UsePusherChannelConventions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnonymousEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Channel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EncryptedPrivateChannel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FakePendingBroadcast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithBroadcasting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithSockets.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingBroadcast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PresenceChannel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrivateChannel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UniqueBroadcastEvent.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Bus
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜BatchDispatched.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Batch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Batchable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BatchFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BatchRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BusServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChainedBatch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseBatchRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DynamoBatchRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingBatch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrunableBatchRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Queueable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UniqueLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UpdatedBatchJobCounts.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Cache
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜cache.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheTableCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClearCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForgetCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PruneStaleTagsCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheFlushed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheFlushFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheFlushing.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheHit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheMissed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForgettingKey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜KeyForgetFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜KeyForgotten.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜KeyWriteFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜KeyWritten.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RetrievingKey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RetrievingManyKeys.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WritingKey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WritingManyKeys.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂RateLimiting
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalLimit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Limit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Unlimited.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApcStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApcWrapper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DynamoDbLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DynamoDbStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasCacheLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Lock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LuaScripts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemcachedConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemcachedLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemcachedStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemoizedStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpRedisLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RateLimiter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisLock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisTaggedCache.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisTagSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Repository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RetrievesMultipleKeys.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SessionStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TaggableStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TaggedCache.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TagSet.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Collections
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Traits
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnumeratesValues.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TransformsToResourceCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Arr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Collection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Enumerable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜functions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜helpers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderCollectionProxy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ItemNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LazyCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MultipleItemsFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Concurrency
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InvokeSerializedClosureCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcurrencyManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcurrencyServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForkDriver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessDriver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SyncDriver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Conditionable
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Traits
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Conditionable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderWhenProxy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Config
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Repository.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallsCommands.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfiguresPrompts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CreatesMatchingTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasParameters.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithIO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithSignals.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PromptsForMissingInput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NewLineAware.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArtisanStarting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommandFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommandStarting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduledBackgroundTaskFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduledTaskFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduledTaskFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduledTaskSkipped.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ScheduledTaskStarting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜alert.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bullet-list.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜line.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜two-column-detail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Scheduling
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheAware.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheEventMutex.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheSchedulingMutex.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallbackEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommandBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Event.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventMutex.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesFrequencies.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingEventAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Schedule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduleClearCacheCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduleFinishCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduleInterruptCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduleListCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduleRunCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduleTestCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScheduleWorkCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SchedulingMutex.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂View
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Mutators
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsureDynamicContentIsHighlighted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsureNoPunctuation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsurePunctuation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜EnsureRelativePaths.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Alert.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Ask.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AskWithCompletion.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BulletList.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Choice.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Component.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Confirm.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Error.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Info.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Line.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Secret.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Success.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Task.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TwoColumnDetail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Warn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TaskResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Application.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BufferedConsoleOutput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheCommandMutex.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Command.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommandMutex.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfirmableTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContainerCommandLoader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GeneratorCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManuallyFailedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationGeneratorCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OutputStyle.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Parser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Prohibitable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PromptValidationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QuestionHelper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Signals.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Container
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Attributes
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Auth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Authenticated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Bind.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cache.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Config.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Context.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CurrentUser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Database.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Give.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Log.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteParameter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Scoped.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Singleton.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Storage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Tag.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BoundMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Container.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContextualBindingBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntryNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RewindableGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Util.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Access
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Authorizable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Gate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AuthenticatesRequests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Authenticatable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CanResetPassword.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Guard.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MustVerifyEmail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordBroker.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordBrokerFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StatefulGuard.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SupportsBasicAuth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UserProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Broadcasting
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Broadcaster.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasBroadcastChannel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldBeUnique.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldBroadcast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldBroadcastNow.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShouldRescue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Bus
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜QueueingDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Cache
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Lock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LockProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LockTimeoutException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Repository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Store.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concurrency
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Driver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Config
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Repository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Application.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Isolatable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Kernel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PromptsForMissingInput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Container
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BindingResolutionException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CircularDependencyException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Container.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContextualAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContextualBindingBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SelfBuilding.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Cookie
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜QueueingFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Database
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Eloquent
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Castable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CastsAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CastsInboundAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparesCastableAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeviatesCastableAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SerializesCastableAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SupportsPartialRelations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MigrationEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Query
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConditionExpression.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Expression.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcurrencyErrorDetector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LostConnectionDetector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ModelIdentifier.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Debug
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShouldntReport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Encryption
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DecryptException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Encrypter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EncryptException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StringEncrypter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldDispatchAfterCommit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShouldHandleEventsAfterCommit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Filesystem
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cloud.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Filesystem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LockTimeoutException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Foundation
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Application.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CachesConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CachesRoutes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MaintenanceMode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Hashing
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Hasher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Http
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Kernel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Log
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ContextLogProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Mail
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Attachable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mailable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mailer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MailQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Notifications
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Pagination
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CursorPaginator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LengthAwarePaginator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Paginator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Pipeline
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Hub.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Pipeline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Process
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokedProcess.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProcessResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Queue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClearableQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityResolver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Job.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Monitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Queue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueableCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueableEntity.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldBeEncrypted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldBeUnique.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldBeUniqueUntilProcessing.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShouldQueueAfterCommit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Redis
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Connection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Connector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LimiterTimeoutException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Routing
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BindingRegistrar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Registrar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UrlGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UrlRoutable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Session
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AuthenticatesSessions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Session.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Arrayable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CanBeEscapedWhenCastToString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeferrableProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeferringDisplayableValue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasOnceHash.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Htmlable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Jsonable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MessageBag.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MessageProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Renderable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Responsable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidatedData.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Translation
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasLocalePreference.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Loader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Translator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Validation
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilableRules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataAwareRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ImplicitRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokableRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UncompromisedVerifier.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidatesWhenResolved.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidationRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Validator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidatorAwareRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂View
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Engine.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜View.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ViewCompilationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Cookie
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AddQueuedCookiesToResponse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜EncryptCookies.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CookieJar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CookieServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CookieValuePrefix.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Database
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Capsule
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Manager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BuildsQueries.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BuildsWhereDateClauses.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesJsonPaths.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExplainsQueries.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesTransactions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ParsesSearchPath.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Connectors
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectionFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Connector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MariaDbConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MySqlConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostgresConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SQLiteConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SqlServerConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Factories
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜factory.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FactoryMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Migrations
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BaseCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FreshCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InstallCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrateCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrateMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RefreshCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResetCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RollbackCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StatusCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TableGuesser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Seeds
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜seeder.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SeedCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SeederMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WithoutModelEvents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseInspectionCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DbCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DumpCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MonitorCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PruneCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShowCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShowModelCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WipeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Eloquent
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Attributes
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Boot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CollectedBy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Initialize.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObservedBy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Scope.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScopedBy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UseEloquentBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UseFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsePolicy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UseResource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UseResourceCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Casts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayObject.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsArrayObject.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsEncryptedArrayObject.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsEncryptedCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsEnumArrayObject.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsEnumCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsFluent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsHtmlString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsStringable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsUri.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Attribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Json.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GuardsAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasEvents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasGlobalScopes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasRelationships.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasTimestamps.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasUlids.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasUniqueIds.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasUniqueStringIds.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasUuids.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasVersion4Uuids.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HidesAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreventsCircularRecursion.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueriesRelationships.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TransformsToResource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Factories
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BelongsToManyRelationship.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BelongsToRelationship.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CrossJoinSequence.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Relationship.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Sequence.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Relations
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsPivot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CanBeOneOfMany.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparesRelatedModels.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithDictionary.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithPivotTable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SupportsDefaultModels.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SupportsInverseRelations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BelongsTo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BelongsToMany.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasMany.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasManyThrough.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasOne.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasOneOrMany.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasOneOrManyThrough.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasOneThrough.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MorphMany.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MorphOne.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MorphOneOrMany.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MorphPivot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MorphTo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MorphToMany.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pivot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Relation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastableModelEventOccurred.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastsEvents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastsEventsAfterCommit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Collection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderBuilderProxy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidCastException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonEncodingException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MassAssignmentException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MassPrunable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MissingAttributeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Model.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModelInspector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModelNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingHasThroughRelationship.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Prunable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueEntityResolver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RelationNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Scope.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SoftDeletes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SoftDeletingScope.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectionEstablished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectionEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseBusy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseRefreshed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationEnded.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationsEnded.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationsEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationsPruned.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationsStarted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationStarted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModelPruningFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModelPruningStarting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModelsPruned.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoPendingMigrations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueryExecuted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SchemaDumped.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SchemaLoaded.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StatementPrepared.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TransactionBeginning.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TransactionCommitted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TransactionCommitting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TransactionRolledBack.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Migrations
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜migration.create.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜migration.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜migration.update.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseMigrationRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Migration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationCreator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationRepositoryInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Migrator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Query
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Grammars
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Grammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MariaDbGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MySqlGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostgresGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SQLiteGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SqlServerGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Processors
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MariaDbProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MySqlProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostgresProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Processor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SQLiteProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SqlServerProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Expression.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IndexHint.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JoinClause.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜JoinLateralClause.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Schema
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Grammars
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Grammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MariaDbGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MySqlGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostgresGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SQLiteGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SqlServerGrammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Blueprint.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlueprintState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ColumnDefinition.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForeignIdColumnDefinition.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForeignKeyDefinition.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IndexDefinition.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MariaDbBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MariaDbSchemaState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MySqlBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MySqlSchemaState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostgresBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostgresSchemaState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SchemaState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SQLiteBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SqliteSchemaState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SqlServerBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassMorphViolationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcurrencyErrorDetector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurationUrlParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Connection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectionResolver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectionResolverInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseTransactionRecord.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseTransactionsManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeadlockException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DetectsConcurrencyErrors.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DetectsLostConnections.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Grammar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LazyLoadingViolationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LostConnectionDetector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LostConnectionException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MariaDbConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultipleColumnsSelectedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultipleRecordsFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MySqlConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostgresConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueryException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RecordNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RecordsNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Seeder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SQLiteConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SQLiteDatabaseDoesNotExistException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SqlServerConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UniqueConstraintViolationException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Encryption
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Encrypter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EncryptionServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MissingAppKeyException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallQueuedListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜functions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokeQueuedClosure.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜QueuedClosure.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Filesystem
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AwsS3V3Adapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Filesystem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilesystemAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilesystemManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilesystemServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜functions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LocalFilesystemAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LockableFile.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ServeFile.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Foundation
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Access
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Authorizable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AuthorizesRequests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailVerificationRequest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜User.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Bootstrap
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BootProviders.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandleExceptions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LoadConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LoadEnvironmentVariables.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RegisterFacades.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RegisterProviders.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SetRequestForConsole.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Bus
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dispatchable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DispatchesJobs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingChain.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingClosureDispatch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PendingDispatch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ResolvesDumpSource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Configuration
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApplicationBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exceptions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Middleware.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜api-routes.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜broadcasting-routes.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cast.inbound.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cast.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜channel.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜class.invokable.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜class.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜config.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜console.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜echo-bootstrap-js.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜echo-js-ably.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜echo-js-pusher.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜echo-js-reverb.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜enum.backed.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜enum.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜event.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exception-render-report.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exception-render.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exception-report.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exception.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜interface.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜job.batched.queued.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜job.middleware.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜job.queued.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜job.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜listener.queued.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜listener.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜listener.typed.queued.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜listener.typed.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mail.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜maintenance-mode.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜markdown-mail.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜markdown-notification.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜markdown.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜model.morph-pivot.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜model.pivot.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜model.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜notification.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observer.plain.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜observer.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pest.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pest.unit.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜policy.plain.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜policy.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜provider.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜request.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜resource-collection.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜resource.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜routes.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜rule.implicit.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜rule.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scope.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜test.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜test.unit.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜trait.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜view-component.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜view-mail.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜view.pest.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜view.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜view.test.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AboutCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApiInstallCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastingInstallCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CastMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChannelListCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChannelMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClearCompiledCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CliDumper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClosureCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComponentMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigCacheCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigClearCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigPublishCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigShowCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DocsCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DownCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnumMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnvironmentCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnvironmentDecryptCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnvironmentEncryptCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventCacheCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventClearCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventGenerateCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventListCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithComposerPackages.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterfaceMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobMiddlewareMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Kernel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜KeyGenerateCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LangPublishCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListenerMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MailMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModelMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObserverMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OptimizeClearCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OptimizeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PackageDiscoverCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PolicyMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProviderMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueuedCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResourceMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteCacheCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteClearCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteListCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RuleMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScopeMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ServeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StorageLinkCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StorageUnlinkCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StubPublishCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TraitMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UpCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜VendorPublishCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ViewCacheCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ViewClearCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ViewMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DiagnosingHealth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DiscoverEvents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dispatchable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LocaleUpdated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MaintenanceModeDisabled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MaintenanceModeEnabled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PublishingStubs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Terminating.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VendorTagPublished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Renderer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Mappers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜BladeMapper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Frame.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Listener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Renderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜401.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜402.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜403.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜404.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜419.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜429.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜500.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜503.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜layout.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜minimal.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Whoops
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WhoopsExceptionRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WhoopsHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Handler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RegisterErrorViewPaths.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ReportableHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Http
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RequestHandled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExcludesPaths.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CheckForMaintenanceMode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConvertEmptyStringsToNull.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandlePrecognitiveRequests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokeDeferredCallbacks.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreventRequestsDuringMaintenance.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TransformsRequest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TrimStrings.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidateCsrfToken.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidatePostSize.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VerifyCsrfToken.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FormRequest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlDumper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Kernel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MaintenanceModeBypassCookie.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Providers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArtisanServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComposerServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleSupportServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FormRequestServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FoundationServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Queue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithUniqueJobs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Queueable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂renderer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂components
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂icons
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜alert.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜check.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chevron-left.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chevron-right.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chevrons-down-up.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chevrons-left.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chevrons-right.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chevrons-up-down.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜copy.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜database.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜folder-open.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜folder.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜globe.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜info.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜laravel-ascii.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜badge.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜empty-state.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜file-with-line.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜formatted-source.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜frame-code.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜frame.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜header.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜http-method.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜laravel-ascii-spotlight.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜layout.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜query.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜request-body.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜request-header.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜request-url.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜routing-parameter.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜routing.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜section-container.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜separator.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜syntax-highlight.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜topbar.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜trace.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜vendor-frame.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜vendor-frames.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scripts.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜styles.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜markdown.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜package-lock.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜package.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜scripts.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜show.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜styles.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜vite.config.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜health-up.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜server.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Routing
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrecognitionCallableDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PrecognitionControllerDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜facade.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Providers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RouteServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Testing
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithAuthentication.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithConsole.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithContainer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithDatabase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithDeprecationHandling.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithExceptionHandling.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithRedis.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithSession.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithTestCaseLifecycle.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithViews.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MakesHttpRequests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WithoutExceptionHandlingHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Traits
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CanConfigureMigrationCommands.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseMigrations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseTransactions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseTransactionsManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseTruncation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LazilyRefreshDatabase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RefreshDatabase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RefreshDatabaseState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WithConsoleEvents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WithFaker.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WithoutMiddleware.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Wormhole.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Validation
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidatesRequests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AliasLoader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Application.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheBasedMaintenanceMode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cloud.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComposerScripts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnvironmentDetector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileBasedMaintenanceMode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜helpers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Inspiring.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MaintenanceModeManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mix.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MixFileNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MixManifestNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PackageManifest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Precognition.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProviderRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Vite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ViteException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ViteManifestNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Hashing
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractHasher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Argon2IdHasher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgonHasher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BcryptHasher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HashManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HashServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Http
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Client
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DeterminesStatusCode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectionFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestSending.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ResponseReceived.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Batch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BatchInProgressException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectionException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HttpClientException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingRequest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pool.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Request.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Response.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseSequence.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StrayRequestException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CanBePrecognitive.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithContentTypes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithFlashData.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InteractsWithInput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HttpResponseException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MalformedUrlException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostTooLargeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ThrottleRequestsException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AddLinkHeadersForPreloadedAssets.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CheckResponseForModifications.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FrameGuard.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandleCors.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SetCacheHeaders.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TrustHosts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TrustProxies.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidatePathEncoding.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidatePostSize.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Json
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnonymousResourceCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonResource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PaginatedResourceResponse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResourceCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ResourceResponse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CollectsResources.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConditionallyLoadsAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DelegatesToResource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MergeValue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MissingValue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PotentiallyMissing.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Testing
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MimeType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileHelpers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonResponse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedirectResponse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Request.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Response.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamedEvent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UploadedFile.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂JsonSchema
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Types
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BooleanType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IntegerType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NumberType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Type.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonSchema.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonSchemaTypeFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Serializer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Log
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Context
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContextDehydrating.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ContextHydrated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContextLogProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContextServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Repository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MessageLogged.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜functions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Logger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ParsesLogConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Macroable
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Traits
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Macroable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Mail
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MessageSending.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MessageSent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Mailables
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Attachment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Content.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Envelope.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Headers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂html
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂themes
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜default.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜button.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜footer.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜header.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜layout.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜message.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜panel.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subcopy.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜table.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂text
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜button.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜footer.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜header.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜layout.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜message.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜panel.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜subcopy.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜table.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Transport
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayTransport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogTransport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResendTransport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SesTransport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SesV2Transport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Attachment.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mailable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mailer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MailManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MailServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Markdown.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Message.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingMail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SendQueuedMailable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SentMessage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TextMessage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Notifications
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Channels
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastChannel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseChannel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MailChannel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜notifications.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NotificationTableCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastNotificationCreated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationSending.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NotificationSent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Messages
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BroadcastMessage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseMessage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MailMessage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SimpleMessage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜email.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Action.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnonymousNotifiable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChannelManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseNotification.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseNotificationCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasDatabaseNotifications.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Notifiable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationSender.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RoutesNotifications.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SendQueuedNotifications.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Pagination
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bootstrap-4.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bootstrap-5.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜default.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜semantic-ui.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜simple-bootstrap-4.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜simple-bootstrap-5.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜simple-default.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜simple-tailwind.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜tailwind.blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractCursorPaginator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractPaginator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cursor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CursorPaginator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LengthAwarePaginator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PaginationServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PaginationState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Paginator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UrlWindow.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Pipeline
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Hub.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pipeline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PipelineServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Process
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessFailedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProcessTimedOutException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FakeInvokedProcess.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FakeProcessDescription.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FakeProcessResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FakeProcessSequence.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokedProcess.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokedProcessPool.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingProcess.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pipe.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pool.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessPoolResults.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProcessResult.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Queue
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Attributes
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeleteWhenMissingModels.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WithoutRelations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Capsule
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Manager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Connectors
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeanstalkdConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConnectorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SqsConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SyncConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜batches.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜failed_jobs.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜jobs.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BatchesTableCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClearCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FailedTableCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FlushFailedCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForgetFailedCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListenCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListFailedCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MonitorCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PruneBatchesCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PruneFailedJobsCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RestartCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RetryBatchCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RetryCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WorkCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobAttempted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobExceptionOccurred.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobPopped.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobPopping.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobProcessed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobProcessing.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobQueued.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobQueueing.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobReleasedAfterException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobRetryRequested.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobTimedOut.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Looping.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueBusy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WorkerStarting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WorkerStopping.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Failed
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CountableFailedJobProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseFailedJobProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseUuidFailedJobProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DynamoDbFailedJobProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FailedJobProviderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileFailedJobProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullFailedJobProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PrunableFailedJobProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Jobs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeanstalkdJob.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseJob.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseJobRecord.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FakeJob.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Job.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobName.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisJob.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SqsJob.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SyncJob.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FailOnException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RateLimited.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RateLimitedWithRedis.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Skip.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SkipIfBatchCancelled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ThrottlesExceptions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ThrottlesExceptionsWithRedis.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WithoutOverlapping.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeanstalkdQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallQueuedClosure.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallQueuedHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPayloadException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Listener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListenerOptions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LuaScripts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManuallyFailedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MaxAttemptsExceededException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Queue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QueueServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SerializesAndRestoresModelIdentifiers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SerializesModels.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SqsQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SyncQueue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TimeoutExceededException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Worker.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WorkerOptions.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Redis
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Connections
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Connection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PacksPhpRedisValues.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpRedisClusterConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpRedisConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PredisClusterConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PredisConnection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Connectors
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpRedisConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PredisConnector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CommandExecuted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Limiters
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcurrencyLimiter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcurrencyLimiterBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DurationLimiter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DurationLimiterBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RedisServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Routing
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.api.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.invokable.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.model.api.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.model.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.nested.api.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.nested.singleton.api.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.nested.singleton.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.nested.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.plain.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.singleton.api.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.singleton.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜controller.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜middleware.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ControllerMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MiddlewareMakeCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallableDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ControllerDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Controllers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasMiddleware.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Middleware.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreparingResponse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponsePrepared.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteMatched.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Routing.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BackedEnumCaseNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidSignatureException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MissingRateLimiterException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamedResponseException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UrlGenerationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Matching
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HostValidator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodValidator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SchemeValidator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UriValidator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidatorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubstituteBindings.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ThrottleRequests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ThrottleRequestsWithRedis.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidateSignature.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractRouteCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallableDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompiledRouteCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Controller.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ControllerDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ControllerMiddlewareOptions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CreatesRegularExpressionRouteConstraints.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FiltersControllerMiddleware.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ImplicitRouteBinding.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MiddlewareNameResolver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingResourceRegistration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingSingletonResourceRegistration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pipeline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedirectController.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Redirector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResolvesRouteDependencies.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResourceRegistrar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Route.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteAction.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteBinding.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteCollectionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteDependencyResolverTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteFileRegistrar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteGroup.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteParameterBinder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Router.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteRegistrar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteSignatureParameters.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteUri.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteUrlGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RoutingServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SortedMiddleware.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UrlGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ViewController.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Session
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜database.stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SessionTableCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticateSession.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StartSession.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArraySessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheBasedSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CookieSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EncryptedStore.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExistenceAwareInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SessionManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SessionServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Store.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SymfonySessionDecorator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TokenMismatchException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Defer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeferredCallback.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DeferredCallbackCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MathException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Facades
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜App.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Artisan.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Auth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Blade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Broadcast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Bus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cache.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Concurrency.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Config.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Context.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cookie.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Crypt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Date.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Event.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exceptions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Gate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Hash.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Http.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Lang.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Log.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mail.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MaintenanceMode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Notification.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParallelTesting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Password.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pipeline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Process.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Queue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RateLimiter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Redirect.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Redis.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Request.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Response.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Route.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Schedule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Schema.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Session.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Storage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜URL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Validator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜View.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Vite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Testing
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Fakes
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BatchFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BatchRepositoryFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BusFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChainedBatchTruthTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionHandlerFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Fake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MailFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotificationFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingBatchFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingChainFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingMailFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜QueueFake.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Traits
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CapsuleManagerTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dumpable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForwardsCalls.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithData.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Localizable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectsClosures.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Tappable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AggregateServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Benchmark.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Carbon.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Composer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurationUrlParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultProviders.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EncodedHtmlString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Env.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Fluent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜functions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜helpers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderTapProxy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InteractsWithTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Js.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Lottery.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Manager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MessageBag.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultipleInstanceManager.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NamespacedItemResolver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Number.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Once.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Onceable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Optional.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pluralizer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessUtils.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Reflector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Sleep.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Str.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Stringable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Timebox.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Uri.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UriQueryString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidatedInput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ViewErrorBag.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Testing
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssertsStatusCodes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RunsInParallel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestDatabases.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Constraints
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArraySubset.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CountInDatabase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasInDatabase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotSoftDeletedInDatabase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SeeInOrder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SoftDeletedInDatabase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Fluent
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Debugging.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Has.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Interaction.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Matching.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AssertableJson.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Assert.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssertableJsonString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LoggedExceptionCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParallelConsoleOutput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParallelRunner.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParallelTesting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParallelTestingServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PendingCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestComponent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestResponse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestResponseAssert.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestView.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Translation
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂lang
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂en
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜auth.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pagination.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜passwords.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜validation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayLoader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CreatesPotentiallyTranslatedStrings.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileLoader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MessageSelector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PotentiallyTranslatedString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TranslationServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Translator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Validation
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilterEmailValidation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FormatsMessages.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplacesAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidatesAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Rules
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Can.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Contains.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabaseRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Date.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dimensions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoesntContain.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Email.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Enum.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExcludeIf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exists.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ImageFile.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜In.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotIn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Numeric.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Password.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProhibitedIf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiredIf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Unique.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClosureValidationRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConditionalRules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabasePresenceVerifier.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DatabasePresenceVerifierInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokableValidationRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NestedRules.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotPwnedVerifier.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PresenceVerifierInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnauthorizedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidatesWhenResolvedTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidationData.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidationRuleParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidationServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Validator.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📂View
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Compilers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesAuthorizations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesClasses.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesComments.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesComponents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesConditionals.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesContexts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesEchos.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesErrors.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesFragments.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesHelpers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesIncludes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesInjections.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesJs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesJson.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesLayouts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesLoops.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesRawPhp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesSessions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesStacks.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesStyles.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilesTranslations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CompilesUseStatements.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BladeCompiler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Compiler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ComponentTagCompiler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesComponents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesEvents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesFragments.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesLayouts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesLoops.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ManagesStacks.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ManagesTranslations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Engines
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CompilerEngine.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Engine.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EngineResolver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileEngine.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhpEngine.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Middleware
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShareErrorsFromSession.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnonymousComponent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AppendableAttributeValue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Component.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComponentAttributeBag.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComponentSlot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DynamicComponent.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileViewFinder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokableComponentVariable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜View.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ViewException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ViewFinderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ViewName.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ViewServiceProvider.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┣ 📜pint.json
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂pail
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Commands
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PailCommand.php
 ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Printer.php
 ┃ ┃ ┃ ┃ ┣ 📂Guards
 ┃ ┃ ┃ ┃ ┃ ┗ 📜EnsurePcntlIsAvailable.php
 ┃ ┃ ┃ ┃ ┣ 📂Printers
 ┃ ┃ ┃ ┃ ┃ ┗ 📜CliPrinter.php
 ┃ ┃ ┃ ┃ ┣ 📂ValueObjects
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Origin
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Console.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Http.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Queue.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜MessageLogged.php
 ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┣ 📜Files.php
 ┃ ┃ ┃ ┃ ┣ 📜Handler.php
 ┃ ┃ ┃ ┃ ┣ 📜LoggerFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜Options.php
 ┃ ┃ ┃ ┃ ┣ 📜PailServiceProvider.php
 ┃ ┃ ┃ ┃ ┗ 📜ProcessFactory.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┣ 📂pint
 ┃ ┃ ┃ ┣ 📂builds
 ┃ ┃ ┃ ┃ ┗ 📜pint
 ┃ ┃ ┃ ┣ 📂overrides
 ┃ ┃ ┃ ┃ ┗ 📂Runner
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Parallel
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProcessFactory.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┣ 📂prompts
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Colors.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Cursor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Erase.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Events.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FakesInputOutput.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Fallback.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Interactivity.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scrolling.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Termwind.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Themes.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Truncation.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TypedValue.php
 ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FormRevertedException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NonInteractiveValidationException.php
 ┃ ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BufferedConsoleOutput.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ConsoleOutput.php
 ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Result.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Utils.php
 ┃ ┃ ┃ ┃ ┣ 📂Themes
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Scrolling.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Default
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DrawsBoxes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DrawsScrollbars.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InteractsWithStrings.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClearRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfirmPromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultiSearchPromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultiSelectPromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoteRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PasswordPromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PausePromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProgressRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Renderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SearchPromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SelectPromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SpinnerRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SuggestPromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TextareaPromptRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TextPromptRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📜Clear.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfirmPrompt.php
 ┃ ┃ ┃ ┃ ┣ 📜FormBuilder.php
 ┃ ┃ ┃ ┃ ┣ 📜FormStep.php
 ┃ ┃ ┃ ┃ ┣ 📜helpers.php
 ┃ ┃ ┃ ┃ ┣ 📜Key.php
 ┃ ┃ ┃ ┃ ┣ 📜MultiSearchPrompt.php
 ┃ ┃ ┃ ┃ ┣ 📜MultiSelectPrompt.php
 ┃ ┃ ┃ ┃ ┣ 📜Note.php
 ┃ ┃ ┃ ┃ ┣ 📜PasswordPrompt.php
 ┃ ┃ ┃ ┃ ┣ 📜PausePrompt.php
 ┃ ┃ ┃ ┃ ┣ 📜Progress.php
 ┃ ┃ ┃ ┃ ┣ 📜Prompt.php
 ┃ ┃ ┃ ┃ ┣ 📜SearchPrompt.php
 ┃ ┃ ┃ ┃ ┣ 📜SelectPrompt.php
 ┃ ┃ ┃ ┃ ┣ 📜Spinner.php
 ┃ ┃ ┃ ┃ ┣ 📜SuggestPrompt.php
 ┃ ┃ ┃ ┃ ┣ 📜Table.php
 ┃ ┃ ┃ ┃ ┣ 📜Terminal.php
 ┃ ┃ ┃ ┃ ┣ 📜TextareaPrompt.php
 ┃ ┃ ┃ ┃ ┗ 📜TextPrompt.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┣ 📜phpunit.xml
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂sail
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┗ 📜sail
 ┃ ┃ ┃ ┣ 📂database
 ┃ ┃ ┃ ┃ ┣ 📂mariadb
 ┃ ┃ ┃ ┃ ┃ ┗ 📜create-testing-database.sh
 ┃ ┃ ┃ ┃ ┣ 📂mysql
 ┃ ┃ ┃ ┃ ┃ ┗ 📜create-testing-database.sh
 ┃ ┃ ┃ ┃ ┗ 📂pgsql
 ┃ ┃ ┃ ┃ ┃ ┗ 📜create-testing-database.sql
 ┃ ┃ ┃ ┣ 📂runtimes
 ┃ ┃ ┃ ┃ ┣ 📂8.0
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dockerfile
 ┃ ┃ ┃ ┃ ┃ ┣ 📜php.ini
 ┃ ┃ ┃ ┃ ┃ ┣ 📜start-container
 ┃ ┃ ┃ ┃ ┃ ┗ 📜supervisord.conf
 ┃ ┃ ┃ ┃ ┣ 📂8.1
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dockerfile
 ┃ ┃ ┃ ┃ ┃ ┣ 📜php.ini
 ┃ ┃ ┃ ┃ ┃ ┣ 📜start-container
 ┃ ┃ ┃ ┃ ┃ ┗ 📜supervisord.conf
 ┃ ┃ ┃ ┃ ┣ 📂8.2
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dockerfile
 ┃ ┃ ┃ ┃ ┃ ┣ 📜php.ini
 ┃ ┃ ┃ ┃ ┃ ┣ 📜start-container
 ┃ ┃ ┃ ┃ ┃ ┗ 📜supervisord.conf
 ┃ ┃ ┃ ┃ ┣ 📂8.3
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dockerfile
 ┃ ┃ ┃ ┃ ┃ ┣ 📜php.ini
 ┃ ┃ ┃ ┃ ┃ ┣ 📜start-container
 ┃ ┃ ┃ ┃ ┃ ┗ 📜supervisord.conf
 ┃ ┃ ┃ ┃ ┗ 📂8.4
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dockerfile
 ┃ ┃ ┃ ┃ ┃ ┣ 📜php.ini
 ┃ ┃ ┃ ┃ ┃ ┣ 📜start-container
 ┃ ┃ ┃ ┃ ┃ ┗ 📜supervisord.conf
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InteractsWithDockerComposeServices.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AddCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InstallCommand.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PublishCommand.php
 ┃ ┃ ┃ ┃ ┗ 📜SailServiceProvider.php
 ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┣ 📜compose.stub
 ┃ ┃ ┃ ┃ ┣ 📜devcontainer.stub
 ┃ ┃ ┃ ┃ ┣ 📜mailpit.stub
 ┃ ┃ ┃ ┃ ┣ 📜mariadb.stub
 ┃ ┃ ┃ ┃ ┣ 📜meilisearch.stub
 ┃ ┃ ┃ ┃ ┣ 📜memcached.stub
 ┃ ┃ ┃ ┃ ┣ 📜minio.stub
 ┃ ┃ ┃ ┃ ┣ 📜mongodb.stub
 ┃ ┃ ┃ ┃ ┣ 📜mysql.stub
 ┃ ┃ ┃ ┃ ┣ 📜pgsql.stub
 ┃ ┃ ┃ ┃ ┣ 📜rabbitmq.stub
 ┃ ┃ ┃ ┃ ┣ 📜redis.stub
 ┃ ┃ ┃ ┃ ┣ 📜selenium.stub
 ┃ ┃ ┃ ┃ ┣ 📜soketi.stub
 ┃ ┃ ┃ ┃ ┣ 📜typesense.stub
 ┃ ┃ ┃ ┃ ┗ 📜valkey.stub
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂serializable-closure
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Serializable.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Signer.php
 ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidSignatureException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MissingSecretKeyException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PhpVersionNotSupportedException.php
 ┃ ┃ ┃ ┃ ┣ 📂Serializers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Native.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Signed.php
 ┃ ┃ ┃ ┃ ┣ 📂Signers
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Hmac.php
 ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClosureScope.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClosureStream.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectionClosure.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SelfReference.php
 ┃ ┃ ┃ ┃ ┣ 📜SerializableClosure.php
 ┃ ┃ ┃ ┃ ┗ 📜UnsignedSerializableClosure.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂tinker
 ┃ ┃ ┃ ┣ 📂config
 ┃ ┃ ┃ ┃ ┗ 📜tinker.php
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TinkerCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜ClassAliasAutoloader.php
 ┃ ┃ ┃ ┃ ┣ 📜TinkerCaster.php
 ┃ ┃ ┃ ┃ ┗ 📜TinkerServiceProvider.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂league
 ┃ ┃ ┣ 📂commonmark
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Delimiter
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Processor
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheableDelimiterProcessorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DelimiterProcessorCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DelimiterProcessorCollectionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DelimiterProcessorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StaggeredDelimiterProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Bracket.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Delimiter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DelimiterInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DelimiterParser.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜DelimiterStack.php
 ┃ ┃ ┃ ┃ ┣ 📂Environment
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Environment.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EnvironmentAwareInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EnvironmentBuilderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜EnvironmentInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractEvent.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DocumentParsedEvent.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DocumentPreParsedEvent.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DocumentPreRenderEvent.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DocumentRenderedEvent.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ListenerData.php
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AlreadyInitializedException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CommonMarkException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IOException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MissingDependencyException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UnexpectedEncodingException.php
 ┃ ┃ ┃ ┃ ┣ 📂Extension
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Attributes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AttributesListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Attributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AttributesInline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AttributesBlockContinueParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AttributesBlockStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AttributesInlineParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AttributesHelper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AttributesExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Autolink
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AutolinkExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailAutolinkParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UrlAutolinkParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂CommonMark
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Delimiter
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Processor
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜EmphasisDelimiterProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Block
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockQuote.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FencedCode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Heading.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlBlock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IndentedCode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListBlock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListData.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListItem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ThematicBreak.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Inline
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractWebResource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Code.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Emphasis.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlInline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Image.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Link.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Strong.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Block
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockQuoteParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockQuoteStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FencedCodeParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FencedCodeStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HeadingParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HeadingStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlBlockParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlBlockStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IndentedCodeParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IndentedCodeStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListBlockParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListBlockStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListItemParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ThematicBreakParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ThematicBreakStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Inline
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AutolinkParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BacktickParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BangParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CloseBracketParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EntityParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EscapableParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlInlineParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜OpenBracketParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Renderer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Block
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockQuoteRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FencedCodeRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HeadingRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlBlockRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IndentedCodeRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListBlockRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListItemRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ThematicBreakRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Inline
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmphasisRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlInlineRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ImageRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LinkRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StrongRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CommonMarkCoreExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂DefaultAttributes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApplyDefaultAttributesProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DefaultAttributesExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂DescriptionList
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsecutiveDescriptionListMerger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LooseDescriptionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Description.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DescriptionList.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DescriptionTerm.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DescriptionContinueParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DescriptionListContinueParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DescriptionStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DescriptionTermContinueParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Renderer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DescriptionListRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DescriptionRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DescriptionTermRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DescriptionListExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂DisallowedRawHtml
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DisallowedRawHtmlExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DisallowedRawHtmlRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Embed
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Bridge
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜OscaroteroEmbedAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DomainFilteringAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Embed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmbedAdapterInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmbedExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmbedParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmbedProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmbedRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜EmbedStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ExternalLink
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExternalLinkExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExternalLinkProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Footnote
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnonymousFootnotesListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FixOrphanedFootnotesAndRefsListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GatherFootnotesListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NumberFootnotesListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Footnote.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FootnoteBackref.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FootnoteContainer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FootnoteRef.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnonymousFootnoteRefParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FootnoteParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FootnoteRefParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FootnoteStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Renderer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FootnoteBackrefRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FootnoteContainerRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FootnoteRefRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FootnoteRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FootnoteExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂FrontMatter
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Data
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FrontMatterDataParserInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LibYamlFrontMatterParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SymfonyYamlFrontMatterParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InvalidFrontMatterException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Input
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MarkdownInputWithFrontMatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Listener
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FrontMatterPostRenderListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FrontMatterPreParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RenderedContentWithFrontMatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FrontMatterExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FrontMatterParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FrontMatterParserInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FrontMatterProviderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂HeadingPermalink
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HeadingPermalink.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HeadingPermalinkExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HeadingPermalinkProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HeadingPermalinkRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂InlinesOnly
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InlinesOnlyExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Mention
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Generator
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallbackGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MentionGeneratorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StringTemplateLinkGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mention.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MentionExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MentionParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂SmartPunct
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DashParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EllipsesParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Quote.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QuoteParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜QuoteProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaceUnpairedQuotesListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SmartPunctExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Strikethrough
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Strikethrough.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StrikethroughDelimiterProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StrikethroughExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StrikethroughRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Table
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Table.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableCell.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableCellRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableRow.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableRowRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableSection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableSectionRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TableStartParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TableOfContents
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableOfContents.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TableOfContentsPlaceholder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Normalizer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsIsNormalizerStrategy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FlatNormalizerStrategy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NormalizerStrategyInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RelativeNormalizerStrategy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableOfContentsBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableOfContentsExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableOfContentsGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableOfContentsGeneratorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableOfContentsPlaceholderParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TableOfContentsPlaceholderRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TableOfContentsRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TaskList
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TaskListExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TaskListItemMarker.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TaskListItemMarkerParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TaskListItemMarkerRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurableExtensionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜GithubFlavoredMarkdownExtension.php
 ┃ ┃ ┃ ┃ ┣ 📂Input
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkdownInput.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜MarkdownInputInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Block
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractBlock.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Document.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Paragraph.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TightBlockInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Inline
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractInline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractStringContainer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AdjacentTextMerger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DelimitedInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Newline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Query
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AndExpr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpressionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜OrExpr.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Node.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeWalker.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeWalkerEvent.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Query.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RawMarkupContainerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StringContainerHelper.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StringContainerInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Normalizer
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SlugNormalizer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TextNormalizer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TextNormalizerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UniqueSlugNormalizer.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UniqueSlugNormalizerInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RenderedContent.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RenderedContentInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Block
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractBlockContinueParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockContinue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockContinueParserInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockContinueParserWithInlinesInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockStart.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BlockStartParserInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DocumentBlockParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParagraphParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SkipLinesStartingWithLettersParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Inline
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InlineParserInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InlineParserMatch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NewlineParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Cursor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CursorState.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InlineParserContext.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InlineParserEngine.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InlineParserEngineInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkdownParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkdownParserInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkdownParserState.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkdownParserStateInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ParserLogicException.php
 ┃ ┃ ┃ ┃ ┣ 📂Reference
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MemoryLimitedReferenceMap.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Reference.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReferenceableInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReferenceInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReferenceMap.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReferenceMapInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ReferenceParser.php
 ┃ ┃ ┃ ┃ ┣ 📂Renderer
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Block
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DocumentRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ParagraphRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Inline
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NewlineRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TextRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildNodeRendererInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DocumentRendererInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlDecorator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkdownRendererInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeRendererInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NoMatchingRendererException.php
 ┃ ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Html5EntityDecoder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlFilter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LinkParserHelper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PrioritizedList.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RegexHelper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SpecReader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UrlEncoder.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Xml.php
 ┃ ┃ ┃ ┃ ┣ 📂Xml
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FallbackNodeXmlRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkdownToXmlConverter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜XmlNodeRendererInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜XmlRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📜CommonMarkConverter.php
 ┃ ┃ ┃ ┃ ┣ 📜ConverterInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜GithubFlavoredMarkdownConverter.php
 ┃ ┃ ┃ ┃ ┣ 📜MarkdownConverter.php
 ┃ ┃ ┃ ┃ ┗ 📜MarkdownConverterInterface.php
 ┃ ┃ ┃ ┣ 📜.phpstorm.meta.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂config
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurationExceptionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidConfigurationException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownOptionException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidationException.php
 ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfigurationAwareInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfigurationBuilderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfigurationInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfigurationProviderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜MutableConfigurationInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ReadOnlyConfiguration.php
 ┃ ┃ ┃ ┃ ┗ 📜SchemaBuilderInterface.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂flysystem
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂UnixVisibility
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PortableVisibilityConverter.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VisibilityConverter.php
 ┃ ┃ ┃ ┃ ┣ 📂UrlGeneration
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChainedPublicUrlGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PrefixPublicUrlGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PublicUrlGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShardedPrefixPublicUrlGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TemporaryUrlGenerator.php
 ┃ ┃ ┃ ┃ ┣ 📜CalculateChecksumFromStream.php
 ┃ ┃ ┃ ┃ ┣ 📜ChecksumAlgoIsNotSupported.php
 ┃ ┃ ┃ ┃ ┣ 📜ChecksumProvider.php
 ┃ ┃ ┃ ┃ ┣ 📜Config.php
 ┃ ┃ ┃ ┃ ┣ 📜CorruptedPathDetected.php
 ┃ ┃ ┃ ┃ ┣ 📜DecoratedAdapter.php
 ┃ ┃ ┃ ┃ ┣ 📜DirectoryAttributes.php
 ┃ ┃ ┃ ┃ ┣ 📜DirectoryListing.php
 ┃ ┃ ┃ ┃ ┣ 📜FileAttributes.php
 ┃ ┃ ┃ ┃ ┣ 📜Filesystem.php
 ┃ ┃ ┃ ┃ ┣ 📜FilesystemAdapter.php
 ┃ ┃ ┃ ┃ ┣ 📜FilesystemException.php
 ┃ ┃ ┃ ┃ ┣ 📜FilesystemOperationFailed.php
 ┃ ┃ ┃ ┃ ┣ 📜FilesystemOperator.php
 ┃ ┃ ┃ ┃ ┣ 📜FilesystemReader.php
 ┃ ┃ ┃ ┃ ┣ 📜FilesystemWriter.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidStreamProvided.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidVisibilityProvided.php
 ┃ ┃ ┃ ┃ ┣ 📜MountManager.php
 ┃ ┃ ┃ ┃ ┣ 📜PathNormalizer.php
 ┃ ┃ ┃ ┃ ┣ 📜PathPrefixer.php
 ┃ ┃ ┃ ┃ ┣ 📜PathTraversalDetected.php
 ┃ ┃ ┃ ┃ ┣ 📜PortableVisibilityGuard.php
 ┃ ┃ ┃ ┃ ┣ 📜ProxyArrayAccessToProperties.php
 ┃ ┃ ┃ ┃ ┣ 📜ResolveIdenticalPathConflict.php
 ┃ ┃ ┃ ┃ ┣ 📜StorageAttributes.php
 ┃ ┃ ┃ ┃ ┣ 📜SymbolicLinkEncountered.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToCheckDirectoryExistence.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToCheckExistence.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToCheckFileExistence.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToCopyFile.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToCreateDirectory.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToDeleteDirectory.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToDeleteFile.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToGeneratePublicUrl.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToGenerateTemporaryUrl.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToListContents.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToMountFilesystem.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToMoveFile.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToProvideChecksum.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToReadFile.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToResolveFilesystemMount.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToRetrieveMetadata.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToSetVisibility.php
 ┃ ┃ ┃ ┃ ┣ 📜UnableToWriteFile.php
 ┃ ┃ ┃ ┃ ┣ 📜UnreadableFileEncountered.php
 ┃ ┃ ┃ ┃ ┣ 📜Visibility.php
 ┃ ┃ ┃ ┃ ┗ 📜WhitespacePathNormalizer.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜INFO.md
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┃ ┣ 📂flysystem-local
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜FallbackMimeTypeDetector.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜LocalFilesystemAdapter.php
 ┃ ┃ ┣ 📂mime-type-detection
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜EmptyExtensionToMimeTypeMap.php
 ┃ ┃ ┃ ┃ ┣ 📜ExtensionLookup.php
 ┃ ┃ ┃ ┃ ┣ 📜ExtensionMimeTypeDetector.php
 ┃ ┃ ┃ ┃ ┣ 📜ExtensionToMimeTypeMap.php
 ┃ ┃ ┃ ┃ ┣ 📜FinfoMimeTypeDetector.php
 ┃ ┃ ┃ ┃ ┣ 📜GeneratedExtensionToMimeTypeMap.php
 ┃ ┃ ┃ ┃ ┣ 📜MimeTypeDetector.php
 ┃ ┃ ┃ ┃ ┗ 📜OverridingExtensionToMimeTypeMap.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE
 ┃ ┃ ┣ 📂uri
 ┃ ┃ ┃ ┣ 📂UriTemplate
 ┃ ┃ ┃ ┃ ┣ 📜Expression.php
 ┃ ┃ ┃ ┃ ┣ 📜Operator.php
 ┃ ┃ ┃ ┃ ┣ 📜Template.php
 ┃ ┃ ┃ ┃ ┣ 📜TemplateCanNotBeExpanded.php
 ┃ ┃ ┃ ┃ ┣ 📜VariableBag.php
 ┃ ┃ ┃ ┃ ┗ 📜VarSpecifier.php
 ┃ ┃ ┃ ┣ 📜BaseUri.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Http.php
 ┃ ┃ ┃ ┣ 📜HttpFactory.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Uri.php
 ┃ ┃ ┃ ┣ 📜UriInfo.php
 ┃ ┃ ┃ ┣ 📜UriResolver.php
 ┃ ┃ ┃ ┗ 📜UriTemplate.php
 ┃ ┃ ┗ 📂uri-interfaces
 ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┣ 📜AuthorityInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜DataPathInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜DomainHostInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜FragmentInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜HostInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜IpHostInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜PathInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜PortInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜QueryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜SegmentedPathInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜UriAccess.php
 ┃ ┃ ┃ ┃ ┣ 📜UriComponentInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜UriException.php
 ┃ ┃ ┃ ┃ ┣ 📜UriInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜UserInfoInterface.php
 ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┣ 📜ConversionFailed.php
 ┃ ┃ ┃ ┃ ┣ 📜MissingFeature.php
 ┃ ┃ ┃ ┃ ┣ 📜OffsetOutOfBounds.php
 ┃ ┃ ┃ ┃ ┗ 📜SyntaxError.php
 ┃ ┃ ┃ ┣ 📂Idna
 ┃ ┃ ┃ ┃ ┣ 📜Converter.php
 ┃ ┃ ┃ ┃ ┣ 📜Error.php
 ┃ ┃ ┃ ┃ ┣ 📜Option.php
 ┃ ┃ ┃ ┃ ┗ 📜Result.php
 ┃ ┃ ┃ ┣ 📂IPv4
 ┃ ┃ ┃ ┃ ┣ 📜BCMathCalculator.php
 ┃ ┃ ┃ ┃ ┣ 📜Calculator.php
 ┃ ┃ ┃ ┃ ┣ 📜Converter.php
 ┃ ┃ ┃ ┃ ┣ 📜GMPCalculator.php
 ┃ ┃ ┃ ┃ ┗ 📜NativeCalculator.php
 ┃ ┃ ┃ ┣ 📂IPv6
 ┃ ┃ ┃ ┃ ┗ 📜Converter.php
 ┃ ┃ ┃ ┣ 📂KeyValuePair
 ┃ ┃ ┃ ┃ ┗ 📜Converter.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Encoder.php
 ┃ ┃ ┃ ┣ 📜FeatureDetection.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜QueryString.php
 ┃ ┃ ┃ ┗ 📜UriString.php
 ┃ ┣ 📂mockery
 ┃ ┃ ┗ 📂mockery
 ┃ ┃ ┃ ┣ 📂docs
 ┃ ┃ ┃ ┃ ┣ 📂cookbook
 ┃ ┃ ┃ ┃ ┃ ┣ 📜big_parent_class.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜class_constants.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜default_expectations.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜detecting_mock_objects.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜map.rst.inc
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mockery_on.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mocking_class_within_class.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mocking_hard_dependencies.rst
 ┃ ┃ ┃ ┃ ┃ ┗ 📜not_calling_the_constructor.rst
 ┃ ┃ ┃ ┃ ┣ 📂getting_started
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜installation.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜map.rst.inc
 ┃ ┃ ┃ ┃ ┃ ┣ 📜quick_reference.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜simple_example.rst
 ┃ ┃ ┃ ┃ ┃ ┗ 📜upgrading.rst
 ┃ ┃ ┃ ┃ ┣ 📂mockery
 ┃ ┃ ┃ ┃ ┃ ┣ 📜configuration.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜exceptions.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜gotchas.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜map.rst.inc
 ┃ ┃ ┃ ┃ ┃ ┗ 📜reserved_method_names.rst
 ┃ ┃ ┃ ┃ ┣ 📂reference
 ┃ ┃ ┃ ┃ ┃ ┣ 📜alternative_should_receive_syntax.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜argument_validation.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜creating_test_doubles.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜demeter_chains.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜expectations.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜final_methods_classes.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜instance_mocking.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜magic_methods.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜map.rst.inc
 ┃ ┃ ┃ ┃ ┃ ┣ 📜partial_mocks.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜pass_by_reference_behaviours.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜phpunit_integration.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜protected_methods.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜public_properties.rst
 ┃ ┃ ┃ ┃ ┃ ┣ 📜public_static_properties.rst
 ┃ ┃ ┃ ┃ ┃ ┗ 📜spies.rst
 ┃ ┃ ┃ ┃ ┣ 📂_static
 ┃ ┃ ┃ ┃ ┃ ┗ 📜.gitkeep
 ┃ ┃ ┃ ┃ ┣ 📜.gitignore
 ┃ ┃ ┃ ┃ ┣ 📜conf.py
 ┃ ┃ ┃ ┃ ┣ 📜index.rst
 ┃ ┃ ┃ ┃ ┣ 📜Makefile
 ┃ ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┃ ┗ 📜requirements.txt
 ┃ ┃ ┃ ┣ 📂library
 ┃ ┃ ┃ ┃ ┣ 📂Mockery
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Adapter
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Phpunit
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockeryPHPUnitIntegration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockeryPHPUnitIntegrationAssertPostConditions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockeryTestCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockeryTestCaseSetUp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestListenerTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂CountValidator
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AtLeast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AtMost.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CountValidatorAbstract.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CountValidatorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exact.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BadMethodCallException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidCountException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidOrderException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockeryExceptionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoMatchingExpectationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Generator
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂StringManipulation
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Pass
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AvoidMethodClashPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallTypeHintPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassAttributesPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassNamePass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstantsPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InstanceMockPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterfacePass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MagicMethodTypeHintsPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodDefinitionPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveBuiltinMethodsThatAreFinalPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveDestructorPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveUnserializeForInternalSerializableClassesPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TraitPass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CachingGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DefinedTargetClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Generator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Method.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockConfigurationBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockDefinition.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockNameBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Parameter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringManipulationGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TargetClassInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UndefinedTargetClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Loader
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EvalLoader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Loader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RequireLoader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Matcher
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AndAnyOtherArgs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Any.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyArgs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArgumentListMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Closure.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Contains.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Ducktype.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasKey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HasValue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsSame.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MatcherAbstract.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MatcherInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultiArgumentClosure.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MustBe.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoArgs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Not.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotAnyOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pattern.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subset.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Type.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClosureWrapper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CompositeExpectation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Container.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Expectation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectationDirector.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectationInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectsHigherOrderMessage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderMessage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Instantiator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LegacyMockInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodCall.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Mock.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MockInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜QuickDefinitionsConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReceivedMethodCalls.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Reflector.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Undefined.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜VerificationDirector.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VerificationExpectation.php
 ┃ ┃ ┃ ┃ ┣ 📜helpers.php
 ┃ ┃ ┃ ┃ ┗ 📜Mockery.php
 ┃ ┃ ┃ ┣ 📜.phpstorm.meta.php
 ┃ ┃ ┃ ┣ 📜.readthedocs.yml
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜composer.lock
 ┃ ┃ ┃ ┣ 📜CONTRIBUTING.md
 ┃ ┃ ┃ ┣ 📜COPYRIGHT.md
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┣ 📂monolog
 ┃ ┃ ┗ 📂monolog
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂Monolog
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Attribute
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsMonologProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WithMonologChannel.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Formatter
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChromePHPFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ElasticaFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ElasticsearchFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FlowdockFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FluentdFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FormatterInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GelfMessageFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GoogleCloudLoggingFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LineFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogglyFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogmaticFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogstashFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MongoDBFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NormalizerFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ScalarFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SyslogFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WildfireFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Handler
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Curl
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Util.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂FingersCrossed
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ActivationStrategyInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChannelLevelActivationStrategy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ErrorLevelActivationStrategy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Slack
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SlackRecord.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂SyslogUdp
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UdpSocket.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractProcessingHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractSyslogHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AmqpHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BrowserConsoleHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BufferHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChromePHPHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CouchDBHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CubeHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeduplicationHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoctrineCouchDBHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DynamoDbHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ElasticaHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ElasticsearchHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorLogHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FallbackGroupHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilterHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FingersCrossedHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FirePHPHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FleepHookHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FlowdockHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FormattableHandlerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FormattableHandlerTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GelfHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GroupHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Handler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandlerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandlerWrapper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IFTTTHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InsightOpsHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogEntriesHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogglyHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogmaticHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MailHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MandrillHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MissingExtensionException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MongoDBHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NativeMailerHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NewRelicHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoopHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OverflowHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PHPConsoleHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessableHandlerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessableHandlerTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PsrHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PushoverHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisPubSubHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RollbarHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RotatingFileHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SamplingHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SendGridHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SlackHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SlackWebhookHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SocketHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SqsHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SymfonyMailerHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SyslogHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SyslogUdpHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TelegramBotHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WebRequestRecognizerTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WhatFailureGroupHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ZendMonitorHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Processor
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClosureContextProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GitProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HostnameProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IntrospectionProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LoadAverageProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemoryPeakUsageProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemoryProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemoryUsageProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MercurialProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessIdProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PsrLogMessageProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TagProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UidProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WebProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MonologTestCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestCase.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTimeImmutable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonSerializableDateTimeImmutable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Level.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Logger.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LogRecord.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Registry.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResettableInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SignalHandler.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Utils.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂myclabs
 ┃ ┃ ┗ 📂deep-copy
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂DeepCopy
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CloneException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PropertyException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Filter
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Doctrine
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoctrineCollectionFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoctrineEmptyCollectionFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DoctrineProxyFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChainableFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Filter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜KeepFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaceFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SetNullFilter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Matcher
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Doctrine
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DoctrineProxyMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Matcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyNameMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PropertyTypeMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Reflection
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ReflectionHelper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TypeFilter
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Date
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DateIntervalFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DatePeriodFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Spl
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayObjectFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SplDoublyLinkedList.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SplDoublyLinkedListFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaceFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShallowCopyFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TypeFilter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TypeMatcher
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TypeMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DeepCopy.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜deep_copy.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂nesbot
 ┃ ┃ ┗ 📂carbon
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┣ 📜carbon
 ┃ ┃ ┃ ┃ ┗ 📜carbon.bat
 ┃ ┃ ┃ ┣ 📂lazy
 ┃ ┃ ┃ ┃ ┗ 📂Carbon
 ┃ ┃ ┃ ┃ ┃ ┣ 📂MessageFormatter
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MessageFormatterMapperStrongType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MessageFormatterMapperWeakType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProtectedDatePeriod.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TranslatorStrongType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TranslatorWeakType.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UnprotectedDatePeriod.php
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂Carbon
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Cli
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Invoker.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BadComparisonUnitException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BadFluentConstructorException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BadFluentSetterException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BadMethodCallException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EndLessPeriodException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ImmutableException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidCastException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidDateException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidFormatException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidIntervalException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPeriodDateException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPeriodParameterException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidTimeZoneException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotACarbonClassException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotAPeriodException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotLocaleAwareException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OutOfRangeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParseErrorException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnitException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnitNotConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownGetterException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownMethodException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownSetterException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownUnitException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnreachableException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnsupportedUnitException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Lang
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜aa.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜aa_DJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜aa_ER.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜aa_ER@saaho.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜aa_ET.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜af.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜af_NA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜af_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜agq.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜agr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜agr_PE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ak.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ak_GH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜am.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜am_ET.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜an.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜anp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜anp_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜an_ES.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_AE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_BH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_DJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_DZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_EG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_EH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_ER.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_IL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_IQ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_JO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_KM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_KW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_LB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_LY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_MA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_MR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_OM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_PS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_QA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_SA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_SD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_Shakl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_SO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_SS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_SY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_TD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_TN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar_YE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜as.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜asa.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ast_ES.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜as_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ayc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ayc_PE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜az.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜az_AZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜az_Cyrl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜az_IR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜az_Latn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bas.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜be.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bem_ZM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ber_DZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ber_MA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bez.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜be_BY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜be_BY@latin.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bg_BG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bhb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bhb_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bho.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bho_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bi_VU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bm.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bn_BD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bn_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bo_CN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bo_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜br.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜brx.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜brx_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜br_FR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bs_BA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bs_Cyrl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bs_Latn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜byn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜byn_ER.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ca.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ca_AD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ca_ES.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ca_ES_Valencia.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ca_FR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ca_IT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ccp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ccp_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ce.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ce_RU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cgg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chr_US.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ckb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cmn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cmn_TW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜crh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜crh_UA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜csb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜csb_PL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cs_CZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cv.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cv_RU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜cy_GB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜da.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dav.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜da_DK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜da_GL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de_AT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de_BE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de_CH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de_DE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de_IT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de_LI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de_LU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dje.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜doi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜doi_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dsb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dsb_DE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dua.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dv.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dv_MV.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dyo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dz.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dz_BT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ebu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ee.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ee_TG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜el.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜el_CY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜el_GR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_001.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_150.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_AG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_AI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_AS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_AT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_AU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_BB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_BE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_BI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_BM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_BS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_BW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_BZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_CA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_CC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_CH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_CK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_CM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_CX.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_CY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_DE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_DG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_DK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_DM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_ER.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_FI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_FJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_FK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_FM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_GB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_GD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_GG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_GH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_GI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_GM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_GU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_GY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_HK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_IE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_IL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_IM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_IO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_ISO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_JE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_JM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_KE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_KI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_KN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_KY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_LC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_LR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_LS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MP.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_MY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_NA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_NF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_NG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_NL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_NR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_NU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_NZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_PG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_PH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_PK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_PN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_PR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_PW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_RW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SX.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_SZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_TC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_TK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_TO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_TT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_TV.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_TZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_UG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_UM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_US.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_US_Posix.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_VC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_VG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_VI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_VU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_WS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_ZM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en_ZW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜eo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_419.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_AR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_BO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_BR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_BZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_CL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_CO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_CR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_CU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_DO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_EA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_EC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_ES.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_GQ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_GT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_HN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_IC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_MX.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_NI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_PA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_PE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_PH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_PR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_PY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_SV.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_US.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_UY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es_VE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜et.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜et_EE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜eu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜eu_ES.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ewo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fa.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fa_AF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fa_IR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ff.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ff_CM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ff_GN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ff_MR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ff_SN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fil.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fil_PH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fi_FI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fo_DK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fo_FO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_BE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_BF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_BI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_BJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_BL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_CA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_CD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_CF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_CG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_CH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_CI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_CM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_DJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_DZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_FR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_GA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_GF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_GN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_GP.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_GQ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_HT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_KM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_LU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_MA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_MC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_MF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_MG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_ML.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_MQ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_MR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_MU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_NC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_NE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_PF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_PM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_RE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_RW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_SC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_SN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_SY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_TD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_TG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_TN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_VU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_WF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr_YT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fur.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fur_IT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fy_DE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fy_NL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ga.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ga_IE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gd_GB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gez.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gez_ER.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gez_ET.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gl_ES.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gom.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gom_Latn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gsw.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gsw_CH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gsw_FR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gsw_LI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜guz.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gu_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gv.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜gv_GB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ha.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hak.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hak_TW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜haw.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ha_GH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ha_NE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ha_NG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜he.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜he_IL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hif.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hif_FJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hi_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hne.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hne_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hr_BA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hr_HR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hsb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hsb_DE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ht.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ht_HT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hu_HU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜hy_AM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜i18n.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ia.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ia_FR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜id.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜id_ID.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ig.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ig_NG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ii.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ik.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ik_CA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜in.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜is.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜is_IS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜it.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜it_CH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜it_IT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜it_SM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜it_VA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iu_CA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜iw.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ja.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ja_JP.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜jgo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜jmc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜jv.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ka.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kab.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kab_DZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kam.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ka_GE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kde.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kea.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜khq.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ki.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kk.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kkj.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kk_KZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kln.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kl_GL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜km.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜km_KH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kn_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ko.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kok.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kok_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ko_KP.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ko_KR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ks.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ksb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ksf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ksh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ks_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ks_IN@devanagari.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ku.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ku_TR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kw.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜kw_GB.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ky.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ky_KG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lag.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lb_LU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lg_UG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜li.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lij.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lij_IT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜li_NL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lkt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ln.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ln_AO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ln_CD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ln_CF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ln_CG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lo_LA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lrc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lrc_IQ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lt_LT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜luo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜luy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lv.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lv_LV.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lzh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lzh_TW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mag.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mag_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mai.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mai_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mas.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mas_TZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mfe.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mfe_MU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mgh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mgo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mg_MG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mhr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mhr_RU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜miq.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜miq_NI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mi_NZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mjw.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mjw_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mk.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mk_MK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ml.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ml_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mni.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mni_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mn_MN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mr_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ms.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ms_BN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ms_MY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ms_SG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mt_MT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mua.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜my.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜my_MM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜mzn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nan.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nan_TW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nan_TW@latin.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜naq.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nb_NO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nb_SJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nds.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nds_DE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nds_NL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ne.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ne_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ne_NP.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nhn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nhn_MX.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜niu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜niu_NU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl_AW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl_BE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl_BQ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl_CW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl_NL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl_SR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl_SX.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nmg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nnh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nn_NO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜no.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nr_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nso.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nso_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nyn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜oc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜oc_FR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜om.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜om_ET.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜om_KE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜or.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜or_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜os.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜os_RU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pa.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pap.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pap_AW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pap_CW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pa_Arab.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pa_Guru.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pa_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pa_PK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pl_PL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜prg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ps.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ps_AF.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_AO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_BR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_CH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_CV.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_GQ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_GW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_LU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_MO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_MZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_PT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_ST.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_TL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜qu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜quz.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜quz_PE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜qu_BO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜qu_EC.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raj.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜raj_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜rm.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜rn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ro.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜rof.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ro_MD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ro_RO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ru.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ru_BY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ru_KG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ru_KZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ru_MD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ru_RU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ru_UA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜rw.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜rwk.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜rw_RW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sa.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sah.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sah_RU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜saq.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sat.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sat_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sa_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sbp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sc_IT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sd_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sd_IN@devanagari.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜se.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜seh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ses.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜se_FI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜se_NO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜se_SE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sgs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sgs_LT.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shi_Latn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shi_Tfng.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shn_MM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shs.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜shs_CA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜si.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sid.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sid_ET.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜si_LK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sk.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sk_SK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sl_SI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sm.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜smn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sm_WS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜so.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜so_DJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜so_ET.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜so_KE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜so_SO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sq.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sq_AL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sq_MK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sq_XK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_Cyrl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_Cyrl_BA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_Cyrl_ME.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_Cyrl_XK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_Latn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_Latn_BA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_Latn_ME.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_Latn_XK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_ME.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_RS.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sr_RS@latin.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ss.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ss_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜st.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜st_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sv.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sv_AX.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sv_FI.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sv_SE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sw.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sw_CD.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sw_KE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sw_TZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜sw_UG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜szl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜szl_PL.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ta.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ta_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ta_LK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ta_MY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ta_SG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tcy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tcy_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜te.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜teo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜teo_KE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜te_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tg_TJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜th.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜the.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜the_NP.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜th_TH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ti.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tig.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tig_ER.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ti_ER.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ti_ET.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tk.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tk_TM.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tlh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tl_PH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tn_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜to.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜to_TO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tpi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tpi_PG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tr_CY.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tr_TR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ts_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tt_RU.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tt_RU@iqtelif.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜twq.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tzl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tzm.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜tzm_Latn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ug.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ug_CN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜uk.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜uk_UA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜unm.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜unm_US.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ur.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ur_IN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ur_PK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜uz.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜uz_Arab.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜uz_Cyrl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜uz_Latn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜uz_UZ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜uz_UZ@cyrillic.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜vai.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜vai_Latn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜vai_Vaii.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ve.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ve_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜vi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜vi_VN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜vo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜vun.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜wa.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜wae.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜wae_CH.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜wal.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜wal_ET.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜wa_BE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜wo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜wo_SN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜xh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜xh_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜xog.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yav.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yi_US.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yo_BJ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yo_NG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yue_Hans.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yue_Hant.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yue_HK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yuw.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜yuw_PG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zgh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_CN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_Hans.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_Hans_HK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_Hans_MO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_Hans_SG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_Hant.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_Hant_HK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_Hant_MO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_Hant_TW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_HK.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_MO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_SG.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_TW.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_YUE.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zu.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zu_ZA.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Laravel
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂List
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜languages.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜regions.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂MessageFormatter
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MessageFormatterMapper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂PHPStan
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MacroExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MacroMethodReflection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Traits
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Boundaries.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Comparison.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Converter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Creator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Date.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeprecatedPeriodProperties.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Difference.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IntervalRounding.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IntervalStep.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LocalFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Localization.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Macro.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MagicParameter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mixin.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Modifiers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mutability.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectInitialisation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Options.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Rounding.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Serialization.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticLocalization.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticOptions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Test.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Timestamp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ToStringFormat.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Units.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Week.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractTranslator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Callback.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Carbon.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonConverterInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonImmutable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonInterval.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonPeriod.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonPeriodImmutable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CarbonTimeZone.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FactoryImmutable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Language.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Month.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Translator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TranslatorImmutable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TranslatorStrongTypeInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Unit.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeekDay.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WrapperClock.php
 ┃ ┃ ┃ ┣ 📜.phpstorm.meta.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜extension.neon
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜readme.md
 ┃ ┃ ┃ ┗ 📜sponsors.php
 ┃ ┣ 📂nette
 ┃ ┃ ┣ 📂schema
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂Schema
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Elements
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Base.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Structure.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Type.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Context.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DynamicParameter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Expect.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Helpers.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Message.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Processor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Schema.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidationException.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜license.md
 ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┃ ┗ 📂utils
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Iterators
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CachingIterator.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Mapper.php
 ┃ ┃ ┃ ┃ ┣ 📂Utils
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayHash.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayList.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Arrays.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Callback.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTime.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜exceptions.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileInfo.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileSystem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Finder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Floats.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Helpers.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Html.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Image.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ImageColor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ImageType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Iterables.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Json.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectHelpers.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Paginator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Random.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Reflection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectionMethod.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Strings.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Type.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Validators.php
 ┃ ┃ ┃ ┃ ┣ 📜compatibility.php
 ┃ ┃ ┃ ┃ ┣ 📜exceptions.php
 ┃ ┃ ┃ ┃ ┣ 📜HtmlStringable.php
 ┃ ┃ ┃ ┃ ┣ 📜SmartObject.php
 ┃ ┃ ┃ ┃ ┣ 📜StaticClass.php
 ┃ ┃ ┃ ┃ ┗ 📜Translator.php
 ┃ ┃ ┃ ┣ 📜.phpstorm.meta.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜license.md
 ┃ ┃ ┃ ┗ 📜readme.md
 ┃ ┣ 📂nikic
 ┃ ┃ ┗ 📂php-parser
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┗ 📜php-parse
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┗ 📂PhpParser
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Builder
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassConst.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Class_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Declaration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnumCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Enum_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionLike.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Function_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Interface_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Method.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Namespace_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Param.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Property.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TraitUse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TraitUseAdaptation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Trait_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Use_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Comment
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Doc.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ErrorHandler
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Collecting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Throwing.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Internal
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DiffElem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Differ.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrintableNewAnonClassNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TokenPolyfill.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TokenStream.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Lexer
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TokenEmulator
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AsymmetricVisibilityTokenEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AttributeEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnumTokenEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExplicitOctalEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜KeywordEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MatchTokenEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullsafeTokenEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PipeOperatorEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyTokenEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReadonlyFunctionTokenEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReadonlyTokenEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReverseEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TokenEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VoidCastEmulator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Emulative.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Expr
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂AssignOp
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseXor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Coalesce.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Concat.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Div.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Minus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mul.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Plus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pow.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShiftLeft.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShiftRight.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂BinaryOp
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseXor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BooleanAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BooleanOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Coalesce.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Concat.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Div.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Equal.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Greater.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GreaterOrEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Identical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalXor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Minus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mul.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotIdentical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pipe.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Plus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Pow.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShiftLeft.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShiftRight.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Smaller.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SmallerOrEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Spaceship.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Cast
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Array_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Bool_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Double.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Int_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Object_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜String_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Unset_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Void_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayDimFetch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayItem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Array_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrowFunction.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Assign.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssignOp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssignRef.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BinaryOp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseNot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BooleanNot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallLike.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassConstFetch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Clone_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Closure.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClosureUse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstFetch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Empty_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Error.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorSuppress.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Eval_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exit_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FuncCall.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Include_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Instanceof_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Isset_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜List_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Match_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodCall.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜New_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullsafeMethodCall.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullsafePropertyFetch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostDec.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostInc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreDec.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreInc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Print_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyFetch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShellExec.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticCall.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticPropertyFetch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Ternary.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Throw_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnaryMinus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnaryPlus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Variable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜YieldFrom.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Yield_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Name
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FullyQualified.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Relative.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Scalar
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂MagicConst
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Class_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dir.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Function_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Line.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Method.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Namespace_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Property.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Trait_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Encapsed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EncapsedStringPart.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Float_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpolatedString.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Int_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LNumber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MagicConst.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜String_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Stmt
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TraitUseAdaptation
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Alias.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Precedence.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Block.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Break_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Case_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Catch_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassConst.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassLike.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Class_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Const_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Continue_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeclareDeclare.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Declare_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Do_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Echo_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ElseIf_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Else_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnumCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Enum_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Expression.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Finally_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Foreach_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜For_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Function_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Global_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Goto_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GroupUse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HaltCompiler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜If_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InlineHTML.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Interface_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Label.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Namespace_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Nop.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Property.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyProperty.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Return_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticVar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Static_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Switch_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TraitUse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TraitUseAdaptation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Trait_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TryCatch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Unset_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UseUse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Use_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜While_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Arg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayItem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Attribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AttributeGroup.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClosureUse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComplexType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Const_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeclareItem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Expr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionLike.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Identifier.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpolatedStringPart.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IntersectionType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MatchArm.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Name.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullableType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Param.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyHook.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyItem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Scalar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticVar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Stmt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnionType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UseItem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜VariadicPlaceholder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VarLikeIdentifier.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂NodeVisitor
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CloningVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommentAnnotatingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FindingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FirstFindingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NameResolver.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeConnectingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ParentConnectingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Php7.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Php8.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂PrettyPrinter
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Standard.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BuilderFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BuilderHelpers.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Comment.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜compatibility_tokens.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprEvaluationException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprEvaluator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Error.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonDecoder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Lexer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Modifiers.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NameContext.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Node.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeAbstract.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeDumper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeTraverser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeTraverserInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeVisitorAbstract.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Parser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParserAbstract.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParserFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpVersion.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PrettyPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PrettyPrinterAbstract.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Token.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂nunomaduro
 ┃ ┃ ┣ 📂collision
 ┃ ┃ ┃ ┣ 📂.temp
 ┃ ┃ ┃ ┃ ┗ 📜.gitkeep
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Adapters
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Laravel
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Commands
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotSupportedYetException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RequirementsException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CollisionServiceProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnitionSolutionsRepository.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Inspector.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Phpunit
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Printers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ReportablePrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscribers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsurePrinterIsRegisteredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ResultReflection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Autoload.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigureIO.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜State.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Style.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestResult.php
 ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Adapters
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Phpunit
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HasPrintableTestCaseName.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RenderableOnCollisionEditor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RenderlessEditor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RenderlessTrace.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SolutionsRepository.php
 ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidStyleException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldNotHappen.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestOutcome.php
 ┃ ┃ ┃ ┃ ┣ 📂SolutionsRepositories
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NullSolutionsRepository.php
 ┃ ┃ ┃ ┃ ┣ 📜ArgumentFormatter.php
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleColor.php
 ┃ ┃ ┃ ┃ ┣ 📜Coverage.php
 ┃ ┃ ┃ ┃ ┣ 📜Handler.php
 ┃ ┃ ┃ ┃ ┣ 📜Highlighter.php
 ┃ ┃ ┃ ┃ ┣ 📜Provider.php
 ┃ ┃ ┃ ┃ ┗ 📜Writer.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┣ 📜phpstan-baseline.neon
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂termwind
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Actions
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StyleToMethod.php
 ┃ ┃ ┃ ┃ ┣ 📂Components
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Anchor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BreakLine.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dd.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Div.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dl.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dt.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Element.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Hr.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Li.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Ol.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Paragraph.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Raw.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Span.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Ul.php
 ┃ ┃ ┃ ┃ ┣ 📂Enums
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Color.php
 ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ColorNotFound.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidChild.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidColor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidStyle.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StyleNotFound.php
 ┃ ┃ ┃ ┃ ┣ 📂Helpers
 ┃ ┃ ┃ ┃ ┃ ┗ 📜QuestionHelper.php
 ┃ ┃ ┃ ┃ ┣ 📂Html
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InheritStyles.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PreRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TableRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📂Laravel
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TermwindServiceProvider.php
 ┃ ┃ ┃ ┃ ┣ 📂Repositories
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Styles.php
 ┃ ┃ ┃ ┃ ┣ 📂ValueObjects
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Node.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Style.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Styles.php
 ┃ ┃ ┃ ┃ ┣ 📜Functions.php
 ┃ ┃ ┃ ┃ ┣ 📜HtmlRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📜Question.php
 ┃ ┃ ┃ ┃ ┣ 📜Terminal.php
 ┃ ┃ ┃ ┃ ┗ 📜Termwind.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜playground.php
 ┃ ┣ 📂pestphp
 ┃ ┃ ┣ 📂pest
 ┃ ┃ ┃ ┣ 📂.temp
 ┃ ┃ ┃ ┃ ┗ 📜.gitkeep
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┣ 📜pest
 ┃ ┃ ┃ ┃ ┗ 📜worker.php
 ┃ ┃ ┃ ┣ 📂overrides
 ┃ ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Value
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ThrowableBuilder.php
 ┃ ┃ ┃ ┃ ┣ 📂Logging
 ┃ ┃ ┃ ┃ ┃ ┗ 📂JUnit
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜JunitXmlLogger.php
 ┃ ┃ ┃ ┃ ┣ 📂Runner
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Filter
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NameFilterIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ResultCache
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DefaultResultCache.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteLoader.php
 ┃ ┃ ┃ ┃ ┗ 📂TextUI
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Commands
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WarmCodeCoverageCacheCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Default
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂ProgressPrinter
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteFilterProcessor.php
 ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┣ 📂views
 ┃ ┃ ┃ ┃ ┃ ┣ 📂components
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜badge.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜new-line.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜two-column-detail.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂installers
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜plugin-browser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜usage.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜version.php
 ┃ ┃ ┃ ┃ ┗ 📜base-phpunit.xml
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂ArchPresets
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractPreset.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Custom.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Laravel.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Php.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Relaxed.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Security.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Strict.php
 ┃ ┃ ┃ ┃ ┣ 📂Bootstrappers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BootExcludeList.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BootFiles.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BootKernelDump.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BootOverrides.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BootSubscribers.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜BootView.php
 ┃ ┃ ┃ ┃ ┣ 📂Collision
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Events.php
 ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Logging
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WritesToConsole.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Expectable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Extendable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Pipeable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Retrievable.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Testable.php
 ┃ ┃ ┃ ┃ ┣ 📂Configuration
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Presets.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Printer.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Project.php
 ┃ ┃ ┃ ┃ ┣ 📂Console
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Help.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Thanks.php
 ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Plugins
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AddsOutput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Bootable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandlesArguments.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HandlesOriginalArguments.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Terminable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ArchPreset.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Bootstrapper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HasPrintableTestCaseName.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Panicable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCaseFilter.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestCaseMethodFilter.php
 ┃ ┃ ┃ ┃ ┣ 📂Evaluators
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Attributes.php
 ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterAllAlreadyExist.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterAllWithinDescribe.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterBeforeTestFunction.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeAllAlreadyExist.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeAllWithinDescribe.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DatasetAlreadyExists.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DatasetArgumentsMismatch.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DatasetDoesNotExist.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DatasetMissing.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectationNotFound.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FatalException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileOrFolderNotFound.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidExpectation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidExpectationValue.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPestCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MissingDependency.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoDirtyTestsFound.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShouldNotHappen.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestAlreadyExist.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCaseAlreadyInUse.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCaseClassOrTraitNotFound.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestClosureMustNotBeStatic.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestDescriptionMissing.php
 ┃ ┃ ┃ ┃ ┣ 📂Expectations
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EachExpectation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderExpectation.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜OppositeExpectation.php
 ┃ ┃ ┃ ┃ ┣ 📂Factories
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HigherOrderable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Covers
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CoversFunction.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Attribute.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCaseFactory.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestCaseMethodFactory.php
 ┃ ┃ ┃ ┃ ┣ 📂Installers
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PluginBrowser.php
 ┃ ┃ ┃ ┃ ┣ 📂Logging
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TeamCity
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestConsideredRiskySubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestExecutionFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ServiceMessage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TeamCityLogger.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Converter.php
 ┃ ┃ ┃ ┃ ┣ 📂Matchers
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Any.php
 ┃ ┃ ┃ ┃ ┣ 📂Mixins
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Expectation.php
 ┃ ┃ ┃ ┃ ┣ 📂PendingCalls
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Describable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterEachCall.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeEachCall.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DescribeCall.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCall.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UsesCall.php
 ┃ ┃ ┃ ┃ ┣ 📂Plugins
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Actions
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallsAddsOutput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallsBoot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallsHandleArguments.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallsHandleOriginalArguments.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CallsTerminable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HandleArguments.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Parallel
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HandlersWorkerArguments.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Handlers
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Laravel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Parallel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Pest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Paratest
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CleanConsoleOutput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResultPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WrapperRunner.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CompactPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Bail.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Cache.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Coverage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Environment.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Help.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Init.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Memory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Only.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Parallel.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Printer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessIsolation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Profile.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Retry.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Shard.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Snapshot.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Verbose.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Version.php
 ┃ ┃ ┃ ┃ ┣ 📂Repositories
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterAllRepository.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterEachRepository.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeAllRepository.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeEachRepository.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DatasetsRepository.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SnapshotRepository.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestRepository.php
 ┃ ┃ ┃ ┃ ┣ 📂Runner
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Filter
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜EnsureTestCaseIsInitiatedFilter.php
 ┃ ┃ ┃ ┃ ┣ 📂Subscribers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsureConfigurationIsAvailable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsureIgnorableTestCasesAreIgnored.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsureKernelDumpIsFlushed.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜EnsureTeamCityEnabled.php
 ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Arr.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Backtrace.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChainableClosure.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Closure.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Container.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Coverage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DatasetInfo.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Description.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionTrace.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectationPipeline.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exporter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderCallables.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderMessage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderMessageCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HigherOrderTapProxy.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NullClosure.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Reflection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Shell.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StateGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Str.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜View.php
 ┃ ┃ ┃ ┃ ┣ 📂TestCaseFilters
 ┃ ┃ ┃ ┃ ┃ ┗ 📜GitDirtyTestCaseFilter.php
 ┃ ┃ ┃ ┃ ┣ 📂TestCaseMethodFilters
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AssigneeTestCaseFilter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IssueTestCaseFilter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotesTestCaseFilter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PrTestCaseFilter.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TodoTestCaseFilter.php
 ┃ ┃ ┃ ┃ ┣ 📂TestCases
 ┃ ┃ ┃ ┃ ┃ ┗ 📜IgnorableTestCase.php
 ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┣ 📜Expectation.php
 ┃ ┃ ┃ ┃ ┣ 📜Functions.php
 ┃ ┃ ┃ ┃ ┣ 📜Kernel.php
 ┃ ┃ ┃ ┃ ┣ 📜KernelDump.php
 ┃ ┃ ┃ ┃ ┣ 📜Panic.php
 ┃ ┃ ┃ ┃ ┣ 📜Pest.php
 ┃ ┃ ┃ ┃ ┣ 📜Plugin.php
 ┃ ┃ ┃ ┃ ┣ 📜Preset.php
 ┃ ┃ ┃ ┃ ┣ 📜Result.php
 ┃ ┃ ┃ ┃ ┗ 📜TestSuite.php
 ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┣ 📂init
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExampleTest.php.stub
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Unit
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExampleTest.php.stub
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Pest.php.stub
 ┃ ┃ ┃ ┃ ┃ ┣ 📜phpunit.xml.stub
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestCase.php.stub
 ┃ ┃ ┃ ┃ ┣ 📂init-laravel
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Feature
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExampleTest.php.stub
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Unit
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExampleTest.php.stub
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Pest.php.stub
 ┃ ┃ ┃ ┃ ┃ ┣ 📜phpunit.xml.stub
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestCase.php.stub
 ┃ ┃ ┃ ┃ ┣ 📜Browser.php
 ┃ ┃ ┃ ┃ ┣ 📜Dataset.php
 ┃ ┃ ┃ ┃ ┣ 📜Feature.php
 ┃ ┃ ┃ ┃ ┗ 📜Unit.php
 ┃ ┃ ┃ ┣ 📂tests-external
 ┃ ┃ ┃ ┃ ┗ 📂Features
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Expect
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜toMatchSnapshot.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜extension.neon
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜phpstan-baseline.neon
 ┃ ┃ ┣ 📂pest-plugin
 ┃ ┃ ┃ ┣ 📂.temp
 ┃ ┃ ┃ ┃ ┗ 📜.gitkeep
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Commands
 ┃ ┃ ┃ ┃ ┃ ┗ 📜DumpCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜Loader.php
 ┃ ┃ ┃ ┃ ┣ 📜Manager.php
 ┃ ┃ ┃ ┃ ┗ 📜PestCommandProvider.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┣ 📂pest-plugin-arch
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Collections
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Dependencies.php
 ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Architectable.php
 ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ArchExpectation.php
 ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ArchExpectationFailedException.php
 ┃ ┃ ┃ ┃ ┣ 📂Expectations
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Targeted.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ToBeUsedIn.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ToBeUsedInNothing.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ToOnlyBeUsedIn.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ToOnlyUse.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ToUse.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ToUseNothing.php
 ┃ ┃ ┃ ┃ ┣ 📂Factories
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LayerFactory.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectDescriptionFactory.php
 ┃ ┃ ┃ ┃ ┣ 📂Objects
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionDescription.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectDescription.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectDescriptionBase.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VendorObjectDescription.php
 ┃ ┃ ┃ ┃ ┣ 📂Options
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LayerOptions.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestCaseOptions.php
 ┃ ┃ ┃ ┃ ┣ 📂Repositories
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectsRepository.php
 ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AssertLocker.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Composer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileLineFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpCoreExpressions.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectionClassForFunction.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UserDefinedFunctions.php
 ┃ ┃ ┃ ┃ ┣ 📂ValueObjects
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dependency.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Targets.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Violation.php
 ┃ ┃ ┃ ┃ ┣ 📜Autoload.php
 ┃ ┃ ┃ ┃ ┣ 📜Blueprint.php
 ┃ ┃ ┃ ┃ ┣ 📜GroupArchExpectation.php
 ┃ ┃ ┃ ┃ ┣ 📜Layer.php
 ┃ ┃ ┃ ┃ ┣ 📜PendingArchExpectation.php
 ┃ ┃ ┃ ┃ ┣ 📜Plugin.php
 ┃ ┃ ┃ ┃ ┗ 📜SingleArchExpectation.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜pint.json
 ┃ ┃ ┣ 📂pest-plugin-laravel
 ┃ ┃ ┃ ┣ 📂resources
 ┃ ┃ ┃ ┃ ┣ 📂database
 ┃ ┃ ┃ ┃ ┃ ┗ 📂migrations
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜2014_10_12_000000_create_users_table.php
 ┃ ┃ ┃ ┃ ┣ 📂views
 ┃ ┃ ┃ ┃ ┃ ┗ 📜welcome.blade.php
 ┃ ┃ ┃ ┃ ┗ 📜routes.php
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Commands
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PestDatasetCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PestDuskCommand.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PestTestCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜Authentication.php
 ┃ ┃ ┃ ┃ ┣ 📜Autoload.php
 ┃ ┃ ┃ ┃ ┣ 📜Console.php
 ┃ ┃ ┃ ┃ ┣ 📜Container.php
 ┃ ┃ ┃ ┃ ┣ 📜Database.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionHandling.php
 ┃ ┃ ┃ ┃ ┣ 📜Expectations.php
 ┃ ┃ ┃ ┃ ┣ 📜Http.php
 ┃ ┃ ┃ ┃ ┣ 📜PestServiceProvider.php
 ┃ ┃ ┃ ┃ ┣ 📜Plugin.php
 ┃ ┃ ┃ ┃ ┣ 📜Session.php
 ┃ ┃ ┃ ┃ ┗ 📜Time.php
 ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┗ 📂Laravel
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Pest.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┃ ┣ 📂pest-plugin-mutate
 ┃ ┃ ┃ ┣ 📂.temp
 ┃ ┃ ┃ ┃ ┣ 📂cache
 ┃ ┃ ┃ ┃ ┗ 📂mutations
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Boostrappers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BootPhpUnitSubscribers.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜BootSubscribers.php
 ┃ ┃ ┃ ┃ ┣ 📂Cache
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileStore.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NullStore.php
 ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Event.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutationTestRunner.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Mutator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutatorSet.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Printer.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂HookMethod
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestExecuted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜BeforeFirstTestExecutedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Outcome
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Tested.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Timeout.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TimeoutSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Uncovered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UncoveredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Untested.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UntestedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂TestSuite
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FinishMutationGeneration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FinishMutationGenerationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FinishMutationSuite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FinishMutationSuiteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StartMutationGeneration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StartMutationGenerationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StartMutationSuite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StartMutationSuiteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Emitter.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Facade.php
 ┃ ┃ ┃ ┃ ┣ 📂Exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidMutatorException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StreamWrapperException.php
 ┃ ┃ ┃ ┃ ┣ 📂Factories
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NodeTraverserFactory.php
 ┃ ┃ ┃ ┃ ┣ 📂Mutators
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Abstract
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractFunctionCallUnwrapMutator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractFunctionReplaceMutator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AbstractMutator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Arithmetic
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseAndToBitwiseOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseOrToBitwiseAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseXorToBitwiseAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DivisionToMultiplication.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MinusToPlus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModulusToMultiplication.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultiplicationToDivision.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PlusToMinus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostDecrementToPostIncrement.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostIncrementToPostDecrement.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PowerToMultiplication.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreDecrementToPreIncrement.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreIncrementToPreDecrement.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShiftLeftToShiftRight.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShiftRightToShiftLeft.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Array
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayKeyFirstToArrayKeyLast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayKeyLastToArrayKeyFirst.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayPopToArrayShift.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayShiftToArrayPop.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayChangeKeyCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayChunk.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayColumn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayCombine.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayCountValues.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayDiff.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayDiffAssoc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayDiffKey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayDiffUassoc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayDiffUkey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayFlip.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayIntersect.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayIntersectAssoc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayIntersectKey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayIntersectUassoc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayIntersectUkey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayKeys.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayMap.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayMerge.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayMergeRecursive.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayPad.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayReduce.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayReplace.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayReplaceRecursive.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayReverse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArraySlice.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArraySplice.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayUdiff.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayUdiffAssoc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayUdiffUassoc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayUintersect.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayUintersectAssoc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayUintersectUassoc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapArrayUnique.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnwrapArrayValues.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Assignment
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseAndToBitwiseOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseOrToBitwiseAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BitwiseXorToBitwiseAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoalesceEqualToEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcatEqualToEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DivideEqualToMultiplyEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MinusEqualToPlusEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModulusEqualToMultiplyEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultiplyEqualToDivideEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PlusEqualToMinusEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PowerEqualToMultiplyEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShiftLeftToShiftRight.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ShiftRightToShiftLeft.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Casting
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveArrayCast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveBooleanCast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveDoubleCast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveIntegerCast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveObjectCast.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RemoveStringCast.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Concerns
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HasName.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ControlStructures
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BreakToContinue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ContinueToBreak.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoWhileAlwaysFalse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ElseIfNegated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForAlwaysFalse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ForeachEmptyIterable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IfNegated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TernaryNegated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WhileAlwaysFalse.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Equality
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EqualToIdentical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EqualToNotEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GreaterOrEqualToGreater.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GreaterOrEqualToSmaller.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GreaterToGreaterOrEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GreaterToSmallerOrEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IdenticalToEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IdenticalToNotIdentical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotEqualToEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotEqualToNotIdentical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotIdenticalToIdentical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotIdenticalToNotEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SmallerOrEqualToGreater.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SmallerOrEqualToSmaller.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SmallerToGreaterOrEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SmallerToSmallerOrEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SpaceshipSwitchSides.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Laravel
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Remove
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LaravelRemoveStringableUpper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂Unwrap
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LaravelUnwrapStrUpper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Logical
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BooleanAndToBooleanOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BooleanOrToBooleanAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoalesceRemoveLeft.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FalseToTrue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InstanceOfToFalse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InstanceOfToTrue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalAndToLogicalOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalOrToLogicalAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalXorToLogicalAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveNot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TrueToFalse.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Math
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CeilToFloor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CeilToRound.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FloorToCiel.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FloorToRound.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MaxToMin.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MinToMax.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RoundToCeil.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RoundToFloor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Number
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DecrementFloat.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DecrementInteger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IncrementFloat.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IncrementInteger.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Removal
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveArrayItem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveEarlyReturn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveFunctionCall.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveMethodCall.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RemoveNullSafeOperator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Return
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AlwaysReturnEmptyArray.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜AlwaysReturnNull.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Sets
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArithmeticSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArraySet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssignmentSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CastingSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ControlStructuresSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EqualitySet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LaravelSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MathSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NumberSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemovalSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VisibilitySet.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂String
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcatRemoveLeft.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcatRemoveRight.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConcatSwitchSides.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyStringToNotEmpty.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NotEmptyStringToEmpty.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StrEndsWithToStrStartsWith.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StrStartsWithToStrEndsWith.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapChop.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapChunkSplit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapHtmlentities.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapHtmlEntityDecode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapHtmlspecialchars.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapHtmlspecialcharsDecode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapLcfirst.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapLtrim.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapMd5.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapNl2br.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapRtrim.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStripTags.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStrIreplace.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStrPad.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStrRepeat.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStrReplace.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStrrev.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStrShuffle.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStrtolower.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapStrtoupper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapSubstr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapTrim.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapUcfirst.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnwrapUcwords.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnwrapWordwrap.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Visibility
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstantProtectedToPrivate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstantPublicToProtected.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionProtectedToPrivate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionPublicToProtected.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyProtectedToPrivate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PropertyPublicToProtected.php
 ┃ ┃ ┃ ┃ ┣ 📂Options
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BailOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClearCacheOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoveredOnlyOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EverythingOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnoreMinScoreOnZeroMutationsOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnoreOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MinScoreOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutateOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutationIdOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutatorsOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoCacheOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParallelOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PathOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessesOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProfileOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RetryOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StopOnUncoveredOption.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StopOnUntestedOption.php
 ┃ ┃ ┃ ┃ ┣ 📂Plugins
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Mutate.php
 ┃ ┃ ┃ ┃ ┣ 📂Repositories
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurationRepository.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutationRepository.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TelemetryRepository.php
 ┃ ┃ ┃ ┃ ┣ 📂Subscribers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DisplayInitialTestRunMessage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EnsureInitialTestRunWasSuccessful.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PrepareForInitialTestRun.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PrinterSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StopOnUncoveredMutation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StopOnUntestedMutation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TrackMutationSuiteFinish.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TrackMutationSuiteStart.php
 ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Configuration
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CliConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Printers
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DefaultPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DocGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutationCache.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutationGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutationTestResult.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutatorMap.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpParserFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResultCache.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StreamWrapper.php
 ┃ ┃ ┃ ┃ ┣ 📂Tester
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MutationTestRunner.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜MutationTestRunnerFake.php
 ┃ ┃ ┃ ┃ ┣ 📜Mutation.php
 ┃ ┃ ┃ ┃ ┣ 📜MutationSuite.php
 ┃ ┃ ┃ ┃ ┣ 📜MutationTest.php
 ┃ ┃ ┃ ┃ ┣ 📜MutationTestCollection.php
 ┃ ┃ ┃ ┃ ┗ 📜Mutators.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┣ 📜pint.json
 ┃ ┃ ┃ ┗ 📜rector.php
 ┃ ┃ ┗ 📂pest-plugin-profanity
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Config
 ┃ ┃ ┃ ┃ ┃ ┗ 📂profanities
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜da.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜de.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜en.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜es.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜fr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜it.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ja.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜nl.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜pt_BR.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ru.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜zh_CN.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜zh_TW.php
 ┃ ┃ ┃ ┃ ┣ 📂Contracts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Logger.php
 ┃ ┃ ┃ ┃ ┣ 📂Logging
 ┃ ┃ ┃ ┃ ┃ ┣ 📜JsonLogger.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NullLogger.php
 ┃ ┃ ┃ ┃ ┣ 📂Support
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurationSourceDetector.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Russian.php
 ┃ ┃ ┃ ┃ ┣ 📜Analyser.php
 ┃ ┃ ┃ ┃ ┣ 📜Error.php
 ┃ ┃ ┃ ┃ ┣ 📜Output.php
 ┃ ┃ ┃ ┃ ┣ 📜Plugin.php
 ┃ ┃ ┃ ┃ ┣ 📜ProfanityAnalyser.php
 ┃ ┃ ┃ ┃ ┣ 📜Result.php
 ┃ ┃ ┃ ┃ ┗ 📜Validator.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜UPGRADE.md
 ┃ ┣ 📂phar-io
 ┃ ┃ ┣ 📂manifest
 ┃ ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┃ ┣ 📂workflows
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ci.yml
 ┃ ┃ ┃ ┃ ┗ 📜FUNDING.yml
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ElementCollectionException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidApplicationNameException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidEmailException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidUrlException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ManifestDocumentException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ManifestDocumentLoadingException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ManifestDocumentMapperException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ManifestElementException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ManifestLoaderException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NoEmailAddressException.php
 ┃ ┃ ┃ ┃ ┣ 📂values
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Application.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ApplicationName.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Author.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthorCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthorCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BundledComponent.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BundledComponentCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BundledComponentCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CopyrightInformation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Email.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Extension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Library.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜License.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Manifest.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpExtensionRequirement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpVersionRequirement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Requirement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequirementCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequirementCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Type.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Url.php
 ┃ ┃ ┃ ┃ ┣ 📂xml
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthorElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthorElementCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BundlesElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ComponentElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ComponentElementCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ContainsElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CopyrightElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ElementCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtElementCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LicenseElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ManifestDocument.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ManifestElement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpElement.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RequiresElement.php
 ┃ ┃ ┃ ┃ ┣ 📜ManifestDocumentMapper.php
 ┃ ┃ ┃ ┃ ┣ 📜ManifestLoader.php
 ┃ ┃ ┃ ┃ ┗ 📜ManifestSerializer.php
 ┃ ┃ ┃ ┣ 📂tools
 ┃ ┃ ┃ ┃ ┗ 📂php-cs-fixer.d
 ┃ ┃ ┃ ┃ ┃ ┣ 📜header.txt
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PhpdocSingleLineVarFixer.php
 ┃ ┃ ┃ ┣ 📜.php-cs-fixer.dist.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜composer.lock
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜manifest.xsd
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂version
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂constraints
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractVersionConstraint.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AndVersionConstraintGroup.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyVersionConstraint.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExactVersionConstraint.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GreaterThanOrEqualToVersionConstraint.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OrVersionConstraintGroup.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SpecificMajorAndMinorVersionConstraint.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SpecificMajorVersionConstraint.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VersionConstraint.php
 ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPreReleaseSuffixException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidVersionException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoBuildMetaDataException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoPreReleaseSuffixException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UnsupportedVersionConstraintException.php
 ┃ ┃ ┃ ┃ ┣ 📜BuildMetaData.php
 ┃ ┃ ┃ ┃ ┣ 📜PreReleaseSuffix.php
 ┃ ┃ ┃ ┃ ┣ 📜Version.php
 ┃ ┃ ┃ ┃ ┣ 📜VersionConstraintParser.php
 ┃ ┃ ┃ ┃ ┣ 📜VersionConstraintValue.php
 ┃ ┃ ┃ ┃ ┗ 📜VersionNumber.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂phpdocumentor
 ┃ ┃ ┣ 📂reflection-common
 ┃ ┃ ┃ ┣ 📂.github
 ┃ ┃ ┃ ┃ ┣ 📂workflows
 ┃ ┃ ┃ ┃ ┃ ┗ 📜push.yml
 ┃ ┃ ┃ ┃ ┗ 📜dependabot.yml
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜Element.php
 ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┣ 📜Fqsen.php
 ┃ ┃ ┃ ┃ ┣ 📜Location.php
 ┃ ┃ ┃ ┃ ┣ 📜Project.php
 ┃ ┃ ┃ ┃ ┗ 📜ProjectFactory.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂reflection-docblock
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂DocBlock
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Tags
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Factory
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractPHPStanFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtendsFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ImplementsFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodParameterFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParamFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PHPStanFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyReadFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyWriteFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TemplateExtendsFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TemplateFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TemplateImplementsFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VarFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Formatter
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AlignFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PassthroughFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Reference
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Fqsen.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Reference.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Url.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Author.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BaseTag.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Covers.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Deprecated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Example.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Extends_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Formatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Generic.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Implements_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidTag.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Link.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Method.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodParameter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Mixin.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Param.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Property.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyRead.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyWrite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Return_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜See.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Since.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Source.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TagWithType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Template.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TemplateCovariant.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TemplateExtends.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TemplateImplements.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Throws.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Uses.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Var_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Version.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Description.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DescriptionFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExampleFinder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Serializer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StandardTagFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Tag.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TagFactory.php
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PcreException.php
 ┃ ┃ ┃ ┃ ┣ 📜DocBlock.php
 ┃ ┃ ┃ ┃ ┣ 📜DocBlockFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜DocBlockFactoryInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜Utils.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂type-resolver
 ┃ ┃ ┃ ┣ 📂.phpdoc
 ┃ ┃ ┃ ┃ ┗ 📂template
 ┃ ┃ ┃ ┃ ┃ ┗ 📜base.html.twig
 ┃ ┃ ┃ ┣ 📂docs
 ┃ ┃ ┃ ┃ ┣ 📜getting-started.rst
 ┃ ┃ ┃ ┃ ┗ 📜index.rst
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂PseudoTypes
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayShape.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayShapeItem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CallableString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExpression.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜False_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FloatValue.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlEscapedString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IntegerRange.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IntegerValue.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ListShape.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ListShapeItem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜List_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LiteralString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LowercaseString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NegativeInteger.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NonEmptyArray.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NonEmptyList.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NonEmptyLowercaseString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NonEmptyString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NumericString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Numeric_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectShape.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectShapeItem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PositiveInteger.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShapeItem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StringValue.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TraitString.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜True_.php
 ┃ ┃ ┃ ┃ ┣ 📂Types
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractList.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AggregatedType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayKey.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Array_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Boolean.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CallableParameter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Callable_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Collection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Compound.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Context.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ContextFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Expression.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Float_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Integer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InterfaceString.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Intersection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Iterable_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Mixed_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Never_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Nullable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Null_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Object_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Parent_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Resource_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Scalar.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Self_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Static_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜String_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜This.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Void_.php
 ┃ ┃ ┃ ┃ ┣ 📜FqsenResolver.php
 ┃ ┃ ┃ ┃ ┣ 📜PseudoType.php
 ┃ ┃ ┃ ┃ ┣ 📜Type.php
 ┃ ┃ ┃ ┃ ┗ 📜TypeResolver.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜phpdoc.dist.xml
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂phpoption
 ┃ ┃ ┗ 📂phpoption
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂PhpOption
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LazyOption.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜None.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Option.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Some.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE
 ┃ ┣ 📂phpstan
 ┃ ┃ ┗ 📂phpdoc-parser
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Ast
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ConstExpr
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprArrayItemNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprArrayNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprFalseNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprFloatNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprIntegerNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprNullNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprStringNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprTrueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstFetchNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DoctrineConstExprStringNode.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂NodeVisitor
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CloningVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂PhpDoc
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Doctrine
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoctrineAnnotation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoctrineArgument.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoctrineArray.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoctrineArrayItem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜DoctrineTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssertTagMethodValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssertTagPropertyValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssertTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeprecatedTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtendsTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GenericTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ImplementsTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodTagValueParameterNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MixinTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParamClosureThisTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParamImmediatelyInvokedCallableTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParamLaterInvokedCallableTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParamOutTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParamTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpDocChildNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpDocNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpDocTagNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpDocTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpDocTextNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PureUnlessCallableIsImpureTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequireExtendsTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequireImplementsTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SealedTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SelfOutTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TemplateTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ThrowsTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TypeAliasImportTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TypeAliasTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TypelessParamTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VarTagValueNode.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Type
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayShapeItemNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayShapeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayShapeUnsealedTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallableTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CallableTypeParameterNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConditionalTypeForParameterNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConditionalTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GenericTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IdentifierTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IntersectionTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullableTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectShapeItemNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectShapeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OffsetAccessTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ThisTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnionTypeNode.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractNodeVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Attribute.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Comment.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Node.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeTraverser.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NodeVisitor.php
 ┃ ┃ ┃ ┃ ┣ 📂Lexer
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Lexer.php
 ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstExprParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParserException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpDocParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StringUnescaper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TokenIterator.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TypeParser.php
 ┃ ┃ ┃ ┃ ┣ 📂Printer
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DiffElem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Differ.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Printer.php
 ┃ ┃ ┃ ┃ ┗ 📜ParserConfig.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜UPGRADING.md
 ┃ ┣ 📂phpunit
 ┃ ┃ ┣ 📂php-code-coverage
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Data
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessedCodeCoverageData.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RawCodeCoverageData.php
 ┃ ┃ ┃ ┃ ┣ 📂Driver
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Driver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PcovDriver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Selector.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜XdebugDriver.php
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BranchAndPathCoverageNotSupportedException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DirectoryCouldNotBeCreatedException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileCouldNotBeWrittenException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidCodeCoverageTargetException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoCodeCoverageDriverAvailableException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoCodeCoverageDriverWithPathCoverageSupportAvailableException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParserException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PathExistsButIsNotDirectoryException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PcovNotAvailableException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectionException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReportAlreadyFinalizedException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticAnalysisCacheNotConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestIdMissingException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnintentionallyCoveredCodeException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WriteOperationFailedException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜XdebugNotAvailableException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜XdebugNotEnabledException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜XdebugVersionNotSupportedException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜XmlException.php
 ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractNode.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CrapIndex.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Directory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Iterator.php
 ┃ ┃ ┃ ┃ ┣ 📂Report
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Html
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Renderer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Template
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜billboard.min.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bootstrap.min.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜custom.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜octicons.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜style.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂icons
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜file-code.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜file-directory.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜billboard.pkgd.min.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜bootstrap.bundle.min.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜file.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜jquery.min.js
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜branches.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜coverage_bar.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜coverage_bar_branch.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dashboard.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜dashboard_branch.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜directory.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜directory_branch.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜directory_item.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜directory_item_branch.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜file.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜file_branch.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜file_item.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜file_item_branch.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜line.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜lines.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜method_item.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜method_item_branch.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜paths.html.dist
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dashboard.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Directory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Colors.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CustomCssFile.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Renderer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Xml
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BuildInformation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Coverage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Directory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Method.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Node.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Project.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Report.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Source.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Tests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Totals.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Unit.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Clover.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Cobertura.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Crap4j.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OpenClover.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PHP.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Thresholds.php
 ┃ ┃ ┃ ┃ ┣ 📂StaticAnalysis
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Value
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnalysisResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Class_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Function_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Interface_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LinesOfCode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Method.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Trait_.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Visibility.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Visitor
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AttributeParentConnectingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeUnitFindingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutableLinesFindingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IgnoredLinesFindingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CacheWarmer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CachingSourceAnalyser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileAnalyser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParsingSourceAnalyser.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SourceAnalyser.php
 ┃ ┃ ┃ ┃ ┣ 📂Target
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassesThatExtendClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassesThatImplementInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Class_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Function_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MapBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Mapper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Method.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Namespace_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Target.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TargetCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TargetCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TargetCollectionValidator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Trait_.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidationFailure.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidationResult.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidationSuccess.php
 ┃ ┃ ┃ ┃ ┣ 📂TestSize
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Known.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Large.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Medium.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Small.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSize.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Unknown.php
 ┃ ┃ ┃ ┃ ┣ 📂TestStatus
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Failure.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Known.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Success.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestStatus.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Unknown.php
 ┃ ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Filesystem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Percentage.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Xml.php
 ┃ ┃ ┃ ┃ ┣ 📜CodeCoverage.php
 ┃ ┃ ┃ ┃ ┣ 📜Filter.php
 ┃ ┃ ┃ ┃ ┗ 📜Version.php
 ┃ ┃ ┃ ┣ 📜ChangeLog-12.4.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂php-file-iterator
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜ExcludeIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┗ 📜Iterator.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂php-invoker
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessControlExtensionNotLoadedException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TimeoutException.php
 ┃ ┃ ┃ ┃ ┗ 📜Invoker.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂php-text-template
 ┃ ┃ ┃ ┣ 📂.psalm
 ┃ ┃ ┃ ┃ ┣ 📜baseline.xml
 ┃ ┃ ┃ ┃ ┗ 📜config.xml
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┗ 📜Template.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂php-timer
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoActiveTimerException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TimeSinceStartOfRequestNotAvailableException.php
 ┃ ┃ ┃ ┃ ┣ 📜Duration.php
 ┃ ┃ ┃ ┃ ┣ 📜ResourceUsageFormatter.php
 ┃ ┃ ┃ ┃ ┗ 📜Timer.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┗ 📂phpunit
 ┃ ┃ ┃ ┣ 📂schema
 ┃ ┃ ┃ ┃ ┣ 📜10.0.xsd
 ┃ ┃ ┃ ┃ ┣ 📜10.1.xsd
 ┃ ┃ ┃ ┃ ┣ 📜10.2.xsd
 ┃ ┃ ┃ ┃ ┣ 📜10.3.xsd
 ┃ ┃ ┃ ┃ ┣ 📜10.4.xsd
 ┃ ┃ ┃ ┃ ┣ 📜10.5.xsd
 ┃ ┃ ┃ ┃ ┣ 📜11.0.xsd
 ┃ ┃ ┃ ┃ ┣ 📜11.1.xsd
 ┃ ┃ ┃ ┃ ┣ 📜11.2.xsd
 ┃ ┃ ┃ ┃ ┣ 📜11.3.xsd
 ┃ ┃ ┃ ┃ ┣ 📜11.4.xsd
 ┃ ┃ ┃ ┃ ┣ 📜11.5.xsd
 ┃ ┃ ┃ ┃ ┣ 📜12.0.xsd
 ┃ ┃ ┃ ┃ ┣ 📜12.1.xsd
 ┃ ┃ ┃ ┃ ┣ 📜12.2.xsd
 ┃ ┃ ┃ ┃ ┣ 📜12.3.xsd
 ┃ ┃ ┃ ┃ ┣ 📜8.5.xsd
 ┃ ┃ ┃ ┃ ┣ 📜9.0.xsd
 ┃ ┃ ┃ ┃ ┣ 📜9.1.xsd
 ┃ ┃ ┃ ┃ ┣ 📜9.2.xsd
 ┃ ┃ ┃ ┃ ┣ 📜9.3.xsd
 ┃ ┃ ┃ ┃ ┣ 📜9.4.xsd
 ┃ ┃ ┃ ┃ ┗ 📜9.5.xsd
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Dispatcher
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CollectingDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeferringDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DirectDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SubscribableDispatcher.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Emitter
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DispatchingEmitter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Emitter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Events
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Application
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Finished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Started.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂HookMethod
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodCalled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodCalledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodErrored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestMethodCalled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestMethodCalledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestMethodErrored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestMethodFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestMethodFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestMethodFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestMethodFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodCalled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodCalledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodErrored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestMethodCalled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestMethodCalledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestMethodErrored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestMethodFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestMethodFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestMethodFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestMethodFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostConditionCalled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostConditionCalledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostConditionErrored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostConditionErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostConditionFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostConditionFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostConditionFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostConditionFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreConditionCalled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreConditionCalledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreConditionErrored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreConditionErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreConditionFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreConditionFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreConditionFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PreConditionFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Issue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsideredRisky.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsideredRiskySubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeprecationTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeprecationTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoticeTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoticeTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpDeprecationTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpDeprecationTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpNoticeTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpNoticeTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpunitDeprecationTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpunitDeprecationTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpunitErrorTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpunitErrorTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpunitNoticeTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpunitNoticeTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpunitWarningTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpunitWarningTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpWarningTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpWarningTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WarningTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WarningTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Lifecycle
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProviderMethodCalled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProviderMethodCalledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProviderMethodFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProviderMethodFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Finished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreparationErrored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreparationErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreparationFailed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreparationFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreparationStarted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreparationStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Prepared.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Outcome
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Errored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Failed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkedIncomplete.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MarkedIncompleteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Passed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PassedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Skipped.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TestDouble
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockObjectCreated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockObjectCreatedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockObjectForIntersectionOfInterfacesCreated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockObjectForIntersectionOfInterfacesCreatedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PartialMockObjectCreated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PartialMockObjectCreatedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestStubCreated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestStubCreatedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestStubForIntersectionOfInterfacesCreated.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestStubForIntersectionOfInterfacesCreatedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AdditionalInformationProvided.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AdditionalInformationProvidedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparatorRegistered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparatorRegisteredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrintedUnexpectedOutput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PrintedUnexpectedOutputSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TestRunner
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BootstrapFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BootstrapFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessErrored.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessStarted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Configured.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfiguredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeprecationTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DeprecationTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventFacadeSealed.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventFacadeSealedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionAborted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionAbortedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionStarted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionBootstrapped.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionBootstrappedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionLoadedFromPhar.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionLoadedFromPharSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Finished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GarbageCollectionDisabled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GarbageCollectionDisabledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GarbageCollectionEnabled.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GarbageCollectionEnabledSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GarbageCollectionTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GarbageCollectionTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoticeTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoticeTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Started.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticAnalysisForCodeCoverageFinished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticAnalysisForCodeCoverageFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticAnalysisForCodeCoverageStarted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticAnalysisForCodeCoverageStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WarningTriggered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WarningTriggeredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TestSuite
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Filtered.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilteredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Finished.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Loaded.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LoadedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Skipped.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Sorted.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SortedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Started.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Event.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜EventCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventAlreadyAssignedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventFacadeIsSealedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidEventException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidSubscriberException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MapError.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoComparisonFailureException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoDataSetFromDataProviderException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoPreviousThrowableException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoTestCaseObjectOnCallStackException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SubscriberTypeAlreadyRegisteredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownEventException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownEventTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownSubscriberException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnknownSubscriberTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Value
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Runtime
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OperatingSystem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PHP.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PHPUnit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Runtime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Telemetry
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Duration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GarbageCollectorStatus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GarbageCollectorStatusProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HRTime.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Info.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemoryMeter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemoryUsage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Snapshot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StopWatch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜System.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SystemGarbageCollectorStatusProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SystemMemoryMeter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SystemStopWatch.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SystemStopWatchWithOffset.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Issue
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DirectTrigger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IndirectTrigger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IssueTrigger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SelfTrigger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTrigger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnknownTrigger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TestData
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataFromDataProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataFromTestDependency.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestData.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDataCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestDataCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Phpt.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Test.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDox.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDoxBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestMethodBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TestSuite
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteForTestClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteForTestMethodWithDataProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteWithName.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparisonFailure.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparisonFailureBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Throwable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ThrowableBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Tracer.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TypeMap.php
 ┃ ┃ ┃ ┃ ┣ 📂Framework
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Assert
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Functions.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Attributes
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜After.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BackupGlobals.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BackupStaticProperties.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Before.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversClassesThatExtendClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversClassesThatImplementInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversFunction.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversNamespace.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversNothing.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProviderExternal.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Depends.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsExternal.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsExternalUsingDeepClone.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsExternalUsingShallowClone.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsOnClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsOnClassUsingDeepClone.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsOnClassUsingShallowClone.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsUsingDeepClone.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsUsingShallowClone.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DisableReturnValueGenerationForTestDoubles.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoesNotPerformAssertions.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExcludeGlobalVariableFromBackup.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExcludeStaticPropertyFromBackup.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Group.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnoreDeprecations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnorePhpunitDeprecations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnorePhpunitWarnings.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Large.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Medium.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PostCondition.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreCondition.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PreserveGlobalState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresEnvironmentVariable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresFunction.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresOperatingSystem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresOperatingSystemFamily.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresPhp.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresPhpExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresPhpunit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresPhpunitExtension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresSetting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RunClassInSeparateProcess.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RunInSeparateProcess.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RunTestsInSeparateProcesses.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Small.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Test.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDox.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDoxFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDoxFormatterExternal.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestWith.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestWithJson.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Ticket.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesClassesThatExtendClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesClassesThatImplementInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesFunction.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesNamespace.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜WithEnvironmentVariable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WithoutErrorHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Constraint
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Boolean
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsFalse.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IsTrue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Cardinality
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Count.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GreaterThan.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEmpty.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LessThan.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SameSize.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Equality
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEqualCanonicalizing.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsEqualIgnoringCase.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IsEqualWithDelta.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionCode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionMessageIsOrContains.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ExceptionMessageMatchesRegularExpression.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Filesystem
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DirectoryExists.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileExists.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsReadable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IsWritable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Math
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsFinite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsInfinite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IsNan.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Object
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectEquals.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectHasProperty.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Operator
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BinaryOperator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalAnd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalNot.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalOr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogicalXor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Operator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnaryOperator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂String
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsJson.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RegularExpression.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringContains.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringEndsWith.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringEqualsStringIgnoringLineEndings.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StringMatchesFormatDescription.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StringStartsWith.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Traversable
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayHasKey.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsList.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TraversableContains.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TraversableContainsEqual.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TraversableContainsIdentical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TraversableContainsOnly.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Type
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsInstanceOf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsNull.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IsType.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Callback.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Constraint.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsAnything.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsIdentical.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜JsonMatches.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Incomplete
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IncompleteTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IncompleteTestError.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ObjectEquals
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ActualValueIsNotAnObjectException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparisonMethodDoesNotAcceptParameterTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparisonMethodDoesNotDeclareBoolReturnTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparisonMethodDoesNotDeclareExactlyOneParameterException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparisonMethodDoesNotDeclareParameterTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ComparisonMethodDoesNotExistException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Skipped
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SkippedTest.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SkippedTestSuiteError.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SkippedWithMessageException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AssertionFailedError.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyStringException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorLogNotWritableException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExpectationFailedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GeneratorNotSupportedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidDataProviderException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidDependencyException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoChildTestSuiteException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhptAssertionFailedError.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessIsolationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownClassOrInterfaceException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnknownNativeTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂MockObject
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BadMethodCallException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CannotUseOnlyMethodsException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IncompatibleReturnValueException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MatchBuilderNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MatcherAlreadyRegisteredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodCannotBeConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodNameAlreadyConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodNameNotConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodParametersAlreadyConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NeverReturningMethodException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoMoreReturnValuesConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnValueNotConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Generator
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassIsEnumerationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassIsFinalException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DuplicateMethodException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidMethodNameException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodNamedMethodException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NameAlreadyInUseException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectionException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownInterfaceException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnknownTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂templates
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜deprecation.tpl
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜doubled_method.tpl
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜doubled_static_method.tpl
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜intersection.tpl
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜test_double_class.tpl
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoubledClass.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoubledMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoubledMethodSet.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Generator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HookedProperty.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HookedPropertyGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TemplateLoader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Runtime
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Api
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DoubledCloneMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Method.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockObjectApi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProxiedCloneMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StubApi.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestDoubleState.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Interface
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvocationStubber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockObject.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MockObjectInternal.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Stub.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StubInternal.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂PropertyHook
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyGetHook.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyHook.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PropertySetHook.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Rule
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyInvokedCount.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AnyParameters.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvocationOrder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokedAtLeastCount.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokedAtLeastOnce.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokedAtMostCount.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvokedCount.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodName.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Parameters.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ParametersRule.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Stub
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsecutiveCalls.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnArgument.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnCallback.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnReference.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnSelf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnStub.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnValueMap.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Stub.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Invocation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvocationHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvocationStubberImplementation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Matcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodNameConstraint.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ReturnValueGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurableMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MockBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TestRunner
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂templates
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜class.tpl
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜method.tpl
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessResultProcessor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsolatedTestRunner.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IsolatedTestRunnerRegistry.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SeparateProcessTestRunner.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestRunner.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TestSize
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Known.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Large.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Medium.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Small.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSize.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Unknown.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TestStatus
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Deprecation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Error.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Failure.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Incomplete.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Known.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Notice.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Risky.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Skipped.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Success.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestStatus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Unknown.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Warning.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Assert.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProviderTestSuite.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionOrderDependency.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NativeType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Reorderable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SelfDescribing.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Test.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestCase.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuite.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteIterator.php
 ┃ ┃ ┃ ┃ ┣ 📂Logging
 ┃ ┃ ┃ ┃ ┃ ┣ 📂JUnit
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMarkedIncompleteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparationErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparationFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparationStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPrintedUnexpectedOutputSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunnerExecutionFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜JunitXmlLogger.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂OpenTestReporting
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CannotOpenUriForWritingException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂schema
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜core-0.2.0.xsd
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜events-0.2.0.xsd
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜git-0.2.0.xsd
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜otr.xsd
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜php.xsd
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜phpunit.xsd
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterLastTestMethodFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeFirstTestMethodFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestAbortedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparationErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparationFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunnerFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunnerStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InfrastructureInformationProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OtrXmlLogger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Status.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TeamCity
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestConsideredRiskySubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMarkedIncompleteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunnerExecutionFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteBeforeFirstTestMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TeamCityLogger.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TestDox
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TestResult
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestConsideredRiskySubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMarkedIncompleteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPassedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitErrorSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestTriggeredWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestResultCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestResultCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestResultCollector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NamePrettifier.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PlainTextRenderer.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜EventLogger.php
 ┃ ┃ ┃ ┃ ┣ 📂Metadata
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Api
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeCoverage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dependencies.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Groups.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HookMethods.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProvidedData.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Requirements.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidAttributeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidVersionRequirementException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜NoVersionRequirementException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AttributeParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CachingParser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Parser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Registry.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Version
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ComparisonRequirement.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstraintRequirement.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Requirement.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜After.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BackupGlobals.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BackupStaticProperties.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Before.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversClassesThatExtendClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversClassesThatImplementInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversFunction.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversMethod.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversNamespace.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversNothing.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CoversTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DataProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsOnClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DependsOnMethod.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DisableReturnValueGenerationForTestDoubles.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DoesNotPerformAssertions.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExcludeGlobalVariableFromBackup.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExcludeStaticPropertyFromBackup.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Group.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnoreDeprecations.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnorePhpunitDeprecations.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IgnorePhpunitWarnings.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Metadata.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MetadataCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MetadataCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PostCondition.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PreCondition.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PreserveGlobalState.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresEnvironmentVariable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresFunction.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresMethod.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresOperatingSystem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresOperatingSystemFamily.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresPhp.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresPhpExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresPhpunit.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresPhpunitExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiresSetting.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RunClassInSeparateProcess.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RunInSeparateProcess.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RunTestsInSeparateProcesses.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Test.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDox.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDoxFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestWith.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesClassesThatExtendClass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesClassesThatImplementInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesFunction.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesMethod.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesNamespace.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UsesTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WithEnvironmentVariable.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WithoutErrorHandler.php
 ┃ ┃ ┃ ┃ ┣ 📂Runner
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Baseline
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CannotLoadBaselineException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CannotWriteBaselineException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FileDoesNotHaveLineException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestTriggeredWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Baseline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Generator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Issue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Reader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RelativePathCalculator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Writer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂DeprecationCollector
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestTriggeredDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Collector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InIsolationCollector.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassCannotBeFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassDoesNotExtendTestCaseException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassIsAbstractException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DirectoryDoesNotExistException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileDoesNotExistException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidOrderException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ParameterDoesNotExistException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Extension
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Extension.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionBootstrapper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ParameterCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PharLoader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Filter
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExcludeGroupFilterIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExcludeNameFilterIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GroupFilterIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IncludeGroupFilterIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IncludeNameFilterIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NameFilterIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestIdFilterIterator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂GarbageCollection
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GarbageCollectionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂HookMethod
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HookMethod.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜HookMethodCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Phpt
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPhptFileException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhptExternalFileCannotBeLoadedException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnsupportedPhptSectionException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂templates
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜phpt.tpl
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Parser.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Renderer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestCase.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ResultCache
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestConsideredRiskySubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMarkedIncompleteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultResultCache.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullResultCache.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResultCache.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResultCacheHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ResultCacheId.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TestResult
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestClassMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AfterTestClassMethodFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestClassMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestClassMethodFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExecutionStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestConsideredRiskySubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMarkedIncompleteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunnerTriggeredDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunnerTriggeredNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunnerTriggeredWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredErrorSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitErrorSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestTriggeredWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Collector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Issue.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PassedTests.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestResult.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BackedUpEnvironmentVariable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeCoverage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeCoverageInitializationStatus.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IssueFilter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShutdownHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteLoader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteSorter.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Version.php
 ┃ ┃ ┃ ┃ ┣ 📂TextUI
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Commands
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AtLeastVersionCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CheckPhpConfigurationCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GenerateConfigurationCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListGroupsCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListTestFilesCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListTestsAsTextCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListTestsAsXmlCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListTestSuitesCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrateConfigurationCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShowHelpCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ShowVersionCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜VersionCheckCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WarmCodeCoverageCacheCommand.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Command.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Result.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Configuration
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Cli
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜XmlConfigurationFileFinder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BootstrapScriptDoesNotExistException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BootstrapScriptException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CannotFindSchemaException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeCoverageReportNotConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurationCannotBeBuiltException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilterNotConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LoggingNotConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoBaselineException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoBootstrapException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoCacheDirectoryException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoConfigurationFileException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoCoverageCacheDirectoryException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoCustomCssFileException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoDefaultTestSuiteException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NoPharExtensionDirectoryException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SpecificDeprecationToStopOnNotConfiguredException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Value
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Constant.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstantCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstantCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Directory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DirectoryCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DirectoryCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionBootstrap.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionBootstrapCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionBootstrapCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilterDirectory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilterDirectoryCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FilterDirectoryCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Group.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GroupCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GroupCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IniSetting.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IniSettingCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IniSettingCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Php.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Source.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDirectory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDirectoryCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDirectoryCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFile.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFileCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFileCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSuiteCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Variable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜VariableCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VariableCollectionIterator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Xml
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂CodeCoverage
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Report
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Clover.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Cobertura.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Crap4j.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜OpenClover.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Php.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Xml.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜CodeCoverage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Logging
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TestDox
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Html.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Text.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Junit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Logging.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Otr.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TeamCity.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Migration
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Migrations
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConvertLogTypes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoverageCloverToReport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoverageCrap4jToReport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoverageHtmlToReport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoveragePhpToReport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoverageTextToReport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CoverageXmlToReport.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IntroduceCacheDirectoryAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IntroduceCoverageElement.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LogToReportMigration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Migration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MoveAttributesFromFilterWhitelistToCoverage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MoveAttributesFromRootToCoverage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MoveCoverageDirectoriesToSource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MoveWhitelistExcludesToCoverage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MoveWhitelistIncludesToCoverage.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveBeStrictAboutResourceUsageDuringSmallTestsAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveBeStrictAboutTodoAnnotatedTestsAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveCacheResultFileAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveCacheTokensAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveConversionToExceptionsAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveCoverageElementCacheDirectoryAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveCoverageElementProcessUncoveredFilesAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveEmptyFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveListeners.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveLoggingElements.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveLogTypes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveNoInteractionAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemovePrinterAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveRegisterMockObjectsFromTestArgumentsRecursivelyAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveTestDoxGroupsElement.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveTestSuiteLoaderAttributes.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RemoveVerboseAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RenameBackupStaticAttributesAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RenameBeStrictAboutCoversAnnotationAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RenameForceCoversAnnotationAttribute.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplaceRestrictDeprecationsWithIgnoreDeprecations.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UpdateSchemaLocation.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigrationException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Migrator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SnapshotNodeList.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂SchemaDetector
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FailedSchemaDetectionResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SchemaDetectionResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SchemaDetector.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SuccessfulSchemaDetectionResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Validator
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidationResult.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Validator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Generator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Groups.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LoadedFromFileConfiguration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Loader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PHPUnit.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SchemaFinder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteMapper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BootstrapLoader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Builder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeCoverageFilterRegistry.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Merger.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Registry.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SourceFilter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SourceMapper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CannotOpenSocketException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidSocketException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestDirectoryNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestFileNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Default
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂ProgressPrinter
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Subscriber
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BeforeTestClassMethodErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ChildProcessErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Subscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestConsideredRiskySubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestErroredSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFailedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestFinishedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestMarkedIncompleteSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestPreparedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunnerExecutionStartedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestSkippedSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredErrorSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpNoticeSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitDeprecationSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpunitWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜TestTriggeredPhpWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TestTriggeredWarningSubscriber.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ProgressPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResultPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnexpectedOutputPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Printer
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Printer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂TestDox
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ResultPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Facade.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SummaryPrinter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Application.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Help.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShellExitCodeCalculator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TestRunner.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TestSuiteFilterProcessor.php
 ┃ ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidDirectoryException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidJsonException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidVersionOperatorException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpProcessException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜XmlException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Http
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Downloader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PhpDownloader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂PHP
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultJobRunner.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Job.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobRunner.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜JobRunnerRegistry.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Result.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Xml
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Loader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Xml.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExcludeList.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exporter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Filesystem.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Filter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalState.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Json.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Reflection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Test.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ThrowableToStringMapper.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VersionComparisonOperator.php
 ┃ ┃ ┃ ┃ ┗ 📜Exception.php
 ┃ ┃ ┃ ┣ 📜ChangeLog-12.4.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜composer.lock
 ┃ ┃ ┃ ┣ 📜DEPRECATIONS.md
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜phpunit
 ┃ ┃ ┃ ┣ 📜phpunit.xsd
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┣ 📂psr
 ┃ ┃ ┣ 📂clock
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📜ClockInterface.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂container
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜ContainerExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ContainerInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜NotFoundExceptionInterface.php
 ┃ ┃ ┃ ┣ 📜.gitignore
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂event-dispatcher
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜EventDispatcherInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ListenerProviderInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜StoppableEventInterface.php
 ┃ ┃ ┃ ┣ 📜.editorconfig
 ┃ ┃ ┃ ┣ 📜.gitignore
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂http-client
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜ClientExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ClientInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜NetworkExceptionInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜RequestExceptionInterface.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂http-factory
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜RequestFactoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ResponseFactoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ServerRequestFactoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜StreamFactoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜UploadedFileFactoryInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜UriFactoryInterface.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂http-message
 ┃ ┃ ┃ ┣ 📂docs
 ┃ ┃ ┃ ┃ ┣ 📜PSR7-Interfaces.md
 ┃ ┃ ┃ ┃ ┗ 📜PSR7-Usage.md
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜MessageInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜RequestInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ResponseInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ServerRequestInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜StreamInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜UploadedFileInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜UriInterface.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂log
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜AbstractLogger.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┣ 📜LoggerAwareInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜LoggerAwareTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜LoggerInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜LoggerTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜LogLevel.php
 ┃ ┃ ┃ ┃ ┗ 📜NullLogger.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┗ 📂simple-cache
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜CacheException.php
 ┃ ┃ ┃ ┃ ┣ 📜CacheInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┣ 📜.editorconfig
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.md
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂psy
 ┃ ┃ ┗ 📂psysh
 ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┗ 📜psysh
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂CodeCleaner
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractClassPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AssignThisVariablePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CalledClassPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CallTimePassByReferencePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeCleanerPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyArrayDimFetchPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExitPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FinalClassPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionContextPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionReturnInWriteContextPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ImplicitReturnPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IssetPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LabelContextPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LeavePsyshAlonePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ListPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LoopContextPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MagicConstantsPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NamespaceAwarePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NamespacePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoReturnValue.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PassableByReferencePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequirePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReturnTypePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StrictTypesPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UseStatementPass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidClassNamePass.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ValidConstructorPass.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidFunctionNamePass.php
 ┃ ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┃ ┣ 📂ListCommand
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassConstantEnumerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassEnumerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstantEnumerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Enumerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionEnumerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalVariableEnumerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodEnumerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PropertyEnumerator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VariableEnumerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂TimeitCommand
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TimeitVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BufferCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClearCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeArgumentParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Command.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DocCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DumpCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EditCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExitCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HelpCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HistoryCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ListCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParseCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PsyVersionCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectingCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShowCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SudoCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ThrowUpCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TimeitCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TraceCommand.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WhereamiCommand.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WtfCommand.php
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BreakException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DeprecatedException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ErrorException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FatalErrorException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParseErrorException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ThrowUpException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UnexpectedTargetException.php
 ┃ ┃ ┃ ┃ ┣ 📂ExecutionLoop
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractListener.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Listener.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessForker.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RunkitReloader.php
 ┃ ┃ ┃ ┃ ┣ 📂Formatter
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DocblockFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectorFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SignatureFormatter.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TraceFormatter.php
 ┃ ┃ ┃ ┃ ┣ 📂Input
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CodeArgument.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FilterOptions.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShellInput.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SilentInput.php
 ┃ ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OutputPager.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PassthruPager.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcOutputPager.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ShellOutput.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Theme.php
 ┃ ┃ ┃ ┃ ┣ 📂Readline
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Hoa
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Terminfo
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂77
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜windows-ansi
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂78
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜xterm
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜xterm-256color
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Autocompleter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AutocompleterAggregate.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AutocompleterPath.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AutocompleterWord.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Console.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleCursor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleInput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleOutput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleProcessus.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleTput.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsoleWindow.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Event.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventBucket.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventListenable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventListener.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventListens.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EventSource.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionIdle.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileDirectory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileDoesNotExistException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileFinder.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileGeneric.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileLink.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileLinkRead.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileLinkReadWrite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileRead.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FileReadWrite.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IStream.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IteratorFileSystem.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IteratorRecursiveDirectory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IteratorSplFileInfo.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Protocol.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProtocolException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProtocolNode.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProtocolNodeLibrary.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProtocolWrapper.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Readline.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Stream.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamBufferable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamContext.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamException.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamIn.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamLockable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamOut.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamPathable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamPointable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamStatable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StreamTouchable.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Ustring.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Xcallable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GNUReadline.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Libedit.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Readline.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Transient.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Userland.php
 ┃ ┃ ┃ ┃ ┣ 📂Reflection
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectionConstant.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectionLanguageConstruct.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ReflectionLanguageConstructParameter.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ReflectionNamespace.php
 ┃ ┃ ┃ ┃ ┣ 📂Sudo
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SudoVisitor.php
 ┃ ┃ ┃ ┃ ┣ 📂TabCompletion
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Matcher
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractContextAwareMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractDefaultParametersMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassAttributesMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassMethodDefaultParametersMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassMethodsMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassNamesMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CommandsMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstantsMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionDefaultParametersMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionsMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜KeywordsMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MongoClientMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MongoDatabaseMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectAttributesMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectMethodDefaultParametersMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectMethodsMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜VariablesMatcher.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜AutoCompleter.php
 ┃ ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Docblock.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Json.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Mirror.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Str.php
 ┃ ┃ ┃ ┃ ┣ 📂VarDumper
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Cloner.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Dumper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Presenter.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PresenterAware.php
 ┃ ┃ ┃ ┃ ┣ 📂VersionUpdater
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Downloader
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CurlDownloader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜FileDownloader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Checker.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Downloader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GitHubChecker.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Installer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IntervalChecker.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoopChecker.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SelfUpdate.php
 ┃ ┃ ┃ ┃ ┣ 📜CodeCleaner.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfigPaths.php
 ┃ ┃ ┃ ┃ ┣ 📜Configuration.php
 ┃ ┃ ┃ ┃ ┣ 📜Context.php
 ┃ ┃ ┃ ┃ ┣ 📜ContextAware.php
 ┃ ┃ ┃ ┃ ┣ 📜EnvInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ExecutionClosure.php
 ┃ ┃ ┃ ┃ ┣ 📜ExecutionLoopClosure.php
 ┃ ┃ ┃ ┃ ┣ 📜functions.php
 ┃ ┃ ┃ ┃ ┣ 📜ParserFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜Shell.php
 ┃ ┃ ┃ ┃ ┣ 📜Sudo.php
 ┃ ┃ ┃ ┃ ┣ 📜SuperglobalsEnv.php
 ┃ ┃ ┃ ┃ ┗ 📜SystemEnv.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂ralouphie
 ┃ ┃ ┗ 📂getallheaders
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📜getallheaders.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂ramsey
 ┃ ┃ ┣ 📂collection
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CollectionException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CollectionMismatchException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPropertyOrMethod.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoSuchElementException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OutOfBoundsException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UnsupportedOperationException.php
 ┃ ┃ ┃ ┃ ┣ 📂Map
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractMap.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractTypedMap.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AssociativeArrayMap.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MapInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NamedParameterMap.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TypedMap.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TypedMapInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Tool
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TypeTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ValueExtractorTrait.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValueToStringTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractArray.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractCollection.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractSet.php
 ┃ ┃ ┃ ┃ ┣ 📜ArrayInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Collection.php
 ┃ ┃ ┃ ┃ ┣ 📜CollectionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜DoubleEndedQueue.php
 ┃ ┃ ┃ ┃ ┣ 📜DoubleEndedQueueInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜GenericArray.php
 ┃ ┃ ┃ ┃ ┣ 📜Queue.php
 ┃ ┃ ┃ ┃ ┣ 📜QueueInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Set.php
 ┃ ┃ ┃ ┃ ┗ 📜Sort.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┗ 📂uuid
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Builder
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BuilderCollection.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultUuidBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DegradedUuidBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FallbackBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UuidBuilderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Codec
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CodecInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GuidStringCodec.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OrderedTimeCodec.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StringCodec.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TimestampFirstCombCodec.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TimestampLastCombCodec.php
 ┃ ┃ ┃ ┃ ┣ 📂Converter
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Number
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BigNumberConverter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DegradedNumberConverter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GenericNumberConverter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Time
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜BigNumberTimeConverter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DegradedTimeConverter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GenericTimeConverter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpTimeConverter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜UnixTimeConverter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NumberConverterInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TimeConverterInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BuilderNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTimeException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DceSecurityException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidBytesException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidUuidStringException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NameException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RandomSourceException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TimeSourceException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnableToBuildUuidException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnsupportedOperationException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UuidExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Fields
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FieldsInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SerializableFieldsTrait.php
 ┃ ┃ ┃ ┃ ┣ 📂Generator
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CombGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DceSecurityGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DceSecurityGeneratorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultNameGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultTimeGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NameGeneratorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NameGeneratorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PeclUuidNameGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PeclUuidRandomGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PeclUuidTimeGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RandomBytesGenerator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RandomGeneratorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RandomGeneratorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RandomLibAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TimeGeneratorFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TimeGeneratorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UnixTimeGenerator.php
 ┃ ┃ ┃ ┃ ┣ 📂Guid
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Fields.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Guid.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜GuidBuilder.php
 ┃ ┃ ┃ ┃ ┣ 📂Lazy
 ┃ ┃ ┃ ┃ ┃ ┗ 📜LazyUuidFromString.php
 ┃ ┃ ┃ ┃ ┣ 📂Math
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BrickMathCalculator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CalculatorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RoundingMode.php
 ┃ ┃ ┃ ┃ ┣ 📂Nonstandard
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Fields.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Uuid.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UuidV6.php
 ┃ ┃ ┃ ┃ ┣ 📂Provider
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Dce
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SystemDceSecurityProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FallbackNodeProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeProviderCollection.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RandomNodeProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticNodeProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SystemNodeProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Time
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FixedTimeProvider.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SystemTimeProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DceSecurityProviderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeProviderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TimeProviderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Rfc4122
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Fields.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FieldsInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MaxTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MaxUuid.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NilTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NilUuid.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TimeTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidV1.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidV2.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidV3.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidV4.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidV5.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidV6.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidV7.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UuidV8.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Validator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜VariantTrait.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VersionTrait.php
 ┃ ┃ ┃ ┃ ┣ 📂Type
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Decimal.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Hexadecimal.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Integer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NumberInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Time.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TypeInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Validator
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GenericValidator.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidatorInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜BinaryUtils.php
 ┃ ┃ ┃ ┃ ┣ 📜DegradedUuid.php
 ┃ ┃ ┃ ┃ ┣ 📜DeprecatedUuidInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜DeprecatedUuidMethodsTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜FeatureSet.php
 ┃ ┃ ┃ ┃ ┣ 📜functions.php
 ┃ ┃ ┃ ┃ ┣ 📜Uuid.php
 ┃ ┃ ┃ ┃ ┣ 📜UuidFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜UuidFactoryInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜UuidInterface.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂sebastian
 ┃ ┃ ┣ 📂cli-parser
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AmbiguousOptionException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OptionDoesNotAllowArgumentException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequiredOptionArgumentMissingException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UnknownOptionException.php
 ┃ ┃ ┃ ┃ ┗ 📜Parser.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂comparator
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┣ 📜ArrayComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜ClosureComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜Comparator.php
 ┃ ┃ ┃ ┃ ┣ 📜ComparisonFailure.php
 ┃ ┃ ┃ ┃ ┣ 📜DateTimeComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜DOMNodeComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜EnumerationComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜Factory.php
 ┃ ┃ ┃ ┃ ┣ 📜MockObjectComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜NumberComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜NumericComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜ObjectComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜ResourceComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜ScalarComparator.php
 ┃ ┃ ┃ ┃ ┣ 📜SplObjectStorageComparator.php
 ┃ ┃ ┃ ┃ ┗ 📜TypeComparator.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂complexity
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Complexity
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Complexity.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ComplexityCollection.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ComplexityCollectionIterator.php
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┣ 📂Visitor
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ComplexityCalculatingVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜CyclomaticComplexityCalculatingVisitor.php
 ┃ ┃ ┃ ┃ ┗ 📜Calculator.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂diff
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConfigurationException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractChunkOutputBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DiffOnlyOutputBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DiffOutputBuilderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StrictUnifiedDiffOutputBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UnifiedDiffOutputBuilder.php
 ┃ ┃ ┃ ┃ ┣ 📜Chunk.php
 ┃ ┃ ┃ ┃ ┣ 📜Diff.php
 ┃ ┃ ┃ ┃ ┣ 📜Differ.php
 ┃ ┃ ┃ ┃ ┣ 📜Line.php
 ┃ ┃ ┃ ┃ ┣ 📜LongestCommonSubsequenceCalculator.php
 ┃ ┃ ┃ ┃ ┣ 📜MemoryEfficientLongestCommonSubsequenceCalculator.php
 ┃ ┃ ┃ ┃ ┣ 📜Parser.php
 ┃ ┃ ┃ ┃ ┗ 📜TimeEfficientLongestCommonSubsequenceCalculator.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂environment
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜Console.php
 ┃ ┃ ┃ ┃ ┗ 📜Runtime.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂exporter
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📜Exporter.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂global-state
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┣ 📜CodeExporter.php
 ┃ ┃ ┃ ┃ ┣ 📜ExcludeList.php
 ┃ ┃ ┃ ┃ ┣ 📜Restorer.php
 ┃ ┃ ┃ ┃ ┗ 📜Snapshot.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂lines-of-code
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IllogicalValuesException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┣ 📜Counter.php
 ┃ ┃ ┃ ┃ ┣ 📜LineCountingVisitor.php
 ┃ ┃ ┃ ┃ ┗ 📜LinesOfCode.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂object-enumerator
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📜Enumerator.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂object-reflector
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📜ObjectReflector.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂recursion-context
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📜Context.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┣ 📂type
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┣ 📂type
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CallableType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FalseType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GenericObjectType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IntersectionType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IterableType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MixedType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NeverType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NullType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SimpleType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StaticType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TrueType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Type.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnionType.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnknownType.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VoidType.php
 ┃ ┃ ┃ ┃ ┣ 📜Parameter.php
 ┃ ┃ ┃ ┃ ┣ 📜ReflectionMapper.php
 ┃ ┃ ┃ ┃ ┗ 📜TypeName.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┃ ┗ 📂version
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📜Version.php
 ┃ ┃ ┃ ┣ 📜ChangeLog.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SECURITY.md
 ┃ ┣ 📂staabm
 ┃ ┃ ┗ 📂side-effects-detector
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📜functionMetadata.php
 ┃ ┃ ┃ ┃ ┣ 📜SideEffect.php
 ┃ ┃ ┃ ┃ ┗ 📜SideEffectsDetector.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂symfony
 ┃ ┃ ┣ 📂clock
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📜now.php
 ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┗ 📜ClockSensitiveTrait.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜Clock.php
 ┃ ┃ ┃ ┣ 📜ClockAwareTrait.php
 ┃ ┃ ┃ ┣ 📜ClockInterface.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜DatePoint.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜MockClock.php
 ┃ ┃ ┃ ┣ 📜MonotonicClock.php
 ┃ ┃ ┃ ┣ 📜NativeClock.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂console
 ┃ ┃ ┃ ┣ 📂Attribute
 ┃ ┃ ┃ ┃ ┣ 📜Argument.php
 ┃ ┃ ┃ ┃ ┣ 📜AsCommand.php
 ┃ ┃ ┃ ┃ ┗ 📜Option.php
 ┃ ┃ ┃ ┣ 📂CI
 ┃ ┃ ┃ ┃ ┗ 📜GithubActionReporter.php
 ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┣ 📜Command.php
 ┃ ┃ ┃ ┃ ┣ 📜CompleteCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜DumpCompletionCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜HelpCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜InvokableCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜LazyCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜ListCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜LockableTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜SignalableCommandInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜TraceableCommand.php
 ┃ ┃ ┃ ┣ 📂CommandLoader
 ┃ ┃ ┃ ┃ ┣ 📜CommandLoaderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ContainerCommandLoader.php
 ┃ ┃ ┃ ┃ ┗ 📜FactoryCommandLoader.php
 ┃ ┃ ┃ ┣ 📂Completion
 ┃ ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BashCompletionOutput.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CompletionOutputInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FishCompletionOutput.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ZshCompletionOutput.php
 ┃ ┃ ┃ ┃ ┣ 📜CompletionInput.php
 ┃ ┃ ┃ ┃ ┣ 📜CompletionSuggestions.php
 ┃ ┃ ┃ ┃ ┗ 📜Suggestion.php
 ┃ ┃ ┃ ┣ 📂DataCollector
 ┃ ┃ ┃ ┃ ┗ 📜CommandDataCollector.php
 ┃ ┃ ┃ ┣ 📂Debug
 ┃ ┃ ┃ ┃ ┗ 📜CliRequest.php
 ┃ ┃ ┃ ┣ 📂DependencyInjection
 ┃ ┃ ┃ ┃ ┗ 📜AddConsoleCommandPass.php
 ┃ ┃ ┃ ┣ 📂Descriptor
 ┃ ┃ ┃ ┃ ┣ 📜ApplicationDescription.php
 ┃ ┃ ┃ ┃ ┣ 📜Descriptor.php
 ┃ ┃ ┃ ┃ ┣ 📜DescriptorInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜JsonDescriptor.php
 ┃ ┃ ┃ ┃ ┣ 📜MarkdownDescriptor.php
 ┃ ┃ ┃ ┃ ┣ 📜ReStructuredTextDescriptor.php
 ┃ ┃ ┃ ┃ ┣ 📜TextDescriptor.php
 ┃ ┃ ┃ ┃ ┗ 📜XmlDescriptor.php
 ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleAlarmEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleCommandEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleErrorEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleSignalEvent.php
 ┃ ┃ ┃ ┃ ┗ 📜ConsoleTerminateEvent.php
 ┃ ┃ ┃ ┣ 📂EventListener
 ┃ ┃ ┃ ┃ ┗ 📜ErrorListener.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜CommandNotFoundException.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidOptionException.php
 ┃ ┃ ┃ ┃ ┣ 📜LogicException.php
 ┃ ┃ ┃ ┃ ┣ 📜MissingInputException.php
 ┃ ┃ ┃ ┃ ┣ 📜NamespaceNotFoundException.php
 ┃ ┃ ┃ ┃ ┣ 📜RunCommandFailedException.php
 ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┣ 📂Formatter
 ┃ ┃ ┃ ┃ ┣ 📜NullOutputFormatter.php
 ┃ ┃ ┃ ┃ ┣ 📜NullOutputFormatterStyle.php
 ┃ ┃ ┃ ┃ ┣ 📜OutputFormatter.php
 ┃ ┃ ┃ ┃ ┣ 📜OutputFormatterInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜OutputFormatterStyle.php
 ┃ ┃ ┃ ┃ ┣ 📜OutputFormatterStyleInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜OutputFormatterStyleStack.php
 ┃ ┃ ┃ ┃ ┗ 📜WrappableOutputFormatterInterface.php
 ┃ ┃ ┃ ┣ 📂Helper
 ┃ ┃ ┃ ┃ ┣ 📜DebugFormatterHelper.php
 ┃ ┃ ┃ ┃ ┣ 📜DescriptorHelper.php
 ┃ ┃ ┃ ┃ ┣ 📜Dumper.php
 ┃ ┃ ┃ ┃ ┣ 📜FormatterHelper.php
 ┃ ┃ ┃ ┃ ┣ 📜Helper.php
 ┃ ┃ ┃ ┃ ┣ 📜HelperInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜HelperSet.php
 ┃ ┃ ┃ ┃ ┣ 📜InputAwareHelper.php
 ┃ ┃ ┃ ┃ ┣ 📜OutputWrapper.php
 ┃ ┃ ┃ ┃ ┣ 📜ProcessHelper.php
 ┃ ┃ ┃ ┃ ┣ 📜ProgressBar.php
 ┃ ┃ ┃ ┃ ┣ 📜ProgressIndicator.php
 ┃ ┃ ┃ ┃ ┣ 📜QuestionHelper.php
 ┃ ┃ ┃ ┃ ┣ 📜SymfonyQuestionHelper.php
 ┃ ┃ ┃ ┃ ┣ 📜Table.php
 ┃ ┃ ┃ ┃ ┣ 📜TableCell.php
 ┃ ┃ ┃ ┃ ┣ 📜TableCellStyle.php
 ┃ ┃ ┃ ┃ ┣ 📜TableRows.php
 ┃ ┃ ┃ ┃ ┣ 📜TableSeparator.php
 ┃ ┃ ┃ ┃ ┣ 📜TableStyle.php
 ┃ ┃ ┃ ┃ ┣ 📜TreeHelper.php
 ┃ ┃ ┃ ┃ ┣ 📜TreeNode.php
 ┃ ┃ ┃ ┃ ┗ 📜TreeStyle.php
 ┃ ┃ ┃ ┣ 📂Input
 ┃ ┃ ┃ ┃ ┣ 📜ArgvInput.php
 ┃ ┃ ┃ ┃ ┣ 📜ArrayInput.php
 ┃ ┃ ┃ ┃ ┣ 📜Input.php
 ┃ ┃ ┃ ┃ ┣ 📜InputArgument.php
 ┃ ┃ ┃ ┃ ┣ 📜InputAwareInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜InputDefinition.php
 ┃ ┃ ┃ ┃ ┣ 📜InputInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜InputOption.php
 ┃ ┃ ┃ ┃ ┣ 📜StreamableInputInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜StringInput.php
 ┃ ┃ ┃ ┣ 📂Logger
 ┃ ┃ ┃ ┃ ┗ 📜ConsoleLogger.php
 ┃ ┃ ┃ ┣ 📂Messenger
 ┃ ┃ ┃ ┃ ┣ 📜RunCommandContext.php
 ┃ ┃ ┃ ┃ ┣ 📜RunCommandMessage.php
 ┃ ┃ ┃ ┃ ┗ 📜RunCommandMessageHandler.php
 ┃ ┃ ┃ ┣ 📂Output
 ┃ ┃ ┃ ┃ ┣ 📜AnsiColorMode.php
 ┃ ┃ ┃ ┃ ┣ 📜BufferedOutput.php
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleOutput.php
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleOutputInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ConsoleSectionOutput.php
 ┃ ┃ ┃ ┃ ┣ 📜NullOutput.php
 ┃ ┃ ┃ ┃ ┣ 📜Output.php
 ┃ ┃ ┃ ┃ ┣ 📜OutputInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜StreamOutput.php
 ┃ ┃ ┃ ┃ ┗ 📜TrimmedBufferOutput.php
 ┃ ┃ ┃ ┣ 📂Question
 ┃ ┃ ┃ ┃ ┣ 📜ChoiceQuestion.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfirmationQuestion.php
 ┃ ┃ ┃ ┃ ┗ 📜Question.php
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┃ ┗ 📜hiddeninput.exe
 ┃ ┃ ┃ ┃ ┣ 📜completion.bash
 ┃ ┃ ┃ ┃ ┣ 📜completion.fish
 ┃ ┃ ┃ ┃ ┗ 📜completion.zsh
 ┃ ┃ ┃ ┣ 📂SignalRegistry
 ┃ ┃ ┃ ┃ ┣ 📜SignalMap.php
 ┃ ┃ ┃ ┃ ┗ 📜SignalRegistry.php
 ┃ ┃ ┃ ┣ 📂Style
 ┃ ┃ ┃ ┃ ┣ 📜OutputStyle.php
 ┃ ┃ ┃ ┃ ┣ 📜StyleInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜SymfonyStyle.php
 ┃ ┃ ┃ ┣ 📂Tester
 ┃ ┃ ┃ ┃ ┣ 📂Constraint
 ┃ ┃ ┃ ┃ ┃ ┗ 📜CommandIsSuccessful.php
 ┃ ┃ ┃ ┃ ┣ 📜ApplicationTester.php
 ┃ ┃ ┃ ┃ ┣ 📜CommandCompletionTester.php
 ┃ ┃ ┃ ┃ ┣ 📜CommandTester.php
 ┃ ┃ ┃ ┃ ┗ 📜TesterTrait.php
 ┃ ┃ ┃ ┣ 📜Application.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜Color.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜ConsoleEvents.php
 ┃ ┃ ┃ ┣ 📜Cursor.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜SingleCommandApplication.php
 ┃ ┃ ┃ ┗ 📜Terminal.php
 ┃ ┃ ┣ 📂css-selector
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ExpressionErrorException.php
 ┃ ┃ ┃ ┃ ┣ 📜InternalErrorException.php
 ┃ ┃ ┃ ┃ ┣ 📜ParseException.php
 ┃ ┃ ┃ ┃ ┗ 📜SyntaxErrorException.php
 ┃ ┃ ┃ ┣ 📂Node
 ┃ ┃ ┃ ┃ ┣ 📜AbstractNode.php
 ┃ ┃ ┃ ┃ ┣ 📜AttributeNode.php
 ┃ ┃ ┃ ┃ ┣ 📜ClassNode.php
 ┃ ┃ ┃ ┃ ┣ 📜CombinedSelectorNode.php
 ┃ ┃ ┃ ┃ ┣ 📜ElementNode.php
 ┃ ┃ ┃ ┃ ┣ 📜FunctionNode.php
 ┃ ┃ ┃ ┃ ┣ 📜HashNode.php
 ┃ ┃ ┃ ┃ ┣ 📜MatchingNode.php
 ┃ ┃ ┃ ┃ ┣ 📜NegationNode.php
 ┃ ┃ ┃ ┃ ┣ 📜NodeInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜PseudoNode.php
 ┃ ┃ ┃ ┃ ┣ 📜SelectorNode.php
 ┃ ┃ ┃ ┃ ┣ 📜Specificity.php
 ┃ ┃ ┃ ┃ ┗ 📜SpecificityAdjustmentNode.php
 ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┣ 📂Handler
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CommentHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HandlerInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HashHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IdentifierHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NumberHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StringHandler.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WhitespaceHandler.php
 ┃ ┃ ┃ ┃ ┣ 📂Shortcut
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ClassParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ElementParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmptyStringParser.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜HashParser.php
 ┃ ┃ ┃ ┃ ┣ 📂Tokenizer
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Tokenizer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TokenizerEscaping.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TokenizerPatterns.php
 ┃ ┃ ┃ ┃ ┣ 📜Parser.php
 ┃ ┃ ┃ ┃ ┣ 📜ParserInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Reader.php
 ┃ ┃ ┃ ┃ ┣ 📜Token.php
 ┃ ┃ ┃ ┃ ┗ 📜TokenStream.php
 ┃ ┃ ┃ ┣ 📂XPath
 ┃ ┃ ┃ ┃ ┣ 📂Extension
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AttributeMatchingExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CombinationExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FunctionExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜HtmlExtension.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NodeExtension.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PseudoClassExtension.php
 ┃ ┃ ┃ ┃ ┣ 📜Translator.php
 ┃ ┃ ┃ ┃ ┣ 📜TranslatorInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜XPathExpr.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜CssSelectorConverter.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂deprecation-contracts
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜function.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂error-handler
 ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┗ 📜ErrorDumpCommand.php
 ┃ ┃ ┃ ┣ 📂Error
 ┃ ┃ ┃ ┃ ┣ 📜ClassNotFoundError.php
 ┃ ┃ ┃ ┃ ┣ 📜FatalError.php
 ┃ ┃ ┃ ┃ ┣ 📜OutOfMemoryError.php
 ┃ ┃ ┃ ┃ ┣ 📜UndefinedFunctionError.php
 ┃ ┃ ┃ ┃ ┗ 📜UndefinedMethodError.php
 ┃ ┃ ┃ ┣ 📂ErrorEnhancer
 ┃ ┃ ┃ ┃ ┣ 📜ClassNotFoundErrorEnhancer.php
 ┃ ┃ ┃ ┃ ┣ 📜ErrorEnhancerInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜UndefinedFunctionErrorEnhancer.php
 ┃ ┃ ┃ ┃ ┗ 📜UndefinedMethodErrorEnhancer.php
 ┃ ┃ ┃ ┣ 📂ErrorRenderer
 ┃ ┃ ┃ ┃ ┣ 📜CliErrorRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📜ErrorRendererInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜FileLinkFormatter.php
 ┃ ┃ ┃ ┃ ┣ 📜HtmlErrorRenderer.php
 ┃ ┃ ┃ ┃ ┗ 📜SerializerErrorRenderer.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜FlattenException.php
 ┃ ┃ ┃ ┃ ┗ 📜SilencedErrorContext.php
 ┃ ┃ ┃ ┣ 📂Internal
 ┃ ┃ ┃ ┃ ┗ 📜TentativeTypes.php
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┣ 📂assets
 ┃ ┃ ┃ ┃ ┃ ┣ 📂css
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜error.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜exception.css
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜exception_full.css
 ┃ ┃ ┃ ┃ ┃ ┣ 📂images
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜chevron-right.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜favicon.png.base64
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜icon-book.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜icon-copy.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜icon-minus-square-o.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜icon-minus-square.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜icon-plus-square-o.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜icon-plus-square.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜icon-support.svg
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜symfony-ghost.svg.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜symfony-logo.svg
 ┃ ┃ ┃ ┃ ┃ ┗ 📂js
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜exception.js
 ┃ ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┃ ┣ 📜extract-tentative-return-types.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜patch-type-declarations
 ┃ ┃ ┃ ┃ ┗ 📂views
 ┃ ┃ ┃ ┃ ┃ ┣ 📜error.html.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜exception.html.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜exception_full.html.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜logs.html.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜trace.html.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜traces.html.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜traces_text.html.php
 ┃ ┃ ┃ ┣ 📜BufferingLogger.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Debug.php
 ┃ ┃ ┃ ┣ 📜DebugClassLoader.php
 ┃ ┃ ┃ ┣ 📜ErrorHandler.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜ThrowableUtils.php
 ┃ ┃ ┣ 📂event-dispatcher
 ┃ ┃ ┃ ┣ 📂Attribute
 ┃ ┃ ┃ ┃ ┗ 📜AsEventListener.php
 ┃ ┃ ┃ ┣ 📂Debug
 ┃ ┃ ┃ ┃ ┣ 📜TraceableEventDispatcher.php
 ┃ ┃ ┃ ┃ ┗ 📜WrappedListener.php
 ┃ ┃ ┃ ┣ 📂DependencyInjection
 ┃ ┃ ┃ ┃ ┣ 📜AddEventAliasesPass.php
 ┃ ┃ ┃ ┃ ┗ 📜RegisterListenersPass.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜EventDispatcher.php
 ┃ ┃ ┃ ┣ 📜EventDispatcherInterface.php
 ┃ ┃ ┃ ┣ 📜EventSubscriberInterface.php
 ┃ ┃ ┃ ┣ 📜GenericEvent.php
 ┃ ┃ ┃ ┣ 📜ImmutableEventDispatcher.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂event-dispatcher-contracts
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Event.php
 ┃ ┃ ┃ ┣ 📜EventDispatcherInterface.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂finder
 ┃ ┃ ┃ ┣ 📂Comparator
 ┃ ┃ ┃ ┃ ┣ 📜Comparator.php
 ┃ ┃ ┃ ┃ ┣ 📜DateComparator.php
 ┃ ┃ ┃ ┃ ┗ 📜NumberComparator.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜AccessDeniedException.php
 ┃ ┃ ┃ ┃ ┗ 📜DirectoryNotFoundException.php
 ┃ ┃ ┃ ┣ 📂Iterator
 ┃ ┃ ┃ ┃ ┣ 📜CustomFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜DateRangeFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜DepthRangeFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜ExcludeDirectoryFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜FilecontentFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜FilenameFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜FileTypeFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜LazyIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜MultiplePcreFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜PathFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜RecursiveDirectoryIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜SizeRangeFilterIterator.php
 ┃ ┃ ┃ ┃ ┣ 📜SortableIterator.php
 ┃ ┃ ┃ ┃ ┗ 📜VcsIgnoredFilterIterator.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Finder.php
 ┃ ┃ ┃ ┣ 📜Gitignore.php
 ┃ ┃ ┃ ┣ 📜Glob.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜SplFileInfo.php
 ┃ ┃ ┣ 📂http-foundation
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜BadRequestException.php
 ┃ ┃ ┃ ┃ ┣ 📜ConflictingHeadersException.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ExpiredSignedUriException.php
 ┃ ┃ ┃ ┃ ┣ 📜JsonException.php
 ┃ ┃ ┃ ┃ ┣ 📜LogicException.php
 ┃ ┃ ┃ ┃ ┣ 📜RequestExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜SessionNotFoundException.php
 ┃ ┃ ┃ ┃ ┣ 📜SignedUriException.php
 ┃ ┃ ┃ ┃ ┣ 📜SuspiciousOperationException.php
 ┃ ┃ ┃ ┃ ┣ 📜UnexpectedValueException.php
 ┃ ┃ ┃ ┃ ┣ 📜UnsignedUriException.php
 ┃ ┃ ┃ ┃ ┗ 📜UnverifiedSignedUriException.php
 ┃ ┃ ┃ ┣ 📂File
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AccessDeniedException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CannotWriteFileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExtensionFileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileNotFoundException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FormSizeFileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜IniSizeFileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoFileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NoTmpDirFileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PartialFileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnexpectedTypeException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜UploadException.php
 ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┣ 📜Stream.php
 ┃ ┃ ┃ ┃ ┗ 📜UploadedFile.php
 ┃ ┃ ┃ ┣ 📂RateLimiter
 ┃ ┃ ┃ ┃ ┣ 📜AbstractRequestRateLimiter.php
 ┃ ┃ ┃ ┃ ┣ 📜PeekableRequestRateLimiterInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜RequestRateLimiterInterface.php
 ┃ ┃ ┃ ┣ 📂RequestMatcher
 ┃ ┃ ┃ ┃ ┣ 📜AttributesRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜ExpressionRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜HeaderRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜HostRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜IpsRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜IsJsonRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜MethodRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜PathRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜PortRequestMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜QueryParameterRequestMatcher.php
 ┃ ┃ ┃ ┃ ┗ 📜SchemeRequestMatcher.php
 ┃ ┃ ┃ ┣ 📂Session
 ┃ ┃ ┃ ┃ ┣ 📂Attribute
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AttributeBag.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜AttributeBagInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Flash
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AutoExpireFlashBag.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FlashBag.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜FlashBagInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Storage
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Handler
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IdentityMarshaller.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MarshallingSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MemcachedSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MigratingSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MongoDbSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NativeFileSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜NullSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PdoSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SessionHandlerFactory.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜StrictSessionHandler.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Proxy
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractProxy.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SessionHandlerProxy.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MetadataBag.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MockArraySessionStorage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MockFileSessionStorage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MockFileSessionStorageFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NativeSessionStorage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NativeSessionStorageFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpBridgeSessionStorage.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpBridgeSessionStorageFactory.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SessionStorageFactoryInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SessionStorageInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜FlashBagAwareSessionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Session.php
 ┃ ┃ ┃ ┃ ┣ 📜SessionBagInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜SessionBagProxy.php
 ┃ ┃ ┃ ┃ ┣ 📜SessionFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜SessionFactoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜SessionInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜SessionUtils.php
 ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┗ 📂Constraint
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestAttributeValueSame.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseCookieValueSame.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseFormatSame.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseHasCookie.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseHasHeader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseHeaderLocationSame.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseHeaderSame.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseIsRedirected.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseIsSuccessful.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseIsUnprocessable.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ResponseStatusCodeSame.php
 ┃ ┃ ┃ ┣ 📜AcceptHeader.php
 ┃ ┃ ┃ ┣ 📜AcceptHeaderItem.php
 ┃ ┃ ┃ ┣ 📜BinaryFileResponse.php
 ┃ ┃ ┃ ┣ 📜ChainRequestMatcher.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Cookie.php
 ┃ ┃ ┃ ┣ 📜EventStreamResponse.php
 ┃ ┃ ┃ ┣ 📜FileBag.php
 ┃ ┃ ┃ ┣ 📜HeaderBag.php
 ┃ ┃ ┃ ┣ 📜HeaderUtils.php
 ┃ ┃ ┃ ┣ 📜InputBag.php
 ┃ ┃ ┃ ┣ 📜IpUtils.php
 ┃ ┃ ┃ ┣ 📜JsonResponse.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜ParameterBag.php
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜RedirectResponse.php
 ┃ ┃ ┃ ┣ 📜Request.php
 ┃ ┃ ┃ ┣ 📜RequestMatcherInterface.php
 ┃ ┃ ┃ ┣ 📜RequestStack.php
 ┃ ┃ ┃ ┣ 📜Response.php
 ┃ ┃ ┃ ┣ 📜ResponseHeaderBag.php
 ┃ ┃ ┃ ┣ 📜ServerBag.php
 ┃ ┃ ┃ ┣ 📜ServerEvent.php
 ┃ ┃ ┃ ┣ 📜StreamedJsonResponse.php
 ┃ ┃ ┃ ┣ 📜StreamedResponse.php
 ┃ ┃ ┃ ┣ 📜UriSigner.php
 ┃ ┃ ┃ ┗ 📜UrlHelper.php
 ┃ ┃ ┣ 📂http-kernel
 ┃ ┃ ┃ ┣ 📂Attribute
 ┃ ┃ ┃ ┃ ┣ 📜AsController.php
 ┃ ┃ ┃ ┃ ┣ 📜AsTargetedValueResolver.php
 ┃ ┃ ┃ ┃ ┣ 📜Cache.php
 ┃ ┃ ┃ ┃ ┣ 📜MapDateTime.php
 ┃ ┃ ┃ ┃ ┣ 📜MapQueryParameter.php
 ┃ ┃ ┃ ┃ ┣ 📜MapQueryString.php
 ┃ ┃ ┃ ┃ ┣ 📜MapRequestPayload.php
 ┃ ┃ ┃ ┃ ┣ 📜MapUploadedFile.php
 ┃ ┃ ┃ ┃ ┣ 📜ValueResolver.php
 ┃ ┃ ┃ ┃ ┣ 📜WithHttpStatus.php
 ┃ ┃ ┃ ┃ ┗ 📜WithLogLevel.php
 ┃ ┃ ┃ ┣ 📂Bundle
 ┃ ┃ ┃ ┃ ┣ 📜AbstractBundle.php
 ┃ ┃ ┃ ┃ ┣ 📜Bundle.php
 ┃ ┃ ┃ ┃ ┣ 📜BundleExtension.php
 ┃ ┃ ┃ ┃ ┗ 📜BundleInterface.php
 ┃ ┃ ┃ ┣ 📂CacheClearer
 ┃ ┃ ┃ ┃ ┣ 📜CacheClearerInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ChainCacheClearer.php
 ┃ ┃ ┃ ┃ ┗ 📜Psr6CacheClearer.php
 ┃ ┃ ┃ ┣ 📂CacheWarmer
 ┃ ┃ ┃ ┃ ┣ 📜CacheWarmer.php
 ┃ ┃ ┃ ┃ ┣ 📜CacheWarmerAggregate.php
 ┃ ┃ ┃ ┃ ┣ 📜CacheWarmerInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜WarmableInterface.php
 ┃ ┃ ┃ ┣ 📂Config
 ┃ ┃ ┃ ┃ ┗ 📜FileLocator.php
 ┃ ┃ ┃ ┣ 📂Controller
 ┃ ┃ ┃ ┃ ┣ 📂ArgumentResolver
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BackedEnumValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateTimeValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DefaultValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜NotTaggedControllerValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜QueryParameterValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestAttributeValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestPayloadValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ServiceValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜SessionValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TraceableValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UidValueResolver.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜VariadicValueResolver.php
 ┃ ┃ ┃ ┃ ┣ 📜ArgumentResolver.php
 ┃ ┃ ┃ ┃ ┣ 📜ArgumentResolverInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ContainerControllerResolver.php
 ┃ ┃ ┃ ┃ ┣ 📜ControllerReference.php
 ┃ ┃ ┃ ┃ ┣ 📜ControllerResolver.php
 ┃ ┃ ┃ ┃ ┣ 📜ControllerResolverInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ErrorController.php
 ┃ ┃ ┃ ┃ ┣ 📜TraceableArgumentResolver.php
 ┃ ┃ ┃ ┃ ┣ 📜TraceableControllerResolver.php
 ┃ ┃ ┃ ┃ ┗ 📜ValueResolverInterface.php
 ┃ ┃ ┃ ┣ 📂ControllerMetadata
 ┃ ┃ ┃ ┃ ┣ 📜ArgumentMetadata.php
 ┃ ┃ ┃ ┃ ┣ 📜ArgumentMetadataFactory.php
 ┃ ┃ ┃ ┃ ┗ 📜ArgumentMetadataFactoryInterface.php
 ┃ ┃ ┃ ┣ 📂DataCollector
 ┃ ┃ ┃ ┃ ┣ 📜AjaxDataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfigDataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜DataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜DataCollectorInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜DumpDataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜EventDataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionDataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜LateDataCollectorInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜LoggerDataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜MemoryDataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜RequestDataCollector.php
 ┃ ┃ ┃ ┃ ┣ 📜RouterDataCollector.php
 ┃ ┃ ┃ ┃ ┗ 📜TimeDataCollector.php
 ┃ ┃ ┃ ┣ 📂Debug
 ┃ ┃ ┃ ┃ ┣ 📜ErrorHandlerConfigurator.php
 ┃ ┃ ┃ ┃ ┣ 📜TraceableEventDispatcher.php
 ┃ ┃ ┃ ┃ ┗ 📜VirtualRequestStack.php
 ┃ ┃ ┃ ┣ 📂DependencyInjection
 ┃ ┃ ┃ ┃ ┣ 📜AddAnnotatedClassesToCachePass.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfigurableExtension.php
 ┃ ┃ ┃ ┃ ┣ 📜ControllerArgumentValueResolverPass.php
 ┃ ┃ ┃ ┃ ┣ 📜Extension.php
 ┃ ┃ ┃ ┃ ┣ 📜FragmentRendererPass.php
 ┃ ┃ ┃ ┃ ┣ 📜LazyLoadingFragmentHandler.php
 ┃ ┃ ┃ ┃ ┣ 📜LoggerPass.php
 ┃ ┃ ┃ ┃ ┣ 📜MergeExtensionConfigurationPass.php
 ┃ ┃ ┃ ┃ ┣ 📜RegisterControllerArgumentLocatorsPass.php
 ┃ ┃ ┃ ┃ ┣ 📜RegisterLocaleAwareServicesPass.php
 ┃ ┃ ┃ ┃ ┣ 📜RemoveEmptyControllerArgumentLocatorsPass.php
 ┃ ┃ ┃ ┃ ┣ 📜ResettableServicePass.php
 ┃ ┃ ┃ ┃ ┣ 📜ServicesResetter.php
 ┃ ┃ ┃ ┃ ┗ 📜ServicesResetterInterface.php
 ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┣ 📜ControllerArgumentsEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜ControllerEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜FinishRequestEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜KernelEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜RequestEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜ResponseEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜TerminateEvent.php
 ┃ ┃ ┃ ┃ ┗ 📜ViewEvent.php
 ┃ ┃ ┃ ┣ 📂EventListener
 ┃ ┃ ┃ ┃ ┣ 📜AbstractSessionListener.php
 ┃ ┃ ┃ ┃ ┣ 📜AddRequestFormatsListener.php
 ┃ ┃ ┃ ┃ ┣ 📜CacheAttributeListener.php
 ┃ ┃ ┃ ┃ ┣ 📜DebugHandlersListener.php
 ┃ ┃ ┃ ┃ ┣ 📜DisallowRobotsIndexingListener.php
 ┃ ┃ ┃ ┃ ┣ 📜DumpListener.php
 ┃ ┃ ┃ ┃ ┣ 📜ErrorListener.php
 ┃ ┃ ┃ ┃ ┣ 📜FragmentListener.php
 ┃ ┃ ┃ ┃ ┣ 📜LocaleAwareListener.php
 ┃ ┃ ┃ ┃ ┣ 📜LocaleListener.php
 ┃ ┃ ┃ ┃ ┣ 📜ProfilerListener.php
 ┃ ┃ ┃ ┃ ┣ 📜ResponseListener.php
 ┃ ┃ ┃ ┃ ┣ 📜RouterListener.php
 ┃ ┃ ┃ ┃ ┣ 📜SessionListener.php
 ┃ ┃ ┃ ┃ ┣ 📜SurrogateListener.php
 ┃ ┃ ┃ ┃ ┗ 📜ValidateRequestListener.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜AccessDeniedHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜BadRequestHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜ConflictHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜ControllerDoesNotReturnResponseException.php
 ┃ ┃ ┃ ┃ ┣ 📜GoneHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜HttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜HttpExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidMetadataException.php
 ┃ ┃ ┃ ┃ ┣ 📜LengthRequiredHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜LockedHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜MethodNotAllowedHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜NearMissValueResolverException.php
 ┃ ┃ ┃ ┃ ┣ 📜NotAcceptableHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜NotFoundHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜PreconditionFailedHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜PreconditionRequiredHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜ResolverNotFoundException.php
 ┃ ┃ ┃ ┃ ┣ 📜ServiceUnavailableHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜TooManyRequestsHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜UnauthorizedHttpException.php
 ┃ ┃ ┃ ┃ ┣ 📜UnexpectedSessionUsageException.php
 ┃ ┃ ┃ ┃ ┣ 📜UnprocessableEntityHttpException.php
 ┃ ┃ ┃ ┃ ┗ 📜UnsupportedMediaTypeHttpException.php
 ┃ ┃ ┃ ┣ 📂Fragment
 ┃ ┃ ┃ ┃ ┣ 📜AbstractSurrogateFragmentRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📜EsiFragmentRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📜FragmentHandler.php
 ┃ ┃ ┃ ┃ ┣ 📜FragmentRendererInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜FragmentUriGenerator.php
 ┃ ┃ ┃ ┃ ┣ 📜FragmentUriGeneratorInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜HIncludeFragmentRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📜InlineFragmentRenderer.php
 ┃ ┃ ┃ ┃ ┣ 📜RoutableFragmentRenderer.php
 ┃ ┃ ┃ ┃ ┗ 📜SsiFragmentRenderer.php
 ┃ ┃ ┃ ┣ 📂HttpCache
 ┃ ┃ ┃ ┃ ┣ 📜AbstractSurrogate.php
 ┃ ┃ ┃ ┃ ┣ 📜CacheWasLockedException.php
 ┃ ┃ ┃ ┃ ┣ 📜Esi.php
 ┃ ┃ ┃ ┃ ┣ 📜HttpCache.php
 ┃ ┃ ┃ ┃ ┣ 📜ResponseCacheStrategy.php
 ┃ ┃ ┃ ┃ ┣ 📜ResponseCacheStrategyInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Ssi.php
 ┃ ┃ ┃ ┃ ┣ 📜Store.php
 ┃ ┃ ┃ ┃ ┣ 📜StoreInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜SubRequestHandler.php
 ┃ ┃ ┃ ┃ ┗ 📜SurrogateInterface.php
 ┃ ┃ ┃ ┣ 📂Log
 ┃ ┃ ┃ ┃ ┣ 📜DebugLoggerConfigurator.php
 ┃ ┃ ┃ ┃ ┣ 📜DebugLoggerInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜Logger.php
 ┃ ┃ ┃ ┣ 📂Profiler
 ┃ ┃ ┃ ┃ ┣ 📜FileProfilerStorage.php
 ┃ ┃ ┃ ┃ ┣ 📜Profile.php
 ┃ ┃ ┃ ┃ ┣ 📜Profiler.php
 ┃ ┃ ┃ ┃ ┣ 📜ProfilerStateChecker.php
 ┃ ┃ ┃ ┃ ┗ 📜ProfilerStorageInterface.php
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📜welcome.html.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜HttpClientKernel.php
 ┃ ┃ ┃ ┣ 📜HttpKernel.php
 ┃ ┃ ┃ ┣ 📜HttpKernelBrowser.php
 ┃ ┃ ┃ ┣ 📜HttpKernelInterface.php
 ┃ ┃ ┃ ┣ 📜Kernel.php
 ┃ ┃ ┃ ┣ 📜KernelEvents.php
 ┃ ┃ ┃ ┣ 📜KernelInterface.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜RebootableInterface.php
 ┃ ┃ ┃ ┗ 📜TerminableInterface.php
 ┃ ┃ ┣ 📂mailer
 ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┗ 📜MailerTestCommand.php
 ┃ ┃ ┃ ┣ 📂DataCollector
 ┃ ┃ ┃ ┃ ┗ 📜MessageDataCollector.php
 ┃ ┃ ┃ ┣ 📂Event
 ┃ ┃ ┃ ┃ ┣ 📜FailedMessageEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageEvent.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageEvents.php
 ┃ ┃ ┃ ┃ ┗ 📜SentMessageEvent.php
 ┃ ┃ ┃ ┣ 📂EventListener
 ┃ ┃ ┃ ┃ ┣ 📜DkimSignedMessageListener.php
 ┃ ┃ ┃ ┃ ┣ 📜EnvelopeListener.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageListener.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageLoggerListener.php
 ┃ ┃ ┃ ┃ ┣ 📜MessengerTransportListener.php
 ┃ ┃ ┃ ┃ ┣ 📜SmimeCertificateRepositoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜SmimeEncryptedMessageListener.php
 ┃ ┃ ┃ ┃ ┗ 📜SmimeSignedMessageListener.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜HttpTransportException.php
 ┃ ┃ ┃ ┃ ┣ 📜IncompleteDsnException.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┣ 📜LogicException.php
 ┃ ┃ ┃ ┃ ┣ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┣ 📜TransportException.php
 ┃ ┃ ┃ ┃ ┣ 📜TransportExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜UnexpectedResponseException.php
 ┃ ┃ ┃ ┃ ┗ 📜UnsupportedSchemeException.php
 ┃ ┃ ┃ ┣ 📂Header
 ┃ ┃ ┃ ┃ ┣ 📜MetadataHeader.php
 ┃ ┃ ┃ ┃ ┗ 📜TagHeader.php
 ┃ ┃ ┃ ┣ 📂Messenger
 ┃ ┃ ┃ ┃ ┣ 📜MessageHandler.php
 ┃ ┃ ┃ ┃ ┗ 📜SendEmailMessage.php
 ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┣ 📂Constraint
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailCount.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜EmailIsQueued.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractTransportFactoryTestCase.php
 ┃ ┃ ┃ ┃ ┣ 📜IncompleteDsnTestTrait.php
 ┃ ┃ ┃ ┃ ┗ 📜TransportFactoryTestCase.php
 ┃ ┃ ┃ ┣ 📂Transport
 ┃ ┃ ┃ ┃ ┣ 📂Smtp
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Auth
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthenticatorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CramMd5Authenticator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LoginAuthenticator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PlainAuthenticator.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜XOAuth2Authenticator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Stream
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractStream.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ProcessStream.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜SocketStream.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EsmtpTransport.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EsmtpTransportFactory.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SmtpTransport.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractApiTransport.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractHttpTransport.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractTransport.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractTransportFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜Dsn.php
 ┃ ┃ ┃ ┃ ┣ 📜FailoverTransport.php
 ┃ ┃ ┃ ┃ ┣ 📜NativeTransportFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜NullTransport.php
 ┃ ┃ ┃ ┃ ┣ 📜NullTransportFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜RoundRobinTransport.php
 ┃ ┃ ┃ ┃ ┣ 📜SendmailTransport.php
 ┃ ┃ ┃ ┃ ┣ 📜SendmailTransportFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜TransportFactoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜TransportInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜Transports.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜DelayedEnvelope.php
 ┃ ┃ ┃ ┣ 📜Envelope.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Mailer.php
 ┃ ┃ ┃ ┣ 📜MailerInterface.php
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜SentMessage.php
 ┃ ┃ ┃ ┗ 📜Transport.php
 ┃ ┃ ┣ 📂mime
 ┃ ┃ ┃ ┣ 📂Crypto
 ┃ ┃ ┃ ┃ ┣ 📜DkimOptions.php
 ┃ ┃ ┃ ┃ ┣ 📜DkimSigner.php
 ┃ ┃ ┃ ┃ ┣ 📜SMime.php
 ┃ ┃ ┃ ┃ ┣ 📜SMimeEncrypter.php
 ┃ ┃ ┃ ┃ ┗ 📜SMimeSigner.php
 ┃ ┃ ┃ ┣ 📂DependencyInjection
 ┃ ┃ ┃ ┃ ┗ 📜AddMimeTypeGuesserPass.php
 ┃ ┃ ┃ ┣ 📂Encoder
 ┃ ┃ ┃ ┃ ┣ 📜AddressEncoderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Base64ContentEncoder.php
 ┃ ┃ ┃ ┃ ┣ 📜Base64Encoder.php
 ┃ ┃ ┃ ┃ ┣ 📜Base64MimeHeaderEncoder.php
 ┃ ┃ ┃ ┃ ┣ 📜ContentEncoderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜EightBitContentEncoder.php
 ┃ ┃ ┃ ┃ ┣ 📜EncoderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜IdnAddressEncoder.php
 ┃ ┃ ┃ ┃ ┣ 📜MimeHeaderEncoderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜QpContentEncoder.php
 ┃ ┃ ┃ ┃ ┣ 📜QpEncoder.php
 ┃ ┃ ┃ ┃ ┣ 📜QpMimeHeaderEncoder.php
 ┃ ┃ ┃ ┃ ┗ 📜Rfc2231Encoder.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜AddressEncoderException.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┣ 📜LogicException.php
 ┃ ┃ ┃ ┃ ┣ 📜RfcComplianceException.php
 ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┣ 📂Header
 ┃ ┃ ┃ ┃ ┣ 📜AbstractHeader.php
 ┃ ┃ ┃ ┃ ┣ 📜DateHeader.php
 ┃ ┃ ┃ ┃ ┣ 📜HeaderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Headers.php
 ┃ ┃ ┃ ┃ ┣ 📜IdentificationHeader.php
 ┃ ┃ ┃ ┃ ┣ 📜MailboxHeader.php
 ┃ ┃ ┃ ┃ ┣ 📜MailboxListHeader.php
 ┃ ┃ ┃ ┃ ┣ 📜ParameterizedHeader.php
 ┃ ┃ ┃ ┃ ┣ 📜PathHeader.php
 ┃ ┃ ┃ ┃ ┗ 📜UnstructuredHeader.php
 ┃ ┃ ┃ ┣ 📂HtmlToTextConverter
 ┃ ┃ ┃ ┃ ┣ 📜DefaultHtmlToTextConverter.php
 ┃ ┃ ┃ ┃ ┣ 📜HtmlToTextConverterInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜LeagueHtmlToMarkdownConverter.php
 ┃ ┃ ┃ ┣ 📂Part
 ┃ ┃ ┃ ┃ ┣ 📂Multipart
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AlternativePart.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DigestPart.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FormDataPart.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MixedPart.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RelatedPart.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractMultipartPart.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractPart.php
 ┃ ┃ ┃ ┃ ┣ 📜DataPart.php
 ┃ ┃ ┃ ┃ ┣ 📜File.php
 ┃ ┃ ┃ ┃ ┣ 📜MessagePart.php
 ┃ ┃ ┃ ┃ ┣ 📜SMimePart.php
 ┃ ┃ ┃ ┃ ┗ 📜TextPart.php
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📂bin
 ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┗ 📂Constraint
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailAddressContains.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailAttachmentCount.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailHasHeader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailHeaderSame.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailHtmlBodyContains.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailSubjectContains.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜EmailTextBodyContains.php
 ┃ ┃ ┃ ┣ 📜Address.php
 ┃ ┃ ┃ ┣ 📜BodyRendererInterface.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜CharacterStream.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜DraftEmail.php
 ┃ ┃ ┃ ┣ 📜Email.php
 ┃ ┃ ┃ ┣ 📜FileBinaryMimeTypeGuesser.php
 ┃ ┃ ┃ ┣ 📜FileinfoMimeTypeGuesser.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Message.php
 ┃ ┃ ┃ ┣ 📜MessageConverter.php
 ┃ ┃ ┃ ┣ 📜MimeTypeGuesserInterface.php
 ┃ ┃ ┃ ┣ 📜MimeTypes.php
 ┃ ┃ ┃ ┣ 📜MimeTypesInterface.php
 ┃ ┃ ┃ ┣ 📜RawMessage.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-ctype
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜bootstrap80.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Ctype.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-intl-grapheme
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜bootstrap80.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Grapheme.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-intl-idn
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📂unidata
 ┃ ┃ ┃ ┃ ┃ ┣ 📜deviation.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜disallowed.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DisallowedRanges.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜disallowed_STD3_mapped.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜disallowed_STD3_valid.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ignored.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜mapped.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Regex.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜virama.php
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜bootstrap80.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Idn.php
 ┃ ┃ ┃ ┣ 📜Info.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-intl-normalizer
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┣ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Normalizer.php
 ┃ ┃ ┃ ┃ ┗ 📂unidata
 ┃ ┃ ┃ ┃ ┃ ┣ 📜canonicalComposition.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜canonicalDecomposition.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜combiningClass.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜compatibilityDecomposition.php
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜bootstrap80.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Normalizer.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-mbstring
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📂unidata
 ┃ ┃ ┃ ┃ ┃ ┣ 📜caseFolding.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜lowerCase.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜titleCaseRegexp.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜upperCase.php
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜bootstrap80.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Mbstring.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-php80
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Attribute.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhpToken.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Stringable.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜UnhandledMatchError.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValueError.php
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Php80.php
 ┃ ┃ ┃ ┣ 📜PhpToken.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-php83
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateError.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateInvalidOperationException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateInvalidTimeZoneException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateMalformedIntervalStringException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateMalformedPeriodStringException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateMalformedStringException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateObjectError.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DateRangeError.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Override.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SQLite3Exception.php
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜bootstrap81.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Php83.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-php84
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Deprecated.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ReflectionConstant.php
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜bootstrap82.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Php84.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-php85
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📂stubs
 ┃ ┃ ┃ ┃ ┃ ┗ 📜NoDiscard.php
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Php85.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂polyfill-uuid
 ┃ ┃ ┃ ┣ 📜bootstrap.php
 ┃ ┃ ┃ ┣ 📜bootstrap80.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜Uuid.php
 ┃ ┃ ┣ 📂process
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┣ 📜LogicException.php
 ┃ ┃ ┃ ┃ ┣ 📜ProcessFailedException.php
 ┃ ┃ ┃ ┃ ┣ 📜ProcessSignaledException.php
 ┃ ┃ ┃ ┃ ┣ 📜ProcessStartFailedException.php
 ┃ ┃ ┃ ┃ ┣ 📜ProcessTimedOutException.php
 ┃ ┃ ┃ ┃ ┣ 📜RunProcessFailedException.php
 ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┣ 📂Messenger
 ┃ ┃ ┃ ┃ ┣ 📜RunProcessContext.php
 ┃ ┃ ┃ ┃ ┣ 📜RunProcessMessage.php
 ┃ ┃ ┃ ┃ ┗ 📜RunProcessMessageHandler.php
 ┃ ┃ ┃ ┣ 📂Pipes
 ┃ ┃ ┃ ┃ ┣ 📜AbstractPipes.php
 ┃ ┃ ┃ ┃ ┣ 📜PipesInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜UnixPipes.php
 ┃ ┃ ┃ ┃ ┗ 📜WindowsPipes.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜ExecutableFinder.php
 ┃ ┃ ┃ ┣ 📜InputStream.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜PhpExecutableFinder.php
 ┃ ┃ ┃ ┣ 📜PhpProcess.php
 ┃ ┃ ┃ ┣ 📜PhpSubprocess.php
 ┃ ┃ ┃ ┣ 📜Process.php
 ┃ ┃ ┃ ┣ 📜ProcessUtils.php
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┃ ┣ 📂routing
 ┃ ┃ ┃ ┣ 📂Annotation
 ┃ ┃ ┃ ┃ ┗ 📜Route.php
 ┃ ┃ ┃ ┣ 📂Attribute
 ┃ ┃ ┃ ┃ ┣ 📜DeprecatedAlias.php
 ┃ ┃ ┃ ┃ ┗ 📜Route.php
 ┃ ┃ ┃ ┣ 📂DependencyInjection
 ┃ ┃ ┃ ┃ ┣ 📜AddExpressionLanguageProvidersPass.php
 ┃ ┃ ┃ ┃ ┗ 📜RoutingResolverPass.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidParameterException.php
 ┃ ┃ ┃ ┃ ┣ 📜LogicException.php
 ┃ ┃ ┃ ┃ ┣ 📜MethodNotAllowedException.php
 ┃ ┃ ┃ ┃ ┣ 📜MissingMandatoryParametersException.php
 ┃ ┃ ┃ ┃ ┣ 📜NoConfigurationException.php
 ┃ ┃ ┃ ┃ ┣ 📜ResourceNotFoundException.php
 ┃ ┃ ┃ ┃ ┣ 📜RouteCircularReferenceException.php
 ┃ ┃ ┃ ┃ ┣ 📜RouteNotFoundException.php
 ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┣ 📂Generator
 ┃ ┃ ┃ ┃ ┣ 📂Dumper
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CompiledUrlGeneratorDumper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GeneratorDumper.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜GeneratorDumperInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜CompiledUrlGenerator.php
 ┃ ┃ ┃ ┃ ┣ 📜ConfigurableRequirementsInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜UrlGenerator.php
 ┃ ┃ ┃ ┃ ┗ 📜UrlGeneratorInterface.php
 ┃ ┃ ┃ ┣ 📂Loader
 ┃ ┃ ┃ ┃ ┣ 📂Configurator
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Traits
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AddTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HostTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LocalizedRouteTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PrefixTrait.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜RouteTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AliasConfigurator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CollectionConfigurator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ImportConfigurator.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RouteConfigurator.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RoutingConfigurator.php
 ┃ ┃ ┃ ┃ ┣ 📂schema
 ┃ ┃ ┃ ┃ ┃ ┗ 📂routing
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜routing-1.0.xsd
 ┃ ┃ ┃ ┃ ┣ 📜AttributeClassLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜AttributeDirectoryLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜AttributeFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜ClosureLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜ContainerLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜DirectoryLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜GlobFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜ObjectLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜PhpFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜Psr4DirectoryLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜XmlFileLoader.php
 ┃ ┃ ┃ ┃ ┗ 📜YamlFileLoader.php
 ┃ ┃ ┃ ┣ 📂Matcher
 ┃ ┃ ┃ ┃ ┣ 📂Dumper
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CompiledUrlMatcherDumper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CompiledUrlMatcherTrait.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MatcherDumper.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MatcherDumperInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StaticPrefixCollection.php
 ┃ ┃ ┃ ┃ ┣ 📜CompiledUrlMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜ExpressionLanguageProvider.php
 ┃ ┃ ┃ ┃ ┣ 📜RedirectableUrlMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜RedirectableUrlMatcherInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜RequestMatcherInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜TraceableUrlMatcher.php
 ┃ ┃ ┃ ┃ ┣ 📜UrlMatcher.php
 ┃ ┃ ┃ ┃ ┗ 📜UrlMatcherInterface.php
 ┃ ┃ ┃ ┣ 📂Requirement
 ┃ ┃ ┃ ┃ ┣ 📜EnumRequirement.php
 ┃ ┃ ┃ ┃ ┗ 📜Requirement.php
 ┃ ┃ ┃ ┣ 📜Alias.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜CompiledRoute.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜RequestContext.php
 ┃ ┃ ┃ ┣ 📜RequestContextAwareInterface.php
 ┃ ┃ ┃ ┣ 📜Route.php
 ┃ ┃ ┃ ┣ 📜RouteCollection.php
 ┃ ┃ ┃ ┣ 📜RouteCompiler.php
 ┃ ┃ ┃ ┣ 📜RouteCompilerInterface.php
 ┃ ┃ ┃ ┣ 📜Router.php
 ┃ ┃ ┃ ┗ 📜RouterInterface.php
 ┃ ┃ ┣ 📂service-contracts
 ┃ ┃ ┃ ┣ 📂Attribute
 ┃ ┃ ┃ ┃ ┣ 📜Required.php
 ┃ ┃ ┃ ┃ ┗ 📜SubscribedService.php
 ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┣ 📜ServiceLocatorTest.php
 ┃ ┃ ┃ ┃ ┗ 📜ServiceLocatorTestCase.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜ResetInterface.php
 ┃ ┃ ┃ ┣ 📜ServiceCollectionInterface.php
 ┃ ┃ ┃ ┣ 📜ServiceLocatorTrait.php
 ┃ ┃ ┃ ┣ 📜ServiceMethodsSubscriberTrait.php
 ┃ ┃ ┃ ┣ 📜ServiceProviderInterface.php
 ┃ ┃ ┃ ┣ 📜ServiceSubscriberInterface.php
 ┃ ┃ ┃ ┗ 📜ServiceSubscriberTrait.php
 ┃ ┃ ┣ 📂string
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┣ 📂Inflector
 ┃ ┃ ┃ ┃ ┣ 📜EnglishInflector.php
 ┃ ┃ ┃ ┃ ┣ 📜FrenchInflector.php
 ┃ ┃ ┃ ┃ ┣ 📜InflectorInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜SpanishInflector.php
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┣ 📂data
 ┃ ┃ ┃ ┃ ┃ ┣ 📜wcswidth_table_wide.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜wcswidth_table_zero.php
 ┃ ┃ ┃ ┃ ┗ 📜functions.php
 ┃ ┃ ┃ ┣ 📂Slugger
 ┃ ┃ ┃ ┃ ┣ 📜AsciiSlugger.php
 ┃ ┃ ┃ ┃ ┗ 📜SluggerInterface.php
 ┃ ┃ ┃ ┣ 📜AbstractString.php
 ┃ ┃ ┃ ┣ 📜AbstractUnicodeString.php
 ┃ ┃ ┃ ┣ 📜ByteString.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜CodePointString.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LazyString.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜TruncateMode.php
 ┃ ┃ ┃ ┗ 📜UnicodeString.php
 ┃ ┃ ┣ 📂translation
 ┃ ┃ ┃ ┣ 📂Catalogue
 ┃ ┃ ┃ ┃ ┣ 📜AbstractOperation.php
 ┃ ┃ ┃ ┃ ┣ 📜MergeOperation.php
 ┃ ┃ ┃ ┃ ┣ 📜OperationInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜TargetOperation.php
 ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┣ 📜TranslationLintCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜TranslationPullCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜TranslationPushCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜TranslationTrait.php
 ┃ ┃ ┃ ┃ ┗ 📜XliffLintCommand.php
 ┃ ┃ ┃ ┣ 📂DataCollector
 ┃ ┃ ┃ ┃ ┗ 📜TranslationDataCollector.php
 ┃ ┃ ┃ ┣ 📂DependencyInjection
 ┃ ┃ ┃ ┃ ┣ 📜DataCollectorTranslatorPass.php
 ┃ ┃ ┃ ┃ ┣ 📜LoggingTranslatorPass.php
 ┃ ┃ ┃ ┃ ┣ 📜TranslationDumperPass.php
 ┃ ┃ ┃ ┃ ┣ 📜TranslationExtractorPass.php
 ┃ ┃ ┃ ┃ ┣ 📜TranslatorPass.php
 ┃ ┃ ┃ ┃ ┗ 📜TranslatorPathsPass.php
 ┃ ┃ ┃ ┣ 📂Dumper
 ┃ ┃ ┃ ┃ ┣ 📜CsvFileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜DumperInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜FileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜IcuResFileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜IniFileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜JsonFileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜MoFileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜PhpFileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜PoFileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜QtFileDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜XliffFileDumper.php
 ┃ ┃ ┃ ┃ ┗ 📜YamlFileDumper.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜IncompleteDsnException.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidResourceException.php
 ┃ ┃ ┃ ┃ ┣ 📜LogicException.php
 ┃ ┃ ┃ ┃ ┣ 📜MissingRequiredOptionException.php
 ┃ ┃ ┃ ┃ ┣ 📜NotFoundResourceException.php
 ┃ ┃ ┃ ┃ ┣ 📜ProviderException.php
 ┃ ┃ ┃ ┃ ┣ 📜ProviderExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜RuntimeException.php
 ┃ ┃ ┃ ┃ ┗ 📜UnsupportedSchemeException.php
 ┃ ┃ ┃ ┣ 📂Extractor
 ┃ ┃ ┃ ┃ ┣ 📂Visitor
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AbstractVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConstraintVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TranslatableMessageVisitor.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TransMethodVisitor.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractFileExtractor.php
 ┃ ┃ ┃ ┃ ┣ 📜ChainExtractor.php
 ┃ ┃ ┃ ┃ ┣ 📜ExtractorInterface.php
 ┃ ┃ ┃ ┃ ┗ 📜PhpAstExtractor.php
 ┃ ┃ ┃ ┣ 📂Formatter
 ┃ ┃ ┃ ┃ ┣ 📜IntlFormatter.php
 ┃ ┃ ┃ ┃ ┣ 📜IntlFormatterInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜MessageFormatter.php
 ┃ ┃ ┃ ┃ ┗ 📜MessageFormatterInterface.php
 ┃ ┃ ┃ ┣ 📂Loader
 ┃ ┃ ┃ ┃ ┣ 📜ArrayLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜CsvFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜FileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜IcuDatFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜IcuResFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜IniFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜JsonFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜LoaderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜MoFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜PhpFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜PoFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜QtFileLoader.php
 ┃ ┃ ┃ ┃ ┣ 📜XliffFileLoader.php
 ┃ ┃ ┃ ┃ ┗ 📜YamlFileLoader.php
 ┃ ┃ ┃ ┣ 📂Provider
 ┃ ┃ ┃ ┃ ┣ 📜AbstractProviderFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜Dsn.php
 ┃ ┃ ┃ ┃ ┣ 📜FilteringProvider.php
 ┃ ┃ ┃ ┃ ┣ 📜NullProvider.php
 ┃ ┃ ┃ ┃ ┣ 📜NullProviderFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜ProviderFactoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ProviderInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜TranslationProviderCollection.php
 ┃ ┃ ┃ ┃ ┗ 📜TranslationProviderCollectionFactory.php
 ┃ ┃ ┃ ┣ 📂Reader
 ┃ ┃ ┃ ┃ ┣ 📜TranslationReader.php
 ┃ ┃ ┃ ┃ ┗ 📜TranslationReaderInterface.php
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┃ ┗ 📜translation-status.php
 ┃ ┃ ┃ ┃ ┣ 📂data
 ┃ ┃ ┃ ┃ ┃ ┗ 📜parents.json
 ┃ ┃ ┃ ┃ ┣ 📂schemas
 ┃ ┃ ┃ ┃ ┃ ┣ 📜xliff-core-1.2-transitional.xsd
 ┃ ┃ ┃ ┃ ┃ ┣ 📜xliff-core-2.0.xsd
 ┃ ┃ ┃ ┃ ┃ ┗ 📜xml.xsd
 ┃ ┃ ┃ ┃ ┗ 📜functions.php
 ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┣ 📜AbstractProviderFactoryTestCase.php
 ┃ ┃ ┃ ┃ ┣ 📜IncompleteDsnTestTrait.php
 ┃ ┃ ┃ ┃ ┣ 📜ProviderFactoryTestCase.php
 ┃ ┃ ┃ ┃ ┗ 📜ProviderTestCase.php
 ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┣ 📜ArrayConverter.php
 ┃ ┃ ┃ ┃ ┗ 📜XliffUtils.php
 ┃ ┃ ┃ ┣ 📂Writer
 ┃ ┃ ┃ ┃ ┣ 📜TranslationWriter.php
 ┃ ┃ ┃ ┃ ┗ 📜TranslationWriterInterface.php
 ┃ ┃ ┃ ┣ 📜CatalogueMetadataAwareInterface.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜DataCollectorTranslator.php
 ┃ ┃ ┃ ┣ 📜IdentityTranslator.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜LocaleSwitcher.php
 ┃ ┃ ┃ ┣ 📜LoggingTranslator.php
 ┃ ┃ ┃ ┣ 📜MessageCatalogue.php
 ┃ ┃ ┃ ┣ 📜MessageCatalogueInterface.php
 ┃ ┃ ┃ ┣ 📜MetadataAwareInterface.php
 ┃ ┃ ┃ ┣ 📜PseudoLocalizationTranslator.php
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜TranslatableMessage.php
 ┃ ┃ ┃ ┣ 📜Translator.php
 ┃ ┃ ┃ ┣ 📜TranslatorBag.php
 ┃ ┃ ┃ ┗ 📜TranslatorBagInterface.php
 ┃ ┃ ┣ 📂translation-contracts
 ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┗ 📜TranslatorTest.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜LocaleAwareInterface.php
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜TranslatableInterface.php
 ┃ ┃ ┃ ┣ 📜TranslatorInterface.php
 ┃ ┃ ┃ ┗ 📜TranslatorTrait.php
 ┃ ┃ ┣ 📂uid
 ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┣ 📜GenerateUlidCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜GenerateUuidCommand.php
 ┃ ┃ ┃ ┃ ┣ 📜InspectUlidCommand.php
 ┃ ┃ ┃ ┃ ┗ 📜InspectUuidCommand.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┗ 📜LogicException.php
 ┃ ┃ ┃ ┣ 📂Factory
 ┃ ┃ ┃ ┃ ┣ 📜NameBasedUuidFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜RandomBasedUuidFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜TimeBasedUuidFactory.php
 ┃ ┃ ┃ ┃ ┣ 📜UlidFactory.php
 ┃ ┃ ┃ ┃ ┗ 📜UuidFactory.php
 ┃ ┃ ┃ ┣ 📜AbstractUid.php
 ┃ ┃ ┃ ┣ 📜BinaryUtil.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜HashableInterface.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜MaxUlid.php
 ┃ ┃ ┃ ┣ 📜MaxUuid.php
 ┃ ┃ ┃ ┣ 📜NilUlid.php
 ┃ ┃ ┃ ┣ 📜NilUuid.php
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜TimeBasedUidInterface.php
 ┃ ┃ ┃ ┣ 📜Ulid.php
 ┃ ┃ ┃ ┣ 📜Uuid.php
 ┃ ┃ ┃ ┣ 📜UuidV1.php
 ┃ ┃ ┃ ┣ 📜UuidV3.php
 ┃ ┃ ┃ ┣ 📜UuidV4.php
 ┃ ┃ ┃ ┣ 📜UuidV5.php
 ┃ ┃ ┃ ┣ 📜UuidV6.php
 ┃ ┃ ┃ ┣ 📜UuidV7.php
 ┃ ┃ ┃ ┗ 📜UuidV8.php
 ┃ ┃ ┣ 📂var-dumper
 ┃ ┃ ┃ ┣ 📂Caster
 ┃ ┃ ┃ ┃ ┣ 📜AddressInfoCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜AmqpCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜ArgsStub.php
 ┃ ┃ ┃ ┃ ┣ 📜Caster.php
 ┃ ┃ ┃ ┃ ┣ 📜ClassStub.php
 ┃ ┃ ┃ ┃ ┣ 📜ConstStub.php
 ┃ ┃ ┃ ┃ ┣ 📜CurlCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜CutArrayStub.php
 ┃ ┃ ┃ ┃ ┣ 📜CutStub.php
 ┃ ┃ ┃ ┃ ┣ 📜DateCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜DoctrineCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜DOMCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜DsCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜DsPairStub.php
 ┃ ┃ ┃ ┃ ┣ 📜EnumStub.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜FFICaster.php
 ┃ ┃ ┃ ┃ ┣ 📜FiberCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜FrameStub.php
 ┃ ┃ ┃ ┃ ┣ 📜GdCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜GmpCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜ImagineCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜ImgStub.php
 ┃ ┃ ┃ ┃ ┣ 📜IntlCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜LinkStub.php
 ┃ ┃ ┃ ┃ ┣ 📜MemcachedCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜MysqliCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜OpenSSLCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜PdoCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜PgSqlCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜ProxyManagerCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜RdKafkaCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜RedisCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜ReflectionCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜ResourceCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜ScalarStub.php
 ┃ ┃ ┃ ┃ ┣ 📜SocketCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜SplCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜SqliteCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜StubCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜SymfonyCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜TraceStub.php
 ┃ ┃ ┃ ┃ ┣ 📜UninitializedStub.php
 ┃ ┃ ┃ ┃ ┣ 📜UuidCaster.php
 ┃ ┃ ┃ ┃ ┣ 📜VirtualStub.php
 ┃ ┃ ┃ ┃ ┣ 📜XmlReaderCaster.php
 ┃ ┃ ┃ ┃ ┗ 📜XmlResourceCaster.php
 ┃ ┃ ┃ ┣ 📂Cloner
 ┃ ┃ ┃ ┃ ┣ 📜AbstractCloner.php
 ┃ ┃ ┃ ┃ ┣ 📜ClonerInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Cursor.php
 ┃ ┃ ┃ ┃ ┣ 📜Data.php
 ┃ ┃ ┃ ┃ ┣ 📜DumperInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜Stub.php
 ┃ ┃ ┃ ┃ ┗ 📜VarCloner.php
 ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┣ 📂Descriptor
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CliDescriptor.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DumpDescriptorInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜HtmlDescriptor.php
 ┃ ┃ ┃ ┃ ┗ 📜ServerDumpCommand.php
 ┃ ┃ ┃ ┣ 📂Dumper
 ┃ ┃ ┃ ┃ ┣ 📂ContextProvider
 ┃ ┃ ┃ ┃ ┃ ┣ 📜CliContextProvider.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ContextProviderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestContextProvider.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜SourceContextProvider.php
 ┃ ┃ ┃ ┃ ┣ 📜AbstractDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜CliDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜ContextualizedDumper.php
 ┃ ┃ ┃ ┃ ┣ 📜DataDumperInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜HtmlDumper.php
 ┃ ┃ ┃ ┃ ┗ 📜ServerDumper.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┗ 📜ThrowingCasterException.php
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┣ 📂bin
 ┃ ┃ ┃ ┃ ┃ ┗ 📜var-dump-server
 ┃ ┃ ┃ ┃ ┣ 📂css
 ┃ ┃ ┃ ┃ ┃ ┗ 📜htmlDescriptor.css
 ┃ ┃ ┃ ┃ ┣ 📂functions
 ┃ ┃ ┃ ┃ ┃ ┗ 📜dump.php
 ┃ ┃ ┃ ┃ ┗ 📂js
 ┃ ┃ ┃ ┃ ┃ ┗ 📜htmlDescriptor.js
 ┃ ┃ ┃ ┣ 📂Server
 ┃ ┃ ┃ ┃ ┣ 📜Connection.php
 ┃ ┃ ┃ ┃ ┗ 📜DumpServer.php
 ┃ ┃ ┃ ┣ 📂Test
 ┃ ┃ ┃ ┃ ┗ 📜VarDumperTestTrait.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┗ 📜VarDumper.php
 ┃ ┃ ┗ 📂yaml
 ┃ ┃ ┃ ┣ 📂Command
 ┃ ┃ ┃ ┃ ┗ 📜LintCommand.php
 ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┣ 📜DumpException.php
 ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┣ 📜ParseException.php
 ┃ ┃ ┃ ┃ ┗ 📜RuntimeException.php
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┃ ┗ 📂bin
 ┃ ┃ ┃ ┃ ┃ ┗ 📜yaml-lint
 ┃ ┃ ┃ ┣ 📂Tag
 ┃ ┃ ┃ ┃ ┗ 📜TaggedValue.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜Dumper.php
 ┃ ┃ ┃ ┣ 📜Escaper.php
 ┃ ┃ ┃ ┣ 📜Inline.php
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┣ 📜Parser.php
 ┃ ┃ ┃ ┣ 📜README.md
 ┃ ┃ ┃ ┣ 📜Unescaper.php
 ┃ ┃ ┃ ┗ 📜Yaml.php
 ┃ ┣ 📂ta-tikoma
 ┃ ┃ ┗ 📂phpunit-architecture-test
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Asserts
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Dependencies
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Elements
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectUses.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DependenciesAsserts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectDependenciesDescription.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Inheritance
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectInheritanceDescription.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Iterator
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜IteratorAsserts.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Methods
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Elements
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodDescription.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectMethods.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MethodsAsserts.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectMethodsDescription.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📂Properties
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂Elements
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectProperties.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PropertyDescription.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectPropertiesDescription.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜PropertiesAsserts.php
 ┃ ┃ ┃ ┃ ┣ 📂Builders
 ┃ ┃ ┃ ┃ ┃ ┗ 📜BuildFromTest.php
 ┃ ┃ ┃ ┃ ┣ 📂Elements
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Layer
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Layer.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LayerExclude.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LayerLeave.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜LayerSplit.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectDescription.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectDescriptionBase.php
 ┃ ┃ ┃ ┃ ┣ 📂Enums
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ObjectType.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Visibility.php
 ┃ ┃ ┃ ┃ ┣ 📂Services
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ServiceContainer.php
 ┃ ┃ ┃ ┃ ┣ 📂Storage
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Filesystem.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ObjectsStorage.php
 ┃ ┃ ┃ ┃ ┗ 📜ArchitectureAsserts.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂theseer
 ┃ ┃ ┗ 📂tokenizer
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜Exception.php
 ┃ ┃ ┃ ┃ ┣ 📜NamespaceUri.php
 ┃ ┃ ┃ ┃ ┣ 📜NamespaceUriException.php
 ┃ ┃ ┃ ┃ ┣ 📜Token.php
 ┃ ┃ ┃ ┃ ┣ 📜TokenCollection.php
 ┃ ┃ ┃ ┃ ┣ 📜TokenCollectionException.php
 ┃ ┃ ┃ ┃ ┣ 📜Tokenizer.php
 ┃ ┃ ┃ ┃ ┗ 📜XMLSerializer.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜composer.lock
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂tijsverkoyen
 ┃ ┃ ┗ 📂css-to-inline-styles
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Css
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Property
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Processor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Property.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Rule
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Processor.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Rule.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Processor.php
 ┃ ┃ ┃ ┃ ┗ 📜CssToInlineStyles.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE.md
 ┃ ┣ 📂vlucas
 ┃ ┃ ┗ 📂phpdotenv
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📂Exception
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ExceptionInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidEncodingException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidFileException.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜InvalidPathException.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ValidationException.php
 ┃ ┃ ┃ ┃ ┣ 📂Loader
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Loader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜LoaderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Resolver.php
 ┃ ┃ ┃ ┃ ┣ 📂Parser
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Entry.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜EntryParser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Lexer.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Lines.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Parser.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParserInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Value.php
 ┃ ┃ ┃ ┃ ┣ 📂Repository
 ┃ ┃ ┃ ┃ ┃ ┣ 📂Adapter
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AdapterInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ApacheAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ArrayAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnvConstAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜GuardedWriter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ImmutableWriter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultiReader.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MultiWriter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜PutenvAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReaderInterface.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ReplacingWriter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ServerConstAdapter.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜WriterInterface.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AdapterRepository.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RepositoryBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RepositoryInterface.php
 ┃ ┃ ┃ ┃ ┣ 📂Store
 ┃ ┃ ┃ ┃ ┃ ┣ 📂File
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Paths.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Reader.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileStore.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StoreBuilder.php
 ┃ ┃ ┃ ┃ ┃ ┣ 📜StoreInterface.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜StringStore.php
 ┃ ┃ ┃ ┃ ┣ 📂Util
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Regex.php
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Str.php
 ┃ ┃ ┃ ┃ ┣ 📜Dotenv.php
 ┃ ┃ ┃ ┃ ┗ 📜Validator.php
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┗ 📜LICENSE
 ┃ ┣ 📂voku
 ┃ ┃ ┗ 📂portable-ascii
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┗ 📂voku
 ┃ ┃ ┃ ┃ ┃ ┗ 📂helper
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂data
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ascii_by_languages.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ascii_extras_by_languages.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ascii_language_max_key.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ascii_ord.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x000.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x001.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x002.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x003.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x004.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x005.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x006.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x007.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x009.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x00a.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x00b.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x00c.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x00d.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x00e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x00f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x010.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x011.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x012.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x013.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x014.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x015.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x016.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x017.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x018.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x01d.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x01e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x01f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x020.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x021.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x022.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x023.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x024.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x025.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x026.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x027.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x028.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x029.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x02a.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x02c.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x02e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x02f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x030.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x031.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x032.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x033.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x04d.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x04e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x04f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x050.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x051.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x052.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x053.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x054.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x055.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x056.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x057.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x058.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x059.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x05a.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x05b.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x05c.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x05d.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x05e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x05f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x060.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x061.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x062.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x063.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x064.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x065.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x066.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x067.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x068.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x069.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x06a.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x06b.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x06c.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x06d.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x06e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x06f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x070.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x071.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x072.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x073.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x074.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x075.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x076.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x077.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x078.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x079.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x07a.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x07b.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x07c.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x07d.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x07e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x07f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x080.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x081.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x082.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x083.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x084.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x085.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x086.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x087.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x088.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x089.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x08a.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x08b.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x08c.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x08d.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x08e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x08f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x090.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x091.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x092.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x093.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x094.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x095.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x096.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x097.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x098.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x099.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x09a.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x09b.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x09c.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x09d.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x09e.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x09f.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0a0.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0a1.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0a2.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0a3.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0a4.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0ac.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0ad.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0ae.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0af.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b0.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b1.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b2.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b3.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b4.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b5.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b6.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b7.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b8.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0b9.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0ba.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0bb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0bc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0bd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0be.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0bf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c0.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c1.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c2.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c3.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c4.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c5.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c6.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c7.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c8.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0c9.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0ca.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0cb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0cc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0cd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0ce.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0cf.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0d0.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0d1.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0d2.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0d3.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0d4.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0d5.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0d6.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0d7.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0f9.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0fa.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0fb.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0fc.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0fd.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0fe.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x0ff.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x1d4.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x1d5.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x1d6.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜x1d7.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜x1f1.php
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ASCII.php
 ┃ ┃ ┃ ┣ 📜.deepsource.toml
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE.txt
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📂webmozart
 ┃ ┃ ┗ 📂assert
 ┃ ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┃ ┣ 📜Assert.php
 ┃ ┃ ┃ ┃ ┣ 📜InvalidArgumentException.php
 ┃ ┃ ┃ ┃ ┗ 📜Mixin.php
 ┃ ┃ ┃ ┣ 📜CHANGELOG.md
 ┃ ┃ ┃ ┣ 📜composer.json
 ┃ ┃ ┃ ┣ 📜LICENSE
 ┃ ┃ ┃ ┗ 📜README.md
 ┃ ┣ 📜autoload.php
 ┃ ┗ 📜pest-plugins.json
 ┣ 📜.editorconfig
 ┣ 📜.env
 ┣ 📜.env.example
 ┣ 📜.gitattributes
 ┣ 📜.gitignore
 ┣ 📜artisan
 ┣ 📜composer.json
 ┣ 📜composer.lock
 ┣ 📜DOCS_SUMMARY.md
 ┣ 📜package-lock.json
 ┣ 📜package.json
 ┣ 📜phpunit.xml
 ┣ 📜postcss.config.js
 ┣ 📜README.md
 ┣ 📜tailwind.config.js
 ┗ 📜vite.config.js

> Tabel Database   
<img width="1920" height="1021" alt="image" src="https://github.com/user-attachments/assets/6cc91d63-4b80-402e-ab78-c562e1a615f7" />

---

## ✅ Kesimpulan  

Pada praktikum ini, mahasiswa telah berhasil membangun aplikasi web sederhana berbasis **Laravel 12** dengan studi kasus **Website SMP Mentari Ceria**.  
Aplikasi ini memanfaatkan konsep **MVC (Model-View-Controller)**, **Blade Template**, dan **Eloquent ORM** untuk mengelola data buku tamu serta menampilkan kegiatan sekolah secara dinamis.  

Melalui percobaan ini, mahasiswa memahami bagaimana Laravel digunakan untuk:
- Membuat halaman interaktif berbasis form,  
- Menyimpan data ke database menggunakan Eloquent,  
- Menampilkan data kembali ke pengguna,  
- Dan mendesain antarmuka yang responsif menggunakan Tailwind CSS.  

Praktikum ini menjadi dasar penting dalam membangun aplikasi web Laravel yang dinamis dan terstruktur dengan baik.  

---
