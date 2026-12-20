<img src="../../translated_images/ml/LangChain4j.90e1d693fcc71b50.webp" alt="LangChain4j" width="800"/>

# തുടക്കക്കാർക്കായി LangChain4j

അടിസ്ഥാന ചാറ്റിൽ നിന്ന് AI ഏജന്റുകളിലേക്ക്, LangChain4j-യും Azure OpenAI GPT-5.2-ഉം ഉപയോഗിച്ച് AI ആപ്ലിക്കേഷനുകൾ നിർമ്മിക്കാനുള്ള കോഴ്സ്.

### 🌐 ബഹുഭാഷാ പിന്തുണ

#### വിവർത്തനങ്ങൾ പരിപാലിക്കുന്നത് [Co-op Translator](https://github.com/Azure/co-op-translator)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[അറബിക്](../ar/README.md) | [ബംഗാളി](../bn/README.md) | [ബൾഗേറിയൻ](../bg/README.md) | [ബർമീസ് (മ്യാൻമർ)](../my/README.md) | [ചൈനീസ് (ലളിതരൂപം)](../zh-CN/README.md) | [ചൈനീസ് (പരമ്പരാഗതം, ഹോങ്കോങ്)](../zh-HK/README.md) | [ചൈനീസ് (പരമ്പരാഗതം, മക്കാവു)](../zh-MO/README.md) | [ചൈനീസ് (പരമ്പരാഗതം, തായ്‌വാൻ)](../zh-TW/README.md) | [ക്രൊയേഷ്യൻ](../hr/README.md) | [ചെക്ക്](../cs/README.md) | [ഡാനിഷ്](../da/README.md) | [ഡച്ച്](../nl/README.md) | [എസ്റ്റോണിയൻ](../et/README.md) | [ഫിന്നിഷ്](../fi/README.md) | [ഫ്രഞ്ച്](../fr/README.md) | [ജർമ്മൻ](../de/README.md) | [ഗ്രീക്ക്](../el/README.md) | [ഹീബ്രു](../he/README.md) | [ഹിന്ദി](../hi/README.md) | [ഹംഗേറിയൻ](../hu/README.md) | [ഇന്തോനേഷ്യൻ](../id/README.md) | [ഇറ്റാലിയൻ](../it/README.md) | [ജാപ്പനീസ്](../ja/README.md) | [കന്നഡ](../kn/README.md) | [ഖമർ](../km/README.md) | [കൊറിയൻ](../ko/README.md) | [ലിത്വാനിയൻ](../lt/README.md) | [മലായ്](../ms/README.md) | [മലയാളം](./README.md) | [മറാത്തി](../mr/README.md) | [നേപ്പാളി](../ne/README.md) | [നൈജീരിയൻ പിഡ്ജിൻ](../pcm/README.md) | [നോർവീജിയൻ](../no/README.md) | [പേർഷ്യൻ (ഫാർസി)](../fa/README.md) | [പോളിഷ്](../pl/README.md) | [പോർച്ചുഗീസ് (ബ്രസീൽ)](../pt-BR/README.md) | [പോർച്ചുഗീസ് (പോർച്ചുഗൽ)](../pt-PT/README.md) | [പഞ്ചാബി (ഗുരുമുഖി)](../pa/README.md) | [റൊമാനിയൻ](../ro/README.md) | [റഷ്യൻ](../ru/README.md) | [സെർബിയൻ (സിറിലിക്)](../sr/README.md) | [സ്ലോവാക്](../sk/README.md) | [സ്ലോവേനിയൻ](../sl/README.md) | [സ്പാനിഷ്](../es/README.md) | [സ്വാഹിലി](../sw/README.md) | [സ്വീഡിഷ്](../sv/README.md) | [തഗാലോഗ് (ഫിലിപ്പിനോ)](../tl/README.md) | [തമിഴ്](../ta/README.md) | [തെലുങ്ക്](../te/README.md) | [തായ്](../th/README.md) | [തുർക്കിഷ്](../tr/README.md) | [ഉക്രേനിയൻ](../uk/README.md) | [ഉർദു](../ur/README.md) | [വിയറ്റ്നാമീസ്](../vi/README.md)

