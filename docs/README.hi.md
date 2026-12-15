# OhMyUnityMCP

[中文](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/README.md) · [English](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.en.md) · [日本語](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ja.md) · [Español](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.es.md) · [فارسی](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.fa.md) · **हिन्दी** · [العربية](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ar.md)

Unity Editor में अपने AI सहायक से सीन की जाँच करवाएँ, प्रीफ़ैब के टूटे संदर्भ खोजें और EditMode टेस्ट चलाएँ।

`[AiTool]` से अपने प्रोजेक्ट के C# मेथड को टूल बनाएँ। इस रिपॉज़िटरी में Unity प्लगइन और CLI हैं। लोकल कनेक्शन साझा [GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server) इस्तेमाल करता है।

यह [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) का फ़ोर्क है जिसे हम Unity 2021.3 के लिए बनाए रखते हैं। पैकेज ID `com.ivanmurzak.unity.mcp` ही है। 2021.3 में मटीरियल वेरिएंट और प्रीफ़ैब से हटाए गए चाइल्ड की जानकारी उपलब्ध नहीं है।

## जल्दी शुरू करें

Git इंस्टॉल करें और प्रोजेक्ट पाथ में स्पेस न रखें। **Window → Package Manager → + → Add package from git URL** में यह URL पेस्ट करें।

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#codex/unity-2021.3-compatibility
```

लोकल कॉपी के लिए **Add package from disk** में यह फ़ाइल चुनें: `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

**Window → AI Game Dev** में लोकल सर्वर के लिए **Custom** या क्लाउड के लिए **Cloud → Authorize** चुनें। अपने क्लाइंट के लिए **Configure** दबाएँ।

> जाँचें: “बिना कोई बदलाव किए सक्रिय सीन के रूट ऑब्जेक्ट दिखाओ।”

## उपयोग

**अपने एजेंट से बात करें।** जो नतीजा चाहिए उसका वर्णन करें; जितना सटीक, उतना बेहतर।

```text
मेरे सीन की हायरार्की समझाओ
धातु जैसा सुनहरा मटीरियल बनाओ और उसे एक नए स्फ़ीयर पर लगाओ
Rigidbody के बिना हर दुश्मन प्रीफ़ैब ढूँढो और उसमें एक जोड़ो
```

**आपका एजेंट क्या कर सकता है** (डिफ़ॉल्ट रूप से दिखने वाले टूल):

| क्षमता | टूल | उदाहरण प्रॉम्प्ट |
| --- | --- | --- |
| सीन और GameObject | `rql-query`, `rql-mutate` | *"खुले सीन में हर निष्क्रिय GameObject की सूची दो"* |
| एसेट और प्रीफ़ैब | `rql-query`, `rql-mutate` | *"एक लाल मटीरियल बनाओ और उसे सभी क्यूब पर लगाओ"* |
| कंसोल और Editor की स्थिति | `rql-query` | *"कंसोल में कौन-सी एरर हैं?"* |
| Editor में C# | `csharp-exec` | *"ऐसा C# चलाओ जो टेरेन पर रैंडम जगहों पर 100 पेड़ रखे"* |
| टेस्ट | `tests-run` | *"EditMode टेस्ट चलाओ और जो फ़ेल हों उन्हें ठीक करो"* |
| स्क्रीनशॉट | `screenshot-isolated` | *"मुझे Player मॉडल सामने से दिखाओ"* |
| पैकेज और Asset Store | `package-*`, `assetstore-*` | *"Cinemachine इंस्टॉल करो"* |
| टूल की सूची | `unity-tool-list` | *"तुम यहाँ कौन-से टूल इस्तेमाल कर सकते हो?"* |

