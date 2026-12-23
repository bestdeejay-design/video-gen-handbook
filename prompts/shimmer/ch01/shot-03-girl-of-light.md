# Шот 3 — «Девушка из света»

Момент книги: девушка, сотканная из потока; говорит без слов — «Ты первый. Но ты не последний» — и смотрит сквозь сон прямо в камеру.

## Кадры

- **first.png**
  `{"type":"image","prompt":"static medium shot, a young woman woven from white light standing inside a vast slow waterfall of luminous threads, white dress, long almost colorless luminous hair blending into the radiance, serene proud expression with a trace of ancient sorrow, dark night desert far below, volumetric light, cinematic 35mm","model":"z-image-turbo","width":704,"height":384,"steps":8,"seed":2005}`
- **last.png**
  `{"type":"image","prompt":"static close-up portrait, the same young woman woven from white light, luminous threads slowly drifting around her face, white dress, long colorless luminous hair, her gaze now fixed directly into the camera through the dream, calm knowing eyes with ancient sorrow, soft volumetric glow, cinematic 35mm","model":"z-image-turbo","width":704,"height":384,"steps":8,"seed":2006}`

## Промпт h3 (FL2VA)

```
integrated_multimodal_description: A dream-vision. A young woman woven from white light stands within a vast slow waterfall of luminous threads, her white dress and long almost colorless hair merging with the radiance. She speaks without sound, and the words arrive directly in the mind, bypassing the ears: "You are the first. But you are not the last. He will come. He will see this. He will understand." Then she stops looking past the dreamer — and turns her gaze straight into the dream, directly at the viewer, with calm knowing eyes that carry ancient sorrow.

overall_soundscape: Weightless dream silence: no wind, no insects, only the faint glassy shimmer of drifting light threads, like distant bells heard through water. As she speaks, the sound is not a voice but a warm resonance felt in the chest, each phrase a slow chord. When her gaze meets the viewer, the shimmer suddenly stops; a single soft low tone holds, intimate and still.

subject_definitions:
  girl: a young woman woven from white light, white dress, long almost colorless luminous hair, serene proud expression with a trace of ancient sorrow

detailed_description: at 00:00.000 medium shot, the light-woven woman inside the slow waterfall of luminous threads; at 00:01.000 threads drift through her hair and dress; she speaks silently, phrases arriving as light pulses; at 00:03.000 she turns her head; at 00:04.000 her gaze locks directly into the camera, through the dream, close-up, the shimmer of threads slows to stillness.
```

## Запуск

```bash
h3-ncnn-vulkan -t fl2va -i first.png -i last.png -p "$(cat prompt.txt)" \
  -s 640,352 -f 124 -l 50 -r 1003 -o shot-03-final.webm
```
