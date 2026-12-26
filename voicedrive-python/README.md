# VoiceDrive Assistant — Python/Kivy

यह स्वतंत्र VoiceDrive repository है। Ludo project से इसका कोई code या branch साझा नहीं है।

## APK build
GitHub Actions में **Build VoiceDrive Python APK** workflow `main` branch पर push के बाद चलेगा। APK सफल build होने पर Actions artifact `VoiceDrive-Python-debug-apk` में मिलेगा।

## अभी उपलब्ध काम
- Kivy आधारित Python Android interface
- Android shared-storage summary और permission request
- Accessible files scan और SHA-256 duplicate detection
- Duplicate हटाने से पहले confirmation

## अधूरी सुविधाएँ / सीमाएँ
- वास्तविक Android फोन पर testing बाकी है। Android 11+ पर all-files access अनुमति Settings में देनी होगी; Android की protected directories scan नहीं होंगी।
- Voice recognition और Hindi text-to-speech bridge अभी अधूरे हैं।
- Linux tab असली Kali Linux नहीं चलाता। Kali NetHunter/proot runtime अलग से integrate और test करना बाकी है।
- इसलिए इसे अभी पूर्ण/production-ready app न मानें।
