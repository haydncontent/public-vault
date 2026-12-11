# public-vault

Source for my writing site: **https://haydncontent.github.io/public-vault**

Posts are written in [Obsidian](https://obsidian.md) and published with [Quartz](https://quartz.jzhao.xyz/) via GitHub Pages.

## Structure

- `content/` is published content.
- `quartz/` and `quartz.config.ts` are quartz configuration
- `.github/workflows/deploy.yml` is the deploy workflow

## Local preview

    npm ci
    npx quartz build --serve

Then open http://localhost:8080

## Licenses

- **Writing** (`content/`): [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/),
  unless a post says otherwise. See `CONTENT-LICENSE.md`. For commercial use or
  other permissions, contact contenthaydn@gmail.com
- **Code** (Quartz): MIT, see `LICENSE.txt`.

## Credits

Built on [Quartz](https://github.com/jackyzha0/quartz) by Jacky Zhao.