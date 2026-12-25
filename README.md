<div align="center">

# 🗂️ FileSorter

**A tiny Python script that organizes a folder into clean category folders by file extension.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-none-2EA043?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

</div>

## ✨ What it does

Point FileSorter at a directory and it moves every file in that directory into a matching category folder. Unrecognized extensions go to an `unknown/` folder; subfolders are left untouched.

| Folder | Example extensions |
| --- | --- |
| `images` | `jpg`, `jpeg`, `png`, `gif`, `bmp`, `tiff`, `svg`, `webp`, `ico`, `raw`, `psd`, `heic` |
| `documents` | `pdf`, `doc`, `docx`, `txt`, `rtf`, `odt`, `pages`, `md` |
| `spreadsheets` | `xls`, `xlsx`, `csv`, `ods`, `numbers` |
| `presentations` | `ppt`, `pptx`, `odp`, `key` |
| `videos` | `mp4`, `avi`, `mkv`, `mov`, `wmv`, `flv`, `webm`, `m4v`, `mpg` |
| `audio` | `mp3`, `wav`, `flac`, `aac`, `ogg`, `wma`, `m4a`, `opus` |
| `archives` | `zip`, `rar`, `7z`, `tar`, `gz`, `bz2`, `iso`, `dmg` |
| `code` | `py`, `js`, `html`, `css`, `cpp`, `c`, `java`, `php`, `rb`, `go` |
| `executables` | `exe`, `msi`, `app`, `deb`, `rpm`, `apk` |
| `ebooks` | `epub`, `mobi`, `azw`, `pdf`, `fb2` |
| `fonts` | `ttf`, `otf`, `woff`, `woff2` |
| `data` | `json`, `xml`, `yaml`, `sql`, `db`, `csv` |
| `3d` | `3mf`, `stl`, `step`, `gcode` |
| `unknown` | anything else |

## 🚀 Usage

```sh
python main.py
```

Enter the directory path when prompted. That's it — no arguments, no third-party packages.

## 📝 Notes

- Files are **moved**, not copied. Run it on a folder you have a backup of.
- Only top-level files in the chosen directory are processed; subfolders are not touched.
- Extensions are matched in the order categories are defined, so shared extensions such as `csv` or `pdf` land in the first matching category (`spreadsheets`, `documents`).
- Add or reorder categories in the `file_types` dictionary at the top of `main.py`.

## 📄 License

MIT — see [LICENSE](LICENSE).
