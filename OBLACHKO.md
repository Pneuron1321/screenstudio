# Облачко — карикатура в облачке над Плюсом (задание для Claude Code, 08.12.26)

Откуда: голосовой звонок Александра с Claude 08.12 ночью. Сверено с кодом quest-claude 020ae08 (мост 2.8.28 ждёт «одобряю»).
Метки: **[код]** — прочитано в коде, файл:строка; **[прогнал]** — запущено 08.12 и работает; **[решено]** — его «да» в звонке;
**[предлагаю]** — не решено; **[открыто]** — спросить его.

Правила (из CLAUDE.md): сборка — только по «одобряю»; проба — под флагом, по умолчанию выкл; «ГЛАВНОЕ» — каждую кнопку и
команду прогнать, в конце список «что проверил, как, что нашёл, что осталось»; строки — целиком, каждая отдельным блоком.
Новое решение, имя или число, которого здесь нет, — сразу в «Журнал» внизу. Функция новая, поэтому сначала шаг 0: проба
15 минут, без кода моста. Облачко упало — эфир идёт как раньше.

## 1. Идея

1. Плюс в углу уже приседает, моргает, улыбается; когда говорит соведущая, он молчит и смотрит вверх на облачко. [код]
2. Новое: в облачке — говорящий персонаж, губы двигаются под текст из журналов. [решено]
3. Персонаж смотрит через камеру на Александра и копирует его лицо утрированно, примерно ×2, как карикатура. Его слова:
   «если неявно — непонятно, смешно или нет». [решено]
4. Токены Claude облачко не тратит: лицо считается на месте, текст берётся из готовых журналов. [предлагаю]

## 2. Что уже есть [код]

- Состояния Плюса — `Nalozhenie.sostoyanie()` (Nalozhenie.kt:458–474): govorit, slushaet, dumaet, spit, obychno, ved.
- `ved` — пока звучит соведущая: `/say?kto=ved` → `Hub.ktoGovorit` (FrameServer.kt:698). Над головой
  `VizorPlashki.znakVedushchey()` (VizorPlashki.kt:206–224): облачко 64×34 точки (1080p), жёлтое с чёрным, внутри 5 полосок
  волны её голоса. В коде: «Её знак — своё лицо другого персонажа». В ухо — без знака.
- Слой "pl" в состоянии ved перерисовывается раз в 100 мс (Nalozhenie.kt:268); рисование — Canvas, композит — Razvilka (GLES20).
- Мимика: `morgaet`, `ulybka`, присед `prisedKadr` (Nalozhenie.kt:263), plus-prised-1…4.png. Лицо «зверь» — `ZverLico`
  (zver-lico.png + челюсть zver-chelyust.png). Губы в govorit — по времени, не по звуку (ZverLico.kt:90).
- Нагрузка: `Hub.dispetcher.igre` («тесно игре» — мост сбрасывает своё), `Hub.teplo`, `razvilka.ekranFps` (Nalozhenie.kt:240, 251).
- Камера — айфон через Moblin или Larix по RTMP (KameraStranica.kt). Своей страницы с JS на айфоне нет.
  Кадра камеры отдельно мост не отдаёт: `/frame.jpg` — вид шлема, `/snimok` — кадр эфира целиком, `/kamera/klip` — MP4.
- Журналы текста в шлеме: слова Александра — `/root/.ushi/zhurnal/ДАТА.log` (ushi:3294) и `/tmp/ushi.log`; последний ответ
  Плюса — `/tmp/golos.posl` (golos:210); речь соведущей — `/tmp/vedushchiy-rech.log` (vedushchiy:78).
- Скрипты шлема и мост — на одном Quest, связь по localhost:8766 (FrameServer).
- Зависимости моста: vosk-android, jna, concentus. MediaPipe и 3D-движка нет.

## 3. Что в звонке было сказано по памяти и не совпало с кодом

| В звонке | По коду |
|---|---|
| Веб-страница с VRM-аватаром, студия на айфоне | Эфир собирает мост на Quest: Kotlin, Canvas, GLES20 |
| Сервер в Termux шлёт строки по WebSocket через туннель с QR | Шлем и мост на одном Quest: HTTP localhost:8766, туннель не нужен |
| Аватар через камеру видит лицо | Камера — айфон по RTMP; в эфире Александр обычно в шлеме, глаза закрыты |

