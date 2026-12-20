<img src="../../translated_images/ta/LangChain4j.90e1d693fcc71b50.webp" alt="LangChain4j" width="800"/>

# ஆரம்பநிலையாளர்களுக்கான LangChain4j

LangChain4j மற்றும் Azure OpenAI GPT-5.2 மூலம் அடிப்படை அரட்டையிலிருந்து AI முகவர்கள் வரை AI பயன்பாடுகளை உருவாக்குவதற்கான பாடநெறி.

### 🌐 பல மொழி ஆதரவு

#### மொழிபெயர்ப்புகளைப் பராமரிப்பது [Co-op Translator](https://github.com/Azure/co-op-translator)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[அரபி](../ar/README.md) | [வங்காளம்](../bn/README.md) | [பல்கேரியம்](../bg/README.md) | [பர்மியம் (மியான்மர்)](../my/README.md) | [சீனம் (எளிமைப்படுத்தப்பட்டது)](../zh-CN/README.md) | [சீனம் (பாரம்பரியம், ஹாங்காங்)](../zh-HK/README.md) | [சீனம் (பாரம்பரியம், மக்காவ்)](../zh-MO/README.md) | [சீனம் (பாரம்பரியம், தைவான்)](../zh-TW/README.md) | [குரோஷியம்](../hr/README.md) | [செக்](../cs/README.md) | [டேனிஷ்](../da/README.md) | [டச்சு](../nl/README.md) | [எஸ்டோனியம்](../et/README.md) | [பின்னிஷ்](../fi/README.md) | [பிரெஞ்சு](../fr/README.md) | [ஜெர்மன்](../de/README.md) | [கிரேக்கம்](../el/README.md) | [ஹீப்ரு](../he/README.md) | [இந்தி](../hi/README.md) | [ஹங்கேரியம்](../hu/README.md) | [இந்தோனேசியம்](../id/README.md) | [இத்தாலியம்](../it/README.md) | [ஜப்பானியம்](../ja/README.md) | [கன்னடம்](../kn/README.md) | [கெமர்](../km/README.md) | [கொரியன்](../ko/README.md) | [லிதுவேனியம்](../lt/README.md) | [மலாய்](../ms/README.md) | [மலையாளம்](../ml/README.md) | [மராத்தி](../mr/README.md) | [நேபாளி](../ne/README.md) | [நைஜீரியன் பிட்ஜின்](../pcm/README.md) | [நார்வேஜியன்](../no/README.md) | [பாரசீகம் (ஃபார்சி)](../fa/README.md) | [போலிஷ்](../pl/README.md) | [போர்ச்சுகீசியம் (பிரேசில்)](../pt-BR/README.md) | [போர்ச்சுகீசியம் (போர்ச்சுகல்)](../pt-PT/README.md) | [பஞ்சாபி (குர்முகி)](../pa/README.md) | [ருமேனியம்](../ro/README.md) | [ரஷ்யம்](../ru/README.md) | [செர்பியம் (சிரிலிக்)](../sr/README.md) | [ஸ்லோவாக்](../sk/README.md) | [ஸ்லோவேனியன்](../sl/README.md) | [ஸ்பானிஷ்](../es/README.md) | [சுவாஹிலி](../sw/README.md) | [ஸ்வீடிஷ்](../sv/README.md) | [டாகலாக் (பிலிப்பினோ)](../tl/README.md) | [தமிழ்](./README.md) | [தெலுங்கு](../te/README.md) | [தாய்](../th/README.md) | [துருக்கி](../tr/README.md) | [உக்ரேனியம்](../uk/README.md) | [உருது](../ur/README.md) | [வியட்நாமியம்](../vi/README.md)

> **உள்ளூரில் குளோன் செய்ய விரும்புகிறீர்களா?**
>
> இந்தக் களஞ்சியத்தில் 50-க்கும் மேற்பட்ட மொழிபெயர்ப்புகள் உள்ளன; இதனால் பதிவிறக்க அளவு கணிசமாக அதிகரிக்கிறது. மொழிபெயர்ப்புகள் இல்லாமல் குளோன் செய்ய, sparse checkout-ஐப் பயன்படுத்தவும்:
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
> இதன் மூலம், மிக வேகமாகப் பதிவிறக்கி பாடநெறியை முடிக்கத் தேவையான அனைத்தையும் பெறுவீர்கள்.
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

## பொருளடக்கம்

