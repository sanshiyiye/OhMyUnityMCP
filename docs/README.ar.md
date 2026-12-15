# OhMyUnityMCP

[中文](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/README.md) · [English](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.en.md) · [日本語](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ja.md) · [Español](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.es.md) · [فارسی](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.fa.md) · [हिन्दी](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.hi.md) · **العربية**

<div dir="rtl">

اربط مساعدك بمحرر Unity لفحص المشاهد والعثور على المراجع المعطلة في Prefab وتشغيل اختبارات EditMode.

استخدم `[AiTool]` لإتاحة دوال C# الخاصة بمشروعك كأدوات. يحتوي المستودع على إضافة Unity وواجهة CLI، ويستخدم الاتصال المحلي خادم [GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server) المشترك.

نحافظ على هذا الفرع من [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) لدعم Unity 2021.3 مع إبقاء معرّف الحزمة `com.ivanmurzak.unity.mcp`. لا يتيح هذا الإصدار معلومات متغيرات المواد أو العناصر الفرعية المحذوفة من Prefab.

## البدء السريع

ثبّت Git واستخدم مسار مشروع بلا مسافات، ثم الصق الرابط التالي في **Window → Package Manager → + → Add package from git URL**.

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#codex/unity-2021.3-compatibility
```

للنسخة المحلية، اختر **Add package from disk** وحدّد الملف: `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

افتح **Window → AI Game Dev** واختر **Custom** للخادم المحلي أو **Cloud → Authorize** للسحابة، ثم اضغط **Configure** لعميلك.

> جرّب طلبًا للقراءة فقط: «اعرض العناصر الجذرية في المشهد النشط دون تغيير أي شيء».

## الاستخدام

‏**تحدّث مع وكيلك.** صِف النتيجة التي تريدها؛ كلما كنت أدق كان أفضل.

</div>

```text
اشرح تسلسل مشهدي الهرمي
أنشئ مادة ذهبية معدنية وطبّقها على كرة جديدة
ابحث عن كل prefab عدو بلا Rigidbody وأضف واحدًا إليه
```

<div dir="rtl">

‏**ما يستطيع وكيلك فعله** (الأدوات الظاهرة افتراضيًا):

| القدرة | الأداة | مثال على طلب |
| --- | --- | --- |
| المشاهد وكائنات GameObject | `rql-query`، `rql-mutate` | *«اعرض كل GameObject معطّل في المشهد المفتوح»* |
| الأصول والـ prefabs | `rql-query`، `rql-mutate` | *«أنشئ مادة حمراء وطبّقها على كل المكعبات»* |
| الكونسول وحالة المحرر | `rql-query` | *«ما الأخطاء الموجودة في الكونسول؟»* |
| ‏C# في المحرر | `csharp-exec` | *«شغّل كود C# يضع 100 شجرة في نقاط عشوائية على التضاريس»* |
| الاختبارات | `tests-run` | *«شغّل اختبارات EditMode وأصلح ما يفشل»* |
| لقطات الشاشة | `screenshot-isolated` | *«أرني نموذج Player من الأمام»* |
| الحزم وAsset Store | `package-*`، `assetstore-*` | *«ثبّت Cinemachine»* |
| قائمة الأدوات | `unity-tool-list` | *«ما الأدوات التي يمكنك استخدامها هنا؟»* |

