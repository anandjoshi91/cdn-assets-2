# cdn-assets-2

Second asset repository for [onlinequicktool.com](https://onlinequicktool.com), served through
jsDelivr (`https://cdn.jsdelivr.net/gh/anandjoshi91/cdn-assets-2@<commit>/…`). It exists because
jsDelivr only serves GitHub repositories up to 50 MB and
[cdn-assets](https://github.com/anandjoshi91/cdn-assets) is close to that limit.

| Folder | Contents | Licence |
|---|---|---|
| `data/jlpt/` | JLPT N5–N1 vocabulary CSVs (8,289 words) used by the `/jlpt-n5-vocabulary/` … `/jlpt-n1-vocabulary/` pages | CC BY-SA 4.0 — see `data/jlpt/README.md` and `LICENSE.txt` |
| `chess-board-to-fen/` | Models for `/image-to-chessboard/`: `nn-v1/` (board detection + piece classifier, TF.js) is what the site loads; `frozen_model-v1/` is the older model, kept for reference | see `chess-board-to-fen/README.md` |
