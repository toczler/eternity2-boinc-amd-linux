# Eternity II (BOINC): GPU-Aufgaben unter Linux mit AMD-Karte und Mesa

*English: [README.md](README.md)*

Die GPU-Aufgaben von [Eternity II](https://boinc.eternityathome.org/eternity/) brechen unter Linux nach bis zu zwei Minuten ab, wenn nur das OpenCL von Mesa (Rusticl) installiert ist:

```
bwgpu: GPU 0 does not exist; this runtime has 0 (no substitution)
```

**Ursache:** Die App akzeptiert nur AMDs eigenes OpenCL aus ROCm („AMD Accelerated Parallel Processing“).

**Lösung:** AMDs OpenCL nur für den BOINC-Dienst einrichten, der Rest des Systems bleibt bei Mesa.

1. [config/get-rocm-opencl.sh](config/get-rocm-opencl.sh) lädt fünf AMD-Pakete (für Ubuntu 24.04, etwa 60 MB), prüft die Prüfsummen und entpackt sie.
2. Nach `/opt/rocm-7.2.3` kopieren und den Treiberordner `/etc/boinc-client/opencl-vendors` anlegen.
3. Prüfen, ob der Benutzer `boinc` die Karte sieht. Er muss in der Gruppe `render` sein.
4. Mit [config/40-amd-opencl.conf](config/40-amd-opencl.conf) den Dienst umstellen und BOINC neu starten.

Ergebnis auf einer RX 9060 XT: Die erste GPU-Aufgabe lief danach in 79 Minuten durch (Exit 0, gemeldet).

Die Umstellung gilt für die OpenCL-Aufgaben aller BOINC-Projekte. Alle Befehle stehen in der [englischen README](README.md).

Inoffizielle Anleitung, nicht verbunden mit Eternity II, BOINC oder AMD. Von **Toczler**, mit KI-Unterstützung (Claude). Lizenz: [MIT](LICENSE) (gilt nur für die Dateien in diesem Repo).
