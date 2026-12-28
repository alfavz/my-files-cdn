# Phase 6A — Integration Planning & Compatibility Audit (READ-ONLY)

Status: **READ-ONLY**. Tidak ada source produksi, plugin, database, PM2, dependency, atau file Phase 5 yang diubah. Laporan ini hanya rencana; integrasi belum dilakukan. Acuan: `lib/identity.js` Phase 5/5.1, `lid_architecture_review.md`, `identity_compatibility.md`, `identity_implementation_blueprint.md`.

## 1. Audit `lib/simple.js`

### 1.1 Descriptor, caching, dan getter

`serialize()` mendefinisikan getter pada `proto.WebMessageInfo.prototype` dengan `Object.defineProperties` (`lib/simple.js:1728-1730`); karena `configurable` tidak disebut, semua descriptor prototype **non-configurable** dan `enumerable` hanya jika ditulis.

| Properti | Lokasi | Perilaku | Dampak integrasi |
|---|---|---|---|
| `m.chat` | `lib/simple.js:1741-1751` | Getter `key.remoteJid` → `decodeJid()`; tidak ada cache. | Mutasi `m.chat` hanya bisa lewat own-property shadow (`defineField`/`Object.defineProperty`), tidak lewat assignment biasa. Grup `@g.us` tidak berubah. |
| `m.sender` | `lib/simple.js:1758-1779` | Getter sinkron: `decodeJid` input; jika `@lid`, cek `mappingCache.get('lid:<user>')` (`:1764-1765`), lalu metadata `conn.chats[this.chat].metadata` dengan `p.lid.includes(rawTarget)` (`:1766-1773`), fallback LID (`:1776`). | Prototype non-configurable, tetapi `Object.defineProperty(m,'sender',...)` membuat own property dan berhasil menimpa getter (dipakai Phase 5 `resolveIdentityFields`). Tidak boleh `m.sender = ...` biasa. |
| `m.senderLid` | `lib/simple.js:1780-1787` | Getter sinkron `participant || key.participant || key.participantAlt`; hanya return bila `@lid`; **tidak** memakai `key.remoteJidAlt`/chat untuk DM. | Phase 5 `defineField(m,'senderLid',...)` membuat own property; DM LID dapat terisi lebih lengkap. Konsumen: `handler.js:217-218`, `lib/print.js:25,29`, `plugins/tools/photolive.js:26`. |
| `m.quoted` | `lib/simple.js:1860-1874` | Lazy getter; cache `this._quoted` (`:1862`) menyimpan hasil getter termasuk `null` (`:1870`); wrapper dibuat dari `JSON.parse(JSON.stringify(quoted[type]))` lalu `Object.defineProperties` (`:1874`). | Akses pertama membuat object wrapper sekali; semua akses berikutnya memakai object yang sama. Semua accessor wrapper default non-configurable. |
| `quoted.chat` | `lib/simple.js:1916-1921` | `contextInfo.remoteJid || self.chat` secara dinamis. | Ikut berubah bila `self.chat`/`contextInfo.remoteJid` dipatch. |
| `quoted.sender` | `lib/simple.js:1922-1943` | Own accessor non-configurable (`enumerable:true`, `configurable` default false). Getter dinamis membaca closure `contextInfo` (`:1868`) → `(contextInfo.participant || this.chat).decodeJid()` (`:1924`), lalu cache/metadata `includes` (`:1928-1934`). | **Penting**: getter tidak meng-cache nilai sender; jika `resolveIdentityFields` memutasi `m.msg.contextInfo.participant` in-place, pembacaan `quoted.sender` berikutnya akan melihat PN hasil patch meskipun `defineField` ke `quoted.sender` gagal. Namun kasus `contextInfo.participant` kosong (DM) masih jatuh ke `this.chat`/`contextInfo.remoteJid`. |
| `quoted.fromMe` | `lib/simple.js:1944-1960` | Membaca `this.sender` dan `contextInfo?.participant` langsung. | Setelah sender dipatch (configurable) atau contextInfo dipatch, `fromMe` mengikuti. |
| `quoted.name` | `lib/simple.js:1995-2007` | Memakai `this.sender` untuk lookup `global.db.data.users[sender]`. | Legacy quoted sender yang masih LID dapat lookup user LID; perlu alias DB. |
| `quoted.vM`/`fakeObj` | `lib/simple.js:2009-2020` | Membentuk `WebMessageInfo` memakai `this.sender` (`:2018`). | Sender resolved atau LID memengaruhi objek turunan/copy. |
| `quoted.download` | `lib/simple.js:2027-2035` | Accessor method dengan `configurable:true` (`:2034`) — kontras dengan `sender`. | Menunjukkan descriptor `configurable:true` didukung dan tidak mengubah `enumerable`. |
| `getQuotedObj`/`copy` | `lib/simple.js:2217-2222`, `:2048-2056` | Membuat `smsg()` baru dari `loadMessage`/`vM`/`toObject`. | Alur baru ini tidak melewati pre-resolution handler; consumer (`biodatamember.js:112,171`, `group/store.js:30,37`, `tools/getIdCh.js:11`, `tools/sendquote.js:10`, `owner/crm.js:121`) dapat menerima identity dari getter sinkron lama. |

