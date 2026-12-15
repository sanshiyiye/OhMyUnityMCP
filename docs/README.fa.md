# OhMyUnityMCP

[中文](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/README.md) · [English](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.en.md) · [日本語](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ja.md) · [Español](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.es.md) · **فارسی** · [हिन्दी](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.hi.md) · [العربية](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ar.md)

<div dir="rtl">

دستیار هوش مصنوعی خود را به ویرایشگر Unity وصل کنید تا صحنه‌ها را بررسی کند، ارجاع‌های خراب Prefab را پیدا کند و آزمون‌های EditMode را اجرا کند.

با `[AiTool]` متدهای C# پروژه را به ابزار تبدیل کنید. این مخزن شامل افزونهٔ Unity و CLI است. اتصال محلی از سرور مشترک [GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server) استفاده می‌کند.

این انشعاب از [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) را برای پروژه‌های Unity 2021.3 نگهداری می‌کنیم. شناسهٔ بسته همچنان `com.ivanmurzak.unity.mcp` است. در نسخهٔ 2021.3 اطلاعات گونه‌های متریال و فرزندان حذف‌شدهٔ Prefab در دسترس نیست.

## شروع سریع

Git را نصب کنید و از مسیر پروژهٔ بدون فاصله استفاده کنید. نشانی زیر را در **Window → Package Manager → + → Add package from git URL** وارد کنید.

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#codex/unity-2021.3-compatibility
```

برای نسخهٔ محلی، **Add package from disk** را بزنید و این فایل را انتخاب کنید: `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

در **Window → AI Game Dev** برای سرور محلی **Custom** و برای سرویس ابری **Cloud → Authorize** را انتخاب کنید. سپس برای کلاینت خود **Configure** را بزنید.

> برای آزمایش بگویید: «اشیای ریشهٔ صحنهٔ فعال را بدون تغییر نمایش بده.»

## استفاده

**با عامل صحبت کنید.** نتیجه‌ای را که می‌خواهید توصیف کنید؛ هر چه دقیق‌تر، بهتر.

</div>

```text
سلسله‌مراتب صحنه من را توضیح بده
یک متریال طلایی فلزی بساز و آن را به یک کره جدید بده
همه پریفب‌های دشمن بدون Rigidbody را پیدا کن و به هر کدام یکی اضافه کن
```

<div dir="rtl">

**عامل شما چه کارهایی می‌تواند انجام دهد** (ابزارهایی که به طور پیش‌فرض نمایش داده می‌شوند):

| قابلیت | ابزار | نمونه پرامپت |
| --- | --- | --- |
| صحنه‌ها و GameObjectها | `rql-query`، `rql-mutate` | *«همه GameObjectهای غیرفعال در صحنه باز را فهرست کن»* |
| دارایی‌ها و پریفب‌ها | `rql-query`، `rql-mutate` | *«یک متریال قرمز بساز و آن را به همه مکعب‌ها اختصاص بده»* |
| کنسول و وضعیت ویرایشگر | `rql-query` | *«چه خطاهایی در کنسول هست؟»* |
| C# در ویرایشگر | `csharp-exec` | *«کد C#ی اجرا کن که ۱۰۰ درخت را در نقاط تصادفی روی زمین قرار دهد»* |
| تست‌ها | `tests-run` | *«تست‌های EditMode را اجرا کن و هر چه شکست خورد را درست کن»* |
| اسکرین‌شات‌ها | `screenshot-isolated` | *«مدل Player را از روبه‌رو به من نشان بده»* |
| پکیج‌ها و Asset Store | `package-*`، `assetstore-*` | *«Cinemachine را نصب کن»* |
| فهرست ابزارها | `unity-tool-list` | *«اینجا از چه ابزارهایی می‌توانی استفاده کنی؟»* |

