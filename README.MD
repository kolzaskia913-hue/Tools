<!DOCTYPE html>
<html lang="id" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>WigCet AI</title>
<meta name="claude:search" content="WigCet AI adalah website chat AI hitam putih dengan latar animasi blackhole, bintang kecil, atau jaringan AI. Halaman landing, login Google dan Apple, riwayat chat, pilihan model Deep, Flash, Instant, proyek, Thinking, Deep search, kamera, dan unggah foto atau dokumen. Pengguna memasukkan Gemini API key sendiri. Logo pixel 8-bit dan ikon 2D.">
<style>
:root{--bg:#000;--panel:rgba(12,12,12,.78);--panel2:rgba(36,36,36,.88);--solid:#101010;--line:rgba(255,255,255,.18);--txt:#f2f2f2;--mut:#9a9a9a;--acc:#fff;--accT:#000;--accS:#6b6b6b;--ub:#fff;--ubt:#000;--hdr:rgba(0,0,0,.62);--ts:0 1px 14px #000;--danger:#ff6b8a;--r:14px;
 --lg1:#f4f4f4;--lg2:#cfcfcf;--lg3:#8d8d8d;--lgw:#000}
[data-theme=light]{--bg:#fff;--panel:rgba(255,255,255,.82);--panel2:rgba(236,236,236,.92);--solid:#fff;--line:rgba(0,0,0,.18);--txt:#0d0d0d;--mut:#666;--acc:#111;--accT:#fff;--accS:#888;--ub:#111;--ubt:#fff;--hdr:rgba(255,255,255,.7);--ts:none;
 --lg1:#3a3a3a;--lg2:#1e1e1e;--lg3:#0a0a0a;--lgw:#fff}
*{box-sizing:border-box;margin:0}
html,body{height:100%}
body{background:var(--bg);color:var(--txt);font:15px/1.55 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;-webkit-font-smoothing:antialiased}
canvas#bg{position:fixed;inset:0;width:100vw;height:100vh;z-index:0;display:block}
button{font:inherit;color:inherit;background:none;border:0;cursor:pointer;-webkit-user-select:none;user-select:none}
input,textarea{font:inherit;color:inherit}
[hidden]{display:none!important}
.ico{width:20px;height:20px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;flex:none}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:11px 18px;border-radius:12px;font-weight:600;border:2px solid var(--line);background:var(--panel2);transition:transform .1s;text-decoration:none;color:var(--txt)}
.btn:active{transform:translateY(2px)}
.btn.pri{background:var(--acc);color:var(--accT);border-color:var(--acc);box-shadow:0 4px 0 var(--accS)}
.btn.pri:active{box-shadow:0 1px 0 var(--accS);transform:translateY(3px)}
.btn.dng{border-color:var(--danger);color:var(--danger)}
.icb{width:40px;height:40px;border-radius:12px;display:inline-grid;place-items:center;background:var(--panel2);border:2px solid var(--line);flex:none}
.icb:active{transform:translateY(1px)}
#sheetOv{position:fixed;inset:0;background:#0009;z-index:69;animation:fade .15s}
@keyframes fade{from{opacity:0}}
.pop{position:fixed;left:0;right:0;bottom:0;margin:0 auto;z-index:70;width:100%;max-width:560px;max-height:80vh;max-height:80dvh;overflow-y:auto;overscroll-behavior:contain;background:var(--solid);border:2px solid var(--line);border-bottom:0;border-radius:22px 22px 0 0;padding:4px 10px calc(20px + env(safe-area-inset-bottom));animation:sheetup .2s ease-out;font-size:15px}
@keyframes sheetup{from{transform:translateY(40px);opacity:0}}
