# Шот 1 — «Поющий камень»

Момент книги: рассвет у руин; Кай протискивается в щель и видит тёмный блеск — камень, который «ждал».

## Кадры (image-gen → media-bff)

- **first.png** — ext. руины на рассвете
  `{"type":"image","prompt":"static wide shot, weathered stone ruins half-buried in desert dunes at dawn, cold blue sand in shadow, first copper sunlight touching the broken wall tops, thin haze, cinematic 35mm, muted palette","model":"z-image-turbo","width":704,"height":384,"steps":8,"seed":2001}`
- **last.png** — int. Кай у камня
  `{"type":"image","prompt":"static medium shot inside a dark collapsed stone chamber, a boy of about twelve with sun-darkened skin and short black hair in a coarse woven shirt crouches beside a small dark elongated stone on the floor, the stone gleams faintly as if holding absorbed light, dense shadows, single shaft of dawn light from a crack, cinematic 35mm, muted palette","model":"z-image-turbo","width":704,"height":384,"steps":8,"seed":2002}`

## Промпт h3 (FL2VA)

```
integrated_multimodal_description: A quiet cinematic dawn scene in a desert of ancient ruins. A boy of about twelve, sun-darkened skin, short black hair, coarse woven shirt, squeezes through a narrow crack in a fallen wall into a dark stone chamber. Inside, dense shadow like deep water. He stops, sees a small dark elongated stone on the floor gleaming faintly, crouches beside it, hesitates, then slowly reaches out his trembling hand and touches the cold surface. At the moment of touch, all wind and sound cease; the silence becomes total and held, like a breath before sleep.

overall_soundscape: Cold pre-dawn desert quiet: faint dry wind over sand, distant single bird, sand grains ticking against stone. Inside the chamber, near-silence with a barely audible low hum from the stone. At the touch, every sound stops abruptly; a deep soft sub-bass swell rises like a slowed heartbeat, then dissolves into ringing stillness.

subject_definitions:
  kai: a boy of about twelve, sun-darkened skin, short black hair, wearing a coarse woven shirt and a leather belt pouch, barefoot

detailed_description: at 00:00.000 dawn exterior of sunken stone ruins, cold sand; at 00:01.000 the boy squeezes through the crack, scraping his elbow; at 00:02.000 interior, he freezes, eyes adjusting to darkness; at 00:03.000 he notices the faint gleam, crouches, long hesitation, hand trembling; at 00:04.000 fingertips touch the stone; all sound and wind cease; his eyes widen slightly, not with fear, with recognition.
```

## Запуск

```bash
# draft
h3-ncnn-vulkan -t fl2va -i first.png -i last.png -p "$(cat prompt.txt)" \
  -s 512,320 -f 56 -l 29 --lora pi-H3-2step --lora-scale 1 -r 1001 -o shot-01-draft.webm
# финал
h3-ncnn-vulkan -t fl2va -i first.png -i last.png -p "$(cat prompt.txt)" \
  -s 640,352 -f 124 -l 50 -r 1001 -o shot-01-final.webm
```
