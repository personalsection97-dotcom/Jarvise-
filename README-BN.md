# JARVIS Android APK Builder

এই প্রজেক্টে আপনার দেওয়া `index.html` ফাইলটি `www/index.html` হিসেবে রাখা হয়েছে।
GitHub Actions দিয়ে Android debug APK তৈরি করা যাবে—কম্পিউটার ছাড়াই Android ফোনের ব্রাউজার থেকে।

## মোবাইল দিয়ে APK বানানোর ধাপ

1. GitHub-এ লগইন/অ্যাকাউন্ট খুলুন।
2. `New repository` দিয়ে একটি repository তৈরি করুন; নাম দিন `jarvis-android`।
3. এই ZIP ফাইলটি ফোনে Extract করুন।
4. GitHub repository-তে `Add file` → `Upload files` থেকে ZIP-এর ভেতরের সব ফাইল/ফোল্ডার আপলোড করে `Commit changes` দিন।
   - ZIP ফাইলটিকে নিজে আপলোড করবেন না; ZIP Extract করে ভেতরের `www`, `.github`, `package.json`, `capacitor.config.json` আপলোড করবেন।
   - `.github` ফোল্ডারটি যেন বাদ না পড়ে।
5. Repository-র `Actions` ট্যাবে যান।
6. `Build JARVIS APK` workflow খুলে `Run workflow` চাপুন। প্রথমবার workflow push-এর পর নিজে থেকেও শুরু হতে পারে।
7. Build শেষ হলে run-এ ঢুকে `Artifacts` থেকে `JARVIS-debug-APK` ডাউনলোড করুন।
8. ZIP artifact Extract করুন। `app-debug.apk` ফাইলে চাপ দিয়ে Install করুন। Android চাইলে ব্রাউজার/ফাইল ম্যানেজারের জন্য “Install unknown apps” অনুমতি দিন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা ও নিরাপত্তা

- এটি একটি **debug APK**; নিজের ফোনে পরীক্ষা করার জন্য। Play Store release-এর জন্য আলাদা signed release build লাগবে।
- আপনার HTML-এ Gemini API key `localStorage`-এ রাখা হয় এবং সরাসরি browser request-এ ব্যবহৃত হয়। APK শেয়ার করলে key প্রকাশ/অপব্যবহারের ঝুঁকি থাকে। অন্য কাউকে APK দেওয়ার আগে server-side proxy ব্যবহার করুন এবং API key সীমাবদ্ধ রাখুন।
- Android WebView-এ `SpeechRecognition` সমর্থন ডিভাইসভেদে/ব্রাউজারভেদে ভিন্ন; সরাসরি hands-free microphone recognition কাজ নাও করতে পারে। Keyboard-এর voice typing আলাদা বিষয়।
- Camera, location, microphone এবং external app launch-এর আচরণ Android WebView permission/configuration-এর ওপর নির্ভর করে। APK ইনস্টল করলেই সব native feature স্বয়ংক্রিয়ভাবে নিশ্চিত হয় না।
- এই workflow-তে microphone/camera/location native permission plugin এখনো যোগ করা হয়নি। প্রয়োজন হলে পরের ধাপে Capacitor plugin দিয়ে যোগ করতে হবে।