### 1.2 Urutan akses aktual

1. Startup: `protoType(); serialize();` di `main.js:138-139`; `simple.js` dipakai main (`main.js:106`) dan jadibot (`lib/jadibot.js:9`, handler di `:191`).
2. `smsg(conn, m)` (`handler.js:185`; implementasi `lib/simple.js:1689-1726`):
   - `M.fromObject(m)` membuat instance baru (`:1694`); `m.conn = conn` (`:1695`).
   - Blok `protocolMessage` membaca `m.sender` (`:1706-1710`) **sebelum** resolver Phase 6.
   - **`m.quoted` sudah disentuh di `smsg`** melalui `if (m.quoted && !m.quoted.mediaMessage) delete m.quoted.download` (`:1713`); artinya `_quoted` (wrapper non-configurable) selalu dimaterialisasi lebih dulu untuk pesan ber-quote.
3. Handler: `smsg` (`handler.js:185`) → `resolveLidFields` saat ini (`handler.js:192`, definisi `:104-118`) → `DATA` (`:203`) → cek akses (`:224-236`) → plugin (`:373`, `:644`).
4. Di `resolveLidFields` saat ini, urutannya: `chat` (`:105`), `sender` (`:106`), `participant` (`:107`), `mentionedJid` (`:109`), `contextInfo.participant` (`:111-113`), baru `quoted.sender` (`:115-116`).
5. Konsekuensi untuk Phase 6:
   - `resolveIdentityFields` harus snapshot raw dari `m.senderRaw`/key (`m.key.participant`, `participantAlt`, `remoteJidAlt`) karena getter `m.sender`/`m.quoted.sender` bisa sudah ter-resolve sinkron oleh `smsg`/getter lama.
   - Patch `contextInfo.participant` sudah ada di `resolveIdentityFields`; untuk quoted produksi, getter dinamis akan mengikuti patch itu. Untuk DM tanpa `contextInfo.participant`, patch `contextInfo.remoteJid`/`chat` atau descriptor configurable diperlukan.
   - `quoted.name`/`fromMe`/`vM` dapat membaca `quoted.sender`; bila descriptor tidak configurable dan contextInfo tidak dipatch, legacy tetap LID.

### 1.3 Dampak jika `quoted.sender` dibuat `configurable: true`

Positif:
- `defineField(quoted,'sender', resolved)` dapat mengganti own accessor non-configurable dengan data property; `quoted.sender` langsung PN untuk semua kasus termasuk DM tanpa `contextInfo.participant`.
- `fromMe`/`name`/`vM`/plugin pembaca `quoted.sender` menjadi konsisten; raw LID tetap tersedia lewat `senderRaw`/`senderLid`.
- `Object.defineProperties` hanya perlu menambah `configurable: true` pada descriptor `sender` (`lib/simple.js:1942`); properti lain tidak perlu diubah; `download` sudah configurable (`:2033-2034`).

Risiko/perilaku yang harus diuji:
- Kehilangan sifat dinamis setelah overwrite: getter saat ini selalu membaca `contextInfo.participant` terbaru; setelah diganti data property, perubahan contextInfo berikutnya tidak tercermin kecuali consumer memakai raw/identity helper. Tidak ditemukan assignment `quoted.sender = ...` di plugins/lib/system (hanya `handler.js:116` via `setField`, yang justru gagal saat ini).
- `sender` tetap `enumerable:true` seperti sekarang; tidak mengubah JSON enumeration. Namun `quoted.senderRaw`/`senderLid`/`senderPn` yang ditambahkan `defineField` saat ini `enumerable:true`; perlu dipertimbangkan non-enumerable untuk metadata wrapper agar tidak ikut terserialisasi bila ada consumer yang mengirim/menyalin wrapper `m.quoted` utuh.
- `smsg` sudah mengakses `m.quoted` (`:1713`) sehingga wrapper di-cache sebelum patch; configurable tetap perlu karena `_quoted` tidak dibuat ulang.
- `quoted.sender` dinamis saat ini memakai metadata `p.lid.includes` (`:1933`); Phase 6 sebaiknya delegasi fallback getter ke `resolveLidSync` exact-match jika descriptor diubah, bukan tetap memakai logika substring.

