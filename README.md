# Street Eye

**Bangladeshi Number Plate Reader for Android (Bangla & English, works offline)**

---

## Overview

**Street Eye** is an Android app that reads Bangladeshi number plates with the phone camera, from a live camera, a photo, a gallery picture or a video. Plate text is shown in Bangla and English, and every plate is saved as a record with its picture, date and time. Everything runs on the phone. The app has no INTERNET permission in its core reading features, so plates and photos never leave the phone unless the user exports or shares them.

It is a student research prototype built for the NSU CSE498R project, using the BanglaLPR V5 reading engine.

Download the APK (`StreetEye.apk`, version 1.5) from GitHub Releases, tag `apps-2026-12-17`.

---

## App Screenshots

| Live Start | Plate Found | First Check (1 of 3) |
| :---: | :---: | :---: |
| ![Live start](docs/images/phone-live-start.png) | ![Plate found](docs/images/phone-plate-found.png) | ![First check](docs/images/phone-check-1-of-3.png) |

| Verified 2 of 3 | Verified 2 to 3 | Verified 3 of 3 |
| :---: | :---: | :---: |
| ![Verified 2 of 3](docs/images/phone-verified-2-of-3.png) | ![Verified 2 to 3](docs/images/phone-verified-2-to-3.png) | ![Verified 3 of 3](docs/images/phone-verified-3-of-3.png) |

| Saved Record | Live Scan | Photo Result |
| :---: | :---: | :---: |
| ![Saved record](docs/images/phone-saved-record.png) | ![Live scan](docs/images/phone-live-scan.png) | ![Photo result](docs/images/phone-photo-result.png) |

> These screenshots are from a real Android phone running version 1.4 (16 Dec 2026). Version 1.5 has a slightly different camera page.

---

## How the App Works

### 1. Install & First Start
- **Install:** open `StreetEye.apk` on the phone and allow installing from that source.
- **First start:** a short splash, then four welcome pages (Skip on each). The top-left button switches between English and বাংলা.
- **Engine ready:** the reading engine loads in the background. Home shows *Engine ready* when it is done.

### 2. Live Camera
- **Read plates live:** point the back camera at vehicles. Each plate gets a box and a check count (1/3, 2/3, 3/3).
- **Verified readings:** a green box means both character readers agree. Each Verified reading is saved right away, up to three times per plate.
- **Blurry plates:** a reading from a blurry frame is saved and marked *blurry*. A sharp reading of the same number replaces it.
- **Night:** after dark the phone light turns on by itself, and night reading is used from 18:00 to 06:00.
- **Zoom (1.5):** a zoom bar above the tabs. Zoom is by hand only.
- **Moving cars:** a shutter setting for fast cars, where the camera allows it.

### 3. Take Photo & Gallery
- **Take photo:** one picture. Every plate in it is read and saved.
- **No plate:** a photo without a readable plate goes to the phone gallery (`Pictures/Street Eye`), like a normal camera photo.
- **From gallery:** read a photo or a video from the phone gallery. A video is read at 4 frames a second, and a plate is saved when 3 frames agree.
- **Share into Street Eye:** pictures and videos can also be sent to Street Eye from another app.

### 4. Video (1.4)
- **Record and read:** the red button records a video with sound while plates are read and saved, as in Live scan.
- **Gallery:** the video is saved to the phone gallery (`Movies/Street Eye`).

### 5. Records
- **Search:** find a record by any part of the number, in Bangla or English digits.
- **Record page:** the original picture, the plate picture, the number, status (Verified, Likely or Check manually), date, time and source.
- **Actions:** share an image card, save the image card to the gallery, copy the number, edit the number, or delete the record.
- **Location (1.2):** each camera plate saves the phone's place, with a small map on the record page.
- **Note (1.2):** add a note of up to 1,000 characters to any record.

### 6. Export
- **One zip:** `plates.csv`, `results.html` and the picture folders.
- **results.html:** one row per plate with the picture and the Bangla and English text. It opens offline in any browser.
- **Save or share:** *Save to phone* puts the zip in `Download/StreetEye`; *Share* sends it with any app.

### 7. Privacy & Permissions
- **Private storage:** plates, pictures and the CSV are kept in the app's private folder. Other apps and a USB cable cannot reach them.
- **Camera and vibrate:** for reading plates and the phone alert on each save.
- **Location:** for the place of each camera plate. Asked once; plates are still saved if the user says no.
- **Internet:** only for the small Google map on a record page, and for the trial check.
- **Microphone:** only for sound in Video, asked on the first recording.
- **Trial check (1.3):** sends only the device status (device ID, model, app version and check times). Plates, photos and GPS never go online.

### 8. Street Eye Auto
- **Second app:** Street Eye Auto is built from the same code, and installs next to Street Eye.
- **Auto photo:** when Live sees a plate it cannot verify, it takes a full photo by itself and reads it.
- **Fewer features:** it has no location, no notes, no trial check, no Video tab and no internet.

---

## Tech Stack

- **Platform:** Android (Java), Android 7.0 and newer, ARM phones
- **Reading engine:** BanglaLPR V5 with ONNX Runtime (plain CPU), with YOLO plate detectors and character readers
- **Camera:** CameraX (preview, frame reader and video streams)
- **Storage:** SQLite database, CSV and picture folders in private app storage
- **Maps & Location:** Google Maps SDK and Android location services
- **Trial check (1.3):** Firebase anonymous sign-in and Firestore (free plan)
- **Languages:** English and Bangla, with all screens and guides translated

---

## Known Limits

- **Real phone testing:** the phone screenshots are from version 1.4 on one real phone. Version 1.5 was tested on BlueStacks (Android 9); the wider set of phones is not tested yet.
- **Android 10 and newer:** the 1.5 photo and video save path (MediaStore) is not yet checked on those versions.
- **Google map:** the map needs a Google Maps key with billing enabled.
- **Trial lock:** when the server says the phone is blocked or the trial has ended, reading stops until the server allows it again. Records can still be opened and exported.
- **Accuracy:** plate reading is a research prototype and can make mistakes, especially for moving cars and at night. Check the picture before you use a reading.

---

## Developer

- **Project:** Street Eye, NSU CSE498R research project (Fall 2026), North South University
- **Supervisor:** Dr. Md. Mansur ul Mulk (MSLK), Assistant Professor, Dept. of ECE
- **Developers:** MD. Rokib Hasan Oli, Md. Yousuf, Md Rakibul Hasan, Tashfia Adiba Zaman Nizhum
