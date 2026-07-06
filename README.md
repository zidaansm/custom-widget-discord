# Panduan Setup Discord Widgets v2 (Social SDK)

> ⚠️ **Catatan Keamanan:** Jangan pernah commit bot token, application ID, atau user ID asli ke repository publik. Semua contoh di bawah menggunakan placeholder — ganti sesuai kebutuhanmu sendiri, dan **jangan** paste token asli ke file ini.

---

## Langkah 1 — Menyiapkan Application di Developer Portal

1. Buka **Discord Developer Portal**.
2. Buat **aplikasi baru**.
3. Di sidebar, masuk ke **Games** → **Social SDK**.
4. Isi formulir untuk mendapatkan akses ke **Social SDK** (Widgets v2 adalah bagian dari SDK ini). Kamu **tidak perlu** punya game asli atau apa pun — cukup isi form, dan akses langsung diberikan setelah klik submit.

### Mengaktifkan Editor Widget (via Console Browser)

Fitur editor konfigurasi widget belum muncul secara default. Kita harus mengaktifkan sebuah **eksperimen tersembunyi** lewat console browser.

1. Buka **DevTools** browser kamu (klik kanan → Inspect, atau tekan F12).
2. Masuk ke tab **Console**.
3. Salin dan jalankan kode berikut persis seperti ini:

```javascript
let _mods = webpackChunkdiscord_developers.push([[Symbol()],{},r=>r.c]);
webpackChunkdiscord_developers.pop();

let findByProps = (...props) => {
    for (let m of Object.values(_mods)) {
        try {
            if (!m.exports || m.exports === window) continue;
            if (props.every((x) => m.exports?.[x])) return m.exports;

            for (let ex in m.exports) {
                if (props.every((x) => m.exports?.[ex]?.[x]) && m.exports[ex][Symbol.toStringTag] !== 'IntlMessagesProxy') return m.exports[ex];
            }
        } catch {}
    }
}

findByProps("getAll").getAll().find(e=>e.getName() === "ApexExperimentStore").createOverride("2026-03-widget-config-editor", 1)
```

4. Setelah kode dijalankan, klik tombol **panah kembali (back)** di pojok kiri atas browser, lalu **buka lagi** halaman aplikasi kamu di Developer Portal.
   - ⚠️ **Jangan refresh halaman** — kalau di-refresh, override eksperimen ini akan hilang lagi dan kamu harus ulangi dari langkah 3.
5. Sekarang seharusnya muncul menu **Widget** baru di bawah section **Games** di sidebar. Di sinilah kamu akan membuat widget-mu.

---

## Langkah 2 — Membuat Widget

1. Klik **Create widget** untuk masuk ke editor widget. Editornya cukup mudah dipahami, tapi ada beberapa konsep penting yang perlu kamu tahu:

Widget-mu harus punya:

- **Widget Top**
- **Widget Bottom**
- **Add Widget Preview**

...dan semua field yang wajib (required) harus diisi.

### Jenis Tipe Field

Ada 2 tipe value untuk sebuah field (kecuali tipe **Number**, yang selalu terkunci ke **User Data**):

| Tipe | Penjelasan |
| --- | --- |
| **Custom String / Application Asset** | Nilainya statis, sama untuk semua orang. Kalau kamu set gambar Widget Top ke Application Asset, semua orang bakal lihat gambar yang sama persis. Kalau judul di-set ke Custom String, semua orang lihat teks yang sama. |
| **User Data** | Nilainya berubah-ubah tergantung usernya. Misalnya kamu mau menampilkan username tiap user sebagai Judul di Widget Top: set field ke tipe "Text", Value Type ke "User Data", lalu Data Field diisi misalnya "username" (bebas, sesuai kebutuhanmu). |

Setiap field User Data sebaiknya punya **fallback** — teks yang ditampilkan kalau aplikasi kamu belum pernah mengirim data untuk user tersebut.

Setelah itu, styling widget bisa kamu atur sesuka hati sesuai desain yang kamu mau.

### Mengisi Data Contoh (Sample Data)

1. Klik tab **"Sample Data"** di bagian bawah, atau klik ikon pensil di sebelah field User Data.
2. Isi semua field dengan data dummy/contoh untuk melihat tampilan widget kalau sudah terisi penuh.
3. Kalau tampilannya sudah sesuai, klik **"Generate Json"** di pojok kanan atas jendela Sample Data.
4. **Simpan JSON tersebut** di suatu tempat (nanti dipakai lagi).
5. Tutup modal, lalu klik **"Save Changes"** dan **"Publish"** di pojok kanan atas layar.

### Setup OAuth2

1. Buka halaman **Application** kamu di Developer Portal → masuk ke **OAuth2** (di bawah Overview di sidebar).
2. Buat **Redirect URI** — bisa arahkan ke website kamu sendiri, atau cukup arahkan ke halaman utama Discord: `https://discord.com`.
3. Klik **Save** di bagian bawah.
4. Scroll ke bawah sampai ketemu **OAuth2 URL Generator**.
   - Ini dilakukan karena user perlu memberi izin ke aplikasi kita untuk mengubah widget mereka.
5. Centang scope berikut: **`openid`** dan **`sdk.social_layer`**.
6. Pilih Redirect URI yang sudah kamu buat tadi, lalu **copy URL** yang dihasilkan.
7. **Simpan URL ini** bersama JSON Sample Data dari langkah sebelumnya.
8. Ubah bagian `response_type=code` di URL menjadi `response_type=token`.
9. Buka URL tersebut sekali untuk memastikan tidak ada error.
   - Kalau muncul error **"invalid scopes"**, pastikan form Social SDK di Langkah 1 sudah benar-benar terisi.

---

## Langkah 3 — Application Identities (Identitas Aplikasi)

> **Kapan skip bab ini?** Kalau kamu sedang membangun **layanan untuk banyak orang** (seperti bot publik), **lewati bab ini**.
> **Kapan bab ini WAJIB dilakukan?** Kalau kamu hanya ingin membuat widget **untuk diri sendiri saja**.

Kalau langkah ini diabaikan (padahal untuk pemakaian pribadi), widget bakal nyangkut di pesan *"Your game stats are still syncing. Keep playing!"* dan nggak akan pernah tampil ke orang lain.

### 3.1 Cek Izin Aplikasi

1. Pastikan kamu sudah berhasil login/autentikasi lewat URL OAuth2 dari langkah sebelumnya.
2. Buka **Discord Settings** → **Authorized Apps**, cari aplikasi kamu.
3. Pastikan aplikasi punya izin berikut:
   - Send you direct messages
   - Manage your Discord friends list and blocked users
   - Access your server and channel membership details
   - Access your Friends list and their online status
   - Update your activity status on Discord
   - Send and receive messages from Discord
   - Access your profile information

### 3.2 Menerbitkan Identity

1. Kembali ke Developer Portal → buka halaman **Bot** → **Reset Token**.
2. Salin token baru tersebut, simpan bersama Sample Data yang sudah kamu simpan sebelumnya.
   - ⚠️ Jangan pernah commit token ini ke git / GitHub. Simpan hanya di `.env` lokal dan pastikan `.env` ada di `.gitignore`.
3. Edit Sample Data sesuai keinginanmu, lalu **tambahkan field `"username"`** di root JSON-nya (isi bebas).
4. Buka Console DevTools lagi, jalankan:

```javascript
copy(JSON.stringify(sampleDataHere));
```

Contoh konkret (dengan data dummy):

```javascript
copy(JSON.stringify({
    "username": "your_username",
    "data": {
        "dynamic": [
            {
                "type": 1,
                "name": "full_name",
                "value": "Chloe Cinders"
            }
        ]
    }
}));
```

Perintah ini akan menyalin string JSON ke clipboard kamu — **simpan** string ini bersama bot token tadi (di catatan lokal, bukan di repo).

### 3.3 Mengirim Request untuk Menerbitkan Identity

Sekarang kirim request untuk "menerbitkan" identity tersebut.

**Kalau kamu pakai Windows (PowerShell):**

1. Buka **Windows PowerShell** (lewat Windows Search, atau tekan `Windows + X` lalu pilih "PowerShell"/"Terminal").
2. Jalankan perintah berikut — ganti `YOUR_APPLICATION_ID`, `YOUR_USER_ID`, `YOUR_BOT_TOKEN`, dan `YOUR_JSON_STRING` dengan milikmu sendiri (idealnya lewat environment variable, bukan hardcode):

```powershell
Invoke-RestMethod -Uri "https://discord.com/api/v9/applications/YOUR_APPLICATION_ID/users/YOUR_USER_ID/identities/0/profile" `
  -Method PATCH `
  -Headers @{
    "Content-Type" = "application/json";
    "Authorization" = "Bot YOUR_BOT_TOKEN";
    "User-Agent" = "DiscordBot (https://github.com/discord/discord-api-docs, 1.0.0)"
  } `
  -Body 'YOUR_JSON_STRING'
```

**Kalau kamu pakai Linux/MacOS:**

1. Buka **Terminal** (di Mac: Finder → Applications → Utilities → Terminal, atau `Cmd + Space` lalu ketik "Terminal"; di Linux biasanya `Ctrl + Alt + T`).
2. Jalankan perintah berikut dengan penggantian variabel yang sama seperti di atas:

```bash
curl -X PATCH "https://discord.com/api/v9/applications/YOUR_APPLICATION_ID/users/YOUR_USER_ID/identities/0/profile" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bot YOUR_BOT_TOKEN" \
  -H "User-Agent: DiscordBot (https://github.com/discord/discord-api-docs, 1.0.0)" \
  -d 'YOUR_JSON_STRING'
```

---

## Tips Keamanan Tambahan

- Simpan token dan ID sensitif di file `.env`, dan pastikan `.env` masuk `.gitignore` sebelum commit pertama.
- Kalau tidak sengaja push token ke GitHub, **reset token secepatnya** di Developer Portal — jangan cuma hapus commit-nya, karena history git tetap menyimpan jejaknya kalau sudah ke-push.
- Untuk repo publik, pertimbangkan pakai GitHub Secret Scanning / push protection biar ke-notice otomatis kalau ada kredensial ke-commit.
