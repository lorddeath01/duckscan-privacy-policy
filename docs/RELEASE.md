# คู่มือปล่อยแอป (Release)

## เวอร์ชัน

อัปเดตใน `pubspec.yaml`:

```yaml
version: 1.4.0+4   # 1.4.0 = versionName, 4 = versionCode/build number
```

---

## Android — Google Play

### 1. สร้าง keystore (ครั้งเดียว)

```bash
keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

วางไฟล์ `upload-keystore.jks` ในโฟลเดอร์ `android/` (อย่า commit — อยู่ใน `.gitignore` แล้ว)

### 2. ตั้งค่า signing

```bash
cp android/key.properties.example android/key.properties
```

แก้ `android/key.properties` ให้ตรงกับ keystore ของคุณ

### 3. Build release

```bash
flutter build appbundle --release
```

ไฟล์: `build/app/outputs/bundle/release/app-release.aab`

### 4. Play Console checklist

- [ ] อัปโหลด AAB
- [ ] นำ `docs/PRIVACY_POLICY.md` ไป host แล้วใส่ Privacy Policy URL
- [ ] กรอก Store listing — ดู `docs/STORE_LISTING.md`
- [ ] Screenshot โทรศัพท์ (อย่างน้อย 2 รูป)
- [ ] ไอคอน 512×512
- [ ] ประกาศ: ใช้กล้อง, เก็บข้อมูลในเครื่อง, ไม่มีบัญชีผู้ใช้
- [ ] Content rating questionnaire
- [ ] Target audience

---

## iOS — App Store

> ต้อง build บน macOS + Xcode

### 1. เปิดโปรเจค

```bash
open ios/Runner.xcworkspace
```

### 2. Signing

- ตั้ง Team ใน Xcode → Signing & Capabilities
- Bundle ID: `com.beeamphon.docScanner` (หรือเปลี่ยให้ตรง Apple Developer)

### 3. Build

```bash
flutter build ipa --release
```

### 4. App Store Connect checklist

- [ ] Privacy Policy URL (เดียวกับ Android)
- [ ] คำอธิบาย + screenshot — ดู `docs/STORE_LISTING.md`
- [ ] App Privacy: ไม่เก็บข้อมูลที่ติดตามผู้ใช้ (local-only app)

---

## ทดสอบก่อนปล่อย

```bash
flutter analyze
flutter test
flutter build apk --release
```

CI รันอัตโนมัติบน push/PR — ดู `.github/workflows/ci.yml`