Rekomendasi deskriptor (untuk Phase 6B, belum diimplementasikan): tambahkan `configurable: true` **hanya** pada `sender` quoted + pertahankan getter sebagai fallback sinkron; jangan ubah descriptor getter prototype (`sender`/`senderLid`) karena own-shadow sudah bekerja. Jika GPT-6 memilih tidak mengubah `simple.js`, `resolveIdentityFields` harus selalu memutasi `m.msg.contextInfo.participant` (dan `contextInfo.remoteJid` untuk DM) sebelum quoted dibaca/di-cache; ini rapuh untuk akses berurutan, jadi opsi descriptor lebih deterministik.

## 2. Tabel Kompatibilitas Konsumen

Legenda: **PN** = butuh JID PN/canonical, **LID** = butuh raw LID, **Both** = dual/raw+resolved.

| Field / Konsumen | Lokasi | Kebutuhan | Dampak integrasi & rekomendasi |
|---|---|---|---|
| Handler core `resolveLidFields`/`lidToPn` | `handler.js:31-118` | Both | Ganti dengan `resolveIdentityFields`; snapshot raw; jangan ubah `m.chat` dulu (`chatMode:'legacy'`). |
| Handler `DATA` user | `handler.js:203`, `system/database/DB_LOCAL.js:9-12,14-35` | PN single key | User dibuat/di-key `m.sender`; perlu dual-key/alias agar tidak membuat akun baru saat PN vs LID. |
| Handler username mirror | `handler.js:209-220` | Both (`m.sender`, `m.senderLid`) | `senderLid` wajib tetap raw; `senderPn`/alias DB. |
| Owner/premium handler | `handler.js:224-236` | PN | `isROwner` numeric + `global.conn.user.id`; `users[m.sender].owner/premium`; unresolved LID tidak boleh fail-open; alias DB untuk record lama. |
| Admin/participant matching | `handler.js:300-321` | PN/LID exact | `matchParticipant` sudah cek `p.lid` exact; pastikan `m.sender` resolved/raw dipakai konsisten. |
| Mention resolution | `handler.js:108-110`; `plugins/group/afk.js:43`, `tag.js:47-48`, `kick.js:44-45`, `trust.js:47`, `laporan` lines; `plugins/rpg/casino-duel.js:36,64`, `merampok.js:18,32,34` | PN canonical + raw dual | `mentionedJid` diganti PN akan cocok dengan key target; record lama LID butuh alias; raw jangan hilang. |
| `m.sender` owner numeric event | `system/utils.js:316-333`, `plugins/events/_culik.js:16-18`, `_antibot.js:11-38`, `_autoblock.js:48-50` | PN | LID unresolved tidak boleh dianggap owner/prefix; mapped LID → PN. Update helper `sameIdentity`/number extraction. |
| Sub-bot owner | `handler.js:224`, `plugins/tools/setbotname.js:4`, `plugins/owner/enable.js:95`, `plugins/owner/template.js:17`, `plugins/group/swgc.js:117,418-425` | PN (`conn.subBotOwner` = `<rawNum>@s.whatsapp.net`, `lib/jadibot.js:152`) | `===` exact gagal untuk LID; pakai `sameIdentity`/resolved PN; jadibot per socket. |
| Reaction owner/admin | `system/utils.js:304-333,390-401` | PN | `:399` hanya cek `p.id.includes(senderNum)`/`p.phoneNumber`, tidak `p.lid`; tambahkan match exact p.lid; resolve via `conn` bukan global. |
| `cekwa.js` | `plugins/tools/cekwa.js:24,50-56,104-105` | **LID** untuk branch device; PN untuk `targetJid` | `quoted.sender` PN mematikan branch `endsWith('@lid')`/`deviceIndex`; gunakan raw quoted (`rawQuotedSender`/`senderLid`/`contextInfo.participant`) dulu, lalu resolver PN untuk target. |
| Owner target DB | `plugins/owner/addprem.js:14,32-45`, `addowner.js:14,31-45`, `addlimit.js:13,38-56`, `addmoney.js:12,35-50`, `addjadibot.js:15,44-57`, `banned.js:22,28-30,48,54-55`, `block.js:10`, `resetuser.js:5,40-44` | PN key + dual | `who = m.quoted.sender`; setelah quoted PN, record legacy LID tidak ketemu → dual-key lookup/create/update; resetuser delete harus canonical. |
| Info/profile quoted | `information/cekpremium.js:16-17,21`, `profile.js:18-22`, `getbio.js:12-17`, `tools/getprofile.js:13`, `tools/cekjadibot.js:13`, `tools/getprofile.js`, `maker/miq.js:36`, `maker/fakecall.js:41` | PN | Lookup `who`; alias DB diperlukan; fallback raw. |
| Group quoted target | `group/kick.js:36-37`, `add.js:41-42`, `afk.js:43`, `blacklist.js:9`, `jabatan.js:12`, `lapor.js:15`, `pin.js:23`, `trust.js:13`, `acc.js:27`, `biodatamember.js:5-7,140-154`, `tools/isbot.js:11`, `viewonce.js:24`, `edit.js:25` | PN / both | `kick/add` resolve direct `getPNForLID`; migrasikan ke `resolveLid`; `biodatamember` sudah dual query; `viewonce/edit` perlu raw participant context. |
| `m.senderLid` | `handler.js:217-218`, `lib/print.js:25,29`, `plugins/tools/photolive.js:26` | LID | Harus raw/normalized LID; jangan timpa dengan PN; tambah `remoteJidAlt` DM di getter/identity. |
| `m.participant` | `handler.js:107`, `plugins/events/_antibot.js:103,307` | raw preferred | `_antibot` memakai `key.participant` dulu; fallback raw `participantRaw`; Phase5 fallback kosong sudah diperbaiki. |
| `lib/print.js` | `lib/print.js:25-33` | PN + `senderLid` | `PhoneNumber('+' + m.sender.replace(...))` tidak aman untuk `@lid` unresolved; guard PN/format. |
| Chat settings/events | `handler.js:230,498-554`; `system/database/DB_LOCAL.js:493-496`; `system/protector.js:11-15`; events `_antilink.js:22`, `_antimeta.js:13`, `_antiMedia.js:34,68-120`, `_antinsfw.js:37`, `_antispam.js:18`, `_checking.js:48-54` | key stabil | Grup `@g.us` aman; DM `@lid` berubah key bila `chatMode` pindah raw; pertahankan legacy dulu. |
| Game/session state | `game/suitpvp-ans.js:15,74-75`, `tictactoe_.js:19,35,53,73`, `war.js:132,182,223`, `rpg/war.js:25,60,133`, `main/menfes.js:93`, `rpg/claimcode.js:40`, `group/swgc.js:141,418-421` | PN key stabil | `m.sender` flips LID↔PN memutus room; helper identity/alias state + stabilkan canonical sebelum join. |
| Chat-keyed game/state | `game/family100.js:6`, `family100-ans.js:13`, `tebaklagu.js:13`, `tebaklagu_ans.js:4`, `tebaklagu_hint.js:3`, `rpg/slot.js:7`, `casino.js:4`, `casino-duel.js:15`, `owner/listsw.js:66`, `owner/chattheme.js:463` | key stabil | DM `m.chat` raw LID akan membuat state key baru; sebaiknya tidak ubah chat sampai user identity stabil; uji DM. |
| DB enumeration | `information/totaluser.js:16-17`, `information/listpremium.js:25-44`, `rpg/leaderboard.js:9-17`, `rpg/rankyt.js:10`, `owner/fixdb.js:48-63,113`, `owner/clearunreg.js:10-13`, `owner/resetuser.js:19-22,40-44`, `system/automatic.js:118-125` | one key/account | Alias enumerable menggandakan count/rank; marker object merusak fixdb/DATA; lihat §3. |
| `m.chat` destination | 474 file memakai `m.chat` (contoh `rpg/nebang.js:51`, `group/link.js:14`, `owner/delsewa.js:16`, `owner/jpmbisnis.js:130`) | JID valid tujuan | Grup tidak berubah; jika raw `@lid` dipakai sebagai destination DM perlu verifikasi runtime Baileys; legacy mode awal aman. |

