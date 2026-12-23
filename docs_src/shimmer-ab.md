# Shimmer гл.1 — A/B прогон: z-image-turbo vs flux2-klein

23.12.2026. Все 12 кадров отрендерены **прямо на Tesla P40** (стенд B), одинаковые
промпты и seed'ы (2001–2006), 704×384, 8 шагов. В каждой серии `last3` — img2img
от `first3` той же модели (strength 0.45) для преемственности лица.

## Ряд A — z-image-turbo (фотореализм)

| Шот 1 | Шот 2 | Шот 3 |
|---|---|---|
| ![z first1](assets/shimmer-ab/z-first1.png) | ![z first2](assets/shimmer-ab/z-first2.png) | ![z first3](assets/shimmer-ab/z-first3.png) |
| ![z last1](assets/shimmer-ab/z-last1.png) | ![z last2](assets/shimmer-ab/z-last2.png) | ![z last3](assets/shimmer-ab/z-last3.png) |

## Ряд B — flux2-klein (атмосфера)

| Шот 1 | Шот 2 | Шот 3 |
|---|---|---|
| ![k first1](assets/shimmer-ab/k-first1.png) | ![k first2](assets/shimmer-ab/k-first2.png) | ![k first3](assets/shimmer-ab/k-first3.png) |
| ![k last1](assets/shimmer-ab/k-last1.png) | ![k last2](assets/shimmer-ab/k-last2.png) | ![k last3](assets/shimmer-ab/k-last3.png) |

## Наблюдения (промежуточные, до вердикта владельца)

- **z-image**: сильный фотореализм людей (Кай у камня, лицо героини), держит
  персонажа через img2img; пейзаж — ближе/приземленнее, утро менее «морозное».
- **klein**: сильнее атмосфера ландшафта — свет, небо, глубина, «киношная»
  постановка; люди — слабее по фактуре.
- **Преемственность лица** работает только через img2img от approved-кадра
  (ср. z-first3 → z-last3): отдельные генерации с похожими промптами дают
  разных людей.


## Итерация strength для last3

v1 (st=0.45): init-кадр задавил композицию — «последний» был почти копией
«первого». Урок: img2img low-strength сохраняет не только лицо, но и композицию.

v2 (st=0.65): композиция отпустила, настоящий крупный план. Платой стал дрейф
идентичности (z-image — девушка похожа, не идентична) и потеря люминесцентности
у klein (белые нити → обычные нити на брюнетке).

| z-image v2 | klein v2 |
|---|---|
| ![z v2](assets/shimmer-ab/z-last3-v2.png) | ![k v2](assets/shimmer-ab/k-last3-v2.png) |

Кандидат на следующий шаг: st=0.55 или кроп init-кадра по лицу (идентичность
максимальная, композиция свободная).

## MANIFEST

| Файл | Модель | Seed | Рендер | Вердикт |
|---|---|---|---|---|
| z-first1…z-last2 | z-image-turbo-Q8_0 | 2001–2004 | прямой P40 | на апрув |
| z-first3 | z-image-turbo-Q8_0 | 2005 | прямой P40 | approved владельцем |
| z-last3 | z-image-turbo-Q8_0 | 2005, i2i st=0.45 от z-first3 | прямой P40 | на апрув |
| k-first1…k-first3 | flux2-klein-4b-Q8_0 | 2001–2005 | прямой P40 | на апрув |
| k-last3 | flux2-klein-4b-Q8_0 | 2005, i2i st=0.45 от k-first3 | прямой P40 | superseded by v2 |
| z-last3-v2 | z-image-turbo-Q8_0 | 2005, i2i st=0.65 | прямой P40 | на апрув |
| k-last3-v2 | flux2-klein-4b-Q8_0 | 2005, i2i st=0.65 | прямой P40 | на апрув |

История версии v1: первые 4 кадра исходной серии были отрендерены cpu-фолбэком
media-bff, который **молча подменяет модель** (z-image → klein) — брак выявлен
по метаданным PNG (встроенный манифест sd-cli) и подтверждён владельцем.
Урок: для серий с единой стилистикой — прямой рендер с проверкой манифеста.
