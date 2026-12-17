# Offline Instagram 📱

Instagramga o‘xshash, Android uchun mahalliy (offline) foto/video kundalik ilovasi.

## Imkoniyatlar
- Telefoningizdan rasm yoki video tanlab post qilish
- Postlarga layk bosish
- Izoh yozish
- Profil nomini saqlash
- Postlarni telefonda saqlash (localStorage)
- Asosiy funksiyalar internet talab qilmaydi

## APK yaratish
1. GitHub repository ichida **Actions** bo‘limini oching.
2. **Build Android APK** workflow tugashini kuting.
3. Yashil muvaffaqiyatli run'ni oching.
4. **Artifacts** bo‘limidan `offline-instagram-apk` faylini yuklab oling.
5. ZIP ichidagi `app-debug.apk` faylini Android telefonga o‘rnating.

Har bir media fayl uchun 2 MB cheklov bor; telefon xotirasidagi brauzer/WebView ma’lumotlari tozalansa, ilova ichidagi saqlangan postlar ham o‘chishi mumkin.

## Muhim
Bu mustaqil offline ilova. Instagram akkauntlariga ulanmaydi; internet orqali boshqa foydalanuvchilar bilan post almashish, obuna va xabar yuborish funksiyalari yo‘q.