لا تحتاج إلى تعلّم RQL: الوكيل يكتبها ويسأل `rql-schema` عن كل مصدر ونوع واستدعاء يحتاجه. تم القياس في محرر Unity: أُنجزت المهام نفسها برموز موجّه (prompt tokens) أقل بنحو 5 أضعاف وباستدعاءات أدوات أقل مقارنةً بأدوات تخصّص أداة لكل إجراء، وبنسبة النجاح نفسها ([اختبار الأداء](benchmark.ar.md)). وعلى عالم لعبة تجريبي (sandbox)، مع RQL يحتاج الوكيل إلى نحو 2–3 استدعاءات أدوات و7–8 آلاف رمز (token) لكل مهمة بنسبة نجاح 100%، مقابل 30–37 استدعاءً و125–170 ألف رمز بنسبة نجاح 67–91% مع أدوات الانعكاس (reflection) البسيطة ([النتائج](https://github.com/IvanMurzak/RQL/blob/main/RESULTS.md#33-rql-vs-conventional-reflection-tools)). هناك أدوات أخرى مثبتة لكنها مخفية حتى تُظهرها. القائمة الكاملة: **[أدوات MCP الافتراضية](default-mcp-tools.ar.md)** أو [ai-game.dev/docs/tools](https://ai-game.dev/docs/tools).

‏**من الطرفية** (يشغّل محررًا بلا واجهة إن لم يكن هناك محرر يعمل):

</div>

```bash
unity-mcp-cli rql 'objects | where name starts-with "Tree" | count'
unity-mcp-cli compile ./MyGame
unity-mcp-cli test ./MyGame --mode PlayMode
```

<div dir="rtl">

‏**أداتك الخاصة.** يكفي صنف عليه `[AiToolType]` ودالة عليها `[AiTool]`:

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

أبقِ أدوات المحرر فقط في مجلد `Editor`؛ وفي غيره ضعها داخل `#if UNITY_EDITOR || UNITY_MCP_RUNTIME ... #endif`، لأن نسخ اللعبة المبنية لا تتضمن OhMyUnityMCP افتراضيًا. الموجّهات وأدوات وقت التشغيل (داخل اللعبة) ومثال كامل: **[الأدوات المخصصة ووقت التشغيل](custom-tools.ar.md)**.

## إعداد العملاء

زر **Configure** في نافذة AI Game Dev، أو الأمر `unity-mcp-cli setup-mcp <agent> ./MyUnityProject`، يكتب هذه الملفات نيابةً عنك (Cloud افتراضيًا، ومحلي مع `--transport stdio`). للإعداد اليدوي لخادم محلي: اضبط الإضافة على **Custom**، وخذ `<port>` من النافذة، واستخدم الملف التنفيذي المناسب لمنصتك من `<project>/Library/mcp-server/<rid>/` (`win-x64/gamedev-mcp-server.exe`، `osx-arm64/gamedev-mcp-server`، `linux-x64/gamedev-mcp-server`، …).

</div>

<details>
<summary><b>Claude Code</b> — <code>.mcp.json</code> في جذر المشروع</summary>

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

الوكلاء الآخرون والإعداد اليدوي: [دليل التثبيت](installation.ar.md).

## الأمان والخصوصية

‏**الإعداد الأكثر خصوصية:** الاتصال **Custom** (خادم محلي على `127.0.0.1`، بلا حساب، وتبقى بيانات المشروع على جهازك) مع ضبط **Authorization Token** على `token` في **Window ▸ AI Game Dev**، ثم **Configure** مرة أخرى كي يرسل وكيلك السرّ.

‏✅ ‏**الإضافة لا تفتح أي منفذ** — بل تتصل هي بخادم MCP.\
‏✅ ‏**الخادم المحلي على واجهة loopback** — يرتبط `gamedev-mcp-server` بالعنوان `127.0.0.1` ما لم تضبط `MCP_BIND` للاستضافة.\
‏✅ ‏**التحقق من Origin** — تُرفض طلبات المتصفح ذات `Origin` غير المسموح (403) في كل أوضاع المصادقة.\
‏✅ ‏**أوضاع المصادقة** — `none` (الافتراضي محليًا)، و`token` (سرّ مشترك واحد يجب أن يرسله الوكيل والإضافة كلاهما)، و`oauth` (حساب ai-game.dev).\
‏✅ ‏**الـ relay السحابي** — relay عديم الحالة (stateless): يوجّه استدعاءات الأدوات بين وكيلك والمحرر دون فحص محتواها أو تخزينه، ولا يجمع المحادثات أو الشيفرة المصدرية أو ملفات المشروع أو الأصول أو بيانات المشاهد. ويسجّل البيانات الوصفية لأحداث MCP (نوع الحدث، والتوقيت، والحالة، ومعرّفات الجلسة، واسم الأداة أو الموجّه أو المورد، وتفاصيل الأخطاء)، وتُستخدم ضمن نافذة متجددة مدتها 90 يومًا ([سياسة الخصوصية](https://ai-game.dev/legal/privacy)).\
‏⚠️ ‏**غير محمي** — في وضع `none` يستطيع أي برنامج على جهازك يصل إلى المنفذ استدعاء الأدوات، والأدوات تعمل بصلاحيات المحرر (`csharp-exec` يشغّل C#). استخدم وضع `token` على الأجهزة المشتركة.

خيارات الخادم وDocker: [خادم MCP والاتصال](mcp-server.ar.md).

## الإضافات

الإضافات حزم UPM اختيارية تضيف أدوات لميزات محددة في Unity.

</div>

```bash
unity-mcp-cli install-extension com.ivanmurzak.unity.mcp.cinemachine ./MyUnityProject
```

<div dir="rtl">

| الإضافة | ما تضيفه | المتطلبات |
| --- | --- | --- |
| [Animation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Animation/README.md) | AnimationClip وAnimatorController |  |
| [Cinemachine](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Cinemachine/README.md) | الكاميرات الافتراضية والأهداف ومسار الكاميرا | `com.unity.cinemachine` 3.1.6+ |
| [InputSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/InputSystem/README.md) | أصول إجراءات الإدخال والخرائط والإجراءات والربط | `com.unity.inputsystem` 1.8.2+ |
| [Navigation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Navigation/README.md) | أسطح NavMesh والخَبز والوكلاء والروابط | `com.unity.ai.navigation` 1.1.7+ |
| [ParticleSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ParticleSystem/README.md) | الانبعاث والشكل والمنحنيات والتدرجات في ParticleSystem |  |
| [ProBuilder](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ProBuilder/README.md) | شبكات قابلة للتحرير: أشكال، بثق، شطف، مواد | `com.unity.probuilder` 5.2.4+ |
| [Splines](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Splines/README.md) | حاويات المنحنيات والعُقد والمماسات | `com.unity.splines` 2.8.4+ |
| [Terrain](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Terrain/README.md) | التضاريس: خرائط الارتفاع والنحت وأخذ العينات |  |
| [Tilemap](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Tilemap/README.md) | Grid وTilemap: رسم البلاطات وتعبئتها وقراءتها | `com.unity.2d.tilemap.extras` 3.1.3+ |
| [Timeline](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Timeline/README.md) | أصول Timeline والمسارات والمقاطع والعلامات | `com.unity.timeline` 1.8.12+ |

تُثبَّت حزم Unity المطلوبة مع الإضافة. يمكنك أيضًا تثبيت الإضافات من قسم **Extensions** في نافذة AI Game Dev.

## التوثيق

| الصفحة | المحتوى |
| --- | --- |
| [دليل التثبيت](installation.ar.md) | خيارات التثبيت، ربط وكيل، إعداد MCP يدويًا، إعدادات الفريق، إلغاء التثبيت |
| [اختبار الأداء](benchmark.ar.md) | قياسات محرر Unity وعالم اللعبة التجريبي (sandbox): الرموز (tokens) واستدعاءات الأدوات ونسبة النجاح مع أدوات RQL |
| [أدوات MCP الافتراضية](default-mcp-tools.ar.md) | كل أداة مدمجة، ومصادر RQL، والأدوات المحذوفة في 1.0.0 وبدائلها في RQL |
| [الأدوات المخصصة ووقت التشغيل](custom-tools.ar.md) | اكتب أدوات وموجّهات؛ استخدم MCP داخل لعبتك |
| [خادم MCP والاتصال](mcp-server.ar.md) | وضعا Cloud وCustom، متغيرات بيئة الإضافة، الخادم المحلي |
| [النشر باستخدام Docker](DOCKER_DEPLOYMENT.ar.md) | شغّل خادم MCP داخل حاوية |
| [التعطيل في CI](ci-disable.ar.md) | أبقِ الإضافة خارج تشغيلات اختبارات CI العادية |
| [مرجع CLI](../cli/docs/README.ar.md) | كل أوامر `unity-mcp-cli` وخياراتها |
| [دليل التطوير](dev/Development.ar.md) | بنية المستودع، أسلوب الكود، الاختبارات وCI للمساهمين |

## الترخيص

‏**مجاني لتطوير الألعاب، بما في ذلك الألعاب التجارية.** الإضافة مرخّصة بموجب [Apache-2.0](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/LICENSE). وهي تستخدم [RQL](https://github.com/IvanMurzak/RQL) و[Code-Exec](https://github.com/IvanMurzak/Code-Exec)، المرخّصتين بموجب PolyForm Shield 1.0.0: وهذا الترخيص لا يقيّد إلا الشركات التي تبني أدوات ذكاء اصطناعي منافسة لتطوير الألعاب. ويمكن لمطوري الألعاب استخدام كل شيء بحرية.

</div>
