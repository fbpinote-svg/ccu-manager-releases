# ส่วนประกอบของบุคคลที่สาม / Third-Party Notices

CCU Manager ใช้ซอฟต์แวร์โอเพนซอร์สและส่วนประกอบของผู้อื่น รายการนี้บอกว่าอะไรอยู่ในไฟล์ที่แจก และอยู่ภายใต้สัญญาอนุญาตอะไร
สัญญาอนุญาตของ CCU Manager เอง ([LICENSE.md](LICENSE.md)) ไม่จำกัดสิทธิ์ที่สัญญาอนุญาตเหล่านี้ให้คุณ

CCU Manager uses open-source software and components made by others. This page lists what is inside the released files and under which license.
The CCU Manager license ([LICENSE.md](LICENSE.md)) does not limit the rights these licenses give you.

ข้อมูล ณ 25 ธ.ค. 2026 (เวอร์ชัน 1.3.62 · รายการไลบรารีอ่านจาก `Cargo.lock` และ `package-lock.json` เมื่อ 20 ธ.ค. หลังเวอร์ชัน 1.3.43 และเทียบซ้ำกับเวอร์ชัน 1.3.62 แล้ว: ไม่มีไลบรารีเพิ่มหรือหาย เวอร์ชันของ Node.js, 9router และ FreeLLMAPI ในชุด AI เท่าเดิม) ตัวเลขอาจเปลี่ยนเล็กน้อยในแต่ละเวอร์ชัน
As of 25 Dec 2026 (version 1.3.62; library lists read from `Cargo.lock` and `package-lock.json` on 20 Dec after version 1.3.43 and compared again with version 1.3.62: no library added or removed, and the Node.js, 9router and FreeLLMAPI versions of the AI pack are the same). Counts may change slightly between versions.

## 1. ภาพรวม / Summary

