# PERMISSION DECLARATIONS — Cheat Codes Guide (060)
Kết quả census (xem compliance_census.md §5): app KHÔNG có permission nhạy cảm cần form Console, KHÔNG có `foregroundServiceType`, KHÔNG Accessibility/overlay/UsageStats/QUERY_ALL_PACKAGES/SMS/Call-log/background-location/MANAGE_EXTERNAL_STORAGE.
→ Không có declaration nào phải khai, không cần video demo (`permission_videos/` bỏ trống có chủ đích).
Chỉ cần: (1) Ads → "Contains ads = Yes", khai **Advertising ID** (AD_ID) mục đích Advertising/Analytics; (2) POST_NOTIFICATIONS là runtime permission thông thường, không cần form.
Điều kiện làm lại: nếu bản sau dựng "Set as default home app" (RoleManager HOME/HomeLauncherActivity), thêm REQUEST_DELETE_PACKAGES hoặc foreground service → phải cập nhật census + khai báo + disclosure trong description.
