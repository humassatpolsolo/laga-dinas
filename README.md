# OPD Rampage

Game bertarung satu lawan satu bertema Satpol PP dan dinas-dinas Kota Surakarta, dengan 19 petarung.

Main di sini: https://humassatpolsolo.github.io/opd-rampage/

- **Main Online**: satu pemain membuat ruang, lalu mengirim link atau kode ke temannya. Setiap pemain memakai perangkat sendiri.
- **2 Pemain**: berdua di satu perangkat.
- **Turnamen**, **Lawan Komputer**, dan **Latihan Bebas**.

Di PC, gerak dengan WASD. Di HP, pakai joystick dan tombol skill dalam posisi mendatar.

Sambungan online memakai WebRTC, dengan server publik PeerJS untuk mempertemukan kedua pemain. Bila jaringan memblokir sambungan langsung, tombol yang ditekan dikirim lewat server MQTT publik (HiveMQ atau EMQX).