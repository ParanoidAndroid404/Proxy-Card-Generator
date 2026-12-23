# Third-party notices

Proxy Card Generator is built with the components below. Every download contains the full,
exact list for that version in `THIRD_PARTY_NOTICES.txt`, with each licence text in its
`LICENSES` folder. This page is a summary.

| Component | Used for | Licence |
| --- | --- | --- |
| [Qt](https://www.qt.io) 6 (Core, Gui, Widgets, Svg, image and platform plugins) | The user interface | GNU LGPL v3 |
| [PySide6 and Shiboken6](https://doc.qt.io/qtforpython-6/) | Qt for Python | GNU LGPL v3 |
| [Python](https://www.python.org) 3.12 runtime, including OpenSSL, libffi, zlib, bzip2, XZ Utils, Expat and libmpdec | Running the program | PSF License and each library's own |
| [Pillow](https://python-pillow.github.io), including FreeType, libjpeg-turbo, libpng, libtiff, libwebp, Little CMS and others | Drawing cards and reading pictures | MIT-CMU and each library's own |
| [fontTools](https://github.com/fonttools/fonttools) | Reading fonts | MIT |
| [Source Serif 4](https://github.com/adobe-fonts/source-serif) | The standard card font | SIL Open Font License 1.1 |
| Microsoft Visual C++ and Universal C runtime | Running the program | Microsoft redistributable terms |
| [PyInstaller](https://pyinstaller.org) bootloader | Starting the program | GPL v2 with an exception that lets the bundled program keep its own licence |

## Qt and PySide6 (LGPL v3)

Qt and PySide6 are used unmodified, under the GNU Lesser General Public License version 3. They
are in the program folder as separate library files, so you can replace them with your own
builds. Their source code is published by The Qt Company:

- Qt: <https://download.qt.io/archive/qt/> (the folder for the Qt version named in the download's
  notices file, under `submodules`: `qtbase`, `qtsvg`, `qtimageformats`)
- PySide6 and Shiboken6: <https://download.qt.io/official_releases/QtForPython/pyside6/>

The exact versions and direct source locations are printed in `THIRD_PARTY_NOTICES.txt` inside
each download, next to the full texts of the LGPL v3 and GPL v3.

## Everything else

The program code, frame templates, symbols, icon and sample cards were made for this program. It
contains no game publisher's artwork, symbols, logos, frames or card text.
