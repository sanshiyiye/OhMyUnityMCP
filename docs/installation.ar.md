<div dir="rtl">

[English](installation.md) | [中文](installation.zh-CN.md) | [日本語](installation.ja.md) | [Español](installation.es.md) | [فارسی](installation.fa.md) | [हिन्दी](installation.hi.md) | <b>العربية</b>

# دليل التثبيت

نحافظ على هذا الفرع من Unity-MCP (Ivan Murzak) لدعم Unity 2021.3 مع إبقاء معرّف الحزمة `com.ivanmurzak.unity.mcp`. لا يتيح هذا الإصدار معلومات متغيرات المواد أو العناصر الفرعية المحذوفة من Prefab.

## المتطلبات

- **OhMyUnityMCP: Unity 2021.3+**
- مسار مشروع **بدون مسافات**. تسجّل الإضافة خطأً عند بدء التشغيل إذا احتوى المسار على مسافة.
  - ‏✅ `C:/MyProjects/MyProject`
  - ‏❌ `C:/My Projects/MyProject`
- لواجهة سطر الأوامر (CLI): [Node.js](https://nodejs.org/) 22.14 أو أحدث.

## 1. تثبيت الإضافة

### OhMyUnityMCP

ثبّت Git واستخدم مسار مشروع بلا مسافات، ثم الصق الرابط التالي في **Window → Package Manager → + → Add package from git URL**.

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#main
```

للنسخة المحلية، اختر **Add package from disk** وحدّد الملف: `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

استخدم عنوان Git هذا أو المصدر المحلي لتثبيت OhMyUnityMCP. يثبّت OpenUPM وعميل npm نسخة Unity-MCP الأصلية افتراضيًا.

## 2. اختر وكيل ذكاء اصطناعي

تحتاج إلى وكيل واحد؛ فهو نافذة المحادثة التي تعمل فيها. يجب أن يدعم Skills أو أدوات MCP التي تتحدّث أثناء تشغيله. يُوصى بـ Claude Code. تكتب نافذة AI Game Developer والأمر `unity-mcp-cli setup-mcp` الإعداد نيابةً عنك لكلٍّ من Claude Code وClaude Desktop وCodex وCursor وGemini وGitHub Copilot (CLI وVS Code وVisual Studio) وAntigravity وCline وOpen Code وRider (Junie) وUnity AI وغيرها؛ ويطبع الأمر `unity-mcp-cli setup-mcp --list` القائمة الكاملة. ويعمل أي عميل MCP آخر بإعداد JSON المعروض في النافذة.

## 3. اربط الوكيل

### تلقائيًا

1. افتح المشروع في Unity.
2. افتح **Window ▸ AI Game Dev**.
3. انقر **Auto-generate** لإنشاء Skills (موصى به)، أو **Configure** لإعداد MCP لوكيلك.

</div>

![AI Game Developer window](img/ai-connector-window.gif)

<div dir="rtl">

الأمر نفسه من الطرفية:

</div>

```bash
unity-mcp-cli setup-skills claude-code ./MyUnityProject
unity-mcp-cli setup-mcp claude-code ./MyUnityProject             # http (default)
unity-mcp-cli setup-mcp cursor ./MyUnityProject --transport stdio
```

<div dir="rtl">

### يدويًا

إذا لم يكن وكيلك في القائمة، فانسخ JSON المعروض في نافذة AI Game Developer إلى إعداد MCP الخاص به.

للوكيل الذي يضيف الخوادم من سطر أوامره الخاص، أنشئ `<command>` الذي يشغّل الخادم المحلي (وضع Custom). استبدل `<unityProjectPath>` بالمسار الكامل للمشروع و`<port>` بالمنفذ الظاهر في نافذة AI Game Developer:

</div>

| المنصة | `<command>` |
| --- | --- |
| Windows x64 | `"<unityProjectPath>/Library/mcp-server/win-x64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows x86 | `"<unityProjectPath>/Library/mcp-server/win-x86/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows arm64 | `"<unityProjectPath>/Library/mcp-server/win-arm64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| macOS Apple Silicon | `"<unityProjectPath>/Library/mcp-server/osx-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| macOS Intel | `"<unityProjectPath>/Library/mcp-server/osx-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux x64 | `"<unityProjectPath>/Library/mcp-server/linux-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux arm64 | `"<unityProjectPath>/Library/mcp-server/linux-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |

<div dir="rtl">

ثم أضفه:

</div>

```bash
claude mcp add ai-game-developer <command>    # Claude Code
gemini mcp add ai-game-developer <command>    # Gemini CLI
```

<div dir="rtl">

‏GitHub Copilot CLI: شغّل `copilot`، ثم `/mcp add` باسم الخادم `ai-game-developer` والنوع `local` و`<command>` أعلاه.

> في VS Code مع Copilot، تأكد من تفعيل وضع **Agent**.

## إعدادات الفريق: إشعارات التحديث

حدّث تثبيت Git من فرع `main` في هذا المستودع عبر **Tools ▸ AI Game Developer ▸ Updates ▸ Update OhMyUnityMCP**. إذا ثبّتّ مراجعة Git محددة، فأعد إضافة رابطها في Package Manager. وللتثبيت المحلي، حدّث نسخة المستودع المحلية. إذا حلّت نسخة OpenUPM مكان الإضافة، فأعد إضافة رابط Git في الخطوة 1.

يعرض التثبيت المباشر من OpenUPM نافذة تحديث منبثقة عند بدء تشغيل المحرر إذا توفّر إصدار أحدث على OpenUPM. الخيار *"Do not show again"* إعداد خاص بكل مستخدم. لإيقاف النافذة المنبثقة **للفريق بأكمله**، افتح **Edit ▸ Project Settings ▸ AI Game Developer** وفعّل *"Disable update notifications for the entire team"*. يُحفظ الإعداد في `ProjectSettings/AI-Game-Developer-UpdateSettings.asset`؛ أضف هذا الملف إلى المستودع (commit). ويوجد المفتاح نفسه في **Tools ▸ AI Game Developer ▸ Updates ▸ Disable Update Notifications (Team)**.

## إلغاء التثبيت

1. افتح **Window ▸ Package Manager**، واختر **AI Game Developer — MCP**، وانقر **Remove** (أو شغّل `unity-mcp-cli remove-plugin ./MyUnityProject`).
2. أغلق Unity، ثم احذف المجلد `Assets/Plugins/NuGet` وملفه `Assets/Plugins/NuGet.meta`.

## التالي

- [أدوات MCP الافتراضية](default-mcp-tools.ar.md)
- [الأدوات المخصصة ووقت التشغيل](custom-tools.ar.md)
- [خادم MCP والاتصال](mcp-server.ar.md)
</div>
