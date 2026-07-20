# surface-info - Hardware Reporter 🐐

Sammelt alle relevanten Kamera-Informationen von Surface Geräten.
Nützlich wenn die Kameras nicht funktionieren oder ein unbekanntes 
Gerät unterstützt werden soll.

## Was wird gesammelt?

- System: Gerät, Kernel, Distro, CPU, GPU
- Kameras: cam --list, v4l2 Devices, Media Controller
- Kernel Module: ipu3, v4l2loopback, dw9719, int3472, OV Sensoren
- dmesg: Alle kamera-relevanten Meldungen und Fehler
- GStreamer Version und Plugins
- surface-pro5-just-works Status

## Verwendung

```bash
git clone https://github.com/EberhartLeberhart/surface-info.git
cd surface-info
chmod +x surface-info.sh
./surface-info.sh
```

Bericht anzeigen oder als GitHub Issue senden damit wir 
dein Gerät unterstützen können!

## Kein Datenschutzproblem

Nur Hardware- und Treiber-Informationen - keine persönlichen Daten.

⚠️ Bitte diesmal nicht wieder kaputtmachen. Danke. 🇩🇪