Итог: базовый путь — 2D, тем же рисованием, что Плюс и зверь. 3D VRM — запасной (раздел 8). [предлагаю]

## 4. Шаг 0 — проба: видно ли лицо в шлеме (15 мин, без кода моста)

Зачем: если MediaPipe не находит лицо в шлеме, мимика с камеры не заработает — строить её нельзя.

1. Попроси у Александра клип 10–20 с с той же камеры, где он в шлеме говорит и улыбается (например, `/kamera/klip` → «Фильмы/Plus»).
2. Сохрани скрипт ниже как `lico-proba.py` в папку пробы.
3. Команды:

```
mkdir -p oblachko-proba && cd oblachko-proba
```
```
python3 -m venv venv && ./venv/bin/pip install -q mediapipe
```
```
curl -sSL -o face_landmarker.task https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
```
```
./venv/bin/python lico-proba.py КЛИП.mp4 0.3
```

Порог 0.3 ниже обычного 0.5 — чтобы дать шанс лицу в шлеме. Решение [предлагаю]: лицо в ≥80 % кадров и jawOpen доходит
до 0,3, когда он говорит → мимика с камеры (шаг 4а); иначе → без камеры (шаг 4б). Числа сказать Александру.

[прогнал 08.12, python 3.13: mediapipe 1.3.0 ставится, модель качается (3 758 596 байт), скрипт отрабатывает и кадр, и клип;
на пустом кадре — «лицо не найдено». Лица в шлеме у меня не было — это и есть проба.]

```python
#!/usr/bin/env python3
# Проба (шаг 0 «Облачка»): видит ли MediaPipe лицо на кадре или клипе камеры. Ничего не меняет.
# python3 lico-proba.py КАДР.jpg|КЛИП.mp4 [ПОРОГ=0.5]   (рядом должен лежать face_landmarker.task)
import sys
import mediapipe as mp
from mediapipe.tasks.python import BaseOptions
from mediapipe.tasks.python import vision

put = sys.argv[1]
porog = float(sys.argv[2]) if len(sys.argv) > 2 else 0.5
KLYUCHI = ['jawOpen', 'mouthSmileLeft', 'mouthSmileRight', 'browInnerUp', 'browDownLeft', 'eyeBlinkLeft', 'eyeBlinkRight']
video = put.lower().endswith(('.mp4', '.mov', '.mkv'))
opts = vision.FaceLandmarkerOptions(
    base_options=BaseOptions(model_asset_path='face_landmarker.task'),
    running_mode=vision.RunningMode.VIDEO if video else vision.RunningMode.IMAGE,
    num_faces=1, output_face_blendshapes=True,
    min_face_detection_confidence=porog, min_face_presence_confidence=porog)
lm = vision.FaceLandmarker.create_from_options(opts)


def chisla(r):
    if not r.face_blendshapes:
        return None
    d = {c.category_name: c.score for c in r.face_blendshapes[0]}
    return {k: round(d.get(k, 0.0), 2) for k in KLYUCHI}


if not video:
    print(chisla(lm.detect(mp.Image.create_from_file(put))) or 'лицо не найдено')
else:
    import cv2
    cap = cv2.VideoCapture(put)
    fps = cap.get(cv2.CAP_PROP_FPS) or 30
    shag = max(1, int(fps / 2))          # 2 кадра в секунду
    i = vsego = est = 0
    maks = {}
    while True:
        ok, kadr = cap.read()
        if not ok:
            break
        if i % shag == 0:
            vsego += 1
            img = mp.Image(image_format=mp.ImageFormat.SRGB, data=cv2.cvtColor(kadr, cv2.COLOR_BGR2RGB))
            ch = chisla(lm.detect_for_video(img, int(i * 1000 / fps)))
            if ch:
                est += 1
                for k, v in ch.items():
                    maks[k] = max(maks.get(k, 0.0), v)
        i += 1
    print(f'кадров проверено {vsego}, лицо найдено в {est} ({100 * est // max(vsego, 1)} %)')
    print('максимумы:', maks)
```

## 5. Шаги (каждый — под флагом, по умолчанию выкл; после каждого — список «ГЛАВНОЕ»)

