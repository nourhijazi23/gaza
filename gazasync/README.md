# Gaza Sync

## تشغيل المشروع على GitHub Codespaces

1. ارفع المشروع إلى مستودع GitHub خاص أو عام.
2. افتح المستودع، ثم اختر `Code` ثم `Codespaces` ثم `Create codespace on main`.
3. عند اكتمال البناء، يفتح الموقع تلقائياً على المنفذ `8080`.
4. يتم إنشاء قاعدة بيانات MySQL وتحميل ملف `DB/gaza_sync_db.sql` تلقائياً عند أول تشغيل.

لا تحتاج إلى رفع كلمات مرور قاعدة بيانات حقيقية إلى GitHub؛ إعدادات Codespaces تجريبية ومحددة للحاويات فقط.

## التشغيل المحلي باستخدام XAMPP

ضع المشروع داخل مجلد `htdocs`، واستورد `DB/gaza_sync_db.sql` في phpMyAdmin، ثم افتح:

`http://localhost/gazasync/index.php`

