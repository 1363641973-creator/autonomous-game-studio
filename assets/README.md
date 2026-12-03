# Assets

**中文说明：** 本文件规定素材目录约定与授权规则。所有素材必须记录来源、作者、许可与署名要求；来源不明、盗用或未授权的素材不得进入交付物。

Place project assets under this folder when the project does not already have an asset pipeline.

## Folder Conventions

```text
assets/
├── models/
├── textures/
├── audio/
│   ├── music/
│   └── sfx/
├── animations/
├── ui/
├── fonts/
└── licenses/
```

## Licensing Rules

- Use only assets with a license that permits the intended distribution.
- Record the source URL, author, license name, and required attribution in `ASSET_MANIFEST.md`.
- Store the original license text in `licenses/`.
- Do not use assets of unknown origin, ripped game assets, or unlicensed trademarks.
- Generated assets are allowed; note the tool and prompt used.
- If a license is unclear, do not ship the asset.

## Manifest Format

| File | Type | Source | Author | License | Attribution required | Used in |
|---|---|---|---|---|---|---|
| | | | | | | |

## Quality Rules

- Keep one consistent visual direction across models, textures, and UI.
- Match texel density and polygon budget to the target platform.
- Keep audio in a consistent loudness range and avoid clipping.
- Name files by role, not by download order.
