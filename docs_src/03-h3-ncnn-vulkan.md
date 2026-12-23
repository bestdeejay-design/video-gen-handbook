# h3-ncnn-vulkan (MiniMax H3) — разбор и практика

> [nihui/h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan) (код Apache-2.0)
> + веса [nihui-szyl/h3-ncnn](https://huggingface.co/nihui-szyl/h3-ncnn)
> (MiniMax H3 Community License — **для коммерческого использования читать условия**).
> Инференс на Vulkan: любой GPU (NVIDIA/AMD/Intel/Apple), без CUDA/PyTorch/Python/FFmpeg.

> ⚠️ **СТАТУС НА P40 (23.12): НЕ ЗАВЕДЁН, НЕ ТРАТИТЬ ВРЕМЯ.** Два апстрим-бага:
> issue #33 (формат весов на HF ≠ релиз 20261222, «unsupported H3 weight storage tag»)
> и issue #35 (Pascal не умеет bf16-storage; fp32/int8 весов нет). Веса скачаны и
> верифицированы — ждём апстрим-фикс или fp32/int8 релиз. Рабочий путь видео на P40 —
> **Wan 2.1 + VACE через sd-cli**, см. [06-wan21-vace.md](06-wan21-vace.md).



## Что умеет

- **T2VA** — текст → видео **со стерео-аудио** (звук генерируется одновременно).
- **FL2VA** — первый/последний кадр + текст; промежуточные ключевые кадры = склейка
  длинного видео из сегментов силами модели.
- **Ref2VA** — до 9 картинок, 3 видео, 3 аудио как референсы (`<Picture 1>`, `<Video 1>`, `<Audio 1>` в промпте по порядку).

Веса: ~128 ГБ T2VA, полный комплект ~206 ГБ; весы стримятся с диска
(`H3_WEIGHT_TMPDIR` — держать на разделе с запасом).

## Ключевые флаги CLI

| Флаг | Что делает |
|---|---|
| `-p TEXT` | промпт (на сегмент в FL2VA) |
| `-o PATH` | выход: `.webm` (VP9+Opus) или `.mkv` (lossless VP9 4:4:4 + FP32 PCM) |
| `-i PATH` | ключевой кадр / референс (повторяемый) |
| `-s W,H` | размер, кратно 32 |
| `-f N` | кадры @ 24 fps; VAE округляет до **17·n+5**; 22–345/сегмент (дефолт 124 ≈ 5 с) |
| `-l N` | точки шедулера (дефолт 50 → 49 forwards) |
| `-r N` | **seed** (дефолт 42) |
| `-t TYPE` | `t2va` / `fl2va` / `ref2va` |
| `--last-image` | финальный кадр FL2VA |
| `--reference-video/audio` | референсы Ref2VA |
| `--lora PATH` / `--lora-scale` | LoRA-адаптеры (повторяемые) |
| `--rough-mode 0..3` | 0 = точно; 1–3 = кэш/заморозка ради скорости |
| `--estimate-memory` | сухой расчёт RAM/VRAM без загрузки весов |
| `--ram-budget` / `--vram-budget MiB` | лимиты (0 = авто) |

Negative prompt **нет** — вся выразительность через позитивный промпт.

## Структура промпта под H3

Модель обучена на **long-form structured** промптах. Шаблон:

```
integrated_multimodal_description: <одним абзацем, что в кадре и как звучит>
overall_soundscape: <звуковая среда: помещение, фон, амбиент>
subject_definitions: <субъекты, дословно одинаково между сегментами>
detailed_description: <раскадровка; тайминг — "at 00:04.000">
```

- Речь — в разметке `<d>[Chinese] текст</d>` (язык в скобках).
- Звук описывать словами в `overall_soundscape` / `non_diegetic_music`.

## Пресеты

| Пресет | Хвост команды | Назначение |
|---|---|---|
| **draft** | `-s 512,320 -f 56 -l 29 --lora pi-H3-2step --lora-scale 1` | разведка, быстро |
| **card** | `-s 640,352 -f 124 -l 50` | дефолт (VRAM ~1.3 ГБ) |
| **poster** | `-s 832,480 -f 124 -l 50` | выше качество (VRAM ~3 ГБ) |
| **fl** | `-t fl2va -i first.png -i last.png …` | управляемый переход — основной рабочий режим |

Ориентир скорости: 832×480/124f/50 шагов ≈ 40 s/it на RTX 3060-классе — полный
клип считается часами. Поэтому итерации — только draft (few-step LoRA вроде
`pi-H3`, `Larry H3 Turbo`, `Pika Flex`), полный рендер — финал. Имена файлов
LoRA не переименовывать — по ним авто-подбираются пресеты.

VRAM-ориентиры (T2VA, rough-mode 0): 640×352/56f ≈ 1.3 ГБ · 1024×1024/124f ≈ 5 ГБ ·
1280×736/243f ≈ 8.3 ГБ · 1920×1088 ≈ 17 ГБ.

## Грабли

- Гибридные/серверные GPU без дисплея: Vulkan ICD может не подняться на headless — первым делом `vulkaninfo --summary`.
- `--rough-mode 1/2` ускоряет, но может менять движение/звук — draft только; финал всегда `0`.
- Turbo-LoRA + `--rough-mode` вместе не смешивать без проверки качества.
- Финальную генерацию тем же seed прогнать дважды → должно совпасть (проверка детерминизма).

## Примеры

```bash
# Text → видео+аудио
h3-ncnn-vulkan -p "A red ceramic teapot slowly rotates..." -s 384,256 -f 56 -o teapot.webm

# Первый/последний кадр
h3-ncnn-vulkan -t fl2va -i first.png -i last.png -p "..." -s 640,352 -f 124 -o keyframes.webm

# Длинное видео из цепочки ключевых кадров (по -f и -p на сегмент)
h3-ncnn-vulkan -t fl2va -i A.png -i B.png -i C.png -i D.png \
  -f 73 -f 90 -f 107 -p "..." -p "..." -p "..." -o joined.webm

# Фиксация seed + бюджета памяти
h3-ncnn-vulkan -s 640,352 -f 124 -l 50 -r 2026 --ram-budget 16384 --vram-budget 8192 \
  -p "..." -o out.webm
```