1. **Ответы Александра** на раздел 7 — до кода шагов 2–6.
2. **Макет на стенде** (`quest-bridge/proba-maket/zapusk.sh`): облачко крупнее, внутри 2D-лицо-заглушка; 2–3 размера и места
   картинками — выбирает он. Готово: картинки для `vid plus pn|ln|pv|lv`, лица plus и zver, с субтитрами и чатом; флаг выкл —
   облачко как сейчас.
3. **Карикатура 2D** рядом с `znakVedushchey`: ручки рот, улыбка, брови, моргание, наклон головы. Губы — пока по времени,
   как ZverLico.kt:90. Готово: стенд `quest-bridge/proba-stol/sobrat.sh` зелёный (старые тесты + новые), картинка каждого состояния.
4. **Числа лица** — по итогу шага 0. [предлагаю]
   - 4а, с камерой: кадр камеры уменьшить до ~256 точек, 5 раз в секунду, только пока облачко открыто и не «тесно игре».
     Где считать: MediaPipe для Android в мосту, или новый `/kamera/kadr.jpg` + Python в шлеме. Оба — правка моста, значит сборка.
   - 4б, без камеры: рот — по уровню его голоса; глаза вверх и покачивание — заготовкой, как у Плюса в ved.
   - Утрирование в обоих: кнопка «ноль лица» (запомнить его спокойное лицо) → сгладить → ×K (1, 2, 3; по умолчанию 2) →
     обрезать 0…1. Моргание и взгляд не умножать. Лево и право — зеркально.
5. **Текст и голос** — по ответам раздела 7.
6. **Кнопки и команды** (имена рабочие): в панели «ОБЛАЧКО» (выкл → волна → карикатура), «НОЛЬ ЛИЦА», «×1/×2/×3»; HTTP
   `/efir/oblachko?v=vykl|volna|karikatura&k=2`; команда шлема `vid oblachko vykl|volna|karikatura`; голосом — последним.
   Каждую — прогнать скриптом, плюс сочетания: облачко + говорит соведущая + говорит Плюс + «тесно игре» + перезапуск моста.
7. **Замер нагрузки:** 20 минут эфира с игрой — ekranFps, drops, Hub.teplo до и после.
8. **Сборка** — только по его «одобряю» (навык zerkalo).

## 6. Швы и цены

- **Лицо в шлеме.** Камера видит рот и подбородок, глаза закрыты — детектор может не найти лицо. Обход — шаг 4б. Цена:
  карикатура повторяет голос, а не лицо.
- **Кадр камеры только в мосту.** Айфон шлёт RTMP из Moblin, своей страницы нет. Цена 4а: сборка, нагрузка на Quest,
  размер APK (Android-пакет MediaPipe — размер отсюда не проверен).
- **Облачко 64×34 точки** — карикатура там не читается. Цена крупного: место у Плюса, чата, субтитров (Razmetka).
- **Облачко — знак соведущей.** Карикатура вместо волны — зрители перестанут видеть, что говорит она.
- **Губы сейчас по времени**, не по звуку. По громкости — нужен уровень голоса в мосту; где идёт звук golos — проверить.
- **Голос карикатуры поверх соведущей.** Облачко открыто, пока она говорит, — вслух будет перекрывать её.
- **×2 удваивает и дрожь.** Сначала сгладить, потом умножать; без «ноля лица» выйдет вечная ухмылка.
- **3D.** В мосту нет 3D-движка. Цена: новый движок (размер, GPU, время) или рендер снаружи и ещё один видеопоток.

## 7. Открытые вопросы — решает Александр [открыто]

1. Кто в облачке: твоя карикатура (как в звонке) или лицо соведущей? Если карикатура — вместо волны, рядом с волной или
   во втором облачке?
2. Чьи слова: твои (журнал ушей), ответы Плюса или речь соведущей?
3. Вслух или молча? Варианты: молча — губы двигаются, слова текстом в облачке, как мысль в комиксе; вслух — после того,
   как она договорит; тихо под ней.
4. Вид: 2D, как Плюс и зверь (дёшево), или 3D VRM (дорого, раздел 8)?
5. Размер и место облачка — выбрать по картинкам шага 2.

## 8. Запасной путь: 3D VRM [прогнал]

