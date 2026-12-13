<h1 align="center">Osirix - DICOM Viewer and 3D Imaging Workstation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat" alt="Release 2026"></p>
​
<p align="center"><i>Osirix - DICOM viewer, 3D reconstruction, PACS client, medical imaging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Osirix on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Open the Setup Guide</h2>

<p align="center">
  <a href="https://di4neb.github.io/osirix/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Osirix

Osirix is a medical imaging application from Pixmeo that imports, annotates, and renders DICOM studies, with 3D reconstruction tools and PACS connectivity built in. It is distributed for macOS and also offered in a Windows edition for clinical and research review workflows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or better |
| RAM | 8 GB | 16 GB or more |
| GPU | Integrated graphics, OpenGL 2.1 | Dedicated GPU with 2 GB VRAM |
| Storage | 20 GB free space | SSD with 100 GB free space |
| Display | 1280x800 | 1920x1080 or higher, calibrated |

## Recipes

### Recipe 1: Import a DICOM folder from a CD or USB drive

Bring a study from removable media into the local Osirix database.

1. Insert the disc or drive and open **File > Import > DICOM Folder**.
2. Select the root folder containing the DICOMDIR or series subfolders.
3. Choose whether to copy files into the local database or reference them in place.
4. Confirm the import and wait for the series thumbnails to populate.

**Gotcha:** If the media uses a Joliet or UDF filesystem, copy the folder to local disk first; importing directly from some optical drives can fail silently.

### Recipe 2: Reconstruct a 3D volume from a CT series

Turn an axial CT stack into a rotating 3D surface or MIP view.

1. Open the series in the 2D viewer and confirm slice spacing is uniform.
2. Click the **3D Viewer** toolbar button to open the volume rendering window.
3. Pick a preset from the **3D presets** menu, such as Bone or MIP.
4. Drag in the viewer to rotate and scroll to adjust the clipping plane.
​
**Gotcha:** Non-uniform slice spacing or mixed series will produce a distorted volume; check the series description before rendering.

### Recipe 3: Query a PACS server for prior studies

Fetch a comparison study from the hospital PACS by patient ID.

1. Open **Plugins > PACS** or the **Query/Retrieve** panel.
2. Select the configured PACS node and enter the patient ID or accession number.
3. Run the C-FIND query and review the returned study list.
4. Select studies and choose **Retrieve** to pull them into the local database.

**Gotcha:** Large multi-series retrievals can time out if the PACS has a short association timeout; retrieve one study at a time.

### Recipe 4: Draw and burn a measurement ROI into a report

Annotate a lesion with a region of interest and capture the result.

1. Open the image and select the **ROI** tool from the toolbar.
2. Drag to define the region, then open the ROI inspector to read area and statistics.
3. Repeat on other slices as needed.
4. Use **File > Export** to produce a JPEG, TIFF, or PDF with ROIs burned in.

**Gotcha:** ROIs live in the Osirix database, not inside the DICOM file; exporting without burn-in will leave the annotations behind.

### Recipe 5: Convert a series to a secondary capture for a colleague

Export a non-DICOM image set when the recipient lacks a DICOM viewer.

1. Select the series in the database and choose **File > Export > Export to JPEG**.
2. Set the resolution and window/level to match the diagnostic view.
3. Choose the destination folder and export.
4. Zip the output if the recipient needs a single file.

**Gotcha:** Window/level applied at export is baked in; re-check the preset for each series before batch exporting.

### Recipe 6: Fuse a PET series onto a CT for review

Overlay functional data on the anatomical scan.

1. Open the CT series and load the matching PET series alongside it.
2. Choose **2D Viewer > Fusion** and pick the PET as the overlay.
3. Align the series using the registration dialog if the frames differ.
4. Adjust the colormap and opacity in the fusion controls.

**Gotcha:** Fusion requires matching Frame of Reference UIDs; manually registered pairs will not survive a re-import without redoing the alignment.

## FAQ

### Does Osirix write annotations back into the original DICOM files?

No. ROIs, measurements, and comments are stored in the Osirix database and exported separately or burned into secondary images, leaving source files untouched.

### Can I run Osirix against a DICOMweb endpoint instead of classic DICOM C-FIND/C-MOVE?

The PACS plugin targets classic DICOM services. DICOMweb support depends on the build and plugin set installed; check the plugin list before relying on it.

### What happens to my local database when I move to a new Windows machine?

The database folder can be copied to the new machine, but paths and the bundled database daemon must be reconfigured; back up the database before any migration.

### Does Osirix support multi-frame and Enhanced DICOM objects?

Multi-frame and Enhanced objects are supported, but some Enhanced IODs render only in the 2D viewer and not in 3D; verify per series.

## Notes
​
Osirix is a product of Pixmeo SARL. Windows, macOS, DICOM, and PACS are referenced as descriptive terms only; all trademarks remain the property of their respective owners. Feature availability differs between the macOS and Windows editions.

<!-- m:13fe43836d -->
