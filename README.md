# NetPractice — منصة تدريب أسئلة الشبكات

منصة تفاعلية مبنية بـ **HTML، CSS، وJavaScript** للتدريب على أسئلة الشبكات والأمن السيبراني عبر الوحدات (**Unit 9، Unit 10، Unit 11، Unit 12، Unit 16**)، مع دعم العمل محليًا عبر `file://` وحفظ التقدم في المتصفح عبر `localStorage`.

---

## هيكل المشروع

```text
NetPractice/
├── index.html
├── manifest.json
├── README.md
├── css/
│   └── style.css
├── js/
│   └── app.js
├── data/
│   ├── questions.js
│   └── questions.json
└── assets/
    ├── fonts/
    │   ├── Cairo-Regular.ttf
    │   ├── Cairo-Medium.ttf
    │   ├── Cairo-SemiBold.ttf
    │   └── Cairo-Bold.ttf
    └── icons/
        └── icon.png
```

---

## طريقة التشغيل

1. ضع ملفات الأسئلة داخل `data/`، وملفات خط **Cairo** داخل `assets/fonts/`، وملف الأيقونة داخل `assets/icons/icon.png`.
2. افتح `index.html` في المتصفح أو شغّله عبر سيرفر محلي مثل Live Server.