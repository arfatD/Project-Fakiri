# Project-Fakiri
Project Fakiri is a minimalist Android application built with .NET MAUI, designed to reduce **impulsive spending** and **doom scrolling** through intentional friction and environmental control.

This is not a traditional budgeting app.
The focus is behavioral correction introducing small, deliberate interruptions at the exact moment of poor decision-making.

---

### **Core Goals**

* Enforce a fixed monthly **Fakiri Fund** (impulse budget)
* Provide a **single-source-of-truth UI** (remaining balance as the primary focus)
* Introduce **friction before spending** (manual logging before purchase)
* Disrupt **doom scrolling behavior** (Instagram trigger + overlay reminder)
* Extend discipline beyond the app via **widget + wallpaper**

---

### **Key Features (v1 Scope)**

#### 1. Fakiri Fund System

* Monthly configurable allowance (default: AED 200)
* Real-time balance tracking
* Automatic reset on the 1st of each month

#### 2. Minimal Home Screen

* Single large number: remaining balance
* “Log Spend” action
* No charts, no analytics (intentional simplicity)

#### 3. Friction Log (Impulse Control)

* Input: item, amount, optional mood (stress / bored / hungry)
* Mandatory before spending
* Stored locally (SQLite)

#### 4. Doom Scrolling Interruption (Android)

* Detect Instagram app launch using Accessibility Service
* Display full-screen overlay with quote
* Optional delay (e.g., 5 seconds before dismiss)

#### 5. Quote System

* Predefined rotating quotes (doom scrolling, spending, discipline)
* Support for custom user-added quotes

#### 6. Widget (Android)

* Displays:

  * Remaining Fakiri Fund
  * Daily spend (optional)
  * Rotating quote (short)

#### 7. Static Wallpaper Generator

* Generates a minimal wallpaper with:

  * Remaining balance
  * Quote
* User manually sets as wallpaper

#### 8. Theme Customization

* Presets: Lime, Amber, Blood Red, White, Violet, Teal
* Optional custom hex color input

---

### **Tech Stack**

* .NET MAUI (UI + shared logic)
* Android platform APIs (Accessibility Service, Overlay)
* SQLite (local persistence)
* Android AppWidgetProvider (widget)
* Local notifications (reminders)

---

### **Non-Goals (v1)**

* No bank integration
* No expense categorization
* No charts or analytics dashboards
* No cloud sync

---

### **Success Criteria**

* User consistently logs impulse spending
* Reduction in untracked purchases
* Increased awareness during Instagram usage
* App remains lightweight, fast, and distraction-free

---

### **Notes**

This app is for **personal use (sideloaded)**.
Google Play compliance is not a priority due to Accessibility Service usage.

---

### **Suggested Sub-Issues**

Break this into separate issues:

* [ ] Project setup (.NET MAUI + Android config)
* [ ] Home screen UI (balance display)
* [ ] Fakiri Fund logic + monthly reset
* [ ] SQLite integration
* [ ] Log Spend screen
* [ ] Quote system (static + custom)
* [ ] Theme system (color switching)
* [ ] Android Accessibility Service (Instagram detection)
* [ ] Overlay screen implementation
* [ ] Widget implementation
* [ ] Wallpaper generator
* [ ] Permissions handling (Accessibility + Overlay)

---

If you actually follow this breakdown and do **1 issue per day**, you’ll have a working version in ~10–14 days.

If you try to build everything at once, you’ll stall.

