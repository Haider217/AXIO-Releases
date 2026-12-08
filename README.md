# AXIO — Public Downloads

This repository hosts **downloadable Windows builds, checksums, and release notes only** for the AXIO software family. Application source code, customer data, authentication material, and internal development files are **not hosted here**.

## Downloads / التنزيلات

Open **[Releases](https://github.com/Haider217/AXIO-Releases/releases)** and choose the product and version you want to evaluate.

### AxioReference — Windows Public Preview v0.32.0 (UNSIGNED)

**[Open the published download page](https://github.com/Haider217/AXIO-Releases/releases/tag/axioreference-v0.32.0-preview.1)** · [Verified SHA-256 GitHub Actions run](https://github.com/Haider217/AXIO-Releases/actions/runs/48088850022)

The release contains **Windows Setup** (`AxioReference-v0.32.0-Public-Preview-UNSIGNED-Setup.exe`) and **Portable ZIP** (`AxioReference-v0.32.0-Windows-PREVIEW-Portable.zip`), plus `SHA256SUMS.txt`, an integrity verifier, bilingual instructions and a testing checklist.

- **Portable ZIP:** extract to a user-writable folder and launch `AxioReference.exe` from inside the extracted application directory.
- **Setup EXE:** per-user Windows x64 UNSIGNED Public Preview installer.
- Reference management is **offline-first**. No AXIO Cloud account or synchronization is enabled in this version.
- **Preview limitation:** this candidate is **not Authenticode-signed**. Do not weaken Windows, SmartScreen, or an organization's device-security policies to install it.
- **Word integration:** native Word COM tests have prior evidence; the Office.js Word task pane has **not** completed live in-Word acceptance. It must not be advertised as verified.
- Back up important reference data before evaluating preview software. Do not use patient information or confidential research as test data.

Every downloadable binary should have an accompanying SHA-256 checksum file and release notes. SHA-256 confirms that a file matches the published bytes; it does **not** prove publisher authenticity.

## تعليمات بالعربية

هذه الصفحة مخصصة **لملفات تنزيل برامج AXIO فقط**، ولا تحتوي على أكواد البرامج الخاصة.

**[تحميل AxioReference v0.32.0 Public Preview](https://github.com/Haider217/AXIO-Releases/releases/tag/axioreference-v0.32.0-preview.1)** — يتضمن نسخة تثبيت `Setup EXE` ونسخة محمولة `Portable ZIP`، وقد نجح التحقق الآلي من بصمات SHA-256.

- افتح قسم **Releases** واختَر اسم البرنامج والإصدار.
- النسخ الموسومة **Pre-release / Pilot** تجريبية وليست إصدارات نهائية.
- إصدار AxioReference v0.32.0 يعمل محلياً، والمزامنة السحابية غير مفعلة.
- ملف تثبيت Windows التجريبي غير موقّع رقمياً؛ لا تُعطّل إعدادات حماية جهازك.
- افحص بصمة `SHA-256` واحتفظ بنسخة احتياطية قبل التجربة.
- لا ترسل بيانات المرضى أو ملفات أبحاث سرية عند تقديم ملاحظاتك.

## Release channels

- **Pre-release / Pilot:** early controlled evaluation, with explicit known limitations.
- **Stable:** only when full acceptance and publication requirements are met.

**No claim of production certification, publisher signing, cloud backup, or live Word Office.js verification is made for the AxioReference public preview.**

© AXIO. Distribution of binaries does not grant rights to redistribute or reverse-engineer proprietary software except as permitted by law or a separately supplied license.
