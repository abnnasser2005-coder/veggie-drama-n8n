# 🥕 دراما الخضار: من الكتابة للفيديو بـ n8n

مشروع مادة **Automation n8n**. بتكتب فكرة قصة بجملة واحدة، وn8n يعمل لوحده فيديو كرتون كامل: يكتب القصة، ويرسم المشاهد، ويسجّل أصوات الشخصيات، ويعمل المونتاج.

**▶️ جرّب نسخة العرض:** https://abnnasser2005-coder.github.io/veggie-drama-n8n/ (بتعيد تشغيل فيديو حقيقي اتعمل بـ n8n)

![الشاشة: n8n على الشمال والموقع على اليمين](docs/screenshot.jpg)

## الشاشة

| الشمال | اليمين |
|---|---|
| سير العمل في n8n. كل نود بتنوّر وهي شغالة (برتقالي) ولما تخلص (أخضر)، والأسلاك بتوضّح الداتا اللي بتتنقل بينهم | موقع عادي: تكتب الفكرة، وتختار الشخصيات وشكل الرسم وعدد المشاهد، وتاخد الفيديو |

## n8n بيعمل إيه خطوة بخطوة

```
الصفحة ──POST──▶ ⚡ Webhook ──▶ ✨ Gemini يكتب القصة والحوار ──▶ 🧩 Code يقسّم المشاهد
                                                                   │
   📤 الفيديو للصفحة ◀── 🎬 ffmpeg مونتاج ◀── 💾 حفظ الملفات ◀── 🎙️ Gemini TTS أصوات ◀── 🎨 Cloudflare FLUX صور
```

- **كل الشغل جوه n8n.** مفيش سيرفر تاني: حتى الصفحة نفسها n8n هو اللي بيعرضها (`GET /webhook/veggie`).
- **الحركة اللي على الشمال حقيقية.** عقد "📡 بلّغ" في الـ workflow بتكتب المرحلة الحالية في ملف صغير، والصفحة بتسأل n8n كل ثانية ونص "وصلنا فين؟".
- **لو حصل خطأ،** workflow تبليغ الأخطاء بيكتبه، والصفحة تعرضه وتنوّر النود اللي وقفت باللون الأحمر.

## الملفات

| الملف | وظيفته |
|---|---|
| `index.html` + `demo/` | نسخة العرض على GitHub Pages |
| `project/workflows/workflow_veggie_all_n8n.json` | الـ workflow الأساسي (27 نود) |
| `project/workflows/workflow_veggie_web_page.json` | بيعرض الصفحة ويرد على أسئلتها (الحالة والملفات) |
| `project/workflows/workflow_veggie_errors.json` | بيبلّغ الصفحة لو حصل خطأ |
| `project/web/index.html` | الصفحة المقسومة نصين |
| `project/build_all_n8n.js`, `project/build_web_page.js` | بيبنوا ملفات الـ workflows |
| `project/تشغيل_المشروع.vbs` | بيشغّل n8n من غير شاشة سودا ويفتح الصفحة |

## التشغيل على جهازك

1. لازم يكون عندك [n8n](https://docs.n8n.io) و [ffmpeg](https://ffmpeg.org) متسطبين.
2. اعمل Import لملفات `credentials_placeholders.json` والتلات workflows، وحط مفتاح Gemini وتوكن Cloudflare في الـ Credentials. وفي نود "01 الإعدادات" حط `YOUR_CLOUDFLARE_ACCOUNT_ID` ومكان فولدر `videos` بتاعك.
3. اعمل Publish للـ workflow الأساسي وworkflow الصفحة.
4. شغّل `تشغيل_المشروع.vbs`، والصفحة هتفتح على `http://localhost:5678/webhook/veggie`.

> المفاتيح الحقيقية مش مرفوعة هنا، والملف ده فيه أماكنها فاضية بس.

---

**English:** A text-to-video app built entirely in n8n. Type a story idea, and n8n writes the script (Gemini), draws each scene (Cloudflare FLUX), voices the dialogue (Gemini TTS) and edits the video (ffmpeg). The left half of the page shows the n8n workflow running live; the right half is the prompt-and-video app. The GitHub Pages version replays a real run.
