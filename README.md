# BTC Options Lab

Delta Exchange India वरील BTC ऑप्शन्ससाठी एकाच फाइलचं कॅल्क्युलेटर (`index.html`). सर्व्हर नाही, इन्स्टॉल नाही. उघडलं की चालतं.

## GitHub वर टाकण्याच्या पायऱ्या (फोनवरून / संगणकावरून)

1. github.com वर लॉगिन करा → वर उजवीकडे **+** → **New repository**.
2. नाव: `btc-options-lab`. **Public** निवडा (GitHub Pages साठी) → **Create repository**.
3. **uploading an existing file** वर क्लिक करा → झिपमधल्या **सगळ्या फाइल्स** (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`, `.gitignore`, `.nojekyll`) ओढून टाका → **Commit changes**.
   - झिप स्वतः अपलोड करू नका. आधी extract करा, मग आतल्या फाइल्स टाका.
4. **Settings → Pages** → *Source*: **Deploy from a branch** → Branch: **main**, folder: **/ (root)** → **Save**.
5. 1-2 मिनिटांत लिंक मिळेल: `https://<तुमचं-युजरनेम>.github.io/btc-options-lab/`. ती फोनवर उघडा आणि "Add to Home screen" किंवा Chrome मेनूमधून "Install app" करा.

## अपडेट कसं करायचं
नवी `index.html` मिळाली की रेपॉसिटरीत **Add file → Upload files** करून जुनी बदला → Commit.

## सुरक्षा (महत्त्वाचं)
- **API Key / Secret कधीही GitHub वर टाकू नका**, फाइलमध्ये लिहू नका. ॲपमध्ये ते फक्त तुमच्या फोनवर भरलं जातं.
- लाईव्ह ऑर्डरसाठी फक्त **Trading** परवानगी असलेली Key वापरा, **Withdraw नको**. Delta मध्ये शक्य असेल तर IP whitelist करा.
- Public रेपॉमध्ये फक्त ॲपचा कोड आहे, तुमचा डेटा (जर्नल, सेटिंग्ज) तुमच्या फोनच्या ब्राउझरमध्येच राहतो.
- हे गणिती साधन आहे, आर्थिक सल्ला नाही. ऑप्शन विक्रीत तोटा अमर्याद असू शकतो.

## फाइल्स
| फाइल | काम |
|---|---|
| `index.html` | पूर्ण ॲप (एकच फाइल) |
| `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` | फोनवर "Install app" / Home screen वर ॲपसारखं बसवण्यासाठी |
| `.nojekyll` | GitHub Pages ला फाइल जशी आहे तशी द्यायला सांगते |
| `.gitignore` | चुकून Key फाइल्स टाकल्या जाऊ नयेत |
v
