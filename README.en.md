# Laue Studio · Single-crystal orientation

[![Total LaueStudio.exe downloads across public releases](https://img.shields.io/github/downloads/zzyzzy2066-collab/LaueStudio-Downloads/LaueStudio.exe.svg?displayAssetName=false&labelColor=112c33&color=087b6b&label=EXE%20downloads)](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/releases) [![Estimated views of both README translations](https://hits.sh/github.com/zzyzzy2066-collab/LaueStudio-Downloads.svg?labelColor=112c33&color=28789b&label=README%20views)](https://hits.sh/github.com/zzyzzy2066-collab/LaueStudio-Downloads/ "Counts badge loads across both guides, including repeat visits")

[中文](README.md) · **English**　|　[Download LaueStudio.exe for Windows x64](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/releases/download/v0.4.0/LaueStudio.exe) · [Release notes for v0.4.0](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/releases/tag/v0.4.0) · [Feedback](#report-a-problem)

Laue Studio estimates the angles between the incident beam and the **a, b and c axes** of a single crystal from a back-reflection Laue pattern. If you already know which crystal direction or plane normal lies along the beam, you can calculate the angles directly from its indices. The program supports all 230 space groups and offers 530 entries in the cell setting menu.

**New in v0.4.0**　For faint or overlapping patterns, try **Weak spot enhancement** and **Multi-domain indexing** under Single crystal. Choose **Two-domain demo** to try both without a lab image.

![Laue Studio in English showing a simulated Laue pattern, matched spots, angles to the beam and a pole plot](docs/preview.en.png)

*In the built-in Pnma example, the c axis lies closest to the beam at 35.47°. The purple arrow shows its azimuth on the image.*

## Choose your language

Use **中文** or **English** in the top bar. On first launch, Laue Studio uses Chinese for a Chinese browser locale and English otherwise. If cookies are enabled, the browser remembers your choice on this computer. Switching languages keeps the image, inputs, zoom, selected candidate and current calculation. The PNG report follows the interface language. The CSV column names stay the same.

## First run

1. Download **LaueStudio.exe** and double-click it on 64-bit Windows. No Python installation is required. The app opens in your default browser. Images and crystal data stay on your computer.
2. The program automatically indexes a synthetic pattern. Compare your results with the values below. Click an angle in the right panel to highlight its azimuth on the image. The center of the pole plot represents the beam axis and the outer ring represents 90°.
3. To quit, close all Laue Studio tabs. The program exits within about 15 seconds.

| Synthetic pattern | Effective distance D | Beam to a | Beam to b | Beam to c |
| --- | ---: | ---: | ---: | ---: |
| Pnma (No. 62) | 48.5 mm | 74.7° | 58.9° | 35.5° |

The example has a = 5.3 Å, b = 6.1 Å and c = 7.1 Å. These values help you check the installation. Experimental accuracy depends on your sample and instrument.

## Analyze your own crystal

Enter the space group number (**Space group**), check the setting (**Cell setting**) and fill in the editable fields for a, b, c in Å and α, β, γ in degrees. Alternatively, choose **Import CIF** to import a CIF with a single unit-cell data block. The program reads the cell and space group and ignores atomic positions. To establish the orientation, choose one of the following inputs.

| What you have | How to proceed |
| --- | --- |
| A back-reflection Laue image | Select **Laue image** and drop in the full frame. Open **Camera and spot detection** to check the image width, beam center and effective detector distance D. For dark spots on a light background, select **Dark spots on a light background**. Click **Index pattern**. |
| A direction or plane normal parallel to the beam | Select **Known indices**. Choose **Direction** for a direction `[u v w]` or **Plane normal** for the normal to a plane `(h k l)`. Enter the three indices and click **Calculate angles**. A single direction leaves rotation about the beam undetermined. |

The preset assumes an uncropped 856 × 570 px image, a physical width of 155 mm, a beam center at (423, 283) px from the top left and an initial D of 50 mm. Check the calibration after changing cameras, cropping or resizing. The model assumes square pixels and a flat detector perpendicular to the beam. Use a single-frame PNG, JPEG, BMP or TIFF file up to 32 MB, with at least 80 px on the shorter side and at most 16 million pixels.

## Interpret the angles

- **Choose the axes.** Select **Direct axes** for the direct axes a, b, c or **Plane normals** for the reciprocal axes a\*, b\*, c\*. In a hexagonal setting, `[100]` points along a, while the normal to `(100)` lies 30° from a.
- **Compare the two columns.** **This setting** reports angles in one consistent coordinate frame. **Nearest equiv.** selects the nearest symmetry equivalent separately for each axis, so two rows can refer to the same physical line. Opposite directions count as the same axis. Angles range from 0° to 90°.
- **Check competing solutions.** Compare the axes of high-scoring candidates. Beam angles also give angles to the sample surface normal only when the beam is perpendicular to the surface. As an independent check, rotate the sample by a small known angle and record another pattern. The on-screen arrow indicates azimuth only. Check the rotation convention of your stage separately.
- **Save results.** Open **Export** to save a PNG of the view and angles or a JSON file with the parameters and results. In image mode, the CSV lists spots for the selected candidate. Rows with `unique_match = 1` count toward the match total.

## Faint spots or overlapping patterns

**Try the simulation first.** Select **Single crystal → Two-domain demo**. The orientations differ by an 8° rotation about b. With c selected, the inclinations to the beam are about 35.47° and 32.46°. The two c axes are about 8° apart in space. Their azimuths matter, so subtracting the inclinations alone misses part of the rotation.

![Two-domain demo with green circles for A, amber squares for B and the orientation selector on the right](docs/domains.en.png)

**Use your own image.** Check the unit cell and calibration, enable either or both options and select **Index pattern**. Both options are off by default, apply to single images only and take longer to run.

- **Weak spot enhancement** estimates noise after background subtraction and can lower the spot detection threshold. A lower manual value is preserved. The display shows both settings. **Boost contrast** affects only the preview and exported view. The original file stays unchanged.
- **Multi-domain indexing** fits A first, then searches the remaining spots for B at the same effective detector distance D. With at least 24 detected spots, the brightest 82% (up to 100) train the fit. The remaining spots through 200 are held out. The second group appears only if it accounts for enough additional holdout spots and passes checks on support, coverage and residuals.

**Inspect the result.** Green circles mark A and amber squares mark B. Shared spots count once in the combined total. Choose **Holdout only** to see matches outside the fit. Switch between A and B in the right panel for their angles, pole plots and arrows. The two groups belong to candidate 1. Export the current view as PNG, both groups as CSV or the full result as JSON. Assembly compares one orientation per crystal. Review dual-group JSON separately.

This experimental feature searches for up to two orientations of the same phase. An absent B does not rule out other domains. The patterns could also come from separate crystallites. Positions alone cannot establish a twin law or volume fraction. Check each group with a smaller beam or a translated sample. Share feedback in [Issues](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/issues) using synthetic examples and omitting unpublished data.

## Save an instrument calibration

Open an original image in **Single crystal → Presets**. Name the instrument and acquisition mode. Check the pixel dimensions, physical width, beam center, effective distance D and spot detection settings. Choose **Save → Apply preset**. In refinement mode, the preset stores your initial D.

Presets stay in your local user profile. They omit images, filenames and unit cells. Entries with incompatible pixel dimensions are disabled. Verify a new camera or geometry with a crystal of known orientation, even if the image dimensions match.

![Instrument presets with image size, physical width, beam center, distance and spot detection settings](docs/presets.en.png)

## Check an assembly

Choose **Assembly → 8-crystal demo**. With B as the reference and a 1° tolerance, F shows about 4° of in-plane rotation and G about 3° of out-of-plane tilt. H contains two overlapping patterns. Its leading solution is close to B, yet H is marked for review and excluded from the summary.

![Assembly report with F and G over tolerance, H marked for review and seven crystals included](docs/assembly.en.png)

1. Check the unit cell and calibration under **Single crystal**. Clear the demo and add **2–64 original images** from the same phase and camera setup. Alternatively, import a batch of single-image JSON exports. Leave all three stage angles at zero for translation alone.
2. Choose a reference and tolerance, then click **Analyze assembly**. Each pattern is indexed independently. A second search checks a small angular range around the reference. Click an ID to inspect competing solutions, held-out spots and any disagreement between the two searches.
3. Compare the crystals with the reference or the robust center of the assembly. Enter all masses to enable mass weighting. Export the table as CSV, save a JSON report for reanalysis or print the results.

**Check weak patterns.** If the nearest axis changes with the detection threshold or two patterns overlap, check a clearer neighboring image and the spots held out of the fit. Check flagged images individually under Single crystal. The RMS describes misorientation across crystals. A neutron rocking width requires a separate measurement.

## Calculate XY moves

Choose **XY moves → Example**. From (0.5, −0.5) mm to A at (1, 1) mm, the first move is (+0.5, +1.5) mm. If the stage reads (1.01, 0.90) mm after reaching A, enter those readings on **row B**, the next destination. The corrected move to B at (4, 1) mm is **(+2.99, +0.10) mm**.

![XY path through eight stops and corrected increments for B using actual stage readings](docs/moves.en.png)

Use coordinates from the assembly or paste X and Y columns from Excel, optionally preceded by an ID and followed by a mass. Use absolute stage readings in mm with a common origin and axis convention. You can skip or reorder stops and export the recalculated moves as CSV. The tool works offline. It does not connect to PSViewer, drive a stage or trigger exposures.

## Report a problem

**Issues and attachments are public.** Keep unpublished Laue images, CIFs, raw data and full exports private. Remove sample identifiers, personal details and file paths from screenshots or error messages.

Search [existing issues](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/issues) first. If the problem is new, sign in to GitHub and [report it in English](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/issues/new?body=Please%20use%20the%20built-in%20synthetic%20example%20when%20possible.%20Omit%20unpublished%20data%2C%20images%2C%20CIFs%2C%20sample%20identifiers%2C%20personal%20details%20and%20sensitive%20file%20paths.%0A%0A-%20Laue%20Studio%20version%20%28see%20Help%29%0A-%20Windows%20and%20browser%20versions%0A-%20Mode%20and%20interface%20language%0A-%20Reproducible%20with%20the%20built-in%20example%3F%0A%0A%23%23%23%20Steps%20to%20reproduce%0A%0A1.%20%0A%0A%23%23%23%20Expected%20result%0A%0A%23%23%23%20Actual%20result%20or%20sanitized%20error%20message%0A). Include the app version shown under **Help**, Windows and browser versions, steps to reproduce, and the expected and actual results. Try the built-in synthetic example first. If the problem involves confidential data, describe the symptoms only.

## Verify the download

The unsigned Windows x64 executable for v0.4.0 is 60,320,611 bytes. In the download folder, run `Get-FileHash .\LaueStudio.exe -Algorithm SHA256` in PowerShell and compare the result with this SHA-256 digest.

```text
e92605b3763656ef76d0c2974ee56cc67047787ba7be131d3d1a0222fb8591f9
```

Download **LaueStudio.exe** to run the program. GitHub’s automatic **Source code** archives contain only the documentation from this downloads repository. Third-party notices are available under **Help** in the app.

## Authors and contributors

[Ziyi Zhou](https://github.com/zzyzzy2066-collab) · ChatGPT (OpenAI) · Gemini (Google)
