---
label: "Installation"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/noregretsrvc/installation/
---

# NoRegretsRVC · Installation

NoRegretsRVC Beta 0.6.1 · Applio 3.7.2 · Gradio 6.33.0

**Kaggle.** Import the official notebook. Enable internet and select a GPU. Run Setup, then Launch. Gradio Share is the default. Localtunnel, Ngrok and Horizon are alternatives. Keep the temporary share link private.

**Lightning AI.** Import the Lightning notebook into a Studio. Run initial setup on CPU if needed, switch to a GPU before launching, then open the forwarded port 6969. Files persist across restarts. Idle shutdown defaults to 15 minutes after a job or one hour without a job, configurable in Settings. BF16 falls back to FP16 on unsupported GPUs such as T4.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Installation

Install Node.js 22 or later with npm on Windows, macOS or Linux. Open a terminal in the project folder and run the commands below. Open the local URL printed by the server and leave that terminal running. For a production frontend build use `npm run build`. Check types with `npm run lint`. If setup fails, check your Node version and read the first terminal error.

~~~bash
git clone https://github.com/HunterThatsMe/NoRegretsRVC.git
cd NoRegretsRVC
node --version
npm install
npm run dev
~~~


[Usage](usage.md) · [Cloud](cloud.md)