> **പ്രാദേശികമായി ക്ലോൺ ചെയ്യാൻ താൽപ്പര്യമുണ്ടോ??**
>
> ഈ റിപ്പോസിറ്ററിയിൽ 50-ലധികം ഭാഷകളിലെ വിവർത്തനങ്ങൾ ഉൾപ്പെടുന്നു; അതിനാൽ ഡൗൺലോഡ് വലുപ്പം ഗണ്യമായി കൂടും. വിവർത്തനങ്ങളില്ലാതെ ക്ലോൺ ചെയ്യാൻ sparse checkout ഉപയോഗിക്കുക:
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
> ഇതിലൂടെ വളരെ വേഗത്തിൽ ഡൗൺലോഡ് ചെയ്ത് കോഴ്സ് പൂർത്തിയാക്കാൻ ആവശ്യമായതെല്ലാം ലഭിക്കും.
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

## ഉള്ളടക്കപ്പട്ടിക

1. [ആമുഖം](01-introduction/README.md) - LangChain4j-യുടെ അടിസ്ഥാനകാര്യങ്ങൾ പഠിക്കുക
2. [പ്രോംപ്റ്റ് എഞ്ചിനീയറിംഗ്](02-prompt-engineering/README.md) - ഫലപ്രദമായ പ്രോംപ്റ്റ് രൂപകൽപ്പനയിൽ പ്രാവീണ്യം നേടുക
3. [RAG (തിരിച്ചെടുക്കൽ-വർധിത ജനറേഷൻ)](03-rag/README.md) - അറിവിനെ അടിസ്ഥാനമാക്കിയുള്ള ബുദ്ധിപരമായ സംവിധാനങ്ങൾ നിർമ്മിക്കുക
4. [ടൂളുകൾ](04-tools/README.md) - ബാഹ്യ ടൂളുകളും ലളിതമായ അസിസ്റ്റന്റുകളും സംയോജിപ്പിക്കുക
5. [MCP (മോഡൽ കോൺടെക്സ്റ്റ് പ്രോട്ടോക്കോൾ)](05-mcp/README.md) - മോഡൽ കോൺടെക്സ്റ്റ് പ്രോട്ടോക്കോളിൽ പ്രവർത്തിക്കുക (MCP) കൂടാതെ ഏജന്റിക് മൊഡ്യൂളുകളും

### വീഡിയോ വിശദീകരണങ്ങൾ

ഓരോ മൊഡ്യൂളിനും അനുബന്ധമായി ഒരു തത്സമയ സെഷനുണ്ട്; അതിൽ ആശയങ്ങളും കോഡും ഘട്ടംഘട്ടമായി പരിശോധിക്കുന്നു.