Catatan: grep `users[...]` menemukan ~2.421 ekspresi; 2.254 di antaranya `users[m.sender]`. Perubahan massal tidak disarankan; cukup handler/init + helper target + alias DB.

## 3. Audit Database (`DATA()`, `users`, serialization)

### 3.1 Fakta statis
- Lowdb dibuat dengan `JSONFile(global.config.database)` (`main.js:144-150`; path `system/database/database.json` di `config.js:38`); default schema ditambah di `loadDatabase` (`main.js:152-164`); autosave tiap 60 detik (`main.js:304-307`); beberapa plugin/owner menulis DB langsung.
- `JSONFile.write(obj)` memakai `JSON.stringify(obj, null, 2)` (`node_modules/lowdb/lib/adapters/JSONFile.js:29`); `read()` memakai `JSON.parse` (`:20-24`).
- `DATA()` (`system/database/DB_LOCAL.js:1`) memakai `global.db.data.users[m.sender]` sebagai key tunggal (`:9-12`), mengisi default user (`:14-35` dst.), lalu `chats[m.chat]` hanya untuk grup (`:493-505`), `settings[botJid]` per bot (`:564-575`). `else` cabang user (`:453-...`) praktis tidak tercapai karena `:10-12` sudah mengubah non-object menjadi `{}` lalu `if(user)` selalu true (catatan dead-code; tidak diubah).
- Akses user berbasis JID di luar `m.sender`:
  - target `who`: `addprem.js:32-45`, `addowner.js:31-45`, `addlimit.js:38-56`, `addmoney.js:35-50`, `banned.js:22-55`, `addjadibot.js:44-57`, `information/cekpremium.js:21`, `limit.js:12-16`, `rpg/transfer.js:22-...`, `rpg/duel.js:13`, `merampok.js:18-34`;
  - `from`: `system/utils.js:284-285` (anti-call banned);
  - `m.mentionedJid[0]`: `plugins/rpg/casino-duel.js:36,64`, `information/limit.js:10`;
  - `m.senderLid`: `handler.js:217-218`, `lib/print.js:25,29`;
  - `conn.subBotOwner`: `plugins/tools/setbotname.js:36`;
  - loop/semua key: `fixdb.js:46-63`, `clearunreg.js:10-13`, `resetuser.js:19-22,40-44`, `system/automatic.js:118-125`, `information/totaluser.js:16-17`, `listpremium.js:25-44`, `rpg/leaderboard.js:9-17`, `rpg/rankyt.js:10`, `owner/listowner.js:14`, `owner/upsw.js:79`.
