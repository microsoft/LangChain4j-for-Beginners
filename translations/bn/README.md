<img src="../../translated_images/bn/LangChain4j.90e1d693fcc71b50.webp" alt="LangChain4j" width="800"/>

# নতুনদের জন্য LangChain4j

LangChain4j এবং Azure OpenAI GPT-5.2 ব্যবহার করে প্রাথমিক চ্যাট থেকে AI এজেন্ট পর্যন্ত AI অ্যাপ্লিকেশন তৈরির কোর্স।

### 🌐 বহু-ভাষা সমর্থন

#### অনুবাদগুলো রক্ষণাবেক্ষণ করে [Co-op Translator](https://github.com/Azure/co-op-translator)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[আরবি](../ar/README.md) | [বাংলা](./README.md) | [বুলগেরীয়](../bg/README.md) | [বার্মিজ (মিয়ানমার)](../my/README.md) | [চীনা (সরলীকৃত)](../zh-CN/README.md) | [চীনা (ঐতিহ্যবাহী, হংকং)](../zh-HK/README.md) | [চীনা (ঐতিহ্যবাহী, ম্যাকাও)](../zh-MO/README.md) | [চীনা (ঐতিহ্যবাহী, তাইওয়ান)](../zh-TW/README.md) | [ক্রোয়েশীয়](../hr/README.md) | [চেক](../cs/README.md) | [ড্যানিশ](../da/README.md) | [ডাচ](../nl/README.md) | [এস্তোনীয়](../et/README.md) | [ফিনিশ](../fi/README.md) | [ফরাসি](../fr/README.md) | [জার্মান](../de/README.md) | [গ্রিক](../el/README.md) | [হিব্রু](../he/README.md) | [হিন্দি](../hi/README.md) | [হাঙ্গেরীয়](../hu/README.md) | [ইন্দোনেশীয়](../id/README.md) | [ইতালীয়](../it/README.md) | [জাপানি](../ja/README.md) | [কন্নড়](../kn/README.md) | [খমের](../km/README.md) | [কোরীয়](../ko/README.md) | [লিথুয়ানীয়](../lt/README.md) | [মালয়](../ms/README.md) | [মালয়ালম](../ml/README.md) | [মারাঠি](../mr/README.md) | [নেপালি](../ne/README.md) | [নাইজেরিয়ান পিজিন](../pcm/README.md) | [নরওয়েজীয়](../no/README.md) | [ফারসি (ফারসি)](../fa/README.md) | [পোলিশ](../pl/README.md) | [পর্তুগিজ (ব্রাজিল)](../pt-BR/README.md) | [পর্তুগিজ (পর্তুগাল)](../pt-PT/README.md) | [পাঞ্জাবি (গুরুমুখী)](../pa/README.md) | [রোমানীয়](../ro/README.md) | [রুশ](../ru/README.md) | [সার্বীয় (সিরিলিক)](../sr/README.md) | [স্লোভাক](../sk/README.md) | [স্লোভেনীয়](../sl/README.md) | [স্প্যানিশ](../es/README.md) | [সোয়াহিলি](../sw/README.md) | [সুইডিশ](../sv/README.md) | [তাগালগ (ফিলিপিনো)](../tl/README.md) | [তামিল](../ta/README.md) | [তেলুগু](../te/README.md) | [থাই](../th/README.md) | [তুর্কি](../tr/README.md) | [ইউক্রেনীয়](../uk/README.md) | [উর্দু](../ur/README.md) | [ভিয়েতনামি](../vi/README.md)

> **স্থানীয়ভাবে ক্লোন করতে চান??**
>
> এই রিপোজিটরিতে ৫০টিরও বেশি ভাষার অনুবাদ রয়েছে, যা ডাউনলোডের আকার উল্লেখযোগ্যভাবে বাড়িয়ে দেয়। অনুবাদ ছাড়া ক্লোন করতে sparse checkout ব্যবহার করুন:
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
> এতে অনেক দ্রুত ডাউনলোডের মাধ্যমে কোর্সটি সম্পন্ন করার জন্য প্রয়োজনীয় সবকিছু পাবেন।
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

