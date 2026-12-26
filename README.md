# SimCity (1989) – Web Edition

A minimalist web wrapper to play the original 1989 city-building simulator **SimCity** directly in your browser using [js-dos](https://js-dos.com).

👉 **[PLAY NOW ONLINE](https://github.io)**

---

## 🖱️ Controls

| Input | Action |
| :--- | :--- |
| **Left Click** | Build / Select Tool |
| **Arrow Keys** | Scroll City Map |
| **Esc** | Options / Speed Menu |

---

## 💻 How to Run Locally
Because modern browsers block local `.jsdos` bundles when opened directly via `file://`, you need a local web server to run it offline:

1. Clone this repository or download the latest `.zip` from the [Releases](../../releases) page.
2. Open a terminal inside the project folder and start a local server:
   * **Python:**
     ```bash
     python -m http.server 8000
     ```
   * **Node.js:**
     ```bash
     npx serve
     ```
   * **VS Code:** Open the folder and click **Go Live** (using the *Live Server* extension).
3. Open `http://localhost:8000` in your browser and click **PLAY**.
