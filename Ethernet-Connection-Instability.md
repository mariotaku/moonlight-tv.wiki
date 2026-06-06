# "Unstable Connection" / Black Screen over Wired Ethernet

> [!TIP]
> **TL;DR** — If your stream shows **"unstable connection"** or a **black screen** over a wired connection, but works fine over Wi-Fi, the problem is almost certainly **not Moonlight**. It's a network issue caused by a **speed mismatch** between your fast PC and your slower TV. The quickest fix: **set your PC's network adapter to "100 Mbps Full Duplex."** Read on for why, and for better long-term fixes.

---

## Do these symptoms match?

You're likely hitting this issue if **several** of these are true:

- ✅ Moonlight shows **"unstable connection"** or **"connection error"**, often after a few seconds or minutes
- ✅ The screen goes **black**, or freezes, then briefly recovers and freezes again
- ✅ It happens over **wired Ethernet**, but streaming over **Wi-Fi works fine** (this feels backwards — wired should be better!)
- ✅ Network/frame drops shoot up; the on-screen stats show decoder latency as **"Not Available"**
- ✅ **Lower resolution or bitrate** sometimes works, **higher** always fails
- ✅ Your host PC has a **fast network card** (Gigabit, or 2.5GbE like Realtek 2.5G / Intel I225)
- ✅ **Steam Link or other devices** stream fine on the same network
- ✅ It started **"out of nowhere"** — possibly after a TV software update

If that sounds like your situation, keep reading.

---

## Why does this happen? (the short version)

Your **TV's built-in Ethernet port is only 100 Mbps** — even on expensive OLED models. Your gaming PC's network card is **10–25× faster** (1000 Mbps or 2500 Mbps).

When your PC sends video, it doesn't send it as a smooth trickle. Every so often it sends a **keyframe** — a complete picture — as one big, fast burst of data. Your PC fires that burst at full gigabit speed. But the path to your TV narrows down to 100 Mbps, like a 10-lane highway suddenly becoming a 1-lane road.

The network switch in the middle tries to buffer the burst, but its buffer is tiny. **Most of the burst gets thrown away.** The TV receives a broken keyframe, can't display it, and asks for another one — which also gets thrown away. That's the "unstable connection" loop.

```mermaid
flowchart LR
    PC["🖥️ Gaming PC<br/>1000+ Mbps NIC"] -->|"big keyframe burst<br/>at full speed"| SW["🔀 Switch / Router"]
    SW -->|"narrow 100 Mbps<br/>link to TV"| TV["📺 LG TV<br/>100 Mbps port"]
    SW -.->|"buffer overflows,<br/>~85% of burst<br/>dropped 🗑️"| X["❌ lost packets"]

    style PC fill:#cce5ff,stroke:#0066cc
    style TV fill:#ffe5cc,stroke:#cc6600
    style X fill:#ffcccc,stroke:#cc0000
    style SW fill:#e5e5e5,stroke:#666
```

### Why doesn't the network just slow the PC down?

Ethernet *has* a built-in mechanism for exactly this — it's called **flow control** (or "pause frames"). The switch is supposed to tell your PC *"slow down, I'm full."* But it only works if **both** the PC and the switch agree to use it. On a lot of consumer hardware, one side doesn't, so the switch has no way to apply the brakes — and it just drops the overflow silently.

### Why does Wi-Fi work but Ethernet doesn't?

Two reasons:

1. **The 100 Mbps limit is specific to the TV's *wired* port.** Over 5 GHz Wi-Fi, the TV can usually receive **much** faster than 100 Mbps — often 200–400+ Mbps. So the gigabit burst meets a far wider path (the "1-lane road" becomes 3–4 lanes) and doesn't get mass-dropped.
2. **Wi-Fi automatically re-sends lost data.** If a few packets are lost over the air, the Wi-Fi hardware quietly resends them at the link layer. The wired switch, by contrast, drops the overflow **silently and permanently** — nothing resends it.

💡 This is also why simply plugging a *faster* USB Ethernet adapter into the TV often **doesn't** fix it on its own: it widens the TV's port, but the overflow just moves upstream to the switch, which still drops bursts unless flow control is enabled (see Fix 2). Use 5 GHz Wi-Fi to confirm the diagnosis, then apply a wired fix below.

---

## How to test if this is your problem

The single most useful question: **does it work on Wi-Fi but fail on Ethernet?**

```mermaid
flowchart TD
    A["Stream is unstable / black screen"] --> B{"Try the same<br/>stream over Wi-Fi"}
    B -->|"Wi-Fi also fails"| C["Probably a different issue —<br/>see the main troubleshooting page"]
    B -->|"Wi-Fi works fine"| D["✅ Very likely this Ethernet issue"]
    D --> E["Apply a fix below"]

    style D fill:#ccffcc,stroke:#00aa00
    style C fill:#fff0cc,stroke:#cc9900
```

