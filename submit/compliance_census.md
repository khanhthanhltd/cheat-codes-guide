# COMPLIANCE CENSUS — Cheat Codes Guide (060) · com.cheatcode.gameguide.vault · store a007 (Khanh Thanh LTD) · ASO run 570

Nguồn bằng chứng: `app/src/main/AndroidManifest.xml`, `app/build.gradle.kts`, `app/src/main/java/**`, `app/src/main/assets/**`
(chưa có build/merged manifest ở thời điểm census → grep manifest nguồn + gradle; manifest của lib ads có thể merge thêm — xem mục IAP/Ads).
targetSdk = 36, minSdk = 24 (`build.gradle.kts` dòng 63-64).

## 1. IAP / billing
Bằng chứng:
- `AndroidManifest.xml:13` `<uses-permission android:name="com.android.vending.BILLING" />` + `:25` intent `InAppBillingService.BIND`.
- `GlobalApp.kt:38-39,113-115` `config.adFreeInAppProductIds = arrayOf(Iap.lifetimeId)`, `adFreeSubscriptionProductIds = arrayOf(weeklyId, monthlyId)`, `AppPurchase.getInstance().initBilling(...)` (lib ads `com.bbl.ads.modules.billing`).
- `features/iap/Iap.kt`: 3 hằng số product id (`weekly_29k`, `monthly_131k`, `lifetime_299k`).
- `grep -rn "Iap\.\|launchPurchase\|purchase" app/src/main/java` → CHỈ GlobalApp.kt (cấu hình ad-free flag) + AdsLoader.kt (đọc cờ ad-free). KHÔNG có màn/nút/paywall mua nào (không file UI nào tham chiếu Iap).
- order.md: "App FREE, mọi nội dung mở khoá, không IAP".
Kết luận: billing chỉ là hạ tầng "biết user ad-free" của lib ads — KHÔNG có IAP thật (v5.49.0). → KHÔNG refund page, KHÔNG khai IAP trong listing, mô tả KHÔNG nhắc giá/gói. Không khuyến nghị gỡ dep lib ads. Lưu ý: 3 product id dangling (chưa tạo trên Play Console) vô hại; nếu sau này thêm màn mua thì census phải làm lại + thêm refund.

## 2. Nội dung do user cung cấp / UGC
Bằng chứng: `grep -rniE "upload|postContent|comment|ugc" app/src/main/java` → 0 hit. Cheat data = `assets/cheats/{gta3,gtavc,gtasa,gta4,gta5,gta6}.json` (bundle tĩnh, chỉ-đọc); news = `assets/news.json` (bundle local, `url: null`). Không có ô nhập nội dung ngoài search + favourite (lưu local).
Kết luận: KHÔNG phải app-là-công-cụ trên nội dung user (không ROM/playlist); không UGC; không host/chia sẻ phía server → KHÔNG trang `dmca`, KHÔNG `child-safety` do UGC. Nhưng có trục IP/trademark riêng (mục 3) → `terms` cần mục Copyright/IP + not-affiliated.

## 3. Trademark / IP / impersonation (TRỌNG TÂM)
Bằng chứng: `assets/cheats/*.json` label "GTA 3 / GTA Vice City / GTA San Andreas / GTA 4 / GTA 5 / GTA 6"; `SettingsScreen.kt:114-119` đã có disclaimer "independent tool ... not created, endorsed, or sponsored by Rockstar Games ...". `grep -rniE "rockstar" app/src res` → chỉ disclaimer. Không có logo/ảnh/âm thanh Rockstar/GTA trong res (cần visuals branch giữ vậy). Nội dung = chuỗi nút tay cầm + mô tả ngắn tự viết (sự kiện công khai, không có asset game).
Rủi ro: Play Metadata policy (không dùng brand bên thứ ba gây hiểu nhầm/nhồi) + Impersonation/IP policy (không mạo danh, không gợi ý chứng thực). Giảm thiểu đã quyết:
- title/short description KHÔNG chứa "GTA"/"Rockstar"/"Grand Theft Auto"; chỉ full description nhắc tên game theo kiểu nominative (mô tả game nào có cheat) + khối DISCLAIMER độc lập, không "official", không "for fans of ... by".
- Không logo/fonts/artwork Rockstar trong icon/feature/screenshot (visuals branch phải đảm bảo; screenshot app thật chỉ có tên game dạng chữ).
- Dữ liệu gta6: nội dung khác hẳn gta5 (0/14 trùng) → không xác minh được ở census này là cheat thật của game đó → mô tả không khẳng định "official/verified", có câu "availability can differ".
→ Quyết định: `terms` phải có mục Copyright/IP + not-affiliated; không cần trang dmca; audit mục "User-supplied content": N/A (không có), thay bằng audit IP/Impersonation (policy_audit.md §B).