## সূচিপত্র

1. [ভূমিকা](01-introduction/README.md) - LangChain4j-এর মৌলিক বিষয়গুলো শিখুন
2. [প্রম্পট ইঞ্জিনিয়ারিং](02-prompt-engineering/README.md) - কার্যকর প্রম্পট ডিজাইনে দক্ষতা অর্জন করুন
3. [RAG (রিট্রিভাল-অগমেন্টেড জেনারেশন)](03-rag/README.md) - জ্ঞানভিত্তিক বুদ্ধিমান সিস্টেম তৈরি করুন
4. [টুল](04-tools/README.md) - বাহ্যিক টুল ও সাধারণ সহকারী যুক্ত করুন
5. [MCP (মডেল কনটেক্সট প্রোটোকল)](05-mcp/README.md) - মডেল কনটেক্সট প্রোটোকল নিয়ে কাজ করুন (MCP) এবং Agentic মডিউলগুলো

### ভিডিও টিউটোরিয়াল

প্রতিটি মডিউলের সঙ্গে একটি সরাসরি সেশন রয়েছে, যেখানে ধারণা ও কোড ধাপে ধাপে আলোচনা করা হয়।

| মডিউল | ভিডিও |
|--------|-------|
| ০১ - ভূমিকা | [LangChain4j দিয়ে শুরু করুন](https://www.youtube.com/live/nl_troDm8rQ) |
| ০২ - প্রম্পট ইঞ্জিনিয়ারিং | [LangChain4j দিয়ে প্রম্পট ইঞ্জিনিয়ারিং](https://www.youtube.com/live/PJ6aBaE6bog) |
| ০৩ - RAG | [LangChain4j দিয়ে RAG](https://www.youtube.com/watch?v=_olq75ZH_eY) |
| ০৪ - টুল এবং ০৫ - MCP | [টুল ও MCP দিয়ে AI এজেন্ট](https://www.youtube.com/watch?v=O_J30kZc0rw) |

---

##  শেখার পথ

**LangChain4j-এ নতুন??** দেখুন [শব্দকোষ](docs/GLOSSARY.md) গুরুত্বপূর্ণ পরিভাষা ও ধারণার সংজ্ঞার জন্য।

> **দ্রুত শুরু**

1. এই রিপোজিটরিটি আপনার GitHub অ্যাকাউন্টে ফর্ক করুন
2. ক্লিক করুন **Code** → **Codespaces** ট্যাবে → **...** → **বিকল্পসহ নতুন...**
3. ডিফল্ট সেটিংস ব্যবহার করুন – এতে এই কোর্সের জন্য তৈরি Development container নির্বাচন করা হবে
4. ক্লিক করুন **codespace তৈরি করুন**
5. পরিবেশ প্রস্তুত হতে ৫–১০ মিনিট অপেক্ষা করুন
6. শুরু করতে সরাসরি যান [ভূমিকা](./01-introduction/README.md) শুরু করার জন্য!

মডিউলগুলো শেষ করার পর দেখুন [পরীক্ষার নির্দেশিকা](docs/TESTING.md) LangChain4j-এর পরীক্ষার ধারণাগুলো বাস্তবে দেখতে।

> **দ্রষ্টব্য:** এই প্রশিক্ষণে Azure OpenAI ব্যবহার করা হয়েছে। শুরু করতে একটি [বিনামূল্যের Azure অ্যাকাউন্ট](https://aka.ms/azure-free-account) নিন, যদি আপনার অ্যাকাউন্ট না থাকে।


## GitHub Copilot দিয়ে শেখা

দ্রুত কোড লেখা শুরু করতে, এই প্রকল্পটি GitHub Codespace-এ অথবা দেওয়া devcontainer-সহ আপনার স্থানীয় IDE-তে খুলুন। এই কোর্সে ব্যবহৃত devcontainer-টি AI যুগল প্রোগ্রামিংয়ের জন্য GitHub Copilot-সহ আগে থেকেই কনফিগার করা আছে।

প্রতিটি কোড উদাহরণে আপনার বোধগম্যতা বাড়ানোর জন্য GitHub Copilot-কে জিজ্ঞাসা করার প্রস্তাবিত প্রশ্ন রয়েছে। 💡/🤖 প্রম্পটগুলো খুঁজুন:

- **Java ফাইলের শিরোনামে** - প্রতিটি উদাহরণ-নির্দিষ্ট প্রশ্ন
- **মডিউলের README-গুলোতে** - কোড উদাহরণের পর অনুসন্ধানমূলক প্রম্পট

**ব্যবহারের নিয়ম:** যেকোনো কোড ফাইল খুলে Copilot-কে প্রস্তাবিত প্রশ্নগুলো করুন। এর কাছে কোডবেসের সম্পূর্ণ প্রেক্ষাপট রয়েছে এবং এটি ব্যাখ্যা করতে, প্রসারিত করতে ও বিকল্প প্রস্তাব করতে পারে।

আরও জানতে চান? দেখুন [AI যুগল প্রোগ্রামিংয়ের জন্য Copilot](https://aka.ms/GitHubCopilotAI).


## অতিরিক্ত রিসোর্স

<!-- CO-OP TRANSLATOR OTHER COURSES START -->
### LangChain
[![নতুনদের জন্য LangChain4j](https://img.shields.io/badge/LangChain4j%20for%20Beginners-22C55E?style=for-the-badge&&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchain4j-for-beginners)
[![নতুনদের জন্য LangChain.js](https://img.shields.io/badge/LangChain.js%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchainjs-for-beginners?WT.mc_id=m365-94501-dwahlin)
[![নতুনদের জন্য LangChain](https://img.shields.io/badge/LangChain%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://github.com/microsoft/langchain-for-beginners?WT.mc_id=m365-94501-dwahlin)
---

### Azure / Edge / MCP / এজেন্ট
[![নতুনদের জন্য AZD](https://img.shields.io/badge/AZD%20for%20Beginners-0078D4?style=for-the-badge&labelColor=E5E7EB&color=0078D4)](https://github.com/microsoft/AZD-for-beginners?WT.mc_id=academic-105485-koreyst)
[![নতুনদের জন্য Edge AI](https://img.shields.io/badge/Edge%20AI%20for%20Beginners-00B8E4?style=for-the-badge&labelColor=E5E7EB&color=00B8E4)](https://github.com/microsoft/edgeai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![নতুনদের জন্য MCP](https://img.shields.io/badge/MCP%20for%20Beginners-009688?style=for-the-badge&labelColor=E5E7EB&color=009688)](https://github.com/microsoft/mcp-for-beginners?WT.mc_id=academic-105485-koreyst)
[![নতুনদের জন্য AI এজেন্ট](https://img.shields.io/badge/AI%20Agents%20for%20Beginners-00C49A?style=for-the-badge&labelColor=E5E7EB&color=00C49A)](https://github.com/microsoft/ai-agents-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### জেনারেটিভ AI সিরিজ
[![নতুনদের জন্য জেনারেটিভ AI](https://img.shields.io/badge/Generative%20AI%20for%20Beginners-8B5CF6?style=for-the-badge&labelColor=E5E7EB&color=8B5CF6)](https://github.com/microsoft/generative-ai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![জেনারেটিভ AI (.NET)](https://img.shields.io/badge/Generative%20AI%20(.NET)-9333EA?style=for-the-badge&labelColor=E5E7EB&color=9333EA)](https://github.com/microsoft/Generative-AI-for-beginners-dotnet?WT.mc_id=academic-105485-koreyst)
[![জেনারেটিভ AI (Java)](https://img.shields.io/badge/Generative%20AI%20(Java)-C084FC?style=for-the-badge&labelColor=E5E7EB&color=C084FC)](https://github.com/microsoft/generative-ai-for-beginners-java?WT.mc_id=academic-105485-koreyst)
[![জেনারেটিভ AI (JavaScript)](https://img.shields.io/badge/Generative%20AI%20(JavaScript)-E879F9?style=for-the-badge&labelColor=E5E7EB&color=E879F9)](https://github.com/microsoft/generative-ai-with-javascript?WT.mc_id=academic-105485-koreyst)

---
 
### মূল বিষয়ভিত্তিক শেখা
[![নতুনদের জন্য ML](https://img.shields.io/badge/ML%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=22C55E)](https://aka.ms/ml-beginners?WT.mc_id=academic-105485-koreyst)
[![নতুনদের জন্য ডেটা সায়েন্স](https://img.shields.io/badge/Data%20Science%20for%20Beginners-84CC16?style=for-the-badge&labelColor=E5E7EB&color=84CC16)](https://aka.ms/datascience-beginners?WT.mc_id=academic-105485-koreyst)
[![নতুনদের জন্য AI](https://img.shields.io/badge/AI%20for%20Beginners-A3E635?style=for-the-badge&labelColor=E5E7EB&color=A3E635)](https://aka.ms/ai-beginners?WT.mc_id=academic-105485-koreyst)
[![নতুনদের জন্য সাইবার নিরাপত্তা](https://img.shields.io/badge/Cybersecurity%20for%20Beginners-F97316?style=for-the-badge&labelColor=E5E7EB&color=F97316)](https://github.com/microsoft/Security-101?WT.mc_id=academic-96948-sayoung)
[![নতুনদের জন্য ওয়েব ডেভেলপমেন্ট](https://img.shields.io/badge/Web%20Dev%20for%20Beginners-EC4899?style=for-the-badge&labelColor=E5E7EB&color=EC4899)](https://aka.ms/webdev-beginners?WT.mc_id=academic-105485-koreyst)
[![নতুনদের জন্য IoT](https://img.shields.io/badge/IoT%20for%20Beginners-14B8A6?style=for-the-badge&labelColor=E5E7EB&color=14B8A6)](https://aka.ms/iot-beginners?WT.mc_id=academic-105485-koreyst)
[![নতুনদের জন্য XR ডেভেলপমেন্ট](https://img.shields.io/badge/XR%20Development%20for%20Beginners-38BDF8?style=for-the-badge&labelColor=E5E7EB&color=38BDF8)](https://github.com/microsoft/xr-development-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### Copilot সিরিজ
[![AI যুগল প্রোগ্রামিংয়ের জন্য Copilot](https://img.shields.io/badge/Copilot%20for%20AI%20Paired%20Programming-FACC15?style=for-the-badge&labelColor=E5E7EB&color=FACC15)](https://aka.ms/GitHubCopilotAI?WT.mc_id=academic-105485-koreyst)
[![C-এর জন্য Copilot#/.NET](https://img.shields.io/badge/Copilot%20for%20C%23/.NET-FBBF24?style=for-the-badge&labelColor=E5E7EB&color=FBBF24)](https://github.com/microsoft/mastering-github-copilot-for-dotnet-csharp-developers?WT.mc_id=academic-105485-koreyst)
[![Copilot Adventure](https://img.shields.io/badge/Copilot%20Adventure-FDE68A?style=for-the-badge&labelColor=E5E7EB&color=FDE68A)](https://github.com/microsoft/CopilotAdventures?WT.mc_id=academic-105485-koreyst)
<!-- CO-OP TRANSLATOR OTHER COURSES END -->

## সহায়তা নিন

AI অ্যাপ তৈরির সময় কোনো সমস্যায় পড়লে বা প্রশ্ন থাকলে এখানে যোগ দিন:

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Microsoft_Foundry_Community_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

পণ্য সম্পর্কে মতামত জানাতে বা তৈরির সময় কোনো ত্রুটি জানাতে এখানে যান:

[![Microsoft Foundry Developer Forum](https://img.shields.io/badge/GitHub-Microsoft_Foundry_Developer_Forum-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

## লাইসেন্স

MIT লাইসেন্স - বিস্তারিত জানতে দেখুন [LICENSE](../../LICENSE) ফাইলটি।

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->