<img src="../../translated_images/ne/LangChain4j.90e1d693fcc71b50.webp" alt="LangChain4j" width="800"/>

# शुरुआतीहरूका लागि LangChain4j

LangChain4j र Azure OpenAI GPT-5.2 प्रयोग गरेर आधारभूत च्याटदेखि AI एजेन्टसम्मका AI अनुप्रयोगहरू निर्माण गर्ने पाठ्यक्रम।

### 🌐 बहुभाषिक समर्थन

#### अनुवादहरूको व्यवस्थापन [Co-op Translator](https://github.com/Azure/co-op-translator)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[अरबी](../ar/README.md) | [बंगाली](../bn/README.md) | [बुल्गेरियाली](../bg/README.md) | [बर्मेली (म्यानमार)](../my/README.md) | [चिनियाँ (सरलीकृत)](../zh-CN/README.md) | [चिनियाँ (परम्परागत, हङकङ)](../zh-HK/README.md) | [चिनियाँ (परम्परागत, मकाउ)](../zh-MO/README.md) | [चिनियाँ (परम्परागत, ताइवान)](../zh-TW/README.md) | [क्रोएसियाली](../hr/README.md) | [चेक](../cs/README.md) | [डेनिस](../da/README.md) | [डच](../nl/README.md) | [एस्टोनियाली](../et/README.md) | [फिनिस](../fi/README.md) | [फ्रान्सेली](../fr/README.md) | [जर्मन](../de/README.md) | [ग्रीक](../el/README.md) | [हिब्रु](../he/README.md) | [हिन्दी](../hi/README.md) | [हङ्गेरियाली](../hu/README.md) | [इन्डोनेसियाली](../id/README.md) | [इटालियन](../it/README.md) | [जापानी](../ja/README.md) | [कन्नड](../kn/README.md) | [खमेर](../km/README.md) | [कोरियाली](../ko/README.md) | [लिथुआनियाली](../lt/README.md) | [मलाय](../ms/README.md) | [मलयालम](../ml/README.md) | [मराठी](../mr/README.md) | [नेपाली](./README.md) | [नाइजेरियन पिजिन](../pcm/README.md) | [नर्वेजियाली](../no/README.md) | [फारसी (फारसी)](../fa/README.md) | [पोलिस](../pl/README.md) | [पोर्तुगाली (ब्राजिल)](../pt-BR/README.md) | [पोर्तुगाली (पोर्चुगल)](../pt-PT/README.md) | [पञ्जाबी (गुरुमुखी)](../pa/README.md) | [रोमानियाली](../ro/README.md) | [रुसी](../ru/README.md) | [सर्बियाली (सिरिलिक)](../sr/README.md) | [स्लोभाक](../sk/README.md) | [स्लोभेनियाली](../sl/README.md) | [स्पेनी](../es/README.md) | [स्वाहिली](../sw/README.md) | [स्विडिस](../sv/README.md) | [टागालोग (फिलिपिनो)](../tl/README.md) | [तमिल](../ta/README.md) | [तेलुगु](../te/README.md) | [थाई](../th/README.md) | [टर्किस](../tr/README.md) | [युक्रेनी](../uk/README.md) | [उर्दु](../ur/README.md) | [भियतनामी](../vi/README.md)

> **स्थानीय रूपमा क्लोन गर्न चाहनुहुन्छ??**
>
> यो रिपोजिटरीमा ५० भन्दा बढी भाषाका अनुवादहरू समावेश छन्, जसले डाउनलोडको आकार उल्लेखनीय रूपमा बढाउँछ। अनुवादहरूबिना क्लोन गर्न sparse checkout प्रयोग गर्नुहोस्:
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
> यसले तपाईंलाई निकै छिटो डाउनलोडमार्फत पाठ्यक्रम पूरा गर्न आवश्यक पर्ने सबै कुरा उपलब्ध गराउँछ।
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

## विषयसूची

