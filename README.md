# Lua Deobfuscator | Razzinsomnia

Web untuk deobfuscate script Lua (Support Prometheus/WeAreDevs + LuaJIT).

## Fitur

- Upload atau drag file `.lua`, `.luac`, `.txt`
- Obfuscator dideteksi otomatis saat menekan Deobfuscate
- Hasil bisa di-download

## Deploy ke Vercel

1. Push `index.html`, `vercel.json`, dan `README.md` ke repository GitHub.
2. Buka Vercel, pilih Add New Project, lalu import repository tersebut.
3. Klik Deploy.

`vercel.json` meneruskan request `/api` ke API deobfuscator agar tidak terkena CORS.
