# Qc.web

نظام ضبط الجودة — تطبيق واحد فيه الشكلين: «كيو ويب» الواسع و«سمارت كيو سي» على الموبايل.

Single self-contained HTML app. No build step, no server, no dependencies.
All records stay on the device; the app works offline after the first load.

Files:
- index.html — the whole app
- manifest.json — web app manifest (installable, standalone, RTL)
- sw.js — service worker for offline use
- icon-192.png, icon-512.png, icon-mask-512.png — app icons
