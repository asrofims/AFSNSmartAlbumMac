================================================================================
AFSNSmartAlbum for macOS — Professional Photo Album Layout Software
Version: 0.1.4
Website / Repository: https://github.com/asrofims/AFSNSmartAlbumMac
Author: AFSN - Asrofims
================================================================================

[ WHAT'S NEW IN 0.1.4 ]
--------------------------------------------------------------------------------
* Calibrated Zoom Sensitivity for Mouse, Magic Mouse & Trackpad: Improved
  scroll-wheel and gesture zoom responsiveness across the Editor Canvas,
  Album/Post Preview Grid, and Crop Mode so external scroll wheels, Apple Magic
  Mouse, and MacBook Trackpads zoom smoothly and accurately without sudden
  overshooting.
* Reliable Non-Blocking macOS Save As & File Dialogs: Upgraded Save As, Export
  Package (.zip), Open Project, Photo Import/Relink, Export Folder, and
  Template/AI dialogs to native non-blocking macOS sheets and offloaded project
  save writes to background workers—resolving intermittent freezes when saving
  projects on macOS.
* Dynamic Decorative Frame Categories & Refined Assets Filters: Added dynamic
  catalog-derived category filtering for Decorative Frames and separated the All
  Layouts | 1 Photo | Multi-Photo layout filter bar from the scrollable category
  strip across Frames, Elements, Icons, and Stock.

[ 1. OVERVIEW ]
--------------------------------------------------------------------------------
AFSNSmartAlbum is a blazing-fast, offline-first desktop application engineered 
specifically for professional wedding, portrait, and commercial photographers, 
as well as album printing labs.

Built with a high-performance Rust core (Tauri 2) and an interactive React/Konva 
design canvas, AFSNSmartAlbum streamlines multi-page photo book creation with 
sub-millimeter precision, smart magnetic snapping, and instantaneous layout 
generation.


[ 1B. MACOS INSTALLATION (FIRST-TIME LAUNCH) ]
--------------------------------------------------------------------------------
NOTE: Current macOS builds are not yet Apple Developer notarized. On first
launch, macOS Gatekeeper may show "AFSNSmartAlbum is damaged and can't be
opened" or "Apple could not verify AFSNSmartAlbum". Follow these steps once:

  1. Download AFSNSmartAlbum_<version>_universal.dmg from:
     https://github.com/asrofims/AFSNSmartAlbumMac/releases
     (Supports both Apple Silicon M1-M4 and Intel Macs natively.)
  2. Open the .dmg and drag AFSNSmartAlbum.app into your Applications folder.
  3. Recommended (Terminal - works on all macOS including Sequoia 15+):
     Open Terminal and run:
       xattr -cr /Applications/AFSNSmartAlbum.app
     Then open AFSNSmartAlbum normally from Applications.
  4. Alternative (System Settings - without Terminal):
     Try opening the app once, dismiss the warning (do NOT click Move to Trash),
     then open System Settings -> Privacy & Security -> Security -> Open Anyway.


[ 2. SYSTEM REQUIREMENTS ]
--------------------------------------------------------------------------------
Minimum Requirements:
  * Operating System: macOS 11 Big Sur or newer (Apple Silicon or Intel)
  * Processor: Apple Silicon (M1+) or 64-bit Intel processor
  * RAM: 8 GB
  * Display: 1280 x 800 minimum resolution
  * Storage: 200 MB free disk space for application

Recommended Requirements:
  * Operating System: macOS 13 Ventura or newer
  * Processor: Apple Silicon (M1 / M2 / M3 / M4)
  * RAM: 16 GB for heavy RAW / high-resolution image libraries
  * Display: Retina or 4K Ultra HD display


[ 3. KEY FEATURES ]
--------------------------------------------------------------------------------
* 2D Topological Spatial Neighbor Graph Multi-Resize:
  Resizing multiple selected photo frames preserves exact physical gap spacing 
  across complex multi-row, multi-column, and asymmetrical collages without 
  position distortion.

* Smart Magnetic Snapping Engine:
  Millimeter-accurate magnetic snapping aligning to Left/Right Blue Safe Margin 
  Boxes, Center Spine Gutter, Outer Bleed Boundaries, and Inter-Frame Equal Gaps 
  with real-time visual HUD measurement guides.

* Dynamic Adaptive Multi-Photo Partitioning Engine:
  Instantly organize 1 to 12+ photos onto spreads with a single click. Choose 
  from dozens of mathematical layout variations that automatically adapt to native 
  photo aspect ratios while strictly honoring configured safe print margins.

* Dual Entity Reset System:
  - ↺ Reset Ratio: Restores frame geometry to the photo's native aspect ratio 
    (3:2, 4:3, 1:1, etc.) without losing custom pan/zoom crop coordinates.
  - ↺ Reset Crop: Re-centers the image inside the frame and resets zoom to 1.0x.

* High-Performance Photo Pipeline:
  Lightweight background thumbnail and preview generation powered by native Rust 
  image engines. Original multi-megabyte image files remain untouched and are only 
  accessed during final high-resolution export.

* Dual-Format Project Persistence:
  - Compressed Single-File Archive (.afsn): Ultra-compact project package with 
    embedded previews and SQLite database.
  - Self-Contained Project Folder: Complete project directory bundle including 
    copied original photos for 100% offline archival and sharing across workstations.

* High-Resolution Print Export:
  Export album spreads at true 300 DPI in uncompressed TIFF, maximum quality JPEG, 
  or Multi-Page PDF. Supports Full Panoramic Spreads, Left/Right Page Splitting, 
  and custom color profiles.

* In-App Update Checker:
  Check for software updates directly through GitHub Releases with changelog 
  previews and one-click installer downloads.


[ 4. KEYBOARD SHORTCUTS REFERENCE ]
--------------------------------------------------------------------------------
Canvas & Navigation:
  * Spacebar + Drag            : Pan / Move Canvas
  * Ctrl + Mouse Wheel         : Zoom In / Zoom Out Canvas
  * Ctrl + 0                   : Fit Spread to Screen (100% View)
  * Left / Right Arrow         : Previous / Next Spread

Selection & Editing:
  * Click                      : Select Frame
  * Shift + Click              : Multi-Select Additional Frames
  * Ctrl + A                   : Select All Frames on Spread
  * Shift + Drag Frame         : Orthogonal Constraint Drag (Straight Horizontal / Vertical)
  * Arrow Keys                 : Nudge Selected Frame(s) by 1mm
  * Shift + Arrow Keys         : Nudge Selected Frame(s) by 10mm
  * Ctrl + C / Ctrl + V        : Copy & Paste Frame(s)
  * Ctrl + D                   : Duplicate Selected Frame(s)
  * Delete / Backspace         : Delete Selected Frame(s)
  * Ctrl + G / Ctrl + Shift + G: Group / Ungroup Selected Frames

Drag & Drop Photo Actions:
  * Drag photo to empty canvas : Add new photo frame
  * Drag photo onto frame      : Overlay / Stack photo freely
  * Hold ALT + Drag onto frame : 🔄 Replace existing photo with new photo
  * Double-Click Frame         : Enter In-Frame Interactive Crop Mode
  * Enter / Esc                : Exit Crop Mode


[ 5. UPDATES & SUPPORT ]
--------------------------------------------------------------------------------
Software Updates:
  To check for the latest releases, open AFSNSmartAlbum and click "Updates" on 
  the top header or "Check Updates" in the About dialog.
  Releases are published at: https://github.com/asrofims/AFSNSmartAlbumMac/releases

Contribution & Donations:
  AFSNSmartAlbum is an independently developed application. If this tool helps 
  your photography business or print production workflow, voluntary contributions 
  can be made via QRIS in the "About" dialog or "Support Developer" modal.


[ 6. LICENSE & CREDITS ]
--------------------------------------------------------------------------------
AFSNSmartAlbum is copyright © AFSN - Asrofims. All rights reserved.

Built with Open Source technologies:
  * Tauri (MIT / Apache-2.0)
  * React & TypeScript (MIT)
  * Konva.js (MIT)
  * SQLite (Public Domain)
  * Vite (MIT)
  * libvips / Rust Image (LGPL-2.1 / MIT)

================================================================================
Thank you for using AFSNSmartAlbum!
================================================================================
