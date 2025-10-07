AURA — DCRM Classifier (No-Code, Free Prototype)

───────────────────────────────────────────────

📁 Folder Structure

AURA_Prototype/
├── index.html             ← Web dashboard
├── model_export/          ← TensorFlow.js model (model.json + weights.bin)
│   ├── model.json
│   └── group1-shard*.bin
├── images/                ← Optional test waveform images
│   ├── Healthy/
│   └── Faulty/
└── README.txt             ← This file

───────────────────────────────────────────────

🛠 Features

1. Upload waveform image (Healthy/Faulty)  
2. Displays prediction: Healthy / Faulty  
3. Shows confidence score (%)  
4. Fully compatible with TensorFlow.js  
5. 100% free, no coding knowledge required  
6. Can be hosted professionally on GitHub Pages  

───────────────────────────────────────────────

📌 How to Run Locally

1. Keep the folder structure as shown above.  
2. Open 'index.html' in a modern browser (Chrome / Edge / Firefox).  
3. Upload a waveform image.  
4. Wait a few seconds for AI prediction.  
5. Result (Healthy/Faulty + confidence) will appear below the image.  

───────────────────────────────────────────────

📌 How to Host on GitHub Pages

1. Create a free GitHub account: https://github.com/  
2. Create a new repository (e.g., 'aura-prototype').  
3. Upload the entire AURA_Prototype folder contents (index.html + model_export + images).  
4. Go to Settings → Pages → Branch: main → / (root) → Save  
5. GitHub Pages will provide a live URL:  
   https://username.github.io/aura-prototype/  

───────────────────────────────────────────────

📌 Notes

- Ensure 'model_export' folder contains the downloaded TensorFlow.js model.  
- For best results, upload waveform images of size 224x224 px.  
- You can optionally use 'images/' folder for testing before deploying.  
- Works fully in-browser; no Python or server required.  

───────────────────────────────────────────────

Enjoy your AURA — AI-powered DCRM Classifier! 🚀