- `plugins/owner/fixdb.js:51-57` menerima key hanya jika berakhiran `@s.whatsapp.net` atau `@lid`; iterasi `Object.keys(users)` dan "memperbaiki" semua object user. `clearunreg/totaluser/leaderboard` juga enumerasi enumerable keys.

### 3.2 Evaluasi alias setelah JSON serialization
- **Pointer alias enumerable** (`users[pn] = users[lid]`): `JSON.stringify` menulis object yang sama dua kali di dua key; setelah `JSON.parse`, keduanya menjadi object terpisah → akun terduplikasi lagi setelah restart; enumerasi (`Object.keys`, leaderboard, totaluser, backup) menghitung dua akun. **Tidak aman**.
- **Marker object** (`users[lid] = { __aliasOf: pn }`): ikut dihitung/enumerasi; `DATA()` akan mengisi default user dan mengubah marker menjadi akun palsu; `fixdb` akan "memperbaiki" marker; leaderboard/rankyt membaca field yang tidak ada. **Tidak aman**.
- **Alias non-enumerable in-memory**: `Object.defineProperty(users, aliasKey, { get(){ return users[canonical] }, set(v){ users[canonical]=v }, enumerable:false, configurable:true })`; `JSON.stringify` tidak menulis alias; `Object.keys`/`for..in`/leaderboard/totaluser hanya melihat canonical; akses langsung `users[m.sender]` tetap menemukan object canonical. Namun alias hilang setelah load dan `delete users[alias]` (resetuser) akan menghapus accessor, bukan canonical — harus dihidrasi ulang dari peta persisten dan operasi delete/target harus lewat helper canonical.
- **Peta alias persisten terpisah** (`global.db.data.identityAliases = { '123@lid': '62811@s.whatsapp.net' }`) hanya berisi string kecil; tidak dihitung sebagai user; dapat dihidrasi menjadi alias non-enumerable setelah `db.read()`. Ini yang direkomendasikan. Perlu inisialisasi default di `loadDatabase` (`main.js:152-164`) dan hook hidrasi setelah read/reload.

