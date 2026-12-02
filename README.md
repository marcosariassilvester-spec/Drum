app/src/main/
├── java/com/example/drumar/
│   ├── MainActivity.kt           cámara (CameraX) + permisos + conexión
│   ├── HandLandmarkerHelper.kt   frame → 21 puntos por mano (MediaPipe)
│   ├── DrumOverlayView.kt        pads, detección de golpe, dibujo
│   └── DrumSounds.kt             SoundPool, un sample por pad
└── assets/
    ├── hand_landmarker.task      modelo (lo descargás vos, ver paso 3)
    └── sounds/*.wav              7 samples sintéticos (cambiables)