لازم نیست RQL را یاد بگیرید: عامل آن را می‌نویسد و برای هر منبع، نوع و فراخوانی که لازم دارد از `rql-schema` می‌پرسد. اندازه‌گیری‌شده در ویرایشگر Unity: همان کارها با حدود ۵ برابر توکن پرامپت کمتر و فراخوانی‌های ابزار کمتر نسبت به ابزارهای تک‌کنشی (یک ابزار برای هر کنش) انجام شدند، با همان نرخ موفقیت ([بنچمارک](benchmark.fa.md)). روی یک دنیای بازی آزمایشی (sandbox)، با RQL عامل برای هر کار حدود ۲ تا ۳ فراخوانی ابزار و ۷ تا ۸ هزار توکن لازم دارد و ۱۰۰٪ موفق است، در حالی که با ابزارهای ساده‌ی reflection به ۳۰ تا ۳۷ فراخوانی و ۱۲۵ تا ۱۷۰ هزار توکن نیاز دارد و ۶۷ تا ۹۱٪ موفق است ([نتایج](https://github.com/IvanMurzak/RQL/blob/main/RESULTS.md#33-rql-vs-conventional-reflection-tools)). ابزارهای دیگر نصب شده‌اند ولی تا زمانی که نمایششان ندهید پنهان هستند. فهرست کامل: **[ابزارهای پیش‌فرض MCP](default-mcp-tools.fa.md)** یا [ai-game.dev/docs/tools](https://ai-game.dev/docs/tools).

**از ترمینال** (اگر ویرایشگری در حال اجرا نباشد، یک ویرایشگر بدون رابط گرافیکی اجرا می‌کند):

</div>

```bash
unity-mcp-cli rql 'objects | where name starts-with "Tree" | count'
unity-mcp-cli compile ./MyGame
unity-mcp-cli test ./MyGame --mode PlayMode
```

<div dir="rtl">

**ابزار خودتان.** یک کلاس با `[AiToolType]` و یک متد با `[AiTool]` کافی است:

</div>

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

<div dir="rtl">

ابزارهای مخصوص ویرایشگر را در یک پوشه `Editor` نگه دارید؛ در جاهای دیگر آن‌ها را در `#if UNITY_EDITOR || UNITY_MCP_RUNTIME ... #endif` قرار دهید، چون buildهای بازی به‌طور پیش‌فرض OhMyUnityMCP را ندارند. پرامپت‌ها، ابزارهای Runtime (درون بازی) و یک نمونه کامل: **[ابزارهای سفارشی و Runtime](custom-tools.fa.md)**.

## پیکربندی کلاینت

دکمه **Configure** در پنجره AI Game Dev، یا `unity-mcp-cli setup-mcp <agent> ./MyUnityProject`، این فایل‌ها را برای شما می‌نویسد (به طور پیش‌فرض Cloud، و محلی با `--transport stdio`). برای پیکربندی دستی با سرور محلی: پلاگین را روی **Custom** بگذارید، `<port>` را از پنجره بردارید و فایل اجرایی مخصوص پلتفرم خود را از `<project>/Library/mcp-server/<rid>/` استفاده کنید (`win-x64/gamedev-mcp-server.exe`، `osx-arm64/gamedev-mcp-server`، `linux-x64/gamedev-mcp-server`، …).

</div>

<details>
<summary><b>Claude Code</b> — <code>.mcp.json</code> در ریشه پروژه</summary>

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

<div dir="rtl">

عامل‌های دیگر و پیکربندی دستی: [راهنمای نصب](installation.fa.md).

## امنیت و حریم خصوصی

**خصوصی‌ترین پیکربندی:** اتصال **Custom** (سرور محلی روی `127.0.0.1`، بدون حساب کاربری، داده‌های پروژه روی دستگاه شما می‌ماند) با **Authorization Token** روی `token` در **Window ▸ AI Game Dev**، سپس دوباره **Configure** تا عامل شما راز را بفرستد.

‏✅ ‏**پلاگین هیچ پورتی باز نمی‌کند** — خودش به سرور MCP وصل می‌شود.\
‏✅ ‏**سرور محلی روی loopback** — `gamedev-mcp-server` به `127.0.0.1` bind می‌شود، مگر اینکه برای میزبانی `MCP_BIND` را تنظیم کنید.\
‏✅ ‏**بررسی Origin** — درخواست‌های مرورگر با `Origin` غیرمجاز در همه حالت‌های احراز هویت رد می‌شوند (403).\
‏✅ ‏**حالت‌های احراز هویت** — `none` (پیش‌فرض محلی)، `token` (یک راز مشترک که عامل و پلاگین هر دو باید بفرستند)، `oauth` (حساب ai-game.dev).\
‏✅ ‏**رله Cloud** — یک رله بدون حالت (stateless): فراخوانی‌های ابزار را بین عامل شما و ویرایشگر مسیریابی می‌کند، بدون اینکه محتوای آن‌ها را بررسی یا ذخیره کند، و گفتگوها، کد منبع، فایل‌های پروژه، دارایی‌ها یا داده‌های صحنه را جمع‌آوری نمی‌کند. فراداده رویدادهای MCP (نوع رویداد، زمان‌بندی، وضعیت، شناسه‌های نشست، نام ابزار، پرامپت یا منبع، جزئیات خطا) را ثبت می‌کند که در یک بازه چرخشی ۹۰ روزه استفاده می‌شود ([سیاست حریم خصوصی](https://ai-game.dev/legal/privacy)).\
‏⚠️ ‏**محافظت‌نشده** — در حالت `none` هر پردازه‌ای روی دستگاه شما که به پورت دسترسی داشته باشد می‌تواند ابزارها را فراخوانی کند، و ابزارها با دسترسی‌های ویرایشگر اجرا می‌شوند (`csharp-exec` کد C# اجرا می‌کند). روی دستگاه‌های مشترک از حالت `token` استفاده کنید.

گزینه‌های سرور و Docker: [سرور MCP و اتصال](mcp-server.fa.md).

## افزونه‌ها

افزونه‌ها پکیج‌های اختیاری UPM هستند که برای قابلیت‌های مشخصی از Unity ابزار اضافه می‌کنند.

</div>

```bash
unity-mcp-cli install-extension com.ivanmurzak.unity.mcp.cinemachine ./MyUnityProject
```

<div dir="rtl">

| افزونه | چه اضافه می‌کند | پیش‌نیاز |
| --- | --- | --- |
| [Animation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Animation/README.md) | AnimationClip و AnimatorController |  |
| [Cinemachine](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Cinemachine/README.md) | دوربین‌های مجازی، هدف‌ها و خط لوله دوربین | `com.unity.cinemachine` 3.1.6+ |
| [InputSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/InputSystem/README.md) | دارایی‌های اکشن ورودی، نقشه‌ها، اکشن‌ها و اتصال‌ها | `com.unity.inputsystem` 1.8.2+ |
| [Navigation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Navigation/README.md) | سطوح NavMesh، بیک، عامل‌ها و لینک‌ها | `com.unity.ai.navigation` 1.1.7+ |
| [ParticleSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ParticleSystem/README.md) | انتشار، شکل، منحنی‌ها و گرادیان‌های ParticleSystem |  |
| [ProBuilder](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ProBuilder/README.md) | مش‌های قابل ویرایش: شکل‌ها، اکستروژن، بِوِل، متریال | `com.unity.probuilder` 5.2.4+ |
| [Splines](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Splines/README.md) | کانتینرهای اسپلاین، گره‌ها و مماس‌ها | `com.unity.splines` 2.8.4+ |
| [Terrain](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Terrain/README.md) | زمین‌ها: نقشه ارتفاع، حجاری و نمونه‌برداری |  |
| [Tilemap](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Tilemap/README.md) | Grid و Tilemap: نقاشی، پر کردن و خواندن تایل‌ها | `com.unity.2d.tilemap.extras` 3.1.3+ |
| [Timeline](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Timeline/README.md) | دارایی‌های Timeline، ترک‌ها، کلیپ‌ها و نشانگرها | `com.unity.timeline` 1.8.12+ |

پکیج‌های لازم Unity همراه افزونه نصب می‌شوند. افزونه‌ها را از بخش **Extensions** در پنجره AI Game Dev هم می‌توانید نصب کنید.

## مستندات

| صفحه | محتوا |
| --- | --- |
| [راهنمای نصب](installation.fa.md) | روش‌های نصب، اتصال عامل، پیکربندی دستی MCP، تنظیمات تیمی، حذف |
| [بنچمارک](benchmark.fa.md) | اندازه‌گیری‌های ویرایشگر Unity و دنیای بازی آزمایشی (sandbox): توکن‌ها، فراخوانی‌های ابزار و موفقیت با ابزارهای RQL |
| [ابزارهای پیش‌فرض MCP](default-mcp-tools.fa.md) | همه ابزارهای داخلی، منابع RQL، ابزارهای حذف‌شده در 1.0.0 و معادل RQL آن‌ها |
| [ابزارهای سفارشی و Runtime](custom-tools.fa.md) | نوشتن ابزار و پرامپت؛ استفاده از MCP درون بازی |
| [سرور MCP و اتصال](mcp-server.fa.md) | حالت‌های Cloud و Custom، متغیرهای محیطی پلاگین، سرور محلی |
| [استقرار با Docker](DOCKER_DEPLOYMENT.fa.md) | اجرای سرور MCP در کانتینر |
| [غیرفعال کردن در CI](ci-disable.fa.md) | خارج نگه داشتن پلاگین از اجرای معمولی تست‌ها در CI |
| [مرجع CLI](../cli/docs/README.fa.md) | همه دستورها و گزینه‌های `unity-mcp-cli` |
| [راهنمای توسعه](dev/Development.fa.md) | ساختار مخزن، سبک کد، تست‌ها و CI برای مشارکت‌کنندگان |

## مجوز

**برای توسعه بازی رایگان است، از جمله بازی‌های تجاری.** مجوز پلاگین [Apache-2.0](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/LICENSE) است. پلاگین از [RQL](https://github.com/IvanMurzak/RQL) و [Code-Exec](https://github.com/IvanMurzak/Code-Exec) استفاده می‌کند که تحت مجوز PolyForm Shield 1.0.0 هستند: این مجوز فقط شرکت‌هایی را محدود می‌کند که ابزارهای هوش مصنوعی رقیب برای توسعه بازی می‌سازند. توسعه‌دهندگان بازی می‌توانند آزادانه از همه چیز استفاده کنند.

</div>