### 3.3 Strategi migrasi non-destruktif (tanpa menggandakan akun)
1. **Preflight read-only** (belum dilakukan Phase 6A; perlu izin terpisah): cadangkan `system/database/database.json`; inventaris key users berformat `@s.whatsapp.net`/`@lid`, deteksi grup duplikat berdasarkan mapping yang tersedia di socket aktif/tersimpan; jangan menebak dari digit. Jangan membaca/mengubah DB di Phase 6A.
2. **Schema alias**: tambah `identityAliases: {}` di root `db.data` (default aman bila belum ada). Jangan menaruh marker di dalam `users`.
3. **Hidrasi alias runtime** setelah DB read dan setelah reconnect/reload: untuk setiap `alias→canonical`, jika `users[canonical]` ada object dan `users[alias]` bukan record user sungguhan, definisikan accessor non-enumerable pada `users` (get/set ke canonical). Jika canonical belum ada, jangan buat; jika alias & canonical sama-sama record terpisah (konflik), jangan timpa; catat/laporkan konflik.
4. **Create user** (`DB_LOCAL.js:9-12` via helper `findOrCreateUserRecord`): cek `[PN, raw LID]`; jika salah satu ada gunakan record itu/alias; jangan buat record kedua. Untuk user baru tanpa record, buat di key canonical yang tersedia (PN diprioritaskan bila resolved; jika unresolved LID, buat di LID dan catat alias saat mapping muncul). Karena accessor non-enumerable tidak tersimpan di JSON, record tetap satu key; alias map yang tersimpan.
5. **Target mutation/delete** (`users[who]`, `resetuser`, `banned`, `transfer`, `owner/add*`, dll.): sebelum read/write/delete, resolve key canonical via helper; update `resetuser.js:19-22,40-44` agar delete canonical + hapus entry alias; `fixdb.js` mempertahankan `identityAliases` dan tidak mengubah alias; `clearunreg` hanya canonical. Jangan ubah 2.254 akses `users[m.sender]` karena alias getter sudah melayani.
6. **Konflik historis** (PN dan LID sama-sama record penuh sebelum migrasi): **jangan auto-merge**; hasilkan laporan dry-run; keputusan GPT-6/user. Opsi konservatif: pertahankan record PN sebagai canonical, isi field kosong dari LID, field kuantitas tidak dijumlahkan (ambil PN; atau max untuk limit/premiumTime; OR untuk owner/premium/banned/registered), backup record LID sebelum menghapus/menandai; jangan pernah menjumlahkan saldo. Eksekusi hanya setelah backup dan persetujuan.
7. **Serialization check**: test dengan lowdb/JSON roundtrip (file temp test) memastikan hanya canonical key ada, alias map tetap, hidrasi mengembalikan akses alias, enumerasi user count tidak berubah, dan tidak ada pointer/copy ganda.

## 4. Audit Multi-Connection (main bot vs jadibot)