आपको RQL सीखने की ज़रूरत नहीं: एजेंट उसे खुद लिखता है और जिस भी सोर्स, टाइप और कॉल की उसे ज़रूरत हो, उसके लिए `rql-schema` से पूछता है। Unity एडिटर में मापा गया: वही टास्क हर एक्शन के लिए एक टूल वाले टूल की तुलना में लगभग 5× कम प्रॉम्प्ट टोकन और कम टूल कॉल में पूरे हुए, और सफलता दर वही रही ([बेंचमार्क](benchmark.hi.md))। एक सैंडबॉक्स गेम वर्ल्ड पर, RQL के साथ एजेंट को प्रति टास्क लगभग 2–3 टूल कॉल और 7–8k टोकन लगते हैं और सफलता 100% रहती है, जबकि साधारण रिफ़्लेक्शन टूल के साथ 30–37 कॉल और 125–170k टोकन लगते हैं और सफलता 67–91% रहती है ([नतीजे](https://github.com/IvanMurzak/RQL/blob/main/RESULTS.md#33-rql-vs-conventional-reflection-tools))। और टूल इंस्टॉल हैं पर जब तक आप उन्हें न दिखाएँ, छिपे रहते हैं। पूरी सूची: **[डिफ़ॉल्ट MCP टूल](default-mcp-tools.hi.md)** या [ai-game.dev/docs/tools](https://ai-game.dev/docs/tools)।

**टर्मिनल से** (कोई एडिटर न चल रहा हो तो एक हेडलेस एडिटर शुरू करता है):

```bash
unity-mcp-cli rql 'objects | where name starts-with "Tree" | count'
unity-mcp-cli compile ./MyGame
unity-mcp-cli test ./MyGame --mode PlayMode
```

**आपका अपना टूल।** `[AiToolType]` वाली एक क्लास और `[AiTool]` वाला एक मेथड काफ़ी है:

```csharp
[AiToolType]
public class Tool_Score
{
    [AiTool("score-reset", Title = "Reset the score")]
    [Description("Sets the player's score to zero.")]
    public string Reset()
    {
        return MainThread.Instance.Run(() =>
        {
            ScoreManager.Instance.Score = 0;
            return "[Success] Score reset.";
        });
    }
}
```

केवल Editor वाले टूल `Editor` फ़ोल्डर में रखें; बाकी जगह उन्हें `#if UNITY_EDITOR || UNITY_MCP_RUNTIME ... #endif` में लपेटें, क्योंकि प्लेयर बिल्ड में डिफ़ॉल्ट रूप से OhMyUnityMCP नहीं होता। प्रॉम्प्ट, रनटाइम (गेम के अंदर) टूल और पूरा उदाहरण: **[कस्टम टूल और रनटाइम](custom-tools.hi.md)**।

## क्लाइंट सेटअप

AI Game Dev विंडो का **Configure** बटन, या `unity-mcp-cli setup-mcp <agent> ./MyUnityProject`, ये फ़ाइलें आपके लिए लिख देता है (डिफ़ॉल्ट रूप से Cloud, `--transport stdio` के साथ लोकल)। लोकल सर्वर के लिए हाथ से: प्लगइन को **Custom** पर सेट करें, विंडो से `<port>` लें, और अपने प्लेटफ़ॉर्म की बाइनरी `<project>/Library/mcp-server/<rid>/` से इस्तेमाल करें (`win-x64/gamedev-mcp-server.exe`, `osx-arm64/gamedev-mcp-server`, `linux-x64/gamedev-mcp-server`, …)।

<details>
<summary><b>Claude Code</b> — प्रोजेक्ट रूट में <code>.mcp.json</code></summary>

```json
{
  "mcpServers": {
    "ai-game-developer": {
      "command": "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe",
      "args": ["port=<port>", "client-transport=stdio"]
    }
  }
}
```

</details>

<details>
<summary><b>Cursor</b> — <code>.cursor/mcp.json</code></summary>

```json
{
  "mcpServers": {
    "ai-game-developer": {
      "type": "stdio",
      "command": "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe",
      "args": ["port=<port>", "client-transport=stdio"]
    }
  }
}
```

</details>

<details>
<summary><b>Codex</b> — <code>.codex/config.toml</code></summary>

```toml
[mcp_servers.ai-game-developer]
enabled = true
command = "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe"
args = ["port=<port>", "client-transport=stdio"]
tool_timeout_sec = 300
```

</details>

दूसरे एजेंट और मैनुअल सेटअप: [इंस्टॉलेशन गाइड](installation.hi.md)।

## सुरक्षा और गोपनीयता

**सबसे निजी सेटअप:** कनेक्शन **Custom** (`127.0.0.1` पर लोकल सर्वर, अकाउंट नहीं, प्रोजेक्ट का डेटा आपकी मशीन पर ही रहता है), साथ में **Window ▸ AI Game Dev** में **Authorization Token** को `token` पर सेट करें, फिर **Configure** दोबारा दबाएँ ताकि आपका एजेंट सीक्रेट भेजे।

✅ **प्लगइन कोई पोर्ट नहीं खोलता** — यह MCP सर्वर से बाहर की ओर कनेक्ट होता है।\
✅ **लूपबैक पर लोकल सर्वर** — `gamedev-mcp-server` `127.0.0.1` पर बाइंड होता है, जब तक आप होस्टिंग के लिए `MCP_BIND` सेट न करें।\
✅ **Origin जाँच** — जिन ब्राउज़र अनुरोधों का `Origin` अनुमत नहीं है, वे हर auth मोड में अस्वीकार (403) होते हैं।\
✅ **Auth मोड** — `none` (लोकल डिफ़ॉल्ट), `token` (एक साझा सीक्रेट जिसे एजेंट और प्लगइन दोनों को भेजना होगा), `oauth` (ai-game.dev अकाउंट)।\
✅ **Cloud रिले** — एक stateless रिले: यह आपके एजेंट और Editor के बीच टूल कॉल पहुँचाता है, उनकी सामग्री की जाँच या संग्रह किए बिना, और बातचीत, सोर्स कोड, प्रोजेक्ट फ़ाइलें, एसेट या सीन डेटा एकत्र नहीं करता। यह MCP इवेंट मेटाडेटा (इवेंट का प्रकार, समय, स्थिति, सेशन पहचानकर्ता, टूल, प्रॉम्प्ट या रिसोर्स का नाम, त्रुटि विवरण) दर्ज करता है, जिसका उपयोग 90 दिनों की रोलिंग अवधि के भीतर होता है ([गोपनीयता नीति](https://ai-game.dev/legal/privacy))।\
⚠️ **सुरक्षित नहीं** — `none` मोड में आपकी मशीन की कोई भी प्रोसेस जो पोर्ट तक पहुँचती है, टूल कॉल कर सकती है, और टूल Editor के अधिकारों के साथ चलते हैं (`csharp-exec` C# चलाता है)। साझा मशीनों पर `token` मोड इस्तेमाल करें।

सर्वर विकल्प और Docker: [MCP सर्वर और कनेक्शन](mcp-server.hi.md)।

## एक्सटेंशन

एक्सटेंशन वैकल्पिक UPM पैकेज हैं जो Unity की खास सुविधाओं के लिए टूल जोड़ते हैं।

```bash
unity-mcp-cli install-extension com.ivanmurzak.unity.mcp.cinemachine ./MyUnityProject
```

| एक्सटेंशन | क्या जोड़ता है | ज़रूरत |
| --- | --- | --- |
| [Animation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Animation/README.md) | AnimationClip और AnimatorController |  |
| [Cinemachine](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Cinemachine/README.md) | वर्चुअल कैमरा, टारगेट और कैमरा पाइपलाइन | `com.unity.cinemachine` 3.1.6+ |
| [InputSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/InputSystem/README.md) | इनपुट एक्शन एसेट, मैप, एक्शन और बाइंडिंग | `com.unity.inputsystem` 1.8.2+ |
| [Navigation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Navigation/README.md) | NavMesh सरफ़ेस, बेकिंग, एजेंट और लिंक | `com.unity.ai.navigation` 1.1.7+ |
| [ParticleSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ParticleSystem/README.md) | ParticleSystem का एमिशन, शेप, कर्व और ग्रेडिएंट |  |
| [ProBuilder](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ProBuilder/README.md) | एडिट करने योग्य मेश: शेप, एक्सट्रूड, बेवल, मटीरियल | `com.unity.probuilder` 5.2.4+ |
| [Splines](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Splines/README.md) | स्प्लाइन कंटेनर, नॉट और टैंजेंट | `com.unity.splines` 2.8.4+ |
| [Terrain](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Terrain/README.md) | टेरेन: हाइटमैप, स्कल्प्टिंग और सैंपलिंग |  |
| [Tilemap](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Tilemap/README.md) | Grid और Tilemap: टाइल पेंट, फ़िल और पढ़ना | `com.unity.2d.tilemap.extras` 3.1.3+ |
| [Timeline](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Timeline/README.md) | Timeline एसेट, ट्रैक, क्लिप और मार्कर | `com.unity.timeline` 1.8.12+ |

ज़रूरी Unity पैकेज एक्सटेंशन के साथ इंस्टॉल हो जाते हैं। आप AI Game Dev विंडो के **Extensions** सेक्शन से भी एक्सटेंशन इंस्टॉल कर सकते हैं।

## दस्तावेज़

| पेज | इसमें क्या है |
| --- | --- |
| [इंस्टॉलेशन गाइड](installation.hi.md) | इंस्टॉल के विकल्प, एजेंट जोड़ना, मैनुअल MCP कॉन्फ़िग, टीम सेटिंग्स, अनइंस्टॉल |
| [बेंचमार्क](benchmark.hi.md) | Unity एडिटर और सैंडबॉक्स माप: RQL टूल के साथ टोकन, टूल कॉल और सफलता |
| [डिफ़ॉल्ट MCP टूल](default-mcp-tools.hi.md) | हर बिल्ट-इन टूल, RQL सोर्स, 1.0.0 में हटाए गए टूल और उनके RQL विकल्प |
| [कस्टम टूल और रनटाइम](custom-tools.hi.md) | टूल और प्रॉम्प्ट लिखें; अपने गेम के अंदर MCP इस्तेमाल करें |
| [MCP सर्वर और कनेक्शन](mcp-server.hi.md) | Cloud और Custom मोड, प्लगइन एनवायरनमेंट वेरिएबल, लोकल सर्वर |
| [Docker डिप्लॉयमेंट](DOCKER_DEPLOYMENT.hi.md) | MCP सर्वर को कंटेनर में चलाएँ |
| [CI में बंद करें](ci-disable.hi.md) | प्लगइन को सामान्य CI टेस्ट रन से बाहर रखें |
| [CLI संदर्भ](../cli/docs/README.hi.md) | `unity-mcp-cli` के सभी कमांड और विकल्प |
| [डेवलपमेंट गाइड](dev/Development.hi.md) | योगदानकर्ताओं के लिए रिपॉज़िटरी संरचना, कोड स्टाइल, टेस्ट और CI |

## लाइसेंस

**गेम डेवलपमेंट के लिए मुफ़्त, व्यावसायिक गेम सहित।** प्लगइन [Apache-2.0](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/LICENSE) के तहत है। यह [RQL](https://github.com/IvanMurzak/RQL) और [Code-Exec](https://github.com/IvanMurzak/Code-Exec) का उपयोग करता है, जो PolyForm Shield 1.0.0 के तहत लाइसेंस हैं: यह लाइसेंस केवल उन कंपनियों पर रोक लगाता है जो गेम डेवलपमेंट के लिए प्रतिस्पर्धी AI टूल बनाती हैं। गेम डेवलपर सब कुछ स्वतंत्र रूप से इस्तेमाल कर सकते हैं।
