# DATA SAFETY — Cheat Codes Guide (060) — bản người đọc + audit
CSV import-được: `data_safety.csv` (chỉ sửa cột Response value; 39 ô = true/false đã điền).

| Data type (Play) | Bằng chứng (grep) | Collected/Shared | Purpose | User control |
|---|---|---|---|---|
| Device or other IDs | `firebase.analytics`, `module.ads`(AdMob/mediation), `adjust.android`, `facebook.android.sdk`, `tiktok.business.android.sdk`; manifest `AD_ID`, `ACCESS_ADSERVICES_AD_ID` | Collected + Shared | Analytics, Advertising, Fraud prevention (share: Advertising, Analytics) | Required |
| Approximate location | AdMob/mediation SDK suy từ IP cho ad targeting (privacy policy §3 nêu "approximate location derived from [IP]") | Collected + Shared | Advertising | Required |
| App interactions | `firebase.analytics` | Collected | Analytics | Required |
| Crash logs | `firebase.crashlytics` | Collected | Analytics, App functionality | Required |
| Diagnostics | `firebase.crashlytics`/`analytics` | Collected | Analytics, App functionality | Required |

Top-level: COLLECTS_PERSONAL_DATA=true · ENCRYPTED_IN_TRANSIT=true (SDK dùng TLS) · tạo account = NONE · xoá dữ liệu = "No" (không account; privacy §6 giải thích) · không outside-app accounts.
KHÔNG khai: Name/Email/User IDs (không login; `grep FirebaseAuth|signIn` = 0), Precise location, Contacts, Photos, Files, Purchase history (không IAP thật), In-app search history (search chỉ local), Installed apps (chỉ `<queries>` cho referrer, không QUERY_ALL_PACKAGES).

## Đối chiếu Privacy Policy (https://khanhthanhltd.github.io/cheat-codes-guide/privacy/)
Mọi type ở trên đều được privacy §3-§5 nhắc (Advertising ID/IP→approx location, usage events, crash/perf diagnostics, install attribution, UMP). Khớp: PASS. Lưu ý: privacy dùng "Firebase Remote Config" (không là data type riêng). Ghi chú: nên bổ sung đích danh "AppLovin" trong privacy nếu mediation AppLovin được bật khi ads.sh hoàn tất (phiên ads đang chạy) — hiện đã bao bởi "mediation partner ad networks".
Nếu phiên ads thêm/bớt network (vd Unity/ironSource/InMobi) → Data Safety & Privacy phải rà lại.
