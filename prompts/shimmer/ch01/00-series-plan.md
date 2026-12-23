# Shimmer — Глава 1 «Камень Ответа» — план серии

Источник: [bestdeejay-design/shimmer](https://github.com/bestdeejay-design/shimmer),
`files/kai/Глава_01_Камень_Ответа.md` (книга публична).

Модель: h3-ncnn-vulkan (MiniMax H3), режим FL2VA (первый/последний кадр).
Кадры генерятся через image-gen (model: z-image-turbo, 704x384 — аспект под видео 640,352).

## Серия (3 шота, 3 ключевых визуальных момента главы)

| # | Шот | Момент книги | Файл |
|---|---|---|---|
| 1 | Поющий камень | Рассвет, руины «Молчаливых Стен»; Кай находит тёмный камень | [shot-01-singing-stone.md](shot-01-singing-stone.md) |
| 2 | Башня и поток | Сон: живая башня в пустыне; небо разошлось потоками света, старик на коленях | [shot-02-tower-and-stream.md](shot-02-tower-and-stream.md) |
| 3 | Девушка из света | Сотканная из света девушка смотрит сквозь сон прямо в камеру | [shot-03-girl-of-light.md](shot-03-girl-of-light.md) |

## Общие правила серии

- **seed: 1001 (шот 1), 1002, 1003** — зафиксированы; итерации промпта не меняют seed.
- **Субъекты описаны дословно одинаково** во всех шотах (subject_definitions ниже) — преемственность персонажей.
- Итерации: draft-пресет (`-s 512,320 -f 56 -l 29 --lora pi-H3-2step`), финал — card (`-s 640,352 -f 124 -l 50`).
- Результаты пишутся в MANIFEST по шаблону [artifacts/template.md](../../../artifacts/template.md).

## subject_definitions (единственные на всю серию)

```
subject_definitions:
  kai: a boy of about twelve, sun-darkened skin, short black hair, wearing a coarse woven shirt and a leather belt pouch, barefoot
  elder: an old man in rough desert-woven cloth and dusty sandals, deep wrinkles, white stubble, calm uplifted face
  girl: a young woman woven from white light, white dress, long almost colorless luminous hair, serene proud expression with a trace of ancient sorrow
```