1. [परिचय](01-introduction/README.md) - LangChain4j का आधारभूत कुराहरू सिक्नुहोस्
2. [प्रम्प्ट इन्जिनियरिङ](02-prompt-engineering/README.md) - प्रभावकारी प्रम्प्ट डिजाइनमा निपुण बन्नुहोस्
3. [RAG (पुनःप्राप्ति-वर्धित उत्पादन)](03-rag/README.md) - बुद्धिमान ज्ञान-आधारित प्रणालीहरू निर्माण गर्नुहोस्
4. [उपकरणहरू](04-tools/README.md) - बाह्य उपकरणहरू र सरल सहायकहरू एकीकृत गर्नुहोस्
5. [MCP (मोडेल कन्टेक्स्ट प्रोटोकल)](05-mcp/README.md) - मोडेल कन्टेक्स्ट प्रोटोकलसँग काम गर्नुहोस् (MCP) र Agentic मोड्युलहरू

### भिडियोमार्फत चरणबद्ध जानकारी

प्रत्येक मोड्युलसँगै प्रत्यक्ष सत्र उपलब्ध छ, जहाँ हामी अवधारणा र कोडलाई चरणबद्ध रूपमा हेर्छौँ।

| मोड्युल | भिडियो |
|--------|-------|
| ०१ - परिचय | [LangChain4j सुरु गर्दै](https://www.youtube.com/live/nl_troDm8rQ) |
| ०२ - प्रम्प्ट इन्जिनियरिङ | [LangChain4j सँग प्रम्प्ट इन्जिनियरिङ](https://www.youtube.com/live/PJ6aBaE6bog) |
| ०३ - RAG | [LangChain4j सँग RAG](https://www.youtube.com/watch?v=_olq75ZH_eY) |
| ०४ - उपकरणहरू र ०५ - MCP | [उपकरणहरू र MCP सँग AI एजेन्टहरू](https://www.youtube.com/watch?v=O_J30kZc0rw) |

---

##  सिकाइ मार्ग

**LangChain4j मा नयाँ हुनुहुन्छ??** हेर्नुहोस् [शब्दावली](docs/GLOSSARY.md) मुख्य पदावली र अवधारणाहरूको परिभाषाका लागि।

> **छिटो सुरु गर्नुहोस्**

1. यो रिपोजिटरी आफ्नो GitHub खातामा फोर्क गर्नुहोस्
2. क्लिक गर्नुहोस् **Code** → **Codespaces** ट्याब → **...** → **विकल्पसहित नयाँ...**
3. पूर्वनिर्धारित सेटिङहरू प्रयोग गर्नुहोस् – यसले यो पाठ्यक्रमका लागि बनाइएको Development कन्टेनर चयन गर्नेछ
4. क्लिक गर्नुहोस् **Create codespace**
5. वातावरण तयार हुन ५–१० मिनेट पर्खनुहोस्
6. सिधै जानुहोस् [परिचय](./01-introduction/README.md) सुरु गर्न!

मोड्युलहरू पूरा गरेपछि, [परीक्षण मार्गदर्शिका](docs/TESTING.md) हेर्नुहोस् र LangChain4j का परीक्षणसम्बन्धी अवधारणाहरू व्यवहारमा कसरी लागू हुन्छन् बुझ्नुहोस्।

> **ध्यान दिनुहोस्:** यो तालिममा Azure OpenAI प्रयोग गरिन्छ। सुरु गर्न [निःशुल्क Azure खाता](https://aka.ms/azure-free-account) लिनुहोस्, यदि तपाईंसँग छैन भने।


## GitHub Copilot सँग सिकाइ

कोडिङ छिटो सुरु गर्न, यो परियोजना GitHub Codespace वा उपलब्ध devcontainer सहितको आफ्नो स्थानीय IDE मा खोल्नुहोस्। यस पाठ्यक्रममा प्रयोग गरिएको devcontainer मा जोडीमा AI प्रोग्रामिङ गर्न GitHub Copilot पहिले नै कन्फिगर गरिएको हुन्छ।

प्रत्येक कोड उदाहरणमा आफ्नो बुझाइ अझ गहिरो बनाउन GitHub Copilot लाई सोध्न सकिने सुझाइएका प्रश्नहरू समावेश छन्। 💡/🤖 प्रम्प्टहरू यहाँ खोज्नुहोस्:

- **Java फाइलका हेडरहरू** - प्रत्येक उदाहरणसँग सम्बन्धित प्रश्नहरू
- **मोड्युलका README हरू** - कोड उदाहरणहरू पछिका अन्वेषण प्रम्प्टहरू

**प्रयोग गर्ने तरिका:** कुनै पनि कोड फाइल खोल्नुहोस् र Copilot लाई सुझाइएका प्रश्नहरू सोध्नुहोस्। यसलाई कोडबेसको पूर्ण सन्दर्भ थाहा हुन्छ र यसले व्याख्या गर्न, विस्तार गर्न तथा विकल्पहरू सुझाउन सक्छ।

अझै जान्न चाहनुहुन्छ? हेर्नुहोस् [AI जोडी प्रोग्रामिङका लागि Copilot](https://aka.ms/GitHubCopilotAI).


## थप स्रोतहरू

<!-- CO-OP TRANSLATOR OTHER COURSES START -->
### LangChain
[![शुरुआतीहरूका लागि LangChain4j](https://img.shields.io/badge/LangChain4j%20for%20Beginners-22C55E?style=for-the-badge&&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchain4j-for-beginners)
[![शुरुआतीहरूका लागि LangChain.js](https://img.shields.io/badge/LangChain.js%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchainjs-for-beginners?WT.mc_id=m365-94501-dwahlin)
[![शुरुआतीहरूका लागि LangChain](https://img.shields.io/badge/LangChain%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://github.com/microsoft/langchain-for-beginners?WT.mc_id=m365-94501-dwahlin)
---

### Azure / Edge / MCP / एजेन्टहरू
[![शुरुआतीहरूका लागि AZD](https://img.shields.io/badge/AZD%20for%20Beginners-0078D4?style=for-the-badge&labelColor=E5E7EB&color=0078D4)](https://github.com/microsoft/AZD-for-beginners?WT.mc_id=academic-105485-koreyst)
[![शुरुआतीहरूका लागि Edge AI](https://img.shields.io/badge/Edge%20AI%20for%20Beginners-00B8E4?style=for-the-badge&labelColor=E5E7EB&color=00B8E4)](https://github.com/microsoft/edgeai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![शुरुआतीहरूका लागि MCP](https://img.shields.io/badge/MCP%20for%20Beginners-009688?style=for-the-badge&labelColor=E5E7EB&color=009688)](https://github.com/microsoft/mcp-for-beginners?WT.mc_id=academic-105485-koreyst)
[![शुरुआतीहरूका लागि AI एजेन्टहरू](https://img.shields.io/badge/AI%20Agents%20for%20Beginners-00C49A?style=for-the-badge&labelColor=E5E7EB&color=00C49A)](https://github.com/microsoft/ai-agents-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### जेनेरेटिभ AI शृङ्खला
[![शुरुआतीहरूका लागि जेनेरेटिभ AI](https://img.shields.io/badge/Generative%20AI%20for%20Beginners-8B5CF6?style=for-the-badge&labelColor=E5E7EB&color=8B5CF6)](https://github.com/microsoft/generative-ai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![जेनेरेटिभ AI (.NET)](https://img.shields.io/badge/Generative%20AI%20(.NET)-9333EA?style=for-the-badge&labelColor=E5E7EB&color=9333EA)](https://github.com/microsoft/Generative-AI-for-beginners-dotnet?WT.mc_id=academic-105485-koreyst)
[![जेनेरेटिभ AI (Java)](https://img.shields.io/badge/Generative%20AI%20(Java)-C084FC?style=for-the-badge&labelColor=E5E7EB&color=C084FC)](https://github.com/microsoft/generative-ai-for-beginners-java?WT.mc_id=academic-105485-koreyst)
[![जेनेरेटिभ AI (JavaScript)](https://img.shields.io/badge/Generative%20AI%20(JavaScript)-E879F9?style=for-the-badge&labelColor=E5E7EB&color=E879F9)](https://github.com/microsoft/generative-ai-with-javascript?WT.mc_id=academic-105485-koreyst)

---
 
### आधारभूत सिकाइ
[![शुरुआतीहरूका लागि ML](https://img.shields.io/badge/ML%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=22C55E)](https://aka.ms/ml-beginners?WT.mc_id=academic-105485-koreyst)
[![शुरुआतीहरूका लागि डेटा विज्ञान](https://img.shields.io/badge/Data%20Science%20for%20Beginners-84CC16?style=for-the-badge&labelColor=E5E7EB&color=84CC16)](https://aka.ms/datascience-beginners?WT.mc_id=academic-105485-koreyst)
[![शुरुआतीहरूका लागि AI](https://img.shields.io/badge/AI%20for%20Beginners-A3E635?style=for-the-badge&labelColor=E5E7EB&color=A3E635)](https://aka.ms/ai-beginners?WT.mc_id=academic-105485-koreyst)
[![शुरुआतीहरूका लागि साइबर सुरक्षा](https://img.shields.io/badge/Cybersecurity%20for%20Beginners-F97316?style=for-the-badge&labelColor=E5E7EB&color=F97316)](https://github.com/microsoft/Security-101?WT.mc_id=academic-96948-sayoung)
[![शुरुआतीहरूका लागि वेब विकास](https://img.shields.io/badge/Web%20Dev%20for%20Beginners-EC4899?style=for-the-badge&labelColor=E5E7EB&color=EC4899)](https://aka.ms/webdev-beginners?WT.mc_id=academic-105485-koreyst)
[![शुरुआतीहरूका लागि IoT](https://img.shields.io/badge/IoT%20for%20Beginners-14B8A6?style=for-the-badge&labelColor=E5E7EB&color=14B8A6)](https://aka.ms/iot-beginners?WT.mc_id=academic-105485-koreyst)
[![शुरुआतीहरूका लागि XR विकास](https://img.shields.io/badge/XR%20Development%20for%20Beginners-38BDF8?style=for-the-badge&labelColor=E5E7EB&color=38BDF8)](https://github.com/microsoft/xr-development-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### Copilot शृङ्खला
[![AI जोडी प्रोग्रामिङका लागि Copilot](https://img.shields.io/badge/Copilot%20for%20AI%20Paired%20Programming-FACC15?style=for-the-badge&labelColor=E5E7EB&color=FACC15)](https://aka.ms/GitHubCopilotAI?WT.mc_id=academic-105485-koreyst)
[![C का लागि Copilot#/.NET](https://img.shields.io/badge/Copilot%20for%20C%23/.NET-FBBF24?style=for-the-badge&labelColor=E5E7EB&color=FBBF24)](https://github.com/microsoft/mastering-github-copilot-for-dotnet-csharp-developers?WT.mc_id=academic-105485-koreyst)
[![Copilot Adventure](https://img.shields.io/badge/Copilot%20Adventure-FDE68A?style=for-the-badge&labelColor=E5E7EB&color=FDE68A)](https://github.com/microsoft/CopilotAdventures?WT.mc_id=academic-105485-koreyst)
<!-- CO-OP TRANSLATOR OTHER COURSES END -->

## सहायता प्राप्त गर्नुहोस्

यदि तपाईंलाई समस्या आयो वा AI एपहरू निर्माण गर्नेबारे कुनै प्रश्न छ भने, यहाँ सामेल हुनुहोस्:

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Microsoft_Foundry_Community_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

उत्पादनबारे प्रतिक्रिया दिन वा निर्माण गर्दा देखिएका त्रुटिहरू जानकारी गराउन यहाँ जानुहोस्:

[![Microsoft Foundry विकासकर्ता फोरम](https://img.shields.io/badge/GitHub-Microsoft_Foundry_Developer_Forum-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

## इजाजतपत्र

MIT इजाजतपत्र - विवरणका लागि [LICENSE](../../LICENSE) फाइल हेर्नुहोस्।

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->