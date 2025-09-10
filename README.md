**Nakshatra Sutra**:

---

# 🌌 Nakshatra Sutra

**Vedic Lifestyle in your Browser – by HashPal Labs**

Nakshatra Sutra is a **browser extension** that brings **daily Panchang, Vedic charts, and lifestyle guidance** directly into your browser.

✨ Your **personal Yogi** — sunrise, Nakshatra, Rahu Kaal, D9 chart, yoga poses, dress/jewelry suggestions, temple focus, and relationship tips — all in one lightweight extension.

---

## 🚀 Features

* 🌞 **Daily Panchang**

  * Sunrise & Sunset (location-aware)
  * Rahu Kaal, Gulika, Abhijit Muhurta
  * Moon phase, Nakshatra & Pada
  * Tithi, Yoga, Karana

* 🌀 **Vedic Astrology Charts**

  * South Indian style birth chart (D1)
  * Divisional chart Navamsa (D9) *(future update with Swiss Ephemeris)*
  * Quick chart stats

* 🧘 **Lifestyle Guidance**

  * Daily Yoga posture or breathing practice
  * Dress & Jewelry suggestions based on Nakshatra
  * Temple/Deity focus
  * Relationship guidance

* 🎨 **Beautiful UI**

  * Inspired by HashPal Labs design system
  * Dark mode toggle
  * Right-side quick tools panel

---

## 📦 Installation

### Developer Mode (Chrome / Edge)

1. Clone or download this repository.
2. Open your browser and navigate to:

   * `chrome://extensions/` (for Chrome/Edge)
3. Enable **Developer Mode** (top right).
4. Click **Load Unpacked** and select the `nakshatra-sutra/` folder.
5. Click the **Nakshatra Sutra** icon → it will open the **Dashboard** in a new tab.

---

## ⚙️ Tech Stack

* Pure **HTML + CSS + JavaScript** (no React, no frameworks).
* **Panchang calculations:** custom algorithms (Sunrise/Sunset, Rahu/Gulika, Moon phase).
* **Chart rendering:** SVG-based South Indian layout.
* **Storage:** LocalStorage — your data never leaves your device.

🔮 For **accurate planetary positions** (Moon longitude, Tithi, Nakshatra, Vargas):
Integrate **Swiss Ephemeris (swisseph)** → planned in upcoming versions.

---

## 📂 Project Structure

```
nakshatra-sutra/
├─ manifest.json         # Extension config
├─ background.js         # Opens dashboard in new tab
├─ dashboard.html        # Main UI
├─ css/
│  └─ style.css          # Styling (HashPal Labs design system)
├─ js/
│  ├─ storage.js         # Save/load user birth details
│  ├─ panchang.js        # Daily Panchang logic
│  ├─ charts.js          # South Indian chart renderer
│  └─ ui.js              # UI interactions and suggestions
└─ images/
   └─ icon_128.png       # Extension icon
```

---

## 🛠 Development

* Edit `dashboard.html` for UI changes.
* Update `panchang.js` for Panchang logic.
* Add chart logic in `charts.js` for D9, D10, etc.
* All assets are local — no external API calls.

Run changes by reloading the extension in `chrome://extensions/`.

---

## 🔒 Privacy

* Your **birth details are stored locally** in your browser.
* No data is sent to any server.

---

## 🌟 Roadmap

* ✅ Phase 1: Panchang + lifestyle tips
* ✅ Phase 2: Natal chart (D1) + Navamsa (placeholder)
* 🔮 Phase 3: Swiss Ephemeris integration → accurate Nakshatra, Tithi, Vargas
* 🔮 Phase 4: Notifications (daily Panchang reminders)
* 🔮 Phase 5: Premium features (multiple charts, festival reminders, shareable insights)

---

## 👨‍💻 Author

**HashPal Labs** – Building practical Vedic tools for modern life.
🔗 [Website](https://www.hashpallabs.com)
