# audioprocessing

Lern-Snippet zum Echtzeit-Audio-FFT. Stand 2019, nicht aktiv gepflegt.

## Was drin ist

`pyrecspecwaterfall.py` — ein einzelnes Python-Script von **Gerald Schuller
(November 2014)**, fremder Code, hier nur archiviert. Es:

1. Liest live vom Standard-Audio-Input (Mikro) via PyAudio,
   Mono, 32 kHz, 16-Bit, Block-Size 2048.
2. Berechnet pro Block die FFT-Magnitude (1024 Bins).
3. Stellt das Ergebnis als rollendes Wasserfall-Spektrogramm dar via OpenCV
   (`cv2.imshow`), Farb-Mapping über drei Kanäle (R = log-Magnitude,
   G = |1−2R|, B = 1−R).
4. Läuft bis `q` im Fenster gedrückt wird.

## Benutzung

```
pip install pyaudio numpy opencv-python
python pyrecspecwaterfall.py
```

Beim Start listet das Script alle Input-Devices auf (Index + Channels +
Sample-Rate). Falls das falsche Device benutzt wird, in Zeile 42
`input_device_index=<i>` setzen.

## Abhängigkeiten

- `pyaudio` (PortAudio-Wrapper — unter Windows ggf. via `pipwin install pyaudio`)
- `numpy`
- `opencv-python` (für `cv2.imshow`)

## Lizenz / Urheberschaft

Code stammt von Gerald Schuller, vermutlich aus einem
Audio-Processing-Lehrkontext. Keine Lizenz im Original-Header — vor
Weiterverwendung Quelle klären.
