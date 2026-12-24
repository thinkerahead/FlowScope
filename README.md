# FlowScope Studio

Analysis of photoacoustic (PAFC `.sig`) and fluorescence (IVFC `.csv`) flow cytometry
recordings: measure, detect events, review them one by one, run whole studies, and draw figures.

**Test version, for research use only. It does not diagnose any disease.**

## Install on a Mac

You need a Mac with Apple silicon (M1 or later) and macOS 14.4 or later. It has been tested on
macOS 15 only. Nothing else has to be installed: Python and all libraries are inside the app.

1. Download **FlowScope-Studio-0.20.0-macOS-arm64.zip** from
   [Releases](https://github.com/thinkerahead/FlowScope/releases/latest).
2. Double-click the zip, then drag **FlowScope Studio** into **Applications**.
3. Open it. macOS will block it the first time, because this test version is not signed with an
   Apple developer certificate. Click **Done**, open **System Settings > Privacy & Security**,
   scroll down, and click **Open Anyway** next to FlowScope Studio. This is needed once.

Intel Macs are not supported.

## Install on Windows

You need 64-bit Windows 10 or 11. Nothing else has to be installed. The app has passed automatic
checks on a Windows server but has not yet been used by hand on a Windows PC.

1. Download **FlowScope-Studio-0.20.0-Windows-x64.zip** from
   [Releases](https://github.com/thinkerahead/FlowScope/releases/latest).
2. Right-click the zip and choose **Extract All**. Do not run the app from inside the zip.
3. Open the extracted **FlowScope Studio** folder and double-click **FlowScope Studio.exe**. Keep
   the `.exe` in that folder, next to `_internal`.
4. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. It
   appears because this test version is not signed.

## First steps

1. Click **Open PAFC folder** and choose one run's folder of `.sig` files, or **Open IVFC CSV**.
2. **1 Measure:** set the depth window and how amplitude is measured.
3. **2 Detect:** the starting settings are sensitive and can mark noise as events. If
   there are far too many, raise **rise**, **smooth over** and the minimum duration.
4. **Review:** scroll over the trace to zoom in on a peak. Press `N` / `P` for the next or previous
   event, `C` to confirm and `R` to reject. Decisions are saved as you go.
   Exported event tables mark each decision; keep rows where `counted` is `yes`.
5. **Batch study** measures many runs with the same settings. **Review peaks…** then shows every
   peak of the batch as a picture, doubtful ones first, so you can check them without opening each
   recording. Clear peaks count unless you reject them; set **Show** to **All peaks** to go
   through every one.
6. **Results & figures** collects the results and draws figures.

Known issues:

- After zooming in on the A-scan (the lower plot), **fit** may not show the whole
  waveform. Scroll the other way to zoom out.
- A study manifest saved on a Mac does not match its folders on Windows, or the reverse. Make the
  manifest on the computer that uses it.

## Where your work is kept

Recordings are only read, never changed, and everything stays on your computer.

Settings and review decisions are in:

- Mac: `~/Library/Preferences/PAFC/PA Signal Analyzer/`
- Windows: `%LOCALAPPDATA%\PAFC\PA Signal Analyzer\`

To uninstall, delete the app, and that folder if you no longer need the reviews.

## Report a problem

Open an [issue](https://github.com/thinkerahead/FlowScope/issues) with the app version, your Mac or
Windows version and what you did. **Issues are public: do not attach recordings, patient names or IDs,
or screenshots that show them.**

The open-source components and their licences are listed in `THIRD-PARTY-LICENSES.txt` in the download.
