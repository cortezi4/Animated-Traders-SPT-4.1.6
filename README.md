# Animated Traders — SPT 4.1.6

**[Скачать готовый ZIP / Download](https://github.com/cortezi4/Animated-Traders-SPT-4.1.6/releases/latest/download/Animated-Traders-SPT-4.1.6.zip)**

Неофициальная адаптация для **SPT 4.1.6 / EFT 0.16.9.5.40743**. EXE и сборка не нужны.

## Установка

1. Закрой игру и сервер. Сохрани старые файлы мода отдельно; не оставляй включёнными две копии.
2. Сначала установи полный оригинальный Animated Traders 1.0.1 из https://github.com/bmpq/spt-tradermod/releases/tag/v1.0.1 — папка BepInEx/plugins/tarkin/bundles с ресурсами обязательна. Затем скопируй поверх две DLL из этого патча. Без оригинальных ресурсов торговцы не появятся.
3. Скачай ZIP выше, распакуй и скопируй папки из него в корень SPT, где лежит EscapeFromTarkov.exe. Объедини папки; не удаляй существующие папки игры.
4. Проверь пути относительно корня игры:

```text
BepInEx/plugins/tarkin/tradermod.eft.dll
BepInEx/plugins/tarkin/tradermod.shared.dll
```

5. Запускай SPT обычным способом.

## Проверка и откат

Проверено локально: окно торговца отображается. Это патч совместимости; ресурсы оригинала не включены.

Откат: Верни обе прежние DLL из резервной копии.

## Авторство

Оригинал: **tarkin / bmpq** — [исходный проект](https://github.com/bmpq/spt-tradermod). Порт совместимости: **cortezi4**. Исходные авторы сохранены; это не официальный релиз автора оригинала. [MIT](LICENSE).

## English

Unofficial SPT 4.1.6 / EFT 0.16.9.5.40743 compatibility port. Close client and server, back up old mod files, extract the release ZIP into the SPT game root (next to EscapeFromTarkov.exe), and merge folders. Exact destinations are listed above. No installer or SDK required. Requires the full original Animated Traders 1.0.1 assets first. This download only replaces its two DLLs; it does not include bundles. Original author(s): tarkin / bmpq. Port by cortezi4.