1. [அறிமுகம்](01-introduction/README.md) - LangChain4j-இன் அடிப்படைகளைக் கற்றுக்கொள்ளுங்கள்
2. [Prompt Engineering](02-prompt-engineering/README.md) - பயனுள்ள prompt வடிவமைப்பில் தேர்ச்சி பெறுங்கள்
3. [RAG (மீட்டெடுப்பு-மேம்படுத்தப்பட்ட உருவாக்கம்)](03-rag/README.md) - அறிவை அடிப்படையாகக் கொண்ட புத்திசாலித்தனமான அமைப்புகளை உருவாக்குங்கள்
4. [கருவிகள்](04-tools/README.md) - வெளிப்புறக் கருவிகளையும் எளிய உதவியாளர்களையும் ஒருங்கிணைக்கவும்
5. [MCP (மாதிரி சூழல் நெறிமுறை)](05-mcp/README.md) - மாதிரி சூழல் நெறிமுறையுடன் பணிபுரியுங்கள் (MCP) மற்றும் Agentic தொகுதிகள்

### வீடியோ வழிகாட்டல்கள்

ஒவ்வொரு தொகுதியுடனும் ஒரு நேரடி அமர்வு உள்ளது; அதில் கருத்துகளையும் குறியீட்டையும் படிப்படியாக விளக்குகிறோம்.

