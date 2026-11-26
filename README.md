# Kuberlaxmi Android App (APK)

## APK बनवण्याचे सोपे मार्ग (कॉम्प्युटरवर Android Studio नको)

### मार्ग 1 — GitHub (फुकट, सर्वात सोपा)
1. github.com वर खाते उघडा (नसेल तर) → **New repository** → नाव `kuberlaxmi` → **Private** → Create.
2. नवीन repository मध्ये **uploading an existing file** वर क्लिक करा.
3. या zip मधले **सगळे फोल्डर/फाइल** (`app`, `.github`, `build.gradle`, `settings.gradle`, `gradle.properties`) ओढून टाका → **Commit changes**.
   (टीप: `.github` फोल्डर वरचा दिसत नसेल तर Show hidden files चालू करा.)
4. वरच्या **Actions** टॅबमध्ये जा → **Build APK** → **Run workflow**. 3–5 मिनिटांत हिरवा ✔ येईल.
5. त्या run वर क्लिक करा → खाली **Artifacts → Kuberlaxmi-APK** डाउनलोड करा → zip उघडून `app-debug.apk` मिळेल.
6. APK फोन/TVS i9200 वर पाठवा → उघडा → "Install unknown apps" ला परवानगी द्या → Install.

### मार्ग 2 — Android Studio
Android Studio मध्ये हा फोल्डर Open करा → Build → Build APK(s).

## Printer
* **Bluetooth mobile printer:** आधी फोनच्या Settings → Bluetooth मध्ये printer **Pair** करा (PIN साधारण 0000 किंवा 1234). मग app मध्ये प्रिंट दाबा.
* **TVS i9200 (built-in printer):** काही करायची गरज नाही, app आपोआप ओळखतो.
* Auto मोडमध्ये: आधी built-in printer, तो नसेल तर pair केलेला जो Bluetooth printer चालू आणि जवळ असेल तो.
* Printer बदलायचा/तपासायचा असेल तर: पावती उघडल्यावरचे **Change Printer** बटण → यादीतून निवडा, किंवा **Test Print**.
* Android 12+ वर पहिल्यांदा "Bluetooth परवानगी" विचारली तर **Allow** करा.

## नंतर HTML update करायची असेल तर
1. GitHub repository मध्ये `app/src/main/assets/index.html` ही फाइल उघडा → ✏️/Upload करून नवीन HTML ने बदला (नाव तेच `index.html` ठेवा) → Commit.
2. Actions आपोआप नवीन APK बनवेल (किंवा Run workflow दाबा) → नवीन `app-debug.apk` डाउनलोड करा.
3. तो जुन्या app वर **थेट install** करा (uninstall करू नका) — सगळा डेटा तसाच राहतो. यासाठी `app/kuberlaxmi.keystore` कधीही बदलू/काढू नका.
4. प्रत्येक नवीन build साठी `app/build.gradle` मधला `versionCode` 1 ने वाढवा (2, 3, 4…) — नाहीतर काही फोन update नाकारतात.
