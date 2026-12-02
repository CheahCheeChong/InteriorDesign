# Laguna ground floor – photoreal results (Recraft image_edit)

Base images: `laguna/renders/` (screenshots of the WebGL model, exact layout).
Files here are the low-res previews; full-resolution originals are on Recraft.

| Space | Model | Credits | Full-res |
| --- | --- | --- | --- |
| Wine area | nano_banana_2 | 11 | https://img.recraft.ai/SCK29teklACFlEy_QTcTkWQ50OJI9UYZkUirc7nxd_c/raw:1/plain/abs://prod/images/df7f0651-d6dc-4c4c-b89a-fbe0f5cface3 |
| Living room | nano_banana_2 | 11 | https://img.recraft.ai/dCvL8vuvJVtvvohKf__9kxIVbMsuxprfGGtUTo3b4D0/raw:1/plain/abs://prod/images/2902a440-67df-40f8-a844-3e4aff172214 |
| Dry kitchen + dining | Gemini app (Nano Banana), free | 0 | in the user's Gemini chat "3D Model Rendering" (Recraft gemini_25_flash_image try barely changed the image) |

Notes: wine-area result added a second plant on the right; living-room result
turned the left wall pillar edge into a window frame. Layout otherwise kept.

## 4096 x 2632 upscales (Recraft crisp_upscale, 1 credit each)

- Living room: https://img.recraft.ai/ozwqCYdjac7ZBeHrAwJA2zGWMgRdaHpO2myg7rWkZWs/raw:1/plain/abs://prod/images/a73713fd-6339-4c03-a85e-107f11f0eb43
- Wine area (still has the extra right-side plant): https://img.recraft.ai/XaLWFl1MtXS-NrN8PPWBAOn_GZpRw8-xHL3XRK9YUH4/raw:1/plain/abs://prod/images/a6c14136-bc57-498b-983d-3ad114fb04bc
- Dry kitchen + dining (final Gemini version: no back-wall cabinet, recessed downlights): https://img.recraft.ai/bHe_10US1krYe4zbgSl7KwbLu5wq5m2bzzGhuF8axX4/raw:1/plain/abs://prod/images/2f93d5b2-8cc0-43c4-b4c5-59d405e7ab3b

## 2026-12-02 – wine drobe v210 (`laguna/renders/wine_area_v210.jpg`)

- Recraft `image_edit` refused every model (nano_banana_2, flux1_kontext_pro, gemini_25_flash_image):
  "Your plan does not include this model or feature" – image_edit is no longer on the user's plan.
- `image_to_image` recraftv4_1_raster at strength 0.3 (4 credits, 2 images) still rearranged the room
  (moved the cabinets, added a sink and a big gold statue) – not usable. Same lesson as before: avoid image_to_image.
- Use the free Gemini app (Nano Banana) with the capture instead, or a Blender render.
