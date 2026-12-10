# FlatOut: Head On (PSP) - HD texture pack for PPSSPP

**RU ниже.**

9 424 upscaled textures for **FlatOut: Head On (ULES00968, EU release)**. I couldn't find a ready-made HD pack
for this game, so I made one.

## Download
Go to **[Releases](../../releases/latest)** and download all three parts:
`FlatOut-Head-On-ULES00968-HD-part1.zip`, `part2.zip`, `part3.zip` (~2.5 GB in total).
GitHub limits a release file to 2 GB, so the pack is split. Each archive has the same `ULES00968` folder inside.

## Install
1. Extract all three archives into `PSP/TEXTURES/` of your PPSSPP memory stick
   (`Documents/PPSSPP/PSP/TEXTURES/` on Windows, `PSP/TEXTURES/` on Android).
   You should get a single `ULES00968` folder with 9 424 `.png` files and `textures.ini`.
2. In PPSSPP: Settings → Tools → Developer tools → **Replace textures** = on.
3. Restart the game: textures are loaded when a level starts.

## How it was made
- The textures were dumped with "Save new textures" while playing through the game on a phone, in four batches.
- Upscaled with Real-ESRGAN `realesrgan-x4plus` on RGB only. Alpha was processed separately, and the final scale is ×2.
- Bug fixed along the way: ground and road textures have alpha = 0 over their whole area. The game ignores it,
  but a naive resize wipes the colour under transparent pixels, so the ground turns black. Here colour and alpha
  are resized separately.

Made for a video about FlatOut: Head On on the AlexLabax channel: https://www.youtube.com/@alexlabax

Fan project. Not affiliated with Empire Interactive, Bugbear Entertainment or Six by Nine.
Game graphics © 2007 Empire Interactive Europe Ltd.

---

# FlatOut: Head On (PSP) - HD-пак текстур для PPSSPP

9 424 текстуры в HD для **FlatOut: Head On (ULES00968, европейская версия)**. Готового HD-пака для этой игры
я не нашел, поэтому сделал свой.

## Скачать
В разделе **[Releases](../../releases/latest)** скачайте все три части:
`FlatOut-Head-On-ULES00968-HD-part1.zip`, `part2.zip`, `part3.zip` (всего ~2,5 ГБ).
GitHub не дает выложить один файл больше 2 ГБ, поэтому пак разбит на три архива. В каждом лежит одна и та же папка `ULES00968`.

## Установка
1. Распакуйте все три архива в `PSP/TEXTURES/` PPSSPP (`Документы/PPSSPP/PSP/TEXTURES/` в Windows,
   `PSP/TEXTURES/` на Android). Должна получиться одна папка `ULES00968`: 9 424 файла `.png` и `textures.ini`.
2. В PPSSPP: Настройки → Инструменты → Инструменты разработчика → **Заменять текстуры** - вкл.
3. Перезапустите игру: текстуры подгружаются при запуске уровня.

## Как сделано
- Текстуры сохранялись через «Сохранять новые текстуры», пока я проходил игру на телефоне. Получилось четыре партии.
- Апскейл Real-ESRGAN `realesrgan-x4plus` только по цвету. Альфа обрабатывалась отдельно, итоговый масштаб ×2.
- Пойманный баг: у текстур земли и дороги альфа = 0 по всей площади. Игра ее не читает, но при обычном ресайзе
  цвет под прозрачными пикселями обнуляется, и земля становится черной. Поэтому цвет и альфа здесь уменьшаются порознь.

Сделано для ролика про FlatOut: Head On на канале AlexLabax: https://www.youtube.com/@alexlabax

Фанатский проект, не связан с Empire Interactive, Bugbear Entertainment и Six by Nine.
Графика игры © 2007 Empire Interactive Europe Ltd.
