# Copenstick App — Sales Pitch

## Why This Is Different

Copenstick isn't a bakery or a zoo. You sell high-value precision machinery to workshops in 14+ countries. Your customers are skilled joiners and fabricators, not consumers. So the app isn't about ordering croissants — it's about turning a one-time machine sale into a **lifetime digital relationship**.

This app makes Copenstick the **first joinery machinery manufacturer with a connected platform**. Nobody else is doing this. That's a massive competitive advantage.

## The Opportunity

Right now, after a machine ships:
- **Support is reactive** — customer calls when something breaks
- **Parts ordering** is manual — phone, email, "what part number do I need?"
- **Custom tooling requests** involve email chains with PDF attachments
- **Training** means sending an engineer or hoping YouTube covers it
- **Machine performance** is invisible — no one knows how efficiently it's running
- **International support** is expensive — you can't fly to Pennsylvania for every issue

## The Solution: The Copenstick Companion App

Every machine ships with the app. It becomes part of the product.

## Key Features

### 1. Live Machine Dashboard (IoT) 📊
**This is the big one.**

A small IoT module (£15 ESP32 or Raspberry Pi Pico W) connects to the machine and reports to the app via WiFi or BLE:
- Cycle count (today / this week / lifetime)
- Average cycle time per piece
- Spindle runtime hours
- Production throughput graphs

**But here's the killer:** Predictive maintenance alerts.
- "Cutter wear at 92% — order replacement now" (before it affects quality)
- "Spindle bearing service due at 2,000 hours — schedule maintenance"
- "Unusual vibration detected — check alignment"

**For Copenstick:** This drives recurring spare parts revenue. Instead of customers running cutters until they're blunt, the app tells them to reorder. One tap. Parts shipped.

**For the customer:** Less downtime, better quality, predictable maintenance costs.

### 2. AR Setup Assistant 🔧
Point the phone at the machine. Augmented reality overlays guide setup:
- "Step 3: Set table angle to 22.5°" (arrow points to the adjustment)
- "Step 5: Position fence 45mm from blade" (measurement overlay)
- Interactive checklist: ✅ Mount cutter → ✅ Set speed → 🔵 Adjust angle

**Why it matters:**
- New operators get up to speed in hours, not days
- Reduces costly setup errors
- Fewer support calls to Copenstick
- Works in any language (visual, not text-dependent) — huge for international customers

### 3. One-Tap Spare Parts 🛒
The app knows which machine you own. It only shows compatible parts:
- "Your SDL uses HSS-E profile cutters — reorder here"
- "Recommended: order 2 sets to avoid downtime"
- Push notification when wear sensors suggest replacement

**Currently:** Customer phones up, describes the part, Copenstick looks it up, emails a quote, customer confirms. 3-4 touchpoints.
**With app:** Tap, tap, ordered. One touchpoint.

### 4. Custom Tooling Portal 📐
Copenstick's bespoke tooling service is a huge differentiator. The app supercharges it:
- **Photo scan:** Take a picture of a timber cross-section, AI extracts the profile shape
- **DXF upload:** Send drawing files directly from phone or cloud storage
- **Track progress:** Design → CNC Grind → Quality Check → Dispatch
- **Chat with engineer:** In-app messaging, no email chains

Turns a 7-9 week process into something visible and professional at every stage.

### 5. Remote Video Support 🌍
You ship to 14+ countries. You can't fly everywhere.

**App enables:** Customer opens video call with Copenstick engineer. Points phone at machine. Engineer sees exactly what they see through AR view. Guides them through the fix in real-time.

Cost of a video call: £0
Cost of sending an engineer to Texas: £2,000+

### 6. Video Tutorials & Training 🎥
Machine-specific content, searchable, downloadable for offline use:
- "How to change cutters on the SDL" (3 min)
- "Setting up the TDL for half-lap cassettes" (7 min)
- "Safety checklist before first use" (2 min)
- "Troubleshooting: spindle vibration" (4 min)

Operators watch on the workshop floor, right next to the machine.

### 7. Production Analytics 📈
Weekly reports emailed or viewed in-app:
- Total parts machined this week
- Average cycle time trend (getting faster or slower?)
- Downtime events
- Cutter life remaining
- Cost-per-sash calculation

**For workshop owners:** Proves the machine's ROI. "This SDL saved us 14 hours this week."
**For Copenstick sales:** "Here's real data from existing customers showing 240% faster cycle times."

### 8. Service & Maintenance Log 📋
Digital record of every service, part replacement, and calibration. Scheduled reminders. Photo evidence of completed work. Exportable PDF for:
- Insurance compliance
- HSE audits
- Resale value documentation

## The Revenue Model

This isn't just a free app — it's a **recurring revenue platform:**

| Stream | How |
|---|---|
| IoT hardware | Sell or include the £15-30 sensor module with each machine |
| Spare parts | Frictionless in-app ordering, driven by predictive alerts |
| Custom tooling | Streamlined ordering = more tooling jobs |
| Premium support | Video call support as a paid tier for international customers |
| Analytics subscription | Advanced production reporting as a monthly add-on |
| Training content | Premium video courses for advanced techniques |

## The Competitive Moat

Name one joinery machinery manufacturer with:
- IoT machine monitoring
- AR setup guides
- Predictive maintenance alerts
- In-app spare parts ordering
- AI-assisted tooling profile scanning

**None of them.** This puts Copenstick in a completely different category. You're not just selling a machine — you're selling a platform.

## Why Flutter + IoT?

- **Flutter:** iOS + Android, one codebase, beautiful UI
- **ESP32/Pico W:** £15 IoT module, BLE + WiFi, industrial-grade
- **Firebase:** Real-time data sync, push notifications, authentication
- **ARCore/ARKit:** Native AR on modern phones, no extra hardware needed
- **WebRTC:** Peer-to-peer video calls, low latency

## The Pitch in One Line

*"Every Copenstick machine becomes a connected, intelligent tool — and you never lose touch with a customer again."*

## Next Steps

1. ✅ Mockup screens (done)
2. Meet to discuss IoT integration and machine data points
3. Pilot with one machine model (SDL?)
4. Build MVP: dashboard + parts ordering + video support
5. Roll out IoT module with new machine sales

---

*Prepared by OCS Consulting*
