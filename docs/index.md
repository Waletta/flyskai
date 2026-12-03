# Privacy Policy for FlyskAI

*Last updated: December 1, 2026*

FlyskAI ("the App") is an open-source, non-commercial in-flight companion app created out of a passion for aviation. Your privacy is fundamental to our design: **FlyskAI does not track, collect, sell, or store your personal data.**

---

## 1. Information We Access and How It Is Used

### Precise and Approximate Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`)
* **Purpose:** The app accesses your device's hardware GNSS (GPS) receiver to compute and display your real-time ground speed, altitude, ground track, heading, and moving-map position during flight.
* **Ephemeral Processing Only:** Location coordinates are processed exclusively in-memory (RAM) in real time to draw your flight display. **Coordinates are never logged, stored on disk, or transmitted to any external server.**
* **Works in Airplane Mode — No Internet Required:** FlyskAI uses your phone's built-in GPS to show your speed, altitude, and position — no internet or mobile data needed. We highly recommend keeping your phone in **Airplane Mode during all flights** and simply turning on GPS/location. Fly safe! ✈️

### Device Sensors (Accelerometer, Gyroscope, Magnetometer)
* **Purpose:** Used strictly in real time to calculate pitch, bank (attitude indicator/artificial horizon), and vertical acceleration (turbulence indications).
* **Storage:** Sensor metrics are processed in real time at ~30 Hz and are discarded immediately after rendering. No sensor data is permanently saved or shared.

---

## 2. Third-Party Services & Map Tiles

### Mapbox Maps SDK
FlyskAI uses the **Mapbox Maps SDK** to render vector map tiles.
* When the device is online (e.g., prior to boarding), the SDK connects to Mapbox servers to download map tiles for rendering.
* Mapbox may collect anonymous device technical telemetry in accordance with their own policy. You can review the [Mapbox Privacy Policy here](https://www.mapbox.com/legal/privacy).
* **Current testing phase:** The app includes a project-provided Mapbox Access Token so maps render without any setup. This shared token will be removed in a future release.
* **Future releases:** Users will provide their own private Mapbox Access Token in the app settings, stored solely on your device's local private storage.
* **Tip:** Open the app once while online before your flight so map tiles are cached for offline viewing.


---

## 3. Data Retention and Deletion

* Because FlyskAI does not collect or transmit your personal data to any server, **we hold no user data to retain or delete.**
* Any local preferences (e.g., Imperial vs. Metric units, saved airport bookmarks, custom Mapbox tokens) are stored locally in the app's sandboxed storage. You can erase all data instantly by clearing the app data in Android Settings or by uninstalling the app.

---

## 4. Children’s Privacy

FlyskAI does not collect personal identifiable information from anyone, including children under the age of 13.

---

## 5. Aviation & Safety Disclaimer

FlyskAI is strictly an auxiliary tool intended for **passenger situational awareness and recreational purposes**. 
* It is **not** certified by the FAA, EASA, or any civil aviation authority.
* It must **never** be used as a primary or backup flight instrument, navigation aid, or reference for piloting an aircraft.
* Operating crew and passengers must always obey official airline cabin crew safety instructions and posted placards.

---

## 6. Open Source & Transparency

FlyskAI is open-source software licensed under the **Apache License 2.0**. You can inspect the source code to verify this privacy policy at:  
[https://github.com/Waletta/flyskai](https://github.com/Waletta/flyskai)

---

## 7. Contact Us

If you have questions, feedback, or concerns regarding this policy, feel free to open an issue on GitHub or reach out to:

* **Project Repository:** [https://github.com/Waletta/flyskai/issues](https://github.com/Waletta/flyskai/issues)
* **Developer:** Waletta
