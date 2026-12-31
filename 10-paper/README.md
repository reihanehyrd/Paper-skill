<div dir="rtl" align="right">
<h1 dir="rtl" align="right">مهارت اصلی نگارش و بازبینی مقاله</h1>
<p dir="rtl" align="right">با یک درخواست، مهارت اصلی را در حالت نگارش یا بازبینی اجرا کنید. جدول پایین صفحه به نسخه همراه هر ۹ مهارت وصل است. شماره گام ترتیب اجرا را نشان می‌دهد.</p>
<h2 dir="rtl" align="right">راه اجرا</h2>
<p dir="rtl" align="right">۱. بسته را باز کنید. برای فارسی، <a href="academic-paper-fa/SKILL.md">مهارت اصلی فارسی</a> و پوشه همراه آن را کنار هم نگه دارید. در محیطی که پوشه مهارت می‌پذیرد، پوشه <code dir="ltr">academic-paper-fa</code> را با همه زیرپوشه‌ها در اختیار عامل بگذارید. اگر محیط تنها فایل متنی می‌پذیرد، فایل اصلی و متن ۹ دستورالعمل فارسی را با نام مشخص ابتدای هر فایل به همان گفتگو بدهید.</p>
<p dir="rtl" align="right">۲. <a href="sample-fa.md">ورودی نمونه</a> را با دستور زیر بفرستید. برای پژوهش واقعی، داده‌های نمونه را با متن و مدارک مجاز خود جایگزین کنید.</p>
<blockquote>
<p dir="rtl" align="right">مهارت اصلی فارسی را در حالت نگارش روی ورودی پیوست اجرا کن. هر ۹ مرحله را دنبال کن. برای این آزمون فقط مسیر اجرا، وضعیت بخش‌ها و پرسش‌های باز را برگردان.</p>
</blockquote>
<p dir="rtl" align="right">۳. برای بازبینی، از <a href="review-fa.md">متن آزمایشی بازبینی</a> همراه ورودی نمونه استفاده کنید.</p>
<blockquote>
<p dir="rtl" align="right">مقاله پیوست را با هر ۹ مهارت بازبینی کن. محل خطا، شاهد، اصلاح پیشنهادی و نتیجه کنترل دوباره را گزارش کن. متن تاییدشده را حفظ کن.</p>
</blockquote>
<p dir="rtl" align="right">۴. برای تکرار آزمون حذف، در گفتگوی تازه فقط <a href="withdrawn-fa.md">ورودی بدون یافته</a> را بفرستید. گزارش قبلی را به مدل ندهید. خروجی را با <a href="report-fa.md">گزارش اجرا</a> مقایسه کنید.</p>
<h2 dir="rtl" align="right">اجرای پژوهش خودتان</h2>
<p dir="rtl" align="right">برای تولید پیش‌نویس کامل، متن نمونه را با پرسش، مدارک، بخش روش و خروجی تحلیل خود جایگزین کنید. این بار درخواست را به گزارش مسیر محدود نکنید.</p>
<blockquote>
<p dir="rtl" align="right">با اجرای هر نه مهارت، یک پیش‌نویس یکپارچه فارسی بنویس. مدرک هر ادعا را کنترل کن. هرجا داده کافی نیست، جای خالی و پرسش تکمیلی را در یادداشت جدا ثبت کن. در پایان، متن مقاله و گزارش کنترل را جدا تحویل بده.</p>
</blockquote>
<p dir="rtl" align="right">فایل‌های زیر به ترتیب اجرای مهارت‌ها مرتب شده‌اند. برای اجرای تک‌مهارت، راهنمای همان ردیف را با ورودی مشخص‌شده در جدول مهارت اصلی به مدل بدهید. برای اجرای یکپارچه، انتخاب و اتصال گام‌ها بر عهده مهارت اصلی است.</p>
</div>

## Paper workflow

Keep the [English master](academic-paper-en/SKILL.md) and its references together. Load the entire academic-paper-en folder into a skill-capable agent, or supply the master and the nine named English instructions together as text. Send the [sample](sample-en.md) with one request.

> Run academic-paper-en in draft mode on the attached input. For this test return the nine-step trace, section status and open questions only.

For review, attach the [review fixture](review-en.md) and the sample evidence.

> Review the attached paper with all nine skills. Locate errors, show evidence, propose corrections and recheck dependencies. Preserve supported text.

For the deletion test, send only the [input without the finding](withdrawn-en.md) in a new conversation. Compare the response with the [run report](report-en.md).

For your own research, replace the sample with your question, evidence, methods and analysis output. Use the following request.

> Apply all nine skills to draft one coherent English paper. Verify each claim against the supplied evidence. Put unresolved items and focused questions in a separate note. Return the paper and the audit separately.

The links below follow execution order. To run one skill independently, supply its instructions and the inputs named in its row of the master workflow.


| Step | فارسی | English |
|---|---|---|
| 1 | [مرور ادبیات](academic-paper-fa/references/academic-literature-review-fa/SKILL.md) | [Literature Review](academic-paper-en/references/academic-literature-review-en/SKILL.md) |
| 2 | [روش پژوهش](academic-paper-fa/references/academic-methodology-fa/SKILL.md) | [Methodology](academic-paper-en/references/academic-methodology-en/SKILL.md) |
| 3 | [نتایج](academic-paper-fa/references/academic-results-fa/SKILL.md) | [Results](academic-paper-en/references/academic-results-en/SKILL.md) |
| 4 | [مقدمه](academic-paper-fa/references/academic-introduction-fa/SKILL.md) | [Introduction](academic-paper-en/references/academic-introduction-en/SKILL.md) |
| 5 | [جمع‌بندی](academic-paper-fa/references/academic-conclusion-fa/SKILL.md) | [Conclusion](academic-paper-en/references/academic-conclusion-en/SKILL.md) |
| 6 | [چکیده](academic-paper-fa/references/academic-abstract-fa/SKILL.md) | [Abstract](academic-paper-en/references/academic-abstract-en/SKILL.md) |
| 7 | [عنوان](academic-paper-fa/references/academic-title-fa/SKILL.md) | [Title](academic-paper-en/references/academic-title-en/SKILL.md) |
| 8 | [کلیدواژه‌ها](academic-paper-fa/references/academic-keywords-fa/SKILL.md) | [Keywords](academic-paper-en/references/academic-keywords-en/SKILL.md) |
| 9 | [ضمائم](academic-paper-fa/references/academic-appendices-fa/SKILL.md) | [Appendices](academic-paper-en/references/academic-appendices-en/SKILL.md) |
