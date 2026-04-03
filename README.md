# Copenstick — Mobile App Concept

A mobile app concept for [Copenstick](https://copenstick.co.uk/), a precision joinery machinery manufacturer in Horsham, West Sussex. Made in Britain, installed in 14+ countries.

## ⚙️ What Is This?

A companion app that turns every Copenstick machine into a connected, supported, and intelligent tool — from purchase through production to maintenance. Not just an app, but a digital service layer that differentiates Copenstick from every competitor.

## 📱 Key Features

### 📊 Live Machine Dashboard (IoT)
Connect a small IoT module (Raspberry Pi/ESP32) to the machine. The app shows real-time stats: cycle count, average cycle time, spindle RPM, runtime hours, and production charts. Predictive alerts: "Cutter wear at 92% — order replacement now." This turns a one-time machine sale into an ongoing digital relationship.

### 🔧 AR Setup Assistant
Point the phone camera at the machine. AR overlays guide the operator through setup step-by-step: "Set table angle to 22.5°", "Position fence 45mm from blade." Reduces setup errors, cuts training time for new operators, and means fewer support calls for Copenstick.

### 🛒 Spare Parts & Tooling Store
One-tap ordering for replacement cutters, bearings, belts, and safety guards. The app knows which machine you own, so it only shows compatible parts. "Your SDL uses HSS-E cutters — reorder here." Push notification when wear sensors suggest it's time.

### 📐 Custom Tooling Request
Photograph a timber cross-section or upload a DXF. AI-assisted profile detection extracts the moulding geometry. Submit directly to Copenstick's tooling engineers. Track progress through design → CNC grind → dispatch. No more email chains with PDF attachments.

### 🎥 Video Tutorials & Knowledge Base
Machine-specific setup guides, maintenance videos, safety training, and troubleshooting. Searchable, offline-capable. "How to change cutters on the SDL" — watch on the workshop floor.

### 📋 Service & Maintenance Log
Digital maintenance history for every machine. Schedule reminders: "Spindle bearing service due at 2,000 hours." Log completed maintenance with photos. Exportable for insurance and HSE compliance.

### 🌍 Remote Commissioning Support
Copenstick ships worldwide with "remote commissioning support." The app enables video calling directly to a Copenstick engineer. Screen-share the AR view so the engineer can see what the customer sees. Point at the machine, get guided help in real-time.

### 📈 Production Analytics
Weekly/monthly reports: total parts machined, average cycle times, downtime analysis, cutter life tracking. Helps workshop owners optimise their production and justify the machine's ROI to their business.

## 💰 Business Value

| Benefit | Impact |
|---------|--------|
| IoT dashboard | Turns one-time sale into ongoing digital relationship |
| Predictive maintenance | Drives recurring spare parts & tooling revenue |
| AR setup | Reduces support calls, cuts operator training time |
| Spare parts store | Frictionless ordering = more aftermarket revenue |
| Custom tooling portal | Streamlines bespoke orders, reduces email overhead |
| Video support | Cheaper than sending engineers on-site, especially internationally |
| Production analytics | Proves ROI to customers, supports sales conversations |
| Competitive moat | No joinery machinery competitor offers this — first mover advantage |

## 📱 Tech Stack

- **Framework:** Flutter (Dart)
- **Platforms:** iOS + Android from single codebase
- **IoT:** ESP32/RPi Pico W with BLE or WiFi → Firebase/MQTT
- **AR:** ARCore (Android) / ARKit (iOS)
- **Backend:** Firebase (Auth, Firestore, Cloud Messaging, Storage)
- **Video:** WebRTC for remote support calls
- **E-commerce:** Stripe for parts ordering

## 🖼️ Mockups

- **Home Screen** — Dashboard with machine status, tooling, support, and parts
- **Machine Dashboard** — Live IoT telemetry with production stats and wear alerts
- **AR Setup Assistant** — Step-by-step augmented reality machine setup guide
- **Custom Tooling Request** — AI-assisted profile scanning and tooling order submission

## Status

🟡 **Pitch phase** — Mockups and concept ready. Awaiting client meeting.

---

Built by OCS Consulting
