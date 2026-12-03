Beef Cuts Master 3D - Android project

โปรเจกต์นี้นำ index.html ที่ให้มาใส่ใน Android WebView เพื่อสร้างแอปติดตั้งบน Android

วิธีสร้าง APK:
1) ติดตั้ง Android Studio และ Android SDK Platform 35
2) แตกไฟล์ ZIP แล้วเปิดโฟลเดอร์ BeefCutsMaster3D-Android ใน Android Studio
3) รอ Gradle Sync ให้เสร็จ
4) เลือก Build > Build Bundle(s) / APK(s) > Build APK(s)
5) ไฟล์ APK จะอยู่ที่ app/build/outputs/apk/debug/app-debug.apk

ข้อกำหนด:
- minSdk 23 (Android 6.0 ขึ้นไป)
- แอปต้องใช้อินเทอร์เน็ตสำหรับโหลด Tailwind CSS, Google Fonts, Lucide และ Three.js จาก CDN ตามที่ HTML เดิมเรียกใช้
- localStorage เปิดใช้งานเพื่อเก็บรายการโปรดและคะแนนสูงสุดใน WebView
- applicationId: com.jo.beefcutsmaster3d