| മൊഡ്യൂൾ | വീഡിയോ |
|--------|-------|
| 01 - ആമുഖം | [LangChain4j ഉപയോഗിച്ച് തുടങ്ങാം](https://www.youtube.com/live/nl_troDm8rQ) |
| 02 - പ്രോംപ്റ്റ് എഞ്ചിനീയറിംഗ് | [LangChain4j ഉപയോഗിച്ചുള്ള പ്രോംപ്റ്റ് എഞ്ചിനീയറിംഗ്](https://www.youtube.com/live/PJ6aBaE6bog) |
| 03 - RAG | [LangChain4j ഉപയോഗിച്ചുള്ള RAG](https://www.youtube.com/watch?v=_olq75ZH_eY) |
| 04 - ടൂളുകൾ, 05 - MCP | [ടൂളുകളും MCP-യും ഉപയോഗിച്ചുള്ള AI ഏജന്റുകൾ](https://www.youtube.com/watch?v=O_J30kZc0rw) |

---

##  പഠനപാത

**LangChain4j-യിൽ പുതുമുഖമാണോ?** നിർവചനങ്ങൾക്കായി [പദാവലി](docs/GLOSSARY.md) പ്രധാന പദങ്ങളുടെയും ആശയങ്ങളുടെയും നിർവചനങ്ങൾ ഇവിടെ കാണുക.

> **ദ്രുതാരംഭം**

1. ഈ റിപ്പോസിറ്ററി നിങ്ങളുടെ GitHub അക്കൗണ്ടിലേക്ക് ഫോർക്ക് ചെയ്യുക
2. ക്ലിക്ക് ചെയ്യുക **Code** → **Codespaces** ടാബ് → **...** → **ഓപ്ഷനുകളോടെ പുതിയത്...**
3. സ്ഥിരസ്ഥിതികൾ ഉപയോഗിക്കുക – ഇതിലൂടെ ഈ കോഴ്സിനായി സൃഷ്ടിച്ച Development container തിരഞ്ഞെടുക്കപ്പെടും
4. ക്ലിക്ക് ചെയ്യുക **കോഡ്സ്പേസ് സൃഷ്ടിക്കുക**
5. പരിസരം തയ്യാറാകാൻ 5-10 മിനിറ്റ് കാത്തിരിക്കുക
6. നേരിട്ട് [ആമുഖം](./01-introduction/README.md) എന്നതിലേക്ക് പോയി തുടങ്ങുക!

മൊഡ്യൂളുകൾ പൂർത്തിയാക്കിയ ശേഷം, [ടെസ്റ്റിംഗ് ഗൈഡ്](docs/TESTING.md) പരിശോധിച്ച് LangChain4j ടെസ്റ്റിംഗ് ആശയങ്ങൾ പ്രയോഗത്തിൽ കാണുക.

> **കുറിപ്പ്:** ഈ പരിശീലനത്തിൽ Azure OpenAI ഉപയോഗിക്കുന്നു. നിങ്ങൾക്ക് അക്കൗണ്ട് ഇല്ലെങ്കിൽ, [സൗജന്യ Azure അക്കൗണ്ട്](https://aka.ms/azure-free-account) ഉപയോഗിച്ച് തുടങ്ങുക.


## GitHub Copilot ഉപയോഗിച്ച് പഠിക്കുക

കോഡിംഗ് വേഗത്തിൽ തുടങ്ങാൻ, ഈ പ്രോജക്റ്റ് GitHub Codespace-ലോ നൽകിയിരിക്കുന്ന devcontainer ഉള്ള നിങ്ങളുടെ പ്രാദേശിക IDE-യിലോ തുറക്കുക. ഈ കോഴ്സിൽ ഉപയോഗിക്കുന്ന devcontainer, AI സഹകരണ പ്രോഗ്രാമിംഗിനായി GitHub Copilot മുൻകൂട്ടി ക്രമീകരിച്ചിരിക്കുന്നു.

നിങ്ങളുടെ അറിവ് ആഴത്തിലാക്കാൻ GitHub Copilot-നോട് ചോദിക്കാവുന്ന നിർദ്ദേശിത ചോദ്യങ്ങൾ ഓരോ കോഡ് ഉദാഹരണത്തിലും ഉൾപ്പെടുത്തിയിട്ടുണ്ട്. 💡/🤖 പ്രോംപ്റ്റുകൾ ഇവിടെ നോക്കുക:

- **Java ഫയലുകളുടെ തലക്കെട്ടുകൾ** - ഓരോ ഉദാഹരണത്തിനും പ്രത്യേകമായ ചോദ്യങ്ങൾ
- **മൊഡ്യൂൾ README-കൾ** - കോഡ് ഉദാഹരണങ്ങൾക്ക് ശേഷമുള്ള പര്യവേക്ഷണ പ്രോംപ്റ്റുകൾ

**ഉപയോഗിക്കുന്ന വിധം:** ഏതെങ്കിലും കോഡ് ഫയൽ തുറന്ന് നിർദ്ദേശിച്ച ചോദ്യങ്ങൾ Copilot-നോട് ചോദിക്കുക. കോഡ്ബേസിന്റെ പൂർണ്ണ പശ്ചാത്തലം അതിനുണ്ട്; അതിനാൽ വിശദീകരിക്കാനും വികസിപ്പിക്കാനും പകരം മാർഗങ്ങൾ നിർദ്ദേശിക്കാനും കഴിയും.

കൂടുതൽ പഠിക്കണോ? പരിശോധിക്കുക [AI സഹകരണ പ്രോഗ്രാമിംഗിനുള്ള Copilot](https://aka.ms/GitHubCopilotAI).


## കൂടുതൽ വിഭവങ്ങൾ

<!-- CO-OP TRANSLATOR OTHER COURSES START -->
### LangChain
[![തുടക്കക്കാർക്കായി LangChain4j](https://img.shields.io/badge/LangChain4j%20for%20Beginners-22C55E?style=for-the-badge&&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchain4j-for-beginners)
[![തുടക്കക്കാർക്കായി LangChain.js](https://img.shields.io/badge/LangChain.js%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchainjs-for-beginners?WT.mc_id=m365-94501-dwahlin)
[![തുടക്കക്കാർക്കായി LangChain](https://img.shields.io/badge/LangChain%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://github.com/microsoft/langchain-for-beginners?WT.mc_id=m365-94501-dwahlin)
---

### Azure / Edge / MCP / ഏജന്റുകൾ
[![തുടക്കക്കാർക്കായി AZD](https://img.shields.io/badge/AZD%20for%20Beginners-0078D4?style=for-the-badge&labelColor=E5E7EB&color=0078D4)](https://github.com/microsoft/AZD-for-beginners?WT.mc_id=academic-105485-koreyst)
[![തുടക്കക്കാർക്കായി Edge AI](https://img.shields.io/badge/Edge%20AI%20for%20Beginners-00B8E4?style=for-the-badge&labelColor=E5E7EB&color=00B8E4)](https://github.com/microsoft/edgeai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![തുടക്കക്കാർക്കായി MCP](https://img.shields.io/badge/MCP%20for%20Beginners-009688?style=for-the-badge&labelColor=E5E7EB&color=009688)](https://github.com/microsoft/mcp-for-beginners?WT.mc_id=academic-105485-koreyst)
[![തുടക്കക്കാർക്കായി AI ഏജന്റുകൾ](https://img.shields.io/badge/AI%20Agents%20for%20Beginners-00C49A?style=for-the-badge&labelColor=E5E7EB&color=00C49A)](https://github.com/microsoft/ai-agents-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### ജനറേറ്റീവ് AI പരമ്പര
[![തുടക്കക്കാർക്കായി ജനറേറ്റീവ് AI](https://img.shields.io/badge/Generative%20AI%20for%20Beginners-8B5CF6?style=for-the-badge&labelColor=E5E7EB&color=8B5CF6)](https://github.com/microsoft/generative-ai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![ജനറേറ്റീവ് AI (.NET)](https://img.shields.io/badge/Generative%20AI%20(.NET)-9333EA?style=for-the-badge&labelColor=E5E7EB&color=9333EA)](https://github.com/microsoft/Generative-AI-for-beginners-dotnet?WT.mc_id=academic-105485-koreyst)
[![ജനറേറ്റീവ് AI (Java)](https://img.shields.io/badge/Generative%20AI%20(Java)-C084FC?style=for-the-badge&labelColor=E5E7EB&color=C084FC)](https://github.com/microsoft/generative-ai-for-beginners-java?WT.mc_id=academic-105485-koreyst)
[![ജനറേറ്റീവ് AI (JavaScript)](https://img.shields.io/badge/Generative%20AI%20(JavaScript)-E879F9?style=for-the-badge&labelColor=E5E7EB&color=E879F9)](https://github.com/microsoft/generative-ai-with-javascript?WT.mc_id=academic-105485-koreyst)

---
 
### അടിസ്ഥാന പഠനം
[![തുടക്കക്കാർക്കായി ML](https://img.shields.io/badge/ML%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=22C55E)](https://aka.ms/ml-beginners?WT.mc_id=academic-105485-koreyst)
[![തുടക്കക്കാർക്കായി ഡാറ്റാ സയൻസ്](https://img.shields.io/badge/Data%20Science%20for%20Beginners-84CC16?style=for-the-badge&labelColor=E5E7EB&color=84CC16)](https://aka.ms/datascience-beginners?WT.mc_id=academic-105485-koreyst)
[![തുടക്കക്കാർക്കായി AI](https://img.shields.io/badge/AI%20for%20Beginners-A3E635?style=for-the-badge&labelColor=E5E7EB&color=A3E635)](https://aka.ms/ai-beginners?WT.mc_id=academic-105485-koreyst)
[![തുടക്കക്കാർക്കായി സൈബർ സുരക്ഷ](https://img.shields.io/badge/Cybersecurity%20for%20Beginners-F97316?style=for-the-badge&labelColor=E5E7EB&color=F97316)](https://github.com/microsoft/Security-101?WT.mc_id=academic-96948-sayoung)
[![തുടക്കക്കാർക്കായി വെബ് വികസനം](https://img.shields.io/badge/Web%20Dev%20for%20Beginners-EC4899?style=for-the-badge&labelColor=E5E7EB&color=EC4899)](https://aka.ms/webdev-beginners?WT.mc_id=academic-105485-koreyst)
[![തുടക്കക്കാർക്കായി IoT](https://img.shields.io/badge/IoT%20for%20Beginners-14B8A6?style=for-the-badge&labelColor=E5E7EB&color=14B8A6)](https://aka.ms/iot-beginners?WT.mc_id=academic-105485-koreyst)
[![തുടക്കക്കാർക്കായി XR വികസനം](https://img.shields.io/badge/XR%20Development%20for%20Beginners-38BDF8?style=for-the-badge&labelColor=E5E7EB&color=38BDF8)](https://github.com/microsoft/xr-development-for-beginners?WT.mc_id=academic-105485-koreyst)

---
 
### Copilot പരമ്പര
[![AI സഹകരണ പ്രോഗ്രാമിംഗിനുള്ള Copilot](https://img.shields.io/badge/Copilot%20for%20AI%20Paired%20Programming-FACC15?style=for-the-badge&labelColor=E5E7EB&color=FACC15)](https://aka.ms/GitHubCopilotAI?WT.mc_id=academic-105485-koreyst)
[![C-ക്കായുള്ള Copilot#/.NET](https://img.shields.io/badge/Copilot%20for%20C%23/.NET-FBBF24?style=for-the-badge&labelColor=E5E7EB&color=FBBF24)](https://github.com/microsoft/mastering-github-copilot-for-dotnet-csharp-developers?WT.mc_id=academic-105485-koreyst)
[![Copilot സാഹസികയാത്ര](https://img.shields.io/badge/Copilot%20Adventure-FDE68A?style=for-the-badge&labelColor=E5E7EB&color=FDE68A)](https://github.com/microsoft/CopilotAdventures?WT.mc_id=academic-105485-koreyst)
<!-- CO-OP TRANSLATOR OTHER COURSES END -->

## സഹായം നേടുക

AI ആപ്പുകൾ നിർമ്മിക്കുമ്പോൾ തടസ്സപ്പെടുകയോ എന്തെങ്കിലും ചോദ്യങ്ങളുണ്ടാകുകയോ ചെയ്താൽ, ഇവിടെ ചേരുക:

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Microsoft_Foundry_Community_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

ഉൽപ്പന്നത്തെക്കുറിച്ചുള്ള അഭിപ്രായങ്ങളോ നിർമ്മാണത്തിനിടെ പിശകുകളോ ഉണ്ടെങ്കിൽ, ഇവിടെ സന്ദർശിക്കുക:

[![Microsoft Foundry Developer Forum](https://img.shields.io/badge/GitHub-Microsoft_Foundry_Developer_Forum-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

## ലൈസൻസ്

MIT ലൈസൻസ് - വിശദാംശങ്ങൾക്ക് [LICENSE](../../LICENSE) ഫയൽ കാണുക.

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**അറിയിപ്പ്**:
ഈ രേഖ AI പരിഭാഷാ സേവനം [Co-op Translator](https://github.com/Azure/co-op-translator) ഉപയോഗിച്ച് പരിഭാഷപ്പെടുത്തിയതാണ്. ഞങ്ങൾ കൃത്യതയ്ക്കായി ശ്രമിക്കുന്നുവെങ്കിലും, ഓട്ടോമേറ്റഡ് പരിഭാഷകളിൽ പിഴവുകൾ അല്ലെങ്കിൽ തെറ്റായ വിവരങ്ങൾ ഉണ്ടാകാൻ സാധ്യതയുണ്ട്. അതിന്റെ സ്വാഭാവിക ഭാഷയിലുള്ള അസൽ രേഖയാണ് പ്രാമാണികമായ ഉറവിടമായി പരിഗണിക്കേണ്ടത്. നിർണായകമായ വിവരങ്ങൾക്ക്, പ്രൊഫഷണൽ മനുഷ്യ പരിഭാഷ ശുപാർശ ചെയ്യുന്നു. ഈ പരിഭാഷ ഉപയോഗിച്ച് ഉണ്ടാകുന്ന തെറ്റിദ്ധാരണകൾ അല്ലെങ്കിൽ തെറ്റായ വ്യാഖ്യാനങ്ങൾക്കായി ഞങ്ങൾ ഉത്തരവാദികളല്ല.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->