- Пробная модель `VRM1_Constraint_Twist_Sample.vrm` из pixiv/three-vrm: 10 776 032 байт, VRM 1.0, автор pixiv Inc.
  Лицензия VRM Public License 1.0 (из меты модели): аватар — всем, коммерция — да, распространять и менять — да, указывать
  автора — не нужно; антисоциальное и ненависть — нет. 18 выражений: aa ih ou ee oh, happy angry sad relaxed surprised neutral,
  blink blinkLeft blinkRight, lookUp lookDown lookLeft lookRight.

```
curl -sSL -o VRM1_Constraint_Twist_Sample.vrm https://raw.githubusercontent.com/pixiv/three-vrm/6282b176be7b1b7219c6567474dcac420915ecf8/packages/three-vrm/examples/models/VRM1_Constraint_Twist_Sample.vrm
```

- Веб-библиотеки (npm, 08.12): three 0.187.0; @pixiv/three-vrm 3.6.1 (нужен three ≥ 0.137); @mediapipe/tasks-vision 1.3.0
  (wasm 14,9 МБ).
- Модель чужая — свою делать потом (VRoid Studio — Windows или Mac).

## 9. MediaPipe — сверено 08.12 [прогнал]

- 52 числа лица (названия из wasm tasks-vision 1.3.0): `_neutral browDownLeft browDownRight browInnerUp browOuterUpLeft
  browOuterUpRight cheekPuff cheekSquintLeft cheekSquintRight eyeBlinkLeft eyeBlinkRight eyeLookDownLeft eyeLookDownRight
  eyeLookInLeft eyeLookInRight eyeLookOutLeft eyeLookOutRight eyeLookUpLeft eyeLookUpRight eyeSquintLeft eyeSquintRight
  eyeWideLeft eyeWideRight jawForward jawLeft jawOpen jawRight mouthClose mouthDimpleLeft mouthDimpleRight mouthFrownLeft
  mouthFrownRight mouthFunnel mouthLeft mouthLowerDownLeft mouthLowerDownRight mouthPressLeft mouthPressRight mouthPucker
  mouthRight mouthRollLower mouthRollUpper mouthShrugLower mouthShrugUpper mouthSmileLeft mouthSmileRight mouthStretchLeft
  mouthStretchRight mouthUpperUpLeft mouthUpperUpRight noseSneerLeft noseSneerRight`
- Python: в результате `face_landmarks`, `face_blendshapes`, `facial_transformation_matrixes`; у числа — `category_name`, `score`.
- Android-пакет `com.google.mediapipe:tasks-vision` — версия и размер отсюда не проверены.
- Ручки 2D [предлагаю]: рот ← jawOpen; улыбка ← (mouthSmileLeft + mouthSmileRight) / 2; грусть ← mouthFrown;
  брови ← browInnerUp − browDown; моргание ← eyeBlink (без ×K).

## 10. Рельсорез — чем это притворится сделанным

1. Мимика работает на видео без шлема, а в эфире он в шлеме — карикатура замерла. Защита: шаг 0 на его клипе.
2. На макете облачко красивое, а в эфире закрывает чат, субтитры или окно камеры. Защита: все виды на стенде.
3. Флаг выключен, а волна соведущей пропала. Защита: при выкл — картинка стенда как до правки.
4. ×2 без «ноля лица» — вечная ухмылка или прищур.
5. Через 20 минут Quest греется или падает FPS эфира. Защита: замер шага 7.
6. Губы шевелятся, когда должны молчать, или наоборот. Защита: тест каждого сочетания говорящих.
7. Лево и право перепутаны. Защита: проба «моргнул левым» на клипе.

## 11. Журнал решений

- 08.12, звонок: Плюс в углу; при ved — облачко; внутри — говорящий персонаж; губы под текст из журналов; мимика Александра
  через камеру, утрированно ×2. [решено]
- 08.12, звонок: файл положить в quest-claude, в отдельную ветку `oblachko`. [решено]
- 08.12, звонок: копию — по открытой ссылке, чтобы Termux забрал её curl'ом: репозиторий screenstudio, ветка `oblachko`,
  файл `OBLACHKO.md`. Секретов в файле нет. [решено]
- 08.12, сверка с кодом: эфир — мост на Quest; связь — localhost:8766; камера — айфон по RTMP; MediaPipe и 3D в мосту нет. [код]
- Дальше — дописывать сюда.
