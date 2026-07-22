# TrueBacktest 📈

**A high-performance financial backtesting engine tailored for Global Forex, Crypto, and Gold markets.**

> **Note:** TrueBacktest is currently in active development as a proprietary SaaS platform. This repository serves as an architectural showcase, highlighting the system design, data pipelines, and core engineering principles behind the platform.

📹 **[Watch the 3-Minute Demo / Technical Walkthrough on Loom](LINK_TO_YOUR_LOOM_VIDEO)**

---

## 🚀 The Problem

Retail traders in global markets lack accessible, high-speed tools to historically backtest their strategies across complex assets like Forex, Crypto (BTC, ETH), and Gold. Existing solutions either suffer from slow data-loading times due to massive historical datasets or lack an intuitive, web-native interface.

**TrueBacktest** solves this by pre-calculating and serving aggregated market data through a highly optimized backend, delivering seamless chart loading and instant strategy validation.

---

## 🛠 Tech Stack

*   **Frontend:** Next.js, React (MERN Stack ecosystem)
*   **Backend:** Node.js, Express
*   **Database / Storage:** MongoDB, Cloudflare R2 (Object Storage)
*   **Architecture:** Async-first, decoupled client/server model

---

## 🧠 System Architecture & Engineering Highlights

To bypass the latency typically associated with rendering heavy financial charts, I engineered a custom data aggregation pipeline. 

### 1. High-Speed Data Aggregation (Cloudflare R2)
Fetching raw tick data or unoptimized daily candles from a standard database causes severe bottlenecks. To solve this:
*   I designed a system to pre-calculate daily trading files for major assets (BTC, ETH, etc.).
*   These static, optimized data chunks are stored in **Cloudflare R2**.
*   **Result:** The Next.js frontend fetches these pre-computed files directly from the edge, reducing chart loading times from seconds to milliseconds.

### 2. Scalable Backend API
The backend acts as the orchestrator, handling user authentication, saving backtest states, and managing subscription tiers. By offloading the heavy data delivery to Cloudflare R2, the Node/Express server remains lightweight and highly responsive.

### 3. State Management & Frontend Performance
Built a robust Next.js frontend capable of handling dense data visualizations without dropping frames. The UI is designed to mimic professional trading environments (similar to FX Replay), prioritizing user experience and fluid interactions.

---

## 👨‍💻 About the Developer

I am a Full-Stack Web Developer specializing in the MERN stack and Next.js, with a strong focus on building scalable SaaS products. I have previously interned as a web developer where I shipped live production code, and I thrive in asynchronous, fast-paced startup environments.

**Let's Connect:**
*   [LinkedIn](www.linkedin.com/in/manju-nath-87460927a)
*   [Email](manjunath1232005@gmail.com)
