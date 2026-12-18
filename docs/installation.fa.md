<div dir="rtl">

[English](installation.md) | [中文](installation.zh-CN.md) | [日本語](installation.ja.md) | [Español](installation.es.md) | <b>فارسی</b> | [हिन्दी](installation.hi.md) | [العربية](installation.ar.md)

# راهنمای نصب

این انشعاب از Unity-MCP (Ivan Murzak) را برای پروژه‌های Unity 2021.3 نگهداری می‌کنیم. شناسهٔ بسته همچنان `com.ivanmurzak.unity.mcp` است. در نسخهٔ 2021.3 اطلاعات گونه‌های متریال و فرزندان حذف‌شدهٔ Prefab در دسترس نیست.

## پیش‌نیازها

- **OhMyUnityMCP: Unity 2021.3+**
- مسیر پروژه **بدون فاصله**. اگر مسیر فاصله داشته باشد، پلاگین هنگام راه‌اندازی یک خطا ثبت می‌کند.
  - ‏✅ `C:/MyProjects/MyProject`
  - ‏❌ `C:/My Projects/MyProject`
- برای CLI: [Node.js](https://nodejs.org/) نسخه 22.14 یا جدیدتر.

## 1. نصب پلاگین

### OhMyUnityMCP

Git را نصب کنید و از مسیر پروژهٔ بدون فاصله استفاده کنید. نشانی زیر را در **Window → Package Manager → + → Add package from git URL** وارد کنید.

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#main
```

برای نسخهٔ محلی، **Add package from disk** را بزنید و این فایل را انتخاب کنید: `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

برای نصب OhMyUnityMCP از این نشانی Git یا کد محلی استفاده کنید. OpenUPM و ابزار npm به‌طور پیش‌فرض Unity-MCP بالادستی را نصب می‌کنند.

## 2. انتخاب عامل هوش مصنوعی

به یک عامل نیاز دارید؛ همان پنجره چتی است که در آن کار می‌کنید. این عامل باید از Skills یا ابزارهای MCP که هنگام اجرا به‌روز می‌شوند پشتیبانی کند. Claude Code توصیه می‌شود. پنجره AI Game Developer و `unity-mcp-cli setup-mcp` پیکربندی را برای Claude Code، Claude Desktop، Codex، Cursor، Gemini، GitHub Copilot (CLI، VS Code، Visual Studio)، Antigravity، Cline، Open Code، Rider (Junie)، Unity AI و دیگران برای شما می‌نویسند؛ `unity-mcp-cli setup-mcp --list` فهرست کامل را چاپ می‌کند. هر کلاینت MCP دیگری هم با پیکربندی JSON موجود در پنجره کار می‌کند.

## 3. اتصال عامل

### خودکار

1. پروژه را در Unity باز کنید.
2. منوی **Window ▸ AI Game Dev** را باز کنید.
3. روی **Auto-generate** Skills (توصیه‌شده) یا **Configure** MCP برای عامل خود کلیک کنید.

</div>

![AI Game Developer window](img/ai-connector-window.gif)

<div dir="rtl">

همین کار از ترمینال:

</div>

```bash
unity-mcp-cli setup-skills claude-code ./MyUnityProject
unity-mcp-cli setup-mcp claude-code ./MyUnityProject             # http (default)
unity-mcp-cli setup-mcp cursor ./MyUnityProject --transport stdio
```

<div dir="rtl">

### دستی

اگر عامل شما در فهرست نیست، JSON نمایش‌داده‌شده در پنجره AI Game Developer را در پیکربندی MCP آن کپی کنید.

برای عاملی که سرورها را از خط فرمان خودش اضافه می‌کند، `<command>`ی را بسازید که سرور محلی را اجرا می‌کند (حالت Custom). `<unityProjectPath>` را با مسیر کامل پروژه و `<port>` را با پورت نمایش‌داده‌شده در پنجره AI Game Developer جایگزین کنید:

</div>

| پلتفرم | `<command>` |
| --- | --- |
| Windows x64 | `"<unityProjectPath>/Library/mcp-server/win-x64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows x86 | `"<unityProjectPath>/Library/mcp-server/win-x86/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows arm64 | `"<unityProjectPath>/Library/mcp-server/win-arm64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| macOS Apple Silicon | `"<unityProjectPath>/Library/mcp-server/osx-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| macOS Intel | `"<unityProjectPath>/Library/mcp-server/osx-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux x64 | `"<unityProjectPath>/Library/mcp-server/linux-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux arm64 | `"<unityProjectPath>/Library/mcp-server/linux-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |

<div dir="rtl">

سپس آن را اضافه کنید:

</div>

```bash
claude mcp add ai-game-developer <command>    # Claude Code
gemini mcp add ai-game-developer <command>    # Gemini CLI
```

<div dir="rtl">

‏GitHub Copilot CLI: دستور `copilot` را اجرا کنید، سپس `/mcp add` را با نام سرور `ai-game-developer`، نوع `local` و `<command>` بالا اجرا کنید.

> در VS Code همراه با Copilot، مطمئن شوید حالت **Agent** فعال است.

### بررسی اتصال HTTP محلی

برای استفاده از سرور محلی، **Window ▸ AI Game Dev** را باز کنید، **Custom** و **http** را انتخاب کنید و منتظر نمایش **Unity: Connected** بمانید. در کلاینت MCP نشانی `http://127.0.0.1:<port>/mcp` را وارد کنید و `<port>` را با درگاه نمایش‌داده‌شده در **Server URL** همان ویرایشگر جایگزین کنید. اگر **Authorization Token** سرور محلی روی `none` باشد، اتصال به اعتبارنامه نیاز ندارد. **Cloud** به `ai-game.dev` متصل می‌شود و حتی اگر ویرایشگر روی رایانهٔ خودتان اجرا شود، ورود به حساب لازم است.

اگر چند ویرایشگر Unity باز هستند، درگاه نشانی کلاینت را با درگاه ویرایشگر مورد نظر تطبیق دهید. نام اتصال در کلاینت فقط یک برچسب است. پرس‌وجوهای فقط‌خواندنی زیر را با `rql-query` اجرا کنید و مسیر صحنه و اشیای ریشه را با ویرایشگر مورد نظر تطبیق دهید.

</div>

```text
scenes | select name path rootCount
roots | select name
```

<div dir="rtl">

## 4. به‌روزرسانی پلاگین

پیش از به‌روزرسانی، ورودی `com.ivanmurzak.unity.mcp` را در `Packages/manifest.json` و مقدار `source` آن را در `Packages/packages-lock.json` بررسی کنید.

- **نصب Git از `#main` این مخزن.** گزینهٔ **Tools ▸ AI Game Developer ▸ Updates ▸ Update OhMyUnityMCP** را انتخاب کنید یا همان نشانی Git را دوباره در Package Manager اضافه کنید. هر دو روش حتی اگر نشانی یکسان باشد، درخواست به‌روزرسانی را به Unity Package Manager می‌فرستند.
- **نسخهٔ ثابت Git یا OpenUPM.** برای جابه‌جایی به شاخهٔ `main` این مخزن، نشانی Git مرحلهٔ ۱ را دوباره در Package Manager اضافه کنید. برای ثابت نگه داشتن نسخه، از نشانی حاوی برچسب یا کامیت مورد نظر استفاده کنید.
- **ارجاع محلی `file:`.** ارجاع را حفظ کنید. مطمئن شوید که به نسخهٔ محلی OhMyUnityMCP روی شاخهٔ `main` و بدون تغییرات محلی اشاره می‌کند، سپس `git pull --ff-only` را اجرا کنید. اگر تغییر محلی دارید یا شاخه‌ها از هم جدا شده‌اند، پیش از به‌روزرسانی تفاوت‌ها را بررسی کنید.

برای نصب Git، کامیت ثبت‌شده را در فیلد `hash` فایل قفل بررسی کنید. برای نصب محلی، در نسخهٔ محلی `git rev-parse HEAD` را اجرا کنید. پس از پایان کامپایل Unity، مطمئن شوید گزینهٔ **Update OhMyUnityMCP** در منو دیده می‌شود و بررسی فقط‌خواندنی بالا را تکرار کنید.

## تنظیمات تیم: اعلان‌های به‌روزرسانی

وقتی نسخهٔ جدیدتری برای بستهٔ نصب‌شده مستقیماً از OpenUPM وجود داشته باشد، افزونه هنگام راه‌اندازی ویرایشگر یک پنجره به‌روزرسانی نشان می‌دهد. گزینه *"Do not show again"* یک تنظیم مخصوص هر کاربر است. برای خاموش کردن این پنجره برای **کل تیم**، **Edit ▸ Project Settings ▸ AI Game Developer** را باز کنید و *"Disable update notifications for the entire team"* را فعال کنید. این تنظیم در `ProjectSettings/AI-Game-Developer-UpdateSettings.asset` ذخیره می‌شود؛ آن فایل را commit کنید. همین گزینه در **Tools ▸ AI Game Developer ▸ Updates ▸ Disable Update Notifications (Team)** هم وجود دارد.

## حذف نصب

1. **Window ▸ Package Manager** را باز کنید، **AI Game Developer — MCP** را انتخاب کنید و روی **Remove** کلیک کنید (یا `unity-mcp-cli remove-plugin ./MyUnityProject` را اجرا کنید).
2. Unity را ببندید، سپس پوشه `Assets/Plugins/NuGet` و فایل `Assets/Plugins/NuGet.meta` آن را حذف کنید.

## بعدی

- [ابزارهای پیش‌فرض MCP](default-mcp-tools.fa.md)
- [ابزارهای سفارشی و runtime](custom-tools.fa.md)
- [سرور MCP و اتصال](mcp-server.fa.md)
</div>
