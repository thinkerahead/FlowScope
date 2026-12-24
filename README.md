# FlowScope Studio

Analysis of photoacoustic (PAFC `.sig`) and fluorescence (IVFC `.csv`) flow cytometry
recordings: measure, detect events, review them one by one, run whole studies, and compare visits.

**Test version, for research use only. It does not diagnose any disease.**

## Install on a Mac

You need a Mac with Apple silicon (M1 or later) and macOS 14.4 or later. It has been tested on
macOS 15 only. Nothing else has to be installed: Python and all libraries are inside the app.

1. Download **FlowScope-Studio-0.19.0-macOS-arm64.zip** from
   [Releases](https://github.com/thinkerahead/FlowScope/releases/latest).
2. Double-click the zip, then drag **FlowScope Studio** into **Applications**.
3. Open it. macOS will block it the first time, because this test version is not signed with an
   Apple developer certificate. Click **Done**, open **System Settings > Privacy & Security**,
   scroll down, and click **Open Anyway** next to FlowScope Studio. This is needed once.

Intel Macs and Windows are not available yet.

## First steps

1. Click **Open PAFC folder** and choose one run's folder of `.sig` files, or **Open IVFC CSV**.
2. **1 Measure:** set the depth window and how amplitude is measured.
3. **2 Detect:** the starting settings are sensitive and can mark noise as events. If
   there are far too many, raise **rise**, **smooth over** and the minimum duration.
4. **Review:** scroll over the trace to zoom in on a peak. Press `N` / `P` for the next or previous
   event, `C` to confirm and `R` to reject. Decisions are saved as you go.
5. **Batch study** measures many runs with the same settings. **FlowScope Results**, at the top
   right, compares patients and visits.

Known issue: after zooming in on the A-scan (the lower plot), **fit** may not show the whole
waveform. Scroll the other way to zoom out.

## Where your work is kept

Recordings are only read, never changed, and everything stays on your computer.

- Settings and review decisions: `~/Library/Preferences/PAFC/PA Signal Analyzer/`
- Results database: `~/Library/Application Support/PAFC/`

To uninstall, delete the app, and those two folders if you no longer need the reviews and results.

## Report a problem

Open an [issue](https://github.com/thinkerahead/FlowScope/issues) with the app version, your macOS
version and what you did. **Issues are public: do not attach recordings, patient names or IDs,
or screenshots that show them.**

The open-source components and their licences are listed in `THIRD-PARTY-LICENSES.txt` in the download.