- **Main bot**: SQLite auth `./session.db` (`main.js:168-169`); socket dibuat `main.js:246`; reload/reconnect menutup ws lama, `removeAllListeners`, membuat socket baru dengan `oldChats` (`main.js:430-440`), rebind handler (`:457,465`). Mapping store (`signalRepository.lidMapping`) adalah milik socket baru.
- **Jadibot**: `global.conns` map (`lib/jadibot.js:32`), maksimal 5 (`:34,78-85`); sesi per nomor `<JADIBOT_DIR>/<rawNum>/session.db` (`:75,100-101`), `useSqliteAuthState` per sesi (`:101`), `makeWASocket(connectionOptions)` (`:146`), flag `isSubBot/subBotOwner/subBotTier` (`:151-154`), handler di-bind ke `sock` (`:190-198`), socket lama ditutup & listener dibersihkan (`:87-94`), `cachedGroupMetadata` memakai socket miliknya (`:135-136`).
- **Handler binding**: `handler.bind(conn)` di main (`main.js:457`) dan jadibot (`lib/jadibot.js:191`); di handler `const conn = this` (`handler.js:127` area); semua query metadata/LID harus memakai `conn`.
- **Risiko lintas koneksi**:
  1. `global.conn` adalah socket main; beberapa kode sengaja memakainya untuk anti-tabrakan (`handler.js:225,329-330`, `system/utils.js:105-115,234`, `_profileUpdate.js:39-47`), tetapi `lib/identity.js` tidak boleh memakainya. Semua panggilan resolver/DB harus menerima `conn` yang terikat.
  2. `conn.chats` per socket; main reload membawa `oldChats` (`main.js:432`) sehingga metadata grup bisa stale lintas reconnect; jadibot punya chat metadata sendiri. Fallback metadata harus memakai `conn` pemberi pesan, dan metadata snapshot harus divalidasi.
  3. Mapping LID per auth state/socket; jangan cache global. `lib/identity.js` stateless dan T13 sudah membuktikan isolasi dengan fake conn; runtime tetap perlu uji dua socket (main+subbot) tanpa setup global cache.
  4. `global.db` bersama semua socket; user canonical/alias DB shared (diinginkan), `settings` per `botJid` (`DB_LOCAL.js:564-575`), tetapi mapping yang ditemukan satu socket tidak boleh otomatis mengubah peta alias untuk socket lain tanpa verifikasi konflik.
  5. `global.crmstore`/message store dan `getMessage` dapat memuat pesan lintas koneksi; identity fields di pesan yang dimuat ulang (`getQuotedObj`, `smsg` di `lib/simple.js:2217-2222`) tidak melewati pre-resolution handler — perlu helper saat digunakan atau resolusi lazy shared.

## 5. Rekomendasi Perubahan & Urutan Migrasi (Phase 6B; belum diimplementasikan)

1. **Fix descriptor `quoted.sender`** di `lib/simple.js:1922-1943`: tambah `configurable: true` dan delegasikan fallback sinkron ke shared resolver/exact match; opsional lengkapi `senderLid` dari `remoteJidAlt` (`:1782`). Sertakan test descriptor + contextInfo dinamis + DM quote.
2. **Handler integration** (`handler.js:31-118,185-203,209-236,273-321`): impor `resolveIdentityFields`; panggil setelah `smsg`, sebelum `DATA`; hapus `lidToPn`/`resolveLidFields` duplikat; snapshot raw; `chatMode:'legacy'`; gunakan metadata snapshot sekali per pesan; jangan ubah owner/access semantics (unresolved LID tidak boleh mendapat hak).
3. **Consumer prep (prioritas)**:
   - `lib/print.js:25-33` guard PN/PhoneNumber;
   - `system/utils.js:304-333,361-401` resolve via `conn`, tambah match `p.lid` exact;
   - owner/subbot checks: `handler.js:224-226`, `setbotname.js:4`, `enable.js:95`, `template.js:17`, `swgc.js:117,418-425`, `_culik.js:16-18`, `_antibot.js:11-38`, `_autoblock.js:48-50`;
   - `cekwa.js:50-56,104-105` pakai raw quoted/senderLid sebelum target resolved;
   - mention consumers (`handler.js:108-110`; `casino-duel.js:36,64`; dll.) dual key;
   - group/owner target plugins daftar §2 pakai helper target dual-key; jangan massal ubah plugin RPG.
4. **DB alias layer**: tambah `identityAliases` + hidrasi non-enumerable setelah `loadDatabase` (`main.js:152-164`), update `DB_LOCAL.js:9-12`, helper target/delete (`resetuser`, `fixdb`, `clearunreg`, owner target); test JSON roundtrip.
5. **Multi-connection verification**: dry-run handler main+subbot fake; pastikan `conn` diteruskan di semua event; tidak ada `global.conn` di modul identitas; jadibot `subBotOwner` PN.
6. **Test & canary**: unit + dry-run fixture, backup DB, feature flag/gate if needed; baru produksi.
7. **Kebijakan `m.chat` raw** ditunda ke fase terpisah setelah identity stabil; jangan digabung dengan perubahan sender/quoted.

## 6. Test Matrix Integrasi (usulan)

