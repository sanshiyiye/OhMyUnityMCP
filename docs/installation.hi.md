[English](installation.md) | [中文](installation.zh-CN.md) | [日本語](installation.ja.md) | [Español](installation.es.md) | [فارسی](installation.fa.md) | <b>हिन्दी</b> | [العربية](installation.ar.md)

# इंस्टॉलेशन गाइड

यह Unity-MCP (Ivan Murzak) का फ़ोर्क है जिसे हम Unity 2021.3 के लिए बनाए रखते हैं। पैकेज ID `com.ivanmurzak.unity.mcp` ही है। 2021.3 में मटीरियल वेरिएंट और प्रीफ़ैब से हटाए गए चाइल्ड की जानकारी उपलब्ध नहीं है।

## आवश्यकताएँ

- **OhMyUnityMCP: Unity 2021.3+**
- एक प्रोजेक्ट पाथ **जिसमें स्पेस न हों**। पाथ में स्पेस होने पर प्लगइन स्टार्टअप पर एक एरर लॉग करता है।
  - ✅ `C:/MyProjects/MyProject`
  - ❌ `C:/My Projects/MyProject`
- CLI के लिए: [Node.js](https://nodejs.org/) 22.14 या उससे नया।

## 1. प्लगइन इंस्टॉल करें

### OhMyUnityMCP

Git इंस्टॉल करें और प्रोजेक्ट पाथ में स्पेस न रखें। **Window → Package Manager → + → Add package from git URL** में यह URL पेस्ट करें।

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#main
```

लोकल कॉपी के लिए **Add package from disk** में यह फ़ाइल चुनें: `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

OhMyUnityMCP को इस Git URL या लोकल स्रोत से इंस्टॉल करें। OpenUPM और npm वाला CLI डिफ़ॉल्ट रूप से मूल Unity-MCP इंस्टॉल करते हैं।

## 2. एक AI एजेंट चुनें

आपको एक एजेंट चाहिए; यही वह चैट विंडो है जिसमें आप काम करते हैं। उसे Skills या ऐसे MCP टूल्स का समर्थन करना चाहिए जो उसके चलते समय अपडेट होते हैं। Claude Code की सिफ़ारिश की जाती है। AI Game Developer विंडो और `unity-mcp-cli setup-mcp` आपके लिए Claude Code, Claude Desktop, Codex, Cursor, Gemini, GitHub Copilot (CLI, VS Code, Visual Studio), Antigravity, Cline, Open Code, Rider (Junie), Unity AI और अन्य के लिए कॉन्फ़िग लिखते हैं; `unity-mcp-cli setup-mcp --list` पूरी सूची प्रिंट करता है। कोई भी अन्य MCP क्लाइंट विंडो से मिले JSON कॉन्फ़िग के साथ काम करता है।

## 3. एजेंट कनेक्ट करें

### स्वचालित

1. Unity में प्रोजेक्ट खोलें।
2. **Window ▸ AI Game Dev** खोलें।
3. **Auto-generate** Skills (अनुशंसित) पर क्लिक करें, या अपने एजेंट के लिए MCP को **Configure** करें।

![AI Game Developer window](img/ai-connector-window.gif)

टर्मिनल से यही काम:

```bash
unity-mcp-cli setup-skills claude-code ./MyUnityProject
unity-mcp-cli setup-mcp claude-code ./MyUnityProject             # http (default)
unity-mcp-cli setup-mcp cursor ./MyUnityProject --transport stdio
```

### मैनुअल

यदि आपका एजेंट सूची में नहीं है, तो AI Game Developer विंडो में दिखाया गया JSON उसके MCP कॉन्फ़िगरेशन में कॉपी करें।

जो एजेंट अपनी कमांड लाइन से सर्वर जोड़ता है, उसके लिए वह `<command>` बनाएँ जो लोकल सर्वर (Custom मोड) शुरू करती है। `<unityProjectPath>` को प्रोजेक्ट के पूरे पाथ से और `<port>` को AI Game Developer विंडो के पोर्ट से बदलें:

| प्लेटफ़ॉर्म | `<command>` |
| --- | --- |
| Windows x64 | `"<unityProjectPath>/Library/mcp-server/win-x64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows x86 | `"<unityProjectPath>/Library/mcp-server/win-x86/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows arm64 | `"<unityProjectPath>/Library/mcp-server/win-arm64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| macOS Apple Silicon | `"<unityProjectPath>/Library/mcp-server/osx-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| macOS Intel | `"<unityProjectPath>/Library/mcp-server/osx-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux x64 | `"<unityProjectPath>/Library/mcp-server/linux-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux arm64 | `"<unityProjectPath>/Library/mcp-server/linux-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |

फिर इसे जोड़ें:

```bash
claude mcp add ai-game-developer <command>    # Claude Code
gemini mcp add ai-game-developer <command>    # Gemini CLI
```

GitHub Copilot CLI: `copilot` चलाएँ, फिर सर्वर नाम `ai-game-developer`, टाइप `local` और ऊपर दी गई `<command>` के साथ `/mcp add` चलाएँ।

> VS Code में Copilot के साथ, सुनिश्चित करें कि **Agent** मोड चालू है।

### लोकल HTTP कनेक्शन की जाँच

लोकल सर्वर के लिए **Window ▸ AI Game Dev** खोलें, **Custom** और **http** चुनें और **Unity: Connected** दिखने तक प्रतीक्षा करें। MCP क्लाइंट में `http://127.0.0.1:<port>/mcp` का उपयोग करें और `<port>` की जगह उसी एडिटर के **Server URL** में दिखा पोर्ट डालें। लोकल सर्वर का **Authorization Token** `none` हो तो कनेक्शन के लिए क्रेडेंशियल की ज़रूरत नहीं होती। **Cloud** `ai-game.dev` से जुड़ता है और एडिटर लोकल रूप से चल रहा हो तब भी साइन इन करना पड़ता है।

एक से अधिक Unity एडिटर खुले हों तो क्लाइंट की URL का पोर्ट उस एडिटर से मिलाएँ जिसे आप इस्तेमाल करना चाहते हैं। क्लाइंट में कनेक्शन का नाम सिर्फ़ एक लेबल है। ये रीड-ओनली क्वेरी `rql-query` से चलाएँ और सीन का पाथ और रूट ऑब्जेक्ट लक्षित एडिटर से मिलाएँ।

```text
scenes | select name path rootCount
roots | select name
```

## 4. प्लगइन अपडेट करें

अपडेट करने से पहले `Packages/manifest.json` में `com.ivanmurzak.unity.mcp` की एंट्री और `Packages/packages-lock.json` में उसका `source` देखें।

- **इस रिपॉज़िटरी के `#main` से Git इंस्टॉलेशन।** **Tools ▸ AI Game Developer ▸ Updates ▸ Update OhMyUnityMCP** चुनें या Package Manager में वही Git URL फिर से जोड़ें। URL वही रहने पर भी दोनों तरीकों से Unity Package Manager को अपडेट अनुरोध जाता है।
- **पिन किया गया Git रिविज़न या OpenUPM।** इस रिपॉज़िटरी की `main` शाखा पर जाने के लिए Package Manager में चरण 1 का Git URL फिर से जोड़ें। रिविज़न पिन रखने के लिए चुने गए टैग या कमिट वाला URL इस्तेमाल करें।
- **लोकल `file:` संदर्भ।** संदर्भ बनाए रखें। पक्का करें कि यह OhMyUnityMCP के लोकल चेकआउट पर जाता है, उसमें कोई लोकल बदलाव नहीं हैं और शाखा `main` है। फिर `git pull --ff-only` चलाएँ। अगर लोकल बदलाव हैं या शाखाएँ अलग हो गई हैं, तो अपडेट से पहले अंतर देखें।

Git इंस्टॉलेशन में लॉक फ़ाइल की एंट्री का `hash` देखें। लोकल इंस्टॉलेशन में चेकआउट के अंदर `git rev-parse HEAD` चलाएँ। Unity की कंपाइलेशन पूरी होने पर देखें कि **Update OhMyUnityMCP** मेनू विकल्प मौजूद है, फिर ऊपर की रीड-ओनली जाँच दोहराएँ।

## टीम सेटिंग्स: अपडेट सूचनाएँ

सीधे OpenUPM से इंस्टॉल किए गए प्लगइन का नया वर्ज़न उपलब्ध होने पर, वह Editor स्टार्टअप पर एक अपडेट पॉपअप दिखाता है। *"Do not show again"* एक प्रति-उपयोगकर्ता सेटिंग है। **पूरी टीम** के लिए पॉपअप बंद करने हेतु **Edit ▸ Project Settings ▸ AI Game Developer** खोलें और *"Disable update notifications for the entire team"* चालू करें। यह सेटिंग `ProjectSettings/AI-Game-Developer-UpdateSettings.asset` में सहेजी जाती है; उस फ़ाइल को कमिट करें। यही टॉगल **Tools ▸ AI Game Developer ▸ Updates ▸ Disable Update Notifications (Team)** में भी है।

## अनइंस्टॉल करें

1. **Window ▸ Package Manager** खोलें, **AI Game Developer — MCP** चुनें, और **Remove** पर क्लिक करें (या `unity-mcp-cli remove-plugin ./MyUnityProject` चलाएँ)।
2. Unity बंद करें, फिर `Assets/Plugins/NuGet` फ़ोल्डर और उसकी `Assets/Plugins/NuGet.meta` फ़ाइल हटा दें।

## आगे

- [डिफ़ॉल्ट MCP टूल्स](default-mcp-tools.hi.md)
- [कस्टम टूल्स और रनटाइम](custom-tools.hi.md)
- [MCP सर्वर और कनेक्शन](mcp-server.hi.md)
