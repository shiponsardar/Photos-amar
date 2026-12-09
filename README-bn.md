# Amar Photos – APK বানানোর নিয়ম (Android Studio ছাড়া)

1. github.com এ একটা ফ্রি account খুলুন → New repository (Private রাখুন)।
2. এই ফোল্ডারের সব ফাইল (www, .github, package.json, capacitor.config.json) repository-তে upload করুন।
   (.github ফোল্ডার সহ upload করা জরুরি।)
3. Repository → Actions ট্যাব → "Build APK" → Run workflow।
4. ৫-১০ মিনিট পর কাজ শেষ হলে ওই run খুলে নিচে Artifacts থেকে **AmarPhotos-APK** ডাউনলোড করুন (zip খুললে app-debug.apk)।
5. ফোনে APK install করুন (Unknown sources allow করতে হবে)।
6. App খুলে login করুন → Settings → "অটো ব্যাকআপ চালু" দিন।

## সীমাবদ্ধতা
- ব্যাকআপ শুধু app খোলা থাকলে (স্ক্রিন অন) চলে; background service পরের ধাপে।
- Telegram ব্লক থাকলে VPN লাগবে।
- বড় ভিডিও RAM বেশি নেয়; Settings-এর max size দিয়ে সীমা দিন (ডিফল্ট ২০০MB)।
- মুছে ফেলার আগে সবসময় নিশ্চিত হোন; "free up space" এখনো নেই।