| ID | Koneksi/Context | Skenario | Ekspektasi |
|---|---|---|---|
| I1 | Main, DM | LID mapped (authoritative/cache) | `sender` PN, `senderRaw`/`senderLid` LID, `senderPn` PN; `chatRaw`/`chatResolved` sesuai `chatMode`; tak ada fabrikasi |
| I2 | Main, DM | LID unmapped/null/error/timeout | `sender` tetap LID, `resolved:false`, no privilege escalation, tidak membuat user PN palsu |
| I3 | Main, grup | Participant LID mapped/unmapped; admin `p.lid` | `participant` PN/LID sesuai, `m.participantRaw` raw, matching admin exact, grup chat tidak berubah |
| I4 | Main, DM quote | Quoted LID mapped, `contextInfo.participant` ada/tidak ada | `quoted.sender` resolved PN di kedua kasus (configurable atau contextInfo patch); raw quoted tetap LID; `fromMe/name` konsisten |
| I5 | Main, grup quote | Quoted LID mapped/unmapped | Quoted target PN/LID aman, raw fields tersedia; tidak merusak `biodatamember`/`kick`/`add` |
| I6 | Main, owner/premium | Owner PN; owner LID mapped; owner LID unmapped; premium DB legacy LID | Mapped → recognized; unmapped tidak fail-open; record legacy ditemukan via alias; premium tidak hilang |
| I7 | Jadibot, DM/grup | Mapping berbeda connA vs connB; `subBotOwner` PN | resolver memakai mapping socket sendiri; `sameIdentity` benar; tidak ada cache global; `handler`/event memakai `sock` |
| I8 | Main+jadibot, DB | JSON roundtrip dengan alias non-enumerable + `identityAliases`; count user; restart/reload | Hanya canonical tersimpan; alias hydrate ulang; jumlah user/leaderboard tidak dobel; konflik tidak ditimpa |
| I9 | Main, chat | Grup `@g.us`; DM `@lid` mode legacy/raw | Grup tidak berubah; legacy menjaga key DM lama; raw mode diuji terpisah untuk pengiriman/state |
| I10 | Main, events | Reaction admin `p.lid`, callUpdate ban `users[from]`, delete event | event memakai `conn` yang benar; LID unresolved tidak salah admin/owner; alias DB update canonical |
| I11 | Main, game/session | Player LID mapped/unmapped lalu mapping tersedia | Session key/matching tetap konsisten atau dipetakan via identity helper; tidak ada crash/room loss |
| I12 | Main, print | `m.sender` unresolved LID | `lib/print.js` tidak error format nomor; log aman |

## 7. Risiko yang Belum Dapat Dibuktikan Secara Statis

- Isi `database.json` produksi (jumlah akun LID/PN, duplikat historis, tipe data) tidak dibaca; rencana merge hanya diusulkan, belum dieksekusi.
- Bentuk aktual `participants` metadata grup pada runtime 1.4.12 (`p.lid`/`p.phoneNumber` JID atau angka, `p.jid`, `p.id`) dan tingkat staleness `conn.chats` (terutama `oldChats` setelah reload) — **UNVERIFIED**.
- Apakah `contextInfo.participant`/`contextInfo.remoteJid` selalu ada untuk quote DM/grup di runtime; dan apakah mutasi `contextInfo.participant` cukup menutup semua kasus getter quoted tanpa `configurable` — perlu runtime.
- Dukungan aktual Baileys 1.4.12 mengirim balasan ke `m.chat='...@lid'` untuk DM pada mode raw — **UNVERIFIED**.
- Perilaku `Object.defineProperty` pada instance `proto.WebMessageInfo` asli dan interaksi `smsg`/`fromObject` belum diuji runtime (test Phase 5 memakai plain object); perlu test/observasi terkontrol.
- Apakah mapping LID↔PN dapat berbeda antar main bot dan jadibot untuk kontak yang sama; asumsi tidak berbagi cache global, konflik alias perlu deteksi runtime — **UNVERIFIED**.
- Plugin yang aktif/dimuat dinamis dapat berbeda dari daftar grep (`_inactive_plugins` dikecualikan); audit runtime plugin list diperlukan.
- Perilaku `PhoneNumber` untuk input `@lid` di `lib/print.js:33` (error vs string) — belum diuji; ditangani wrapper `try/catch` print di handler, tetapi output bisa salah — **UNVERIFIED**.
- Jika `opts['mongo']` diaktifkan (`main.js:144-150`), perilaku serialisasi alias pada adapter Mongo berbeda dari JSONFile; produksi diasumsikan JSON (`config.js:38`) — **UNVERIFIED**.
- Performa/timeout resolver async dan efek pemanggilan `getPNForLID` untuk banyak mention/quoted secara paralel belum diukur.

**STOP — Phase 6A selesai. Tidak ada implementasi Phase 6; menunggu review GPT-6 dan persetujuan pengguna.**
