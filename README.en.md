# Laue Studio · Single-crystal orientation

[中文](README.md) · **English**　|　[Download LaueStudio.exe for Windows x64](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/releases/download/v0.1.0/LaueStudio.exe) · [Release notes for v0.1.0](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/releases/tag/v0.1.0)

Laue Studio estimates the angles between the incident beam and the **a, b and c axes** of a single crystal from a back-reflection Laue pattern. If you already know which crystal direction or plane normal lies along the beam, you can calculate the angles directly from its indices. The program supports all 230 space groups and 530 settings.

## First run

1. Download **LaueStudio.exe** and double-click it on 64-bit Windows. No Python installation is required. The Chinese-language interface opens in your default browser. Images and crystal data stay on your computer.
2. The program automatically indexes a synthetic pattern. Compare your results with the values below. Click an angle in the right panel to highlight its azimuth on the image. The center of the pole plot represents the beam axis and the outer ring represents 90°.
3. To quit, close all Laue Studio tabs. The program exits within about 15 seconds.

| Synthetic pattern | Effective distance D | Beam to a | Beam to b | Beam to c |
| --- | ---: | ---: | ---: | ---: |
| Pnma (No. 62) | 48.5 mm | 74.7° | 58.9° | 35.5° |

The example has a = 5.3 Å, b = 6.1 Å and c = 7.1 Å. These values help you check the installation. Experimental accuracy depends on your sample and instrument.

## Analyze your own crystal

Enter the space group number (**空间群号**), check the setting (**晶胞设置**) and fill in the editable fields for a, b, c in Å and α, β, γ in degrees. Alternatively, choose **导入 CIF** to import a CIF with a single unit-cell data block. The program reads the cell and space group and ignores atomic positions. To establish the orientation, choose one of the following inputs.

| What you have | How to proceed |
| --- | --- |
| A back-reflection Laue image | Select **劳厄图** (Laue image) and drop in the full frame. Open **相机与寻峰** (camera and spot detection) to check the image width, beam center and effective detector distance D. For dark spots on a light background, select **深色斑点、浅色背景**. Click **开始定向** (index pattern). |
| A direction or plane normal parallel to the beam | Select **已知指数** (known indices). Choose **晶向** for a direction `[u v w]` or **晶面法线** for the normal to a plane `(h k l)`. Enter the three indices and click **计算偏角** (calculate angles). A single direction leaves rotation about the beam undetermined. |

The preset assumes an uncropped 856 × 570 px image, a physical width of 155 mm, a beam center at (423, 283) px from the top left and an initial D of 50 mm. Check the calibration after changing cameras, cropping or resizing. The model assumes square pixels and a flat detector perpendicular to the beam. Use a single-frame PNG, JPEG, BMP or TIFF file up to 32 MB, with at least 80 px on the shorter side and at most 16 million pixels.

## Interpret the angles

- **Choose the axes.** Select **实空间晶轴** for the direct axes a, b, c or **晶面法线** for the reciprocal axes a\*, b\*, c\*. In a hexagonal setting, `[100]` points along a, while the normal to `(100)` lies 30° from a.
- **Compare the two columns.** **本组偏角** reports angles in one consistent coordinate frame. **最近等价** selects the nearest symmetry equivalent separately for each axis, so two rows can refer to the same physical line. Opposite directions count as the same axis. Angles range from 0° to 90°.
- **Check competing solutions.** Compare the axes of high-scoring candidates. Beam angles also give angles to the sample surface normal only when the beam is perpendicular to the surface. As an independent check, rotate the sample by a small known angle and record another pattern. The on-screen arrow indicates azimuth only. Check the rotation convention of your stage separately.
- **Save results.** Open **导出结果** (export) to save a PNG of the view and angles or a JSON file with the parameters and results. In image mode, the CSV lists spots for the selected candidate. Rows with `unique_match = 1` count toward the match total.

## Verify the download

The unsigned Windows x64 executable for v0.1.0 is 59,299,311 bytes. In the download folder, run `Get-FileHash .\LaueStudio.exe -Algorithm SHA256` in PowerShell and compare the result with this SHA-256 digest.

```text
9884a27b7211f2152d0cfd21667d6340c9a98199c65020665652f1061b201eed
```

GitHub’s automatic **Source code** archives contain only the two language versions of this guide. Download **LaueStudio.exe** to run the program. Third-party notices are available under **使用说明** (help) in the app.

## Authors and contributors

[Ziyi Zhou](https://github.com/zzyzzy2066-collab) · ChatGPT (OpenAI) · Gemini (Google)
