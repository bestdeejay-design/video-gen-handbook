# Wan 2.1 + VACE через sd-cli — рабочий путь видео на P40

Проверено на практике 23.12 (первый рендер успешен). sd-cli (stable-diffusion.cpp)
умеет видео напрямую: `--mode vid_gen`. Модели — GGUF, ставятся рядом с image-моделями.

## Комплект (на B: ~/wan/)

| Файл | Размер | Источник |
|---|---|---|
| wan-t2v-1.3b-q5km.gguf | 1.09G | HF samuelchristlie/Wan2.1-T2V-1.3B-GGUF |
| umt5-q5km.gguf (text encoder) | 4.15G | HF city96/umt5-xxl-encoder-gguf |
| wan-vae.safetensors | 254M | HF Comfy-Org/Wan_2.1_ComfyUI_repackaged → split_files/vae |

## T2V — проверенная команда

```bash
cd ~/wan && sd-cli \
  --mode vid_gen \
  --diffusion-model wan-t2v-1.3b-q5km.gguf \
  --t5xxl umt5-q5km.gguf \
  --vae wan-vae.safetensors \
  -p "PROMPT" \
  --video-frames 33 -s 480,272 --steps 20 --cfg-scale 6 --flow-shift 5 \
  -o out.mp4
```

Замер на P40: **329 с** за 33 кадра (480×272, 20 шагов) — т.е. ~10 с/кадр,视频 5 с
(81 кадр) ≈ 13–15 мин. Реальные пресеты: draft `--video-frames 33 --steps 20`,
финал `--video-frames 81 --steps 25`.

## VACE — first/last-frame (наш основной режим)

- Модель: HF samuelchristlie/Wan2.1-VACE-1.3B-GGUF (энкодер/VAE те же).
- Флаги: `--control-video <папка кадров>` + `--vae-format wan`.
- Это ровно методология из [01-methodology.md](01-methodology.md): кадры-ключи
  фиксируют композицию, модель строит переход.

## Грабли (проверены на практике)

- **Выходной AVI с битым заголовком** (w=1, h=786432, total_frames=0): плееры
  ругаются, данные целые. Фикс: вытащить 00dc-чанки (MJPEG) и пересобрать mp4
  (на маке — через imageio; скрипт в LOVII workspace).
- Текст-энкодер = `--t5xxl`, **НЕ** `--clip` (с clip не стартует).
- Без `--mode vid_gen` Wan не стартует.
- `wget` на B — всегда с `--timeout=30 --tries=5 --continue`.

## Сравнение с h3 (MiniMax H3)

| | Wan 2.1 + VACE (sd-cli) | h3-ncnn-vulkan |
|---|---|---|
| P40 (Pascal) | ✅ работает, 329 с/33f | ❌ апстрим-баги #33/#35 |
| Звук | ❌ без аудио | ✅ видео+аудио (но недоступно) |
| FLF | ✅ VACE | ✅ FL2VA |
| Вес комплекта | ~5.5 ГБ | ~133 ГБ |
