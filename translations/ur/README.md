<img src="../../translated_images/ur/LangChain4j.90e1d693fcc71b50.webp" alt="LangChain4j" width="800"/>

# ابتدائی افراد کے لیے LangChain4j

LangChain4j اور Azure OpenAI GPT-5.2 کے ساتھ AI ایپلی کیشنز بنانے کا کورس، بنیادی چیٹ سے لے کر AI ایجنٹس تک۔

### 🌐 کثیر لسانی معاونت

#### ترجموں کی دیکھ بھال [Co-op Translator](https://github.com/Azure/co-op-translator)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[عربی](../ar/README.md) | [بنگالی](../bn/README.md) | [بلغاریائی](../bg/README.md) | [برمی (میانمار)](../my/README.md) | [چینی (آسان چینی)](../zh-CN/README.md) | [چینی (روایتی چینی، ہانگ کانگ)](../zh-HK/README.md) | [چینی (روایتی چینی، مکاؤ)](../zh-MO/README.md) | [چینی (روایتی چینی، تائیوان)](../zh-TW/README.md) | [کروشیائی](../hr/README.md) | [چیک](../cs/README.md) | [ڈینش](../da/README.md) | [ڈچ](../nl/README.md) | [اسٹونین](../et/README.md) | [فِنش](../fi/README.md) | [فرانسیسی](../fr/README.md) | [جرمن](../de/README.md) | [یونانی](../el/README.md) | [عبرانی](../he/README.md) | [ہندی](../hi/README.md) | [ہنگیرین](../hu/README.md) | [انڈونیشیائی](../id/README.md) | [اطالوی](../it/README.md) | [جاپانی](../ja/README.md) | [کنڑ](../kn/README.md) | [خمیر](../km/README.md) | [کوریائی](../ko/README.md) | [لتھوانیائی](../lt/README.md) | [ملائی](../ms/README.md) | [ملیالم](../ml/README.md) | [مراٹھی](../mr/README.md) | [نیپالی](../ne/README.md) | [نائجیرین پِڈجن](../pcm/README.md) | [نارویجین](../no/README.md) | [فارسی (فارسی)](../fa/README.md) | [پولش](../pl/README.md) | [پرتگالی (برازیل)](../pt-BR/README.md) | [پرتگالی (پرتگال)](../pt-PT/README.md) | [پنجابی (گرمکھی)](../pa/README.md) | [رومانیائی](../ro/README.md) | [روسی](../ru/README.md) | [سربیائی (سیریلک)](../sr/README.md) | [سلوواک](../sk/README.md) | [سلووینیائی](../sl/README.md) | [ہسپانوی](../es/README.md) | [سواحلی](../sw/README.md) | [سویڈش](../sv/README.md) | [تاگالوگ (فلپائنی)](../tl/README.md) | [تمل](../ta/README.md) | [تیلگو](../te/README.md) | [تھائی](../th/README.md) | [ترکی](../tr/README.md) | [یوکرینی](../uk/README.md) | [اردو](./README.md) | [ویتنامی](../vi/README.md)

> **مقامی طور پر کلون کرنا پسند کریں گے؟?**
>
> اس ریپوزٹری میں 50 سے زیادہ زبانوں کے ترجمے شامل ہیں، جس سے ڈاؤن لوڈ کا حجم نمایاں طور پر بڑھ جاتا ہے۔ ترجموں کے بغیر کلون کرنے کے لیے sparse checkout استعمال کریں:
>
> **Bash / macOS / Linux:**
> ```bash
> git clone --filter=blob:none --sparse https://github.com/microsoft/LangChain4j-for-Beginners.git
> cd LangChain4j-for-Beginners
> git sparse-checkout set --no-cone '/*' '!translations' '!translated_images'
> ```
>
> **CMD (Windows):**
> ```cmd
> git clone --filter=blob:none --sparse https://github.com/microsoft/LangChain4j-for-Beginners.git
> cd LangChain4j-for-Beginners
> git sparse-checkout set --no-cone "/*" "!translations" "!translated_images"
> ```
>
> اس طرح آپ کو کورس مکمل کرنے کے لیے درکار ہر چیز بہت تیز ڈاؤن لوڈ کے ساتھ مل جائے گی۔
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

## فہرستِ مضامین

