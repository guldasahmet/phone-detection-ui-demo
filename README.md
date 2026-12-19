# Phone Detection • Camera UI

A desktop interface for detecting and tracking mobile phones in live camera feeds and recorded video on Raspberry Pi 5 and Hailo-8.

<p align="center">
  <img src="docs/assets/cover.jpg" width="780" alt="An illustrated camera bench with a phone inside a detection box">
  <br><sub>AI-generated cover illustration</sub>
</p>

## Interface behavior

The display marks each confirmed phone and highlights one active device. When several phones are visible, the highlighted device keeps its identity while it remains in view. If it leaves the frame, the interface selects the confirmed phone closest to the center.

| Input | What the interface shows |
| --- | --- |
| Live camera | A preview with phone detections and a center reference |
| Recorded video | Repeatable playback for comparing detection behavior |
| Multiple phones | Individual boxes and a distinct indicator for the active phone |

The confidence threshold can be adjusted from the interface. The cover is a concept illustration. It does not represent a measured result or a screenshot of the application.

---

[Ahmet Güldaş](https://github.com/guldasahmet) · Public demonstration only. Source code, model files and firmware remain private.
