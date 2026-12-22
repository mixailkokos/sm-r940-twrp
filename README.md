# TWRP для Samsung Galaxy Watch6 44mm (SM-R940 / fresh6bl)

Неофициальная сборка Team Win Recovery Project (TWRP 12.1), скомпилированная через GitHub Actions.

## Информация о сборке
* **Устройство:** Samsung Galaxy Watch6 44mm Wi-Fi/BT (`SM-R940` / `fresh6bl`)
* **Прошивка-источник:** `R940XXS2CZF5` (OXM, Wear OS / Android 16, патч безопасности от июля 2026)
* **Компоненты:** Ядро, DTB, `recovery_dtbo`, модули ядра (`lib/modules`) и прошивка модулей (`vendor/firmware`) извлечены из стокового `recovery.img`.
* **Дерево устройства:** `device/samsung/fresh6bl` (основано на наработках AhmetTheDev0725 и адаптировано под минимальный манифест `twrp-12.1`).
* **Сборка:** `.github/workflows/build.yml` (`lunch twrp_fresh6bl-eng && mka recoveryimage`).

## Артефакты сборки
* `recovery.img` — образ раздела рекавери.
* `twrp-fresh6bl-odin.tar` — архив для прошивки через Odin / NetOdin / Brokkr (в слот **AP**).

## Дисклеймер
Все модификации устройства вы выполняете исключительно на свой страх и риск. Автор сборки не несет ответственности за выход часов из строя, потерю данных или срабатывание счетчика Knox.
