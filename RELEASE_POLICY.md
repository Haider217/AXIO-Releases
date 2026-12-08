# AXIO Release Policy / سياسة إصدار برامج AXIO

This repository is **binaries-only**. Application source repositories, credentials, user databases, research files, and patient information remain outside this public repository.

## Channels

- **Preview / Pre-release:** clearly marked experimental Windows packages. If publisher code signing is absent, show **UNSIGNED** in the release title and notes; never encourage bypassing Windows security.
- **Stable:** requires an approved release candidate, test evidence for the features advertised, transparent software licensing/distribution terms, and publisher code signing where applicable. Do not promote a preview to Stable by changing only its title.

## Minimum Windows release gate

1. **Freeze** an exact source/runtime version and preserve owner data.
2. Build a Windows x64 **Portable ZIP** and a separate per-user **Setup EXE** without including personal profiles, databases, research files, configuration secrets, or signing keys.
3. Publish **SHA256SUMS.txt** with exact filenames and provide a simple integrity-verification script.
4. Test **installation, actual GUI launch, local data persistence, uninstall** and correct handling of synthetic data. Test the portable build from a clean extracted directory.
5. Advertise only the features verified in real applications (for example, native Word COM results do not prove Office.js Word-pane readiness).
6. Declare whether cloud identity, account sync, and backup are truly enabled. **Never imply cloud backup when it does not exist.**
7. Post an accessible Arabic README, English release notes, known limitations, and a privacy-conscious issue-report template.
8. Attach the final binaries to a product-specific **GitHub Release**, use a product-specific tag such as `axioreference-v0.32.0-preview.1`, and check the published asset digests.
9. Confirm the public release link and the release checksum workflow result before announcing successful verification.

## تعليمات أساسية

- لا تنشر كود البرامج الخاصة أو قواعد البيانات أو معلومات المرضى مع حزم التنزيل.
- أرفق نسخة محمولة وملف تثبيت وملف بصمات `SHA-256` وتعليمات عربية واضحة.
- النسخة التجريبية غير الموقّعة يجب أن تحمل وسم **UNSIGNED / Pre-release**.
- لا تعلن عن مزامنة سحابية أو دعم Word لم يتم اختبارهما فعلياً.
- يجب حفظ نتائج اختبار التثبيت والتشغيل والإزالة قبل الإصدار العام.

**Security note:** file hashes verify integrity, not the identity or trustworthiness of a publisher.