1. [تعارف](01-introduction/README.md) - LangChain4j کے بنیادی اصول سیکھیں
2. [پرامپٹ انجینئرنگ](02-prompt-engineering/README.md) - مؤثر پرامپٹ ڈیزائن میں مہارت حاصل کریں
3. [RAG (بازیافت سے تقویت یافتہ تخلیق)](03-rag/README.md) - ذہین، معلومات پر مبنی نظام بنائیں
4. [ٹولز](04-tools/README.md) - بیرونی ٹولز اور سادہ معاونین کو مربوط کریں
5. [MCP (ماڈل کانٹیکسٹ پروٹوکول)](05-mcp/README.md) - ماڈل کانٹیکسٹ پروٹوکول کے ساتھ کام کریں (MCP) اور ایجنٹک ماڈیولز

### ویڈیو کے ذریعے رہنمائی

ہر ماڈیول کے ساتھ ایک لائیو سیشن ہے جس میں ہم تصورات اور کوڈ کو مرحلہ وار دیکھتے ہیں۔

| ماڈیول | ویڈیو |
|--------|-------|
| 01 - تعارف | [LangChain4j کے ساتھ شروعات](https://www.youtube.com/live/nl_troDm8rQ) |
| 02 - پرامپٹ انجینئرنگ | [LangChain4j کے ساتھ پرامپٹ انجینئرنگ](https://www.youtube.com/live/PJ6aBaE6bog) |
| 03 - RAG | [LangChain4j کے ساتھ RAG](https://www.youtube.com/watch?v=_olq75ZH_eY) |
| 04 - ٹولز اور 05 - MCP | [ٹولز اور MCP کے ساتھ AI ایجنٹس](https://www.youtube.com/watch?v=O_J30kZc0rw) |

---

##  تعلیمی راستہ

**LangChain4j میں نئے ہیں?** دیکھیں [اصطلاحات کی فہرست](docs/GLOSSARY.md) اہم اصطلاحات اور تصورات کی تعریفیں۔

> **فوری آغاز**

1. اس ریپوزٹری کو اپنے GitHub اکاؤنٹ میں فورک کریں
2. پر کلک کریں **Code** → **Codespaces** ٹیب → **...** → **اختیارات کے ساتھ نیا...**
3. ڈیفالٹ ترتیبات استعمال کریں – اس سے اس کورس کے لیے بنایا گیا Development کنٹینر منتخب ہو جائے گا
4. پر کلک کریں **Codespace بنائیں**
5. ماحول تیار ہونے کے لیے 5-10 منٹ انتظار کریں
6. براہِ راست جائیں [تعارف](./01-introduction/README.md) شروع کرنے کے لیے!

ماڈیولز مکمل کرنے کے بعد، دیکھیں [ٹیسٹنگ گائیڈ](docs/TESTING.md) تاکہ LangChain4j کی ٹیسٹنگ کے تصورات کو عملی طور پر دیکھ سکیں۔

> **نوٹ:** اس تربیت میں Azure OpenAI استعمال ہوتا ہے۔ شروع کرنے کے لیے حاصل کریں [مفت Azure اکاؤنٹ](https://aka.ms/azure-free-account) اگر آپ کے پاس پہلے سے نہیں ہے۔


## GitHub Copilot کے ساتھ سیکھنا

تیزی سے کوڈنگ شروع کرنے کے لیے، اس پروجیکٹ کو GitHub Codespace میں یا فراہم کردہ devcontainer کے ساتھ اپنے مقامی IDE میں کھولیں۔ اس کورس میں استعمال ہونے والا devcontainer، AI کے ساتھ جوڑی بنا کر پروگرامنگ کرنے کے لیے GitHub Copilot کے ساتھ پہلے سے ترتیب شدہ ہے۔

کوڈ کی ہر مثال میں تجویز کردہ سوالات شامل ہیں جو آپ اپنی سمجھ کو مزید گہرا کرنے کے لیے GitHub Copilot سے پوچھ سکتے ہیں۔ 💡/🤖 پرامپٹس یہاں تلاش کریں:

- **Java فائل کے ہیڈرز** - ہر مثال سے متعلق مخصوص سوالات
- **ماڈیول کی READMEs** - کوڈ کی مثالوں کے بعد دریافت کے لیے پرامپٹس

**استعمال کا طریقہ:** کوئی بھی کوڈ فائل کھولیں اور Copilot سے تجویز کردہ سوالات پوچھیں۔ اسے پورے کوڈبیس کا سیاق و سباق معلوم ہوتا ہے اور یہ وضاحت کر سکتا ہے، توسیع دے سکتا ہے اور متبادل تجویز کر سکتا ہے۔

مزید سیکھنا چاہتے ہیں؟ دیکھیں [AI کے ساتھ جوڑی بنا کر پروگرامنگ کے لیے Copilot](https://aka.ms/GitHubCopilotAI).


## اضافی وسائل

<!-- CO-OP TRANSLATOR OTHER COURSES START -->
### LangChain
[![ابتدائی افراد کے لیے LangChain4j](https://img.shields.io/badge/LangChain4j%20for%20Beginners-22C55E?style=for-the-badge&&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchain4j-for-beginners)
[![ابتدائی افراد کے لیے LangChain.js](https://img.shields.io/badge/LangChain.js%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchainjs-for-beginners?WT.mc_id=m365-94501-dwahlin)
[![ابتدائی افراد کے لیے LangChain](https://img.shields.io/badge/LangChain%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://github.com/microsoft/langchain-for-beginners?WT.mc_id=m365-94501-dwahlin)
---

### Azure / Edge / MCP / ایجنٹس
[![ابتدائی افراد کے لیے AZD](https://img.shields.io/badge/AZD%20for%20Beginners-0078D4?style=for-the-badge&labelColor=E5E7EB&color=0078D4)](https://github.com/microsoft/AZD-for-beginners?WT.mc_id=academic-105485-koreyst)
[![ابتدائی افراد کے لیے Edge AI](https://img.shields.io/badge/Edge%20AI%20for%20Beginners-00B8E4?style=for-the-badge&labelColor=E5E7EB&color=00B8E4)](https://github.com/microsoft/edgeai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![ابتدائی افراد کے لیے MCP](https://img.shields.io/badge/MCP%20for%20Beginners-009688?style=for-the-badge&labelColor=E5E7EB&color=009688)](https://github.com/microsoft/mcp-for-beginners?WT.mc_id=academic-105485-koreyst)
[![ابتدائی افراد کے لیے AI ایجنٹس](https://img.shields.io/badge/AI%20Agents%20for%20Beginners-00C49A?style=for-the-badge&labelColor=E5E7EB&color=00C49A)](https://github.com/microsoft/ai-agents-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### جنریٹو AI سلسلہ
[![ابتدائی افراد کے لیے جنریٹو AI](https://img.shields.io/badge/Generative%20AI%20for%20Beginners-8B5CF6?style=for-the-badge&labelColor=E5E7EB&color=8B5CF6)](https://github.com/microsoft/generative-ai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![جنریٹو AI (.NET)](https://img.shields.io/badge/Generative%20AI%20(.NET)-9333EA?style=for-the-badge&labelColor=E5E7EB&color=9333EA)](https://github.com/microsoft/Generative-AI-for-beginners-dotnet?WT.mc_id=academic-105485-koreyst)
[![جنریٹو AI (Java)](https://img.shields.io/badge/Generative%20AI%20(Java)-C084FC?style=for-the-badge&labelColor=E5E7EB&color=C084FC)](https://github.com/microsoft/generative-ai-for-beginners-java?WT.mc_id=academic-105485-koreyst)
[![جنریٹو AI (JavaScript)](https://img.shields.io/badge/Generative%20AI%20(JavaScript)-E879F9?style=for-the-badge&labelColor=E5E7EB&color=E879F9)](https://github.com/microsoft/generative-ai-with-javascript?WT.mc_id=academic-105485-koreyst)

---
 
### بنیادی تعلیم
[![ابتدائی افراد کے لیے مشین لرننگ](https://img.shields.io/badge/ML%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=22C55E)](https://aka.ms/ml-beginners?WT.mc_id=academic-105485-koreyst)
[![ابتدائی افراد کے لیے ڈیٹا سائنس](https://img.shields.io/badge/Data%20Science%20for%20Beginners-84CC16?style=for-the-badge&labelColor=E5E7EB&color=84CC16)](https://aka.ms/datascience-beginners?WT.mc_id=academic-105485-koreyst)
[![ابتدائی افراد کے لیے AI](https://img.shields.io/badge/AI%20for%20Beginners-A3E635?style=for-the-badge&labelColor=E5E7EB&color=A3E635)](https://aka.ms/ai-beginners?WT.mc_id=academic-105485-koreyst)
[![ابتدائی افراد کے لیے سائبر سیکیورٹی](https://img.shields.io/badge/Cybersecurity%20for%20Beginners-F97316?style=for-the-badge&labelColor=E5E7EB&color=F97316)](https://github.com/microsoft/Security-101?WT.mc_id=academic-96948-sayoung)
[![ابتدائی افراد کے لیے ویب ڈویلپمنٹ](https://img.shields.io/badge/Web%20Dev%20for%20Beginners-EC4899?style=for-the-badge&labelColor=E5E7EB&color=EC4899)](https://aka.ms/webdev-beginners?WT.mc_id=academic-105485-koreyst)
[![ابتدائی افراد کے لیے IoT](https://img.shields.io/badge/IoT%20for%20Beginners-14B8A6?style=for-the-badge&labelColor=E5E7EB&color=14B8A6)](https://aka.ms/iot-beginners?WT.mc_id=academic-105485-koreyst)
[![ابتدائی افراد کے لیے XR ڈیولپمنٹ](https://img.shields.io/badge/XR%20Development%20for%20Beginners-38BDF8?style=for-the-badge&labelColor=E5E7EB&color=38BDF8)](https://github.com/microsoft/xr-development-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### Copilot سلسلہ
[![AI کے ساتھ جوڑی بنا کر پروگرامنگ کے لیے Copilot](https://img.shields.io/badge/Copilot%20for%20AI%20Paired%20Programming-FACC15?style=for-the-badge&labelColor=E5E7EB&color=FACC15)](https://aka.ms/GitHubCopilotAI?WT.mc_id=academic-105485-koreyst)
[![C کے لیے Copilot#/.NET](https://img.shields.io/badge/Copilot%20for%20C%23/.NET-FBBF24?style=for-the-badge&labelColor=E5E7EB&color=FBBF24)](https://github.com/microsoft/mastering-github-copilot-for-dotnet-csharp-developers?WT.mc_id=academic-105485-koreyst)
[![Copilot مہم](https://img.shields.io/badge/Copilot%20Adventure-FDE68A?style=for-the-badge&labelColor=E5E7EB&color=FDE68A)](https://github.com/microsoft/CopilotAdventures?WT.mc_id=academic-105485-koreyst)
<!-- CO-OP TRANSLATOR OTHER COURSES END -->

## مدد حاصل کریں

اگر آپ کو کوئی مشکل پیش آئے یا AI ایپس بنانے کے بارے میں کوئی سوال ہو تو یہاں شامل ہوں:

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Microsoft_Foundry_Community_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

اگر آپ کے پاس پروڈکٹ کے بارے میں رائے ہو یا اسے بناتے وقت کوئی خرابی پیش آئے تو یہاں تشریف لائیں:

[![Microsoft Foundry Developer Forum](https://img.shields.io/badge/GitHub-Microsoft_Foundry_Developer_Forum-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

## لائسنس

MIT لائسنس - تفصیلات کے لیے دیکھیں [LICENSE](../../LICENSE) فائل۔

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ڈس کلیمر**:
یہ دستاویز AI ترجمہ سروس [Co-op Translator](https://github.com/Azure/co-op-translator) کے ذریعے ترجمہ کی گئی ہے۔ جبکہ ہم درستگی کے لیے کوشاں ہیں، براہ کرم اس بات سے آگاہ رہیں کہ خودکار ترجمے میں غلطیاں یا عدم درستیاں ہو سکتی ہیں۔ اصل دستاویز اپنے مادری زبان میں مستند ماخذ سمجھی جائے گی۔ حساس معلومات کے لیے پیشہ ور انسانی ترجمہ کی سفارش کی جاتی ہے۔ اس ترجمے کے استعمال سے پیدا ہونے والی کسی بھی غلط فہمی یا غلط تشریح کی ذمہ داری ہم قبول نہیں کرتے۔
<!-- CO-OP TRANSLATOR DISCLAIMER END -->