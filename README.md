# TWRP для Galaxy Watch6 44mm (SM-R940 / fresh6bl)

Сборка TWRP через GitHub Actions (Пк нет)

- Официальная прошивка-источник: `R940XXS2CZF5` (OXM, Wear OS 16, июль 2026).
- Из стокового `recovery.img` взяты ядро, dtb, recovery_dtbo, модули ядра
  (`lib/modules`) и firmware (`vendor/firmware`).
- Дерево устройства: `device/samsung/fresh6bl` (на основе дерева
  AhmetTheDev0725, адаптировано под TWRP minimal manifest `twrp-12.1`).
- Workflow: `.github/workflows/build.yml` (`lunch twrp_fresh6bl-eng && mka recoveryimage`).
ДЕЛАЙТЕ НА СВОЙ СТРАХ И РИСК Я НЕ НЕСУ КИРПИЧИ
Результат сборки: `recovery.img` и `twrp-fresh6bl-odin.tar` (для Odin, слот AP).
Это вайбкод я пидор я ленивая жопа