---

## Fixes (try in this order)

### ✅ Fix 1 — Force your PC's network card to 100 Mbps (easiest, works for everyone)

This removes the speed mismatch entirely. The whole path becomes 100 Mbps, so there's no burst for the switch to drop. **100 Mbps is plenty** for streaming up to ~80 Mbps bitrate, which covers 4K for most people.

**On Windows:**
1. Press `Win + R`, type `ncpa.cpl`, press Enter
2. Right-click your Ethernet adapter → **Properties** → **Configure…**
3. Go to the **Advanced** tab
4. Find **"Speed & Duplex"** in the list
5. Change the value from *Auto Negotiation* to **"100 Mbps Full Duplex"**
6. Click OK and restart your stream

| Pros | Cons |
|---|---|
| Works on any network, no extra hardware | Caps your PC's *total* network speed at 100 Mbps |
| Free, takes 30 seconds | Bitrates above ~80 Mbps may still struggle |

> [!WARNING]
> Keep your Moonlight **bitrate at or below ~80 Mbps** when using this fix. Above that, you'll run out of the genuine 100 Mbps capacity and the stream will struggle again — this time for real bandwidth reasons.

---

### ✅ Fix 2 — Enable Flow Control on a managed switch (best long-term fix)

If you have a **managed switch** (TP-Link Easy Smart, Netgear ProSafe, Mikrotik, Zyxel, UniFi, etc.), turning on **Flow Control** on the port your TV is connected to lets the switch properly slow down your PC instead of dropping data. This keeps your PC at **full gigabit speed** for everything else.

1. Log into your switch's admin page
2. Find **"Flow Control"** (sometimes under Port Settings or QoS)
3. **Enable it on the port the TV (or TV's adapter) is plugged into**
4. Save and restart your stream

With this, you can put your PC's adapter back to **Auto Negotiation** and stream at high bitrates (people run 4K HDR 120Hz at 95 Mbps this way).

| Pros | Cons |
|---|---|
| Keeps full gigabit speed on the PC | Requires a managed switch |
| Supports the highest bitrates | A little networking know-how needed |

---

### ✅ Fix 3 — Lower the bitrate (partial help only)

Lowering the bitrate makes the bursts smaller, which **can** help marginally — but on its own it often **isn't enough**, because even modest keyframes are bigger than the switch's buffer. Treat this as a band-aid, not a cure. Combine it with Fix 1 or Fix 2.

---

## Which fix should I use?

```mermaid
flowchart TD
    Start["Want to fix the Ethernet issue"] --> Q1{"Do you own a<br/>managed switch?"}
    Q1 -->|"Yes"| F2["Fix 2:<br/>Enable Flow Control<br/>on the TV's port"]
    Q1 -->|"No"| Q2{"Need bitrate<br/>above ~80 Mbps?"}
    Q2 -->|"No"| F1["Fix 1:<br/>Force PC NIC to<br/>100 Mbps Full Duplex"]
    Q2 -->|"Yes"| F4["Consider a managed switch,<br/>or accept ~80 Mbps cap<br/>with Fix 1"]

    style F2 fill:#ccffcc,stroke:#00aa00
    style F1 fill:#cce5ff,stroke:#0066cc
    style F4 fill:#fff0cc,stroke:#cc9900
```

---

## Frequently asked questions

**Will the Moonlight developers fix this in the app?**
No — and not because they don't want to. The data is being dropped by your *network switch* before it ever reaches the TV or the Moonlight app. No app can recover data that was thrown away on the wire. This is a hardware/network configuration issue. The good news is the fixes above are reliable.

**I bought a Gigabit USB Ethernet adapter for my TV and it got worse. Why?**
A faster adapter on the TV widens the link right up to the bottleneck (your switch), making the burst overflow worse, not better. A USB adapter only helps if you *also* enable flow control (Fix 2) — and even then, the built-in 100 Mbps port plus Fix 1 is usually simpler.

**Why did this start after a TV software update?**
A TV firmware/driver update can change how the TV's network port negotiates flow control with your switch. If it used to cooperate and now doesn't, the switch loses its ability to slow your PC down — and the dropping begins. The fixes above restore stable behavior regardless.

**It still doesn't work after trying these.**
Then it may be a different problem. Please open an issue and include:
- Whether it happens on **Wi-Fi vs Ethernet** on the *same TV*
- Your **host PC's network adapter** make/model (e.g. Realtek 2.5GbE, Intel I225)
- Whether **forcing 100 Mbps** changed anything
- Your TV model and webOS version

---

## For the curious — the technical details

This page is the friendly version. If you want the full breakdown — packet captures, the 802.3x pause-negotiation analysis, and bench measurements showing ~85% packet loss on keyframe bursts across a 1G→100M transition — see the detailed write-up in **[issue #581](https://github.com/mariotaku/moonlight-tv/issues/581)**.