## 4. Data & privacy
Bằng chứng (`app/build.gradle.kts:203-214`): `module.ads`, `adjust.android`, `facebook.android.sdk`, `tiktok.business.android.sdk`, `user.messaging.platform` (UMP consent), `play.review.ktx`, `firebase.analytics`, `firebase.crashlytics`, `firebase.config`. Manifest: INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE, AD_ID, ACCESS_ADSERVICES_AD_ID/ATTRIBUTION, BILLING, POST_NOTIFICATIONS; meta-data AdMob app id, AppLovin sdk key, Facebook app id/client token (`AdvertiserIDCollectionEnabled=true`, `AutoLogAppEventsEnabled=true`).
`grep -rniE "FirebaseAuth|signIn|login|account" app/src/main/java` → 0 hit (không login; Auth SDK dropped). Không camera/location/contacts/mic. Dữ liệu nội dung (favourites, game, platform, language) chỉ lưu DataStore local.
Kết luận: KHÔNG có tài khoản → KHÔNG `delete-account`. Có thu thập/chia sẻ data rời máy qua SDK: Device/Advertising ID (ads, Adjust, Meta, TikTok), app interactions + diagnostics (Firebase Analytics/Crashlytics), approx. location suy từ IP (ads). → Privacy Policy phải liệt kê đúng các SDK này (AdMob/mediation, Meta Audience Network, AppLovin, Adjust, TikTok Business, Firebase), cơ chế consent (UMP), quyền reset Ad ID. Data Safety (xem data_safety.csv): Device or other IDs = Collected+Shared (Advertising/Analytics); App activity + Diagnostics = Collected; không personal info/location chính xác/tài khoản.
Phát hiện: `SettingsScreen.kt:44-45` đang trỏ PRIVACY/TERMS tới `https://ddpsolution.github.io/cheat-codes-guide-legal/...` (staging placeholder BBL) → phải đổi sang URL legal của store a007 sau khi legal publish (xem legal_urls.json). Đây là việc sửa SOURCE, ASO KHÔNG làm (phiên khác).

## 5. API nhạy cảm
Grep manifest (`AndroidManifest.xml`) tìm: BIND_ACCESSIBILITY_SERVICE, SYSTEM_ALERT_WINDOW, PACKAGE_USAGE_STATS, QUERY_ALL_PACKAGES, NOTIFICATION_LISTENER, VPN, DEVICE_ADMIN, SMS/CALL_LOG, background location, MANAGE_EXTERNAL_STORAGE, foregroundServiceType, READ_CONTACTS, READ_MEDIA_*, REQUEST_DELETE_PACKAGES, category.HOME → 0 hit mỗi thứ. Chỉ có `<queries>` package com.android.vending / com.facebook.katana / instagram / facebook.lite (phục vụ referrer/attribution — KHÔNG phải QUERY_ALL_PACKAGES) và `POST_NOTIFICATIONS` (runtime, thông báo thường).
Ghi chú: app gốc là launcher-replacement (Default Home); bản clone HIỆN KHÔNG dựng HomeLauncherActivity/RoleManager (grep `category.HOME|RoleManager` → 0 hit) → KHÔNG khai/KHÔNG mô tả "set as default home" trong listing. Nếu sau này dựng, census + permission/role disclosure + mô tả listing phải làm lại.
Kết luận: không có capability nhạy cảm → ma trận capability↔listing rỗng; KHÔNG `permissions_declarations.md` thực chất (file ghi "không cần khai"); không video demo; targetSdk 36 ≤ 36, không READ_CONTACTS/FINE_LOCATION/READ_MEDIA → minimize policy 16909972 chưa áp. Call-log/SMS handler-gate: không perm → N/A.

## 6. Ads
Bằng chứng: `build.gradle.kts` `module.ads`, `user.messaging.platform`; manifest `com.google.android.gms.ads.APPLICATION_ID`, `applovin.sdk.key`, Facebook; `ads/AdsLoader.kt, AdsPolicy.kt, NativeFullAfterInter.kt`, `ui/components/ads/{NativeAdFrame,AdBanner}.kt`; `order.md ads_integration: Fail` (chưa gắn ads xong), phiên khác đang sửa ads (ads.sh run 569).
Kết luận: app CÓ ads (AdMob + mediation) → Play Console "Contains ads = Yes"; description nói rõ "free and contains ads", không gọi "100% free/no ads"; ad ID declaration = có dùng Advertising ID. Có UMP consent (EEA).

## 7. Đối tượng
Bằng chứng: order.md — người chơi game hành động thế giới mở; nội dung tham chiếu game rating M/18+ (cheat về vũ khí, wanted level) nhưng app không chứa hình ảnh/bạo lực, chỉ chữ + glyph nút; không social/UGC.
Kết luận: đối tượng teen/adult, KHÔNG nhắm trẻ em (target age 13+/16+ khuyến nghị 18+ an toàn; không chọn "Designed for Families") → không `child-safety`; Content rating questionnaire: không bạo lực hiển thị, có tham chiếu game bạo lực → trả lời trung thực, dự kiến Teen/Mature tuỳ kết quả IARC.

## 8. Appearance variants
`order.md: design_variants: 1`; không Variants.kt → một giao diện duy nhất (dark neon mặc định). Không cần `--variant`.

## 9. Call Log/SMS handler-gate · Minimize targetSdk
Không perm liên quan; targetSdk 36 → N/A (xem mục 5).

---
## KẾT LUẬN CENSUS — app CẦN GÌ
**Trang legal cần dựng:** `privacy` (đúng SDK ads/analytics + UMP consent + Ad ID) · `terms` (có mục Copyright/IP, "independent/not affiliated with Rockstar Games", informational purpose) — KHÔNG refund, KHÔNG dmca, KHÔNG delete-account, KHÔNG child-safety. Brand/email = Khanh Thanh LTD / khanhthanhltd@gmail.com.
**Disclosure bắt buộc trong description:** (a) "free and contains ads" · (b) disclaimer độc lập/không liên kết Rockstar + tên game chỉ để mô tả + không chứa asset game · (c) không có capability nhạy cảm nên không cần câu API.
**Mục audit:** metadata limits · keyword stuffing · trademark/impersonation (Rockstar/GTA) · free vs ads · privacy URL live + data safety khớp SDK · IAP-gate (không kích hoạt) · sensitive-API (rỗng) · user-content (N/A) · asset visuals (không logo Rockstar).
**Việc sửa phía SOURCE (ngoài quyền ASO — báo caller):** thay PRIVACY_URL/TERMS_URL staging ddpsolution bằng URL store a007; xác minh nội dung gta6.json; nếu chưa dựng Default-Home thì ok, nếu dựng thì làm lại census.
