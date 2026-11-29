# malmo (moto g85 5G) — base para el port de Moto Camera 5

Este repo se usó como **base** para el port de cámara del moto g85 5G (`malmo`, SM6375).
Rama `malmo` con lo que aplicamos encima:

- `F1.xml`: perfil GCam (BSG) adaptado, basado en los perfiles de este repo.
- El APK de Camera 5 recompilado para malmo (3 cámaras físicas / 4 tipos: principal, frontal, wide id `2` y macro sobre el
  mismo id `2`, firmado con la platform key del ROM) **no va en el repo** por tamaño (~260 MB):
  está como asset `MotCamera5-malmo.apk` en el release `malmo-v1` de
  `Pannacotta-coder/android_device_motorola_malmo`.

Cambios sobre el base:
- Cámara wide expuesta como id `2` vía `ro.camera.extra_id=2` (parche en `CameraManager`).
- Config de 3 cámaras físicas / 4 tipos (wide + macro en el id `2`) y firma de plataforma.
- Macro: segmento de flor con `MACRO_MODE_WITH_WIDE=1.515`; requiere el parche de
  `classes2.dex` (`Setting.getSupportedValues` y `CacheBehavior.getKey`) descrito en
  `device/motorola/malmo/camera5/MACRO-PATCH.md`.
- Perfil GCam ajustado para el sensor de malmo.
