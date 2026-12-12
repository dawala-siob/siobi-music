# Siobi Music

Aplikasi musik Android dari **mrobis Studio**: klien YouTube Music dengan
tampilan Material 3, playback latar belakang, unduhan offline, lirik sinkron,
equalizer parametrik + AutoEQ, Automix, dan output bit-perfect USB DAC.

## Unduh

APK terbaru selalu ada di release
[`terbaru`](https://github.com/dawala-siob/siobi-music/releases/tag/terbaru)
(`SiobiMusic.apk`). Aplikasi memeriksa pembaruan dari repo ini dan bisa
mengunduh serta memasang versi baru dari dalam aplikasi; Android tetap
meminta satu ketuk konfirmasi pasang.

## Asal-usul dan lisensi

Siobi Music adalah fork yang dimodifikasi dari
[LastWave](https://github.com/Clash-Projects/LastWave-Native) oleh
Clash-Projects. Perubahan dari upstream (ditandai sesuai GPL-3.0):

- Rebranding total menjadi Siobi Music / mrobis Studio: nama aplikasi,
  `applicationId` `id.mrobis.siobimusic`, ikon, About, dan README.
- Updater dalam aplikasi diarahkan ke release repo ini.
- Telemetri Sentry upstream dimatikan secara bawaan.
- Workflow rilis `terbaru` dengan `SiobiMusic.apk` + `version.json`.

Kode sumber tetap terbuka di bawah **GNU General Public License v3.0**,
sama seperti upstream. Teks lisensi lengkap ada di berkas
[LICENSE](LICENSE); pemberitahuan copyright asli para penulis upstream
dipertahankan. Siobi Music tidak berafiliasi dengan Google, YouTube, atau
YouTube Music.