| ส่วนประกอบ / Component | อยู่ที่ / Where | สัญญาอนุญาต / License |
|---|---|---|
| ไลบรารี Rust 252 ตัว / 252 Rust crates | `ccu-agent.exe`, `ccu-hub`, `ccu-menu.exe`, `ccu-nowplaying.exe` | ส่วนใหญ่ MIT / Apache-2.0 (ดูข้อ 2) |
| SQLite (ผ่าน `libsqlite3-sys`, bundled) | ทุก exe ที่มีฐานข้อมูล | Public Domain |
| Zstandard (ผ่าน `zstd-sys`) | `ccu-agent.exe` | BSD-3-Clause |
| หน้าเว็บ (React ฯลฯ) / Web UI libraries | ฝังใน `ccu-agent.exe` และ `ccu-menu.exe` | MIT, ISC, OFL-1.1 (ดูข้อ 3) |
| Node.js 24.24.0 | ชุด AI ใน `ccu-agent.exe` | MIT (+ สัญญาของส่วนประกอบภายใน Node.js ในไฟล์ `node-LICENSE.txt`) |
| 9router 0.6.1 + แพ็กเกจที่ต้องใช้ 63 ตัว | ชุด AI ใน `ccu-agent.exe` | MIT (ดูข้อ 4) |
| FreeLLMAPI 0.16.72 + แพ็กเกจที่ต้องใช้ 130 ตัว | ชุด AI ใน `ccu-agent.exe` | MIT (ดูข้อ 4) |
| smartmontools 7.5 (`smartctl.exe`) | `OSYNC\System\ThirdParty\smartmontools\` ใน zip และฝังใน `ccu-agent.exe` (ตั้งแต่ 1.3.55) | GPL-2.0-or-later (ซอร์สโค้ดแนบอยู่ใน zip ดูข้อ 5) |

ชุด AI ถูกแตกจาก `ccu-agent.exe` ไปไว้ที่โฟลเดอร์ `ai\9router` / `ai\freellmapi` (หรือ `tools\` ในโหมด Portable) ตอนใช้งาน ไฟล์สัญญาอนุญาตของแต่ละแพ็กเกจอยู่ในโฟลเดอร์ `node_modules\<ชื่อแพ็กเกจ>\` ตามที่ผู้พัฒนาแพ็กเกจแจกมา
The AI pack is unpacked from `ccu-agent.exe` into `ai\9router` / `ai\freellmapi` (or `tools\` in portable mode) when used. Each package's own license file stays in its `node_modules\<package>\` folder as its authors ship it.

## 2. ไลบรารี Rust / Rust crates

ไลบรารีที่ลิงก์เข้าไปในโปรแกรม (ไม่นับที่ใช้เฉพาะตอนทดสอบ) จัดกลุ่มตามสัญญาอนุญาต
Crates linked into the programs (test-only crates excluded), grouped by license.

| สัญญาอนุญาต / License | จำนวน / Count | ตัวอย่างหรือรายชื่อ / Examples or names |
|---|---|---|
| MIT OR Apache-2.0 | 156 | serde, clap, rand, sha2, time, tar, ureq, windows, wry, indexmap, zeroize |
| MIT | 51 | tokio, axum, hyper, tracing, rusqlite, libsqlite3-sys, sysinfo, tokio-tungstenite, webview2-com |
| Unicode-3.0 | 18 | icu_collections, icu_normalizer, icu_properties, icu_provider, litemap, tinystr, writeable, yoke, zerofrom, zerotrie, zerovec และตัวที่เกี่ยวข้อง |
| Unlicense OR MIT | 4 | memchr, same-file, walkdir, winapi-util |
| BSD-3-Clause | 3 | subtle, zstd, zstd-safe |
| Apache-2.0 | 2 | sync_wrapper, tao |
| CDLA-Permissive-2.0 | 2 | webpki-roots (ข้อมูลใบรับรอง root จาก Mozilla) |
| ISC | 2 | rustls-webpki, untrusted |
| Apache-2.0 AND ISC | 1 | ring |
| Apache-2.0 OR ISC OR MIT | 1 | rustls |
| (MIT OR Apache-2.0) AND Unicode-3.0 | 1 | unicode-ident |
| Apache-2.0 AND MIT | 1 | dpi |
| Apache-2.0 OR BSL-1.0 | 1 | ryu |
| BSD-2-Clause OR Apache-2.0 OR MIT | 1 | zerocopy |
| BSD-3-Clause AND BSD-2-Clause | 1 | zstd-sys (Zstandard 1.6.0) |
| 0BSD OR MIT OR Apache-2.0 | 1 | adler2 |
| CC0-1.0 OR MIT-0 OR Apache-2.0 | 1 | dunce |
| MIT AND BSD-3-Clause | 1 | matchit |
| MIT OR Apache-2.0 OR Zlib | 1 | raw-window-handle |
| MIT OR BSD-3-Clause | 1 | if-addrs |
| MIT OR Zlib OR Apache-2.0 | 1 | miniz_oxide |
| Zlib | 1 | foldhash |
| **รวม / Total** | **252** | |

## 3. หน้าเว็บของโปรแกรม / Web UI (embedded)

| แพ็กเกจ / Package | เวอร์ชัน / Version | สัญญาอนุญาต / License |
|---|---|---|
| react, react-dom | 19.3.1 | MIT |
| scheduler | 0.28.0 | MIT |
| sonner | 2.0.8 | MIT |
| lucide-react (ไอคอน / icons) | 1.89.0 | ISC |
| @fontsource/ibm-plex-sans-thai (ฟอนต์ IBM Plex Sans Thai) | 5.3.1 | SIL Open Font License 1.1 |
| Kanit, Prompt, Chakra Petch (ฟอนต์ของเมนูเกมเครื่องลูก จาก Google Fonts · ฝังใน `ccu-menu.exe` และอยู่ในซอร์สของเมนูเดิมใน `OSYNC.zip` / game menu fonts from Google Fonts, embedded in `ccu-menu.exe` and in the old menu's source inside `OSYNC.zip`) | - | SIL Open Font License 1.1 |
| Tailwind CSS (CSS ที่สร้างตอน build / generated CSS) | 4.x | MIT |

ลิขสิทธิ์ฟอนต์ของเมนูเกม ตามไฟล์สัญญาอนุญาตของ Google Fonts / Game menu font copyrights, as stated in the Google Fonts license files: Kanit: Copyright 2020 The Kanit Project Authors (https://github.com/cadsondemak/kanit) · Prompt: Copyright (c) 2015, Cadson Demak (info@cadsondemak.com) · Chakra Petch: Copyright 2018 The Chakra Petch Project Authors (https://github.com/m4rc1e/Chakra-Petch.git) · ข้อความสัญญาอนุญาต / license text: http://scripts.sil.org/OFL

## 4. ชุดผู้ช่วย AI / AI pack (embedded in `ccu-agent.exe`)

### Node.js 24.24.0

- สัญญาอนุญาต MIT ไฟล์ `node-LICENSE.txt` (สัญญาของ Node.js และส่วนประกอบภายใน เช่น V8, OpenSSL, ICU, libuv) แจกคู่กับ `node.exe` เสมอ
- MIT. `node-LICENSE.txt` (the licenses of Node.js and the components inside it, such as V8, OpenSSL, ICU and libuv) always ships next to `node.exe`.

### 9router 0.6.1 (github.com/decolua/9router)

สัญญาอนุญาต MIT · Copyright (c) 2026 9Router Contributors · ใช้ร่วมกับ wreq-js 3.3.0 (MIT)
แพ็กเกจที่ 9router ต้องใช้ตอนทำงาน (63 ตัว รวม 9router เอง):

| สัญญาอนุญาต / License | จำนวน / Count | หมายเหตุ / Notes |
|---|---|---|
| MIT | 36 | 9router, wreq-js, react, react-dom, enquirer, node-machine-id ฯลฯ |
| Apache-2.0 | 23 | @aws-sdk/*, @smithy/*, @swc/helpers, baseline-browser-mapping |
| (BSD-3-Clause OR GPL-2.0) | 1 | node-forge (ใช้ภายใต้ BSD-3-Clause) |
| CC-BY-4.0 | 1 | caniuse-lite (ข้อมูล) |
| ISC | 1 | picocolors |
| BSD-3-Clause | 1 | source-map-js |

### FreeLLMAPI 0.16.72 (github.com/tashfeenahmed/freellmapi)

สัญญาอนุญาต MIT · Copyright (c) 2026 Tashfeen Ahmed · build จากซอร์สรุ่น v0.16.72 (เก็บเฉพาะแพ็กเกจที่เซิร์ฟเวอร์ต้องใช้)
แพ็กเกจที่ต้องใช้ตอนทำงาน (130 ตัว) รวม better-sqlite3 12.10.0 (MIT), express 5.2.1 (MIT), sharp 0.35.6 (Apache-2.0):

| สัญญาอนุญาต / License | จำนวน / Count | หมายเหตุ / Notes |
|---|---|---|
| MIT | 113 | better-sqlite3, express, zod, undici, jose, openid-client ฯลฯ |
| ISC | 7 | chownr, inherits, ini, once, semver, setprototypeof, wrappy |
| Apache-2.0 | 3 | detect-libc, sharp, tunnel-agent |
| BSD-3-Clause | 3 | fast-uri, ieee754, qs |
| Apache-2.0 AND LGPL-3.0-or-later | 1 | @img/sharp-win32-x64 (มี libvips แบบ LGPL เป็นไฟล์ DLL แยก เปลี่ยนแทนได้) |
| BSD-2-Clause | 1 | dotenv |
| (MIT OR WTFPL) | 1 | expand-template |
| (BSD-2-Clause OR MIT OR Apache-2.0) | 1 | rc |

**ข้อควรรู้ / Note:** ผู้พัฒนา FreeLLMAPI ระบุว่าโปรเจกต์นี้ทำมาเพื่อทดลองและเรียนรู้ และการใช้บริการ AI ฟรีของผู้ให้บริการแต่ละรายผ่านโปรแกรมนี้ยังอยู่ภายใต้เงื่อนไขของผู้ให้บริการรายนั้น ร้านต้องตรวจเงื่อนไขของบัญชีที่ใช้เอง
The FreeLLMAPI author describes it as a project for experimentation and learning, and each AI provider's terms still apply to traffic sent through it. Shops must check the terms of the accounts they use.

## 5. OSYNC (เกมเมนูเครื่องลูก): ในไฟล์ zip และฝังใน `ccu-agent.exe` / OSYNC (client game menu): in the zip and embedded in `ccu-agent.exe`

ตั้งแต่ 1.3.58 ชุดเกมเมนูเครื่องลูก (OSYNC) ฝังอยู่ใน `ccu-agent.exe` ด้วย เพื่อให้ติดตั้งและอัปเดตได้จากในโปรแกรม ชุดที่ฝังไม่มีส่วนประกอบของผู้อื่นนอกเหนือจากที่อยู่ใน `OSYNC.zip` ของไฟล์ zip
Since 1.3.58 the client game menu kit (OSYNC) is also embedded in `ccu-agent.exe`, so that it can be installed and updated from inside the program. The embedded kit holds no third-party part that is not also in the `OSYNC.zip` of the release zip.

| ส่วนประกอบ / Component | สัญญาอนุญาต / License | หมายเหตุ / Notes |
|---|---|---|
| smartmontools 7.5 `smartctl.exe` (smartmontools.org) | GPL-2.0-or-later | ใช้อ่านสุขภาพดิสก์ (SMART) ของเครื่องลูก และของเครื่องแม่ (ตั้งแต่ 1.3.55) ไม่ได้ดัดแปลง · ใน zip: ซอร์สโค้ด `smartmontools-7.5.tar.gz` (+ ลายเซ็น `.asc`) และ `COPYING.txt` อยู่ในโฟลเดอร์เดียวกัน · ที่ฝังใน `ccu-agent.exe`: มากับ `COPYING.txt` และ `SOURCE.txt` ที่บอกที่อยู่ดาวน์โหลดซอร์สโค้ดชุดเดียวกัน (ไฟล์ซอร์สไม่ได้ฝังใน exe ซอร์สฉบับเต็มอยู่ใน zip ของ release เดียวกัน) · Unmodified. In the zip, the source code and `COPYING.txt` are in the same folder. The copy embedded in `ccu-agent.exe` comes with `COPYING.txt` and a `SOURCE.txt` giving the download address of the same source archive; the full source archive is in the zip of the same release. |
| `OSYNC-Console.exe`, `vdd-tool.exe` | ของ CCU Manager / OSYNC | สร้างจากซอร์ส C# ที่แนบในโฟลเดอร์เดียวกัน (ทั้งใน zip และในชุดที่ฝัง) / built from the C# source in the same folder (in the zip and in the embedded kit) |

## 6. โปรแกรมที่ไม่ได้แจก แต่โหลดจากแหล่งทางการเมื่อร้านสั่ง / Not shipped: fetched from the official source on request

ผู้ช่วย AI ของ CCU ("แอปของ OSYNC") ดาวน์โหลดโปรแกรมเหล่านี้จากเว็บหรือ GitHub ทางการของผู้พัฒนาเมื่อเจ้าของร้านสั่งเท่านั้น (ตรวจโดเมน ลายเซ็น หรือ SHA-256 ตามที่ตั้งไว้) โปรแกรมเหล่านี้ไม่อยู่ในไฟล์ release ร้านต้องยอมรับเงื่อนไขของแต่ละรายเอง
CCU's AI helper ("OSYNC apps") downloads these from the developer's official site or GitHub only when the shop owner asks (checking the host, signature or SHA-256 as configured). They are not in the release files. Each shop accepts their terms itself.

| โปรแกรม / Program | สัญญาอนุญาต / License |
|---|---|
| Sunshine (LizardByte) และ fork ของร้าน / and the shop's fork | GPL-3.0 |
| DepotDownloader (SteamRE) ใช้ในหน้าขอเกม Steam / used by Steam game requests | GPL-2.0 |
| aria2 | GPL-2.0 |
| Virtual Display Driver (VirtualDrivers) | MIT |
| Node.js, Python | MIT, PSF License |
| ReShade (crosire) · reshade-shaders | ของผู้พัฒนา / proprietary · BSD-3-Clause |
| VB-CABLE (VB-Audio) | Donationware ตามเงื่อนไขผู้ผลิต / per vendor terms |
| WO Mic, Parsec, StarDesk, Medal, FACEIT AC | ตามเงื่อนไขของผู้ผลิตแต่ละราย / per vendor terms |
| WinRAR | โปรแกรมเสียเงิน (มีช่วงทดลองใช้) ไม่มีไฟล์ไลเซนส์ให้ / paid software, no license key included |
| Microsoft Edge WebView2 Runtime | ตามเงื่อนไขของ Microsoft / Microsoft terms |
| ไดรเวอร์การ์ดจอ NVIDIA / AMD / Intel, NVIDIA App, AMD Software | ตามเงื่อนไขของผู้ผลิต / vendor license terms |

ไดรเวอร์ที่ร้านแชร์กันใน "คลังไดรเวอร์รวม" เป็นไฟล์ต้นฉบับที่ผู้ผลิตเซ็นไว้ และยังอยู่ภายใต้เงื่อนไขของผู้ผลิต
Drivers shops share in the "shared driver library" are the vendor's signed original files and stay under the vendor's terms.

## 7. ซอฟต์แวร์ที่โปรแกรมทำงานด้วย แต่ไม่ได้แจก / Software the program works with but does not ship

- **SP30 / LW diskless** ซอฟต์แวร์ diskless ของผู้ผลิต ร้านต้องมีใบอนุญาตของตัวเอง CCU Manager ไม่มีส่วนเกี่ยวข้องกับผู้ผลิต / the vendor's diskless software; each shop needs its own license. CCU Manager is not affiliated with the vendor.
- **Windows, Steam, Battle.net** และ launcher อื่น ๆ / and other launchers: ตามเงื่อนไขของเจ้าของแต่ละราย / under their owners' terms.
- **macOS** (ฟังก์ชันทดลอง): ไม่มีไฟล์ของ Apple แจกในโปรแกรม ร้านต้องตรวจเงื่อนไขสิทธิ์การใช้งานของ Apple เอง / experimental feature: no Apple files are distributed; shops must check Apple's license terms themselves.

---

ถ้าพบว่ารายการนี้ขาดหรือผิด แจ้งได้ที่ [GitHub Issues](https://github.com/fbpinote-svg/ccu-manager-releases/issues)
If you find something missing or wrong here, please report it through [GitHub Issues](https://github.com/fbpinote-svg/ccu-manager-releases/issues).
