# Speak Street 3D — İngilizce Konuşma Sokağı (hafif sürüm)

Bu repo **sadece `index.html`** (yaklaşık 2 MB) içerir. Doğal İngilizce sesler ilk açılışta
internetten kendiliğinden iner ve tarayıcıda saklanır; sonraki açılışlarda internetsiz çalışır.

- Ses motoru: Piper (https://github.com/OHF-Voice/piper1-gpl, GPL-3.0)
- Ses modeli: `en_US-libritts_r-medium` — https://huggingface.co/rhasspy/piper-voices (LibriTTS-R, CC BY 4.0)
- Kadın (390) / erkek (246) / çocuk-ince (97) ses ayrımı index.html içinde hazır.
- Çalıştırıcılar: onnxruntime-web 1.18 ve piper-wasm (cdn.jsdelivr.net üzerinden)

## Yayınlama (GitHub Pages)
1. Yeni repo aç, `index.html` ve `README.md` dosyalarını yükle.
2. Settings → Pages → Branch: `main` / `(root)` → Save.
3. Birkaç dakika sonra `https://KULLANICIADI.github.io/REPO/` adresinden aç.

İlk açılışta yaklaşık 100 MB ses verisi iner (bir kez). Okulda çok sayıda öğrenci aynı anda
ilk kez açacaksa önce okul ağında bir kez açıp denemen iyi olur.