| தொகுதி | வீடியோ |
|--------|-------|
| 01 - அறிமுகம் | [LangChain4j-உடன் தொடங்குதல்](https://www.youtube.com/live/nl_troDm8rQ) |
| 02 - Prompt Engineering | [LangChain4j-உடன் Prompt Engineering](https://www.youtube.com/live/PJ6aBaE6bog) |
| 03 - RAG | [LangChain4j-உடன் RAG](https://www.youtube.com/watch?v=_olq75ZH_eY) |
| 04 - கருவிகள் & 05 - MCP | [கருவிகள் மற்றும் MCP உடனான AI முகவர்கள்](https://www.youtube.com/watch?v=O_J30kZc0rw) |

---

##  கற்றல் பாதை

**LangChain4j-க்கு புதியவரா?** முக்கிய சொற்கள் மற்றும் கருத்துகளின் வரையறைகளுக்கு [சொற்களஞ்சியத்தைப்](docs/GLOSSARY.md) பார்க்கவும்.

> **விரைவு தொடக்கம்**

1. இந்தக் களஞ்சியத்தை உங்கள் GitHub கணக்கில் Fork செய்யுங்கள்
2. கிளிக் செய்யவும் **Code** → **Codespaces** தாவலை → **...** → **விருப்பங்களுடன் புதியது...**
3. இயல்புநிலை அமைப்புகளைப் பயன்படுத்துங்கள் – இதன் மூலம் இந்தப் பாடநெறிக்காக உருவாக்கப்பட்ட Development container தேர்ந்தெடுக்கப்படும்
4. கிளிக் செய்யவும் **codespace-ஐ உருவாக்கு**
5. சூழல் தயாராக 5–10 நிமிடங்கள் காத்திருக்கவும்
6. நேரடியாகச் செல்லுங்கள் [அறிமுகத்திற்கு](./01-introduction/README.md) தொடங்குவதற்கு!

தொகுதிகளை முடித்த பிறகு, [சோதனை வழிகாட்டியைப்](docs/TESTING.md) பார்த்து LangChain4j சோதனைக் கருத்துகளைச் செயல்பாட்டில் காணுங்கள்.

> **குறிப்பு:** இந்தப் பயிற்சியில் Azure OpenAI பயன்படுத்தப்படுகிறது. தொடங்குவதற்கு [இலவச Azure கணக்கைப்](https://aka.ms/azure-free-account) பெறுங்கள்.


## GitHub Copilot மூலம் கற்றல்

விரைவாகக் குறியீடு எழுதத் தொடங்க, இந்தத் திட்டத்தை GitHub Codespace-இல் அல்லது வழங்கப்பட்ட devcontainer உடன் உங்கள் உள்ளூர் IDE-இல் திறக்கவும். இந்தப் பாடநெறியில் பயன்படுத்தப்படும் devcontainer, AI இணைநிரலாக்கத்திற்கான GitHub Copilot உடன் முன்கூட்டியே உள்ளமைக்கப்பட்டுள்ளது.

ஒவ்வொரு குறியீட்டு எடுத்துக்காட்டிலும் உங்கள் புரிதலை ஆழப்படுத்த GitHub Copilot-இடம் கேட்கக்கூடிய பரிந்துரைக்கப்பட்ட கேள்விகள் உள்ளன. 💡/🤖 prompts உள்ள இடங்கள்:

- **Java கோப்பு தலைப்புகள்** - ஒவ்வொரு எடுத்துக்காட்டுக்கும் குறிப்பான கேள்விகள்
- **தொகுதி README-கள்** - குறியீட்டு எடுத்துக்காட்டுகளுக்குப் பிறகான ஆராய்ச்சிக்கான prompts

**பயன்படுத்தும் முறை:** எந்தக் குறியீட்டு கோப்பையும் திறந்து, பரிந்துரைக்கப்பட்ட கேள்விகளை Copilot-இடம் கேளுங்கள். குறியீட்டுத் தளத்தின் முழுச் சூழலும் அதற்குத் தெரியும்; அது விளக்கவும், விரிவுபடுத்தவும், மாற்று வழிகளைப் பரிந்துரைக்கவும் முடியும்.

மேலும் அறிய விரும்புகிறீர்களா? இதைப் பாருங்கள்: [AI இணைநிரலாக்கத்திற்கான Copilot](https://aka.ms/GitHubCopilotAI).


## கூடுதல் ஆதாரங்கள்

<!-- CO-OP TRANSLATOR OTHER COURSES START -->
### LangChain
[![ஆரம்பநிலையாளர்களுக்கான LangChain4j](https://img.shields.io/badge/LangChain4j%20for%20Beginners-22C55E?style=for-the-badge&&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchain4j-for-beginners)
[![ஆரம்பநிலையாளர்களுக்கான LangChain.js](https://img.shields.io/badge/LangChain.js%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchainjs-for-beginners?WT.mc_id=m365-94501-dwahlin)
[![ஆரம்பநிலையாளர்களுக்கான LangChain](https://img.shields.io/badge/LangChain%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://github.com/microsoft/langchain-for-beginners?WT.mc_id=m365-94501-dwahlin)
---

### Azure / Edge / MCP / முகவர்கள்
[![ஆரம்பநிலையாளர்களுக்கான AZD](https://img.shields.io/badge/AZD%20for%20Beginners-0078D4?style=for-the-badge&labelColor=E5E7EB&color=0078D4)](https://github.com/microsoft/AZD-for-beginners?WT.mc_id=academic-105485-koreyst)
[![ஆரம்பநிலையாளர்களுக்கான Edge AI](https://img.shields.io/badge/Edge%20AI%20for%20Beginners-00B8E4?style=for-the-badge&labelColor=E5E7EB&color=00B8E4)](https://github.com/microsoft/edgeai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![ஆரம்பநிலையாளர்களுக்கான MCP](https://img.shields.io/badge/MCP%20for%20Beginners-009688?style=for-the-badge&labelColor=E5E7EB&color=009688)](https://github.com/microsoft/mcp-for-beginners?WT.mc_id=academic-105485-koreyst)
[![ஆரம்பநிலையாளர்களுக்கான AI முகவர்கள்](https://img.shields.io/badge/AI%20Agents%20for%20Beginners-00C49A?style=for-the-badge&labelColor=E5E7EB&color=00C49A)](https://github.com/microsoft/ai-agents-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### உருவாக்க AI தொடர்
[![ஆரம்பநிலையாளர்களுக்கான உருவாக்க AI](https://img.shields.io/badge/Generative%20AI%20for%20Beginners-8B5CF6?style=for-the-badge&labelColor=E5E7EB&color=8B5CF6)](https://github.com/microsoft/generative-ai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![உருவாக்க AI (.NET)](https://img.shields.io/badge/Generative%20AI%20(.NET)-9333EA?style=for-the-badge&labelColor=E5E7EB&color=9333EA)](https://github.com/microsoft/Generative-AI-for-beginners-dotnet?WT.mc_id=academic-105485-koreyst)
[![உருவாக்க AI (Java)](https://img.shields.io/badge/Generative%20AI%20(Java)-C084FC?style=for-the-badge&labelColor=E5E7EB&color=C084FC)](https://github.com/microsoft/generative-ai-for-beginners-java?WT.mc_id=academic-105485-koreyst)
[![உருவாக்க AI (JavaScript)](https://img.shields.io/badge/Generative%20AI%20(JavaScript)-E879F9?style=for-the-badge&labelColor=E5E7EB&color=E879F9)](https://github.com/microsoft/generative-ai-with-javascript?WT.mc_id=academic-105485-koreyst)

---
 
### அடிப்படைக் கற்றல்
[![ஆரம்பநிலையாளர்களுக்கான ML](https://img.shields.io/badge/ML%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=22C55E)](https://aka.ms/ml-beginners?WT.mc_id=academic-105485-koreyst)
[![ஆரம்பநிலையாளர்களுக்கான தரவு அறிவியல்](https://img.shields.io/badge/Data%20Science%20for%20Beginners-84CC16?style=for-the-badge&labelColor=E5E7EB&color=84CC16)](https://aka.ms/datascience-beginners?WT.mc_id=academic-105485-koreyst)
[![ஆரம்பநிலையாளர்களுக்கான AI](https://img.shields.io/badge/AI%20for%20Beginners-A3E635?style=for-the-badge&labelColor=E5E7EB&color=A3E635)](https://aka.ms/ai-beginners?WT.mc_id=academic-105485-koreyst)
[![ஆரம்பநிலையாளர்களுக்கான இணையப் பாதுகாப்பு](https://img.shields.io/badge/Cybersecurity%20for%20Beginners-F97316?style=for-the-badge&labelColor=E5E7EB&color=F97316)](https://github.com/microsoft/Security-101?WT.mc_id=academic-96948-sayoung)
[![ஆரம்பநிலையாளர்களுக்கான வலை மேம்பாடு](https://img.shields.io/badge/Web%20Dev%20for%20Beginners-EC4899?style=for-the-badge&labelColor=E5E7EB&color=EC4899)](https://aka.ms/webdev-beginners?WT.mc_id=academic-105485-koreyst)
[![ஆரம்பநிலையாளர்களுக்கான IoT](https://img.shields.io/badge/IoT%20for%20Beginners-14B8A6?style=for-the-badge&labelColor=E5E7EB&color=14B8A6)](https://aka.ms/iot-beginners?WT.mc_id=academic-105485-koreyst)
[![ஆரம்பநிலையாளர்களுக்கான XR மேம்பாடு](https://img.shields.io/badge/XR%20Development%20for%20Beginners-38BDF8?style=for-the-badge&labelColor=E5E7EB&color=38BDF8)](https://github.com/microsoft/xr-development-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### Copilot தொடர்
[![AI இணைநிரலாக்கத்திற்கான Copilot](https://img.shields.io/badge/Copilot%20for%20AI%20Paired%20Programming-FACC15?style=for-the-badge&labelColor=E5E7EB&color=FACC15)](https://aka.ms/GitHubCopilotAI?WT.mc_id=academic-105485-koreyst)
[![C-க்கான Copilot#/.NET](https://img.shields.io/badge/Copilot%20for%20C%23/.NET-FBBF24?style=for-the-badge&labelColor=E5E7EB&color=FBBF24)](https://github.com/microsoft/mastering-github-copilot-for-dotnet-csharp-developers?WT.mc_id=academic-105485-koreyst)
[![Copilot சாகசம்](https://img.shields.io/badge/Copilot%20Adventure-FDE68A?style=for-the-badge&labelColor=E5E7EB&color=FDE68A)](https://github.com/microsoft/CopilotAdventures?WT.mc_id=academic-105485-koreyst)
<!-- CO-OP TRANSLATOR OTHER COURSES END -->

## உதவி பெறுதல்

AI செயலிகளை உருவாக்கும்போது சிக்கினால் அல்லது ஏதேனும் கேள்விகள் இருந்தால், இதில் இணையுங்கள்:

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Microsoft_Foundry_Community_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

தயாரிப்பு குறித்த கருத்துகள் அல்லது உருவாக்கும்போது பிழைகள் இருந்தால், இங்கு செல்லுங்கள்:

[![Microsoft Foundry Developer Forum](https://img.shields.io/badge/GitHub-Microsoft_Foundry_Developer_Forum-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

## உரிமம்

MIT உரிமம் - விவரங்களுக்கு [LICENSE](../../LICENSE) கோப்பைப் பார்க்கவும்.

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**மறுப்பு**:
இந்த ஆவணம் AI மொழிபெயர்ப்பு சேவை [Co-op Translator](https://github.com/Azure/co-op-translator) பயன்படுத்தி மொழிபெயர்க்கப்பட்டுள்ளது. நாங்கள் துல்லியத்திற்காக முயற்சி செய்துள்ளோம், ஆனால் தானாக செய்யப்படும் மொழிபெயர்ப்புகளில் பிழைகள் அல்லது தவறுகள் இருக்கலாம் என்பதை கவனத்தில் கொள்ளவும். அசல் ஆவணம் அதன் தாய்மொழியில் அதிகாரப்பூர்வ ஆதாரமாக கருதப்பட வேண்டும். முக்கியமான தகவல்களுக்கு, தொழில்நுட்பமான மனித மொழிபெயர்ப்பு பரிந்துரைக்கப்படுகிறது. இந்த மொழிபெயர்ப்பைப் பயன்படுத்துவதால் ஏற்படும் எந்த தவறான புரிதல்கள் அல்லது தவறான விளக்கத்திற்கும் நாங்கள் பொறுப்பில்வில்லை.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->