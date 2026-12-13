# SecureTask Pro: مهام مشفّرة في المتصفح · SecureTask Pro: encrypted tasks in the browser

[العربية](#arabic) · [English](#english)

---

<a id="arabic" name="arabic"></a>
## العربية

تطبيق مهام يعمل بالكامل داخل المتصفح، ويشفّر المهام قبل تخزينها. عند أول فتح تختار عبارة سرية، ويُشتق المفتاح منها داخل الصفحة، وتُخزن كل مهمة مشفرة بـ AES-256-GCM. وبدون هذه العبارة، يكون ما في التخزين نصًا غير مقروء.

### ما يفعله التطبيق

- **خزنة بعبارة سرية:** عند أول تشغيل تختار عبارة من 12 حرفًا على الأقل وتكتبها مرتين، وبعد ذلك يطلب منك التطبيق العبارة عند كل فتح للخزنة.
- **مهام:** تضيف مهمة بزر Add Task أو بمفتاح Enter، وتضع عليها علامة Completed، أو تحذفها. وكل تعديل يُشفّر ويُخزن فورًا.
- **قفل:** زر Lock vault يغلق الخزنة ويزيل المفتاح من الذاكرة، وتبقى المهام مشفرة على الجهاز.
- **ترحيل المهام القديمة:** إذا كان المتصفح يحتوي مهام من النسخة القديمة التي كانت تخزن نصًا عاديًا، فإن أول إنشاء للخزنة يأخذها ويشفّرها ويحذف النسخة القديمة.
- **رسائل واضحة:** عبارة أقل من 12 حرفًا، أو عبارتان مختلفتان، أو عبارة خاطئة، لكل حالة رسالة خاصة.
- **تصميم متجاوب:** تحت 768 بكسل يترتب رأس الصفحة عموديًا وتأخذ المهام العرض كاملًا.

### التشفير بالتفصيل

| العنصر | التفاصيل |
|---|---|
| توليد المفتاح | PBKDF2-SHA-256 بـ 600,000 دورة، وملح عشوائي 16 بايت لكل خزنة |
| تشفير المهام | AES-256-GCM، و IV عشوائي 12 بايت لكل مهمة |
| التحقق من العبارة | نص معروف يُخزن مشفرًا مع الخزنة، فتُرفض العبارة الخاطئة قبل قراءة أي مهمة |
| مكان التخزين | `localStorage` تحت المفتاح `secureTaskVault.v2` |
| المفتاح نفسه | لا يُخزن ولا يُرسل إلى أي خادم، ويُزال من الذاكرة عند القفل |

التشفير كله في `secure-vault.js` دون أي مكتبة خارجية، ويعتمد على Web Crypto الموجود في المتصفح.

### الملفات

| الملف | الوصف |
|---|---|
| `index.html` | الصفحة: الخزنة، والمهام، About، Contact |
| `secure-vault.js` | التشفير: توليد المفتاح، والتشفير والفتح، والتخزين، وترحيل المهام القديمة |
| `script.js` | واجهة الخزنة وقائمة المهام |
| `style.css` | التنسيق |
| `assets/` | صور الـ README |

### طريقة التشغيل

افتح `index.html` في المتصفح. لا تثبيت ولا build، وكل المتصفحات الحديثة تدعم Web Crypto.

إذا رغبت في تشغيله على خادم محلي:

```
python3 -m http.server 8000
```

ثم افتح `http://localhost:8000`.

ولعرضه على الإنترنت، فعّل GitHub Pages من Settings ← Pages واختر الفرع `main` والمجلد الجذر.

### الصور

أول تشغيل، بلا خزنة: تختار العبارة السرية وتنشئها.

![إنشاء الخزنة أول مرة](assets/vault-create.png)

بعد فتح الخزنة: المهام ظاهرة، وكل واحدة مخزنة مشفرة.

![الخزنة مفتوحة والمهام بداخلها](assets/vault-open.png)

وعلى الهاتف، بعرض 390 بكسل:

![التطبيق على الهاتف](assets/mobile.png)

### ما لا يقدمه التطبيق

- **لا خادم ولا حسابات:** الخزنة على هذا المتصفح فقط، ولا تتزامن بين الأجهزة.
- **لا استرجاع للعبارة:** إذا نسيتها، فلن تُفتح المهام المخزنة مرة أخرى.
- **المهام مقروءة أثناء فتح الخزنة:** إذا كان أحد على الجهاز نفسه أثناء فتحها، أو كان سكربت يعمل على الصفحة نفسها، أمكنه قراءتها في تلك اللحظة.
- **نموذج Contact موجود في الشكل وغير مرتبط بأي شيء:** لا يوجد handler ولا خادم يستقبل الرسالة.
- **لا تعديل لنص المهمة:** تضيف وتحذف وتؤشر، لكن لا تحرير لمهمة قائمة.


---

<a id="english" name="english"></a>
## English

A task app that runs entirely in the browser, and encrypts tasks before they are stored. The first time you open it you choose a passphrase, the key is derived from it inside the page, and every task is saved encrypted with AES-256-GCM. Without that passphrase, what sits in storage is unreadable text.

### What it does

- **Passphrase vault:** on first run you choose a passphrase of at least 12 characters and type it twice; after that, every visit asks for the passphrase before the vault opens.
- **Tasks:** add a task with the Add Task button or the Enter key, mark it Completed, or delete it. Every change is encrypted and saved immediately.
- **Lock:** the Lock vault button closes the vault and drops the key from memory; tasks stay encrypted on the device.
- **Old task migration:** if the browser still holds tasks from the earlier version that stored plain text, creating a vault takes them, encrypts them, and deletes the old copy.
- **Clear messages:** a passphrase under 12 characters, two passphrases that differ, and a wrong passphrase each get their own message.
- **Responsive layout:** below 768px the header stacks and the task rows take the full width.

### How the encryption works

| Piece | Detail |
|---|---|
| Key derivation | PBKDF2-SHA-256, 600,000 iterations, with a random 16-byte salt per vault |
| Task encryption | AES-256-GCM, with a random 12-byte IV per task |
| Passphrase check | A known string is stored encrypted with the vault, so a wrong passphrase is rejected before any task is read |
| Storage | `localStorage`, under the key `secureTaskVault.v2` |
| The key itself | Never stored and never sent anywhere, and cleared from memory when the vault is locked |

The crypto lives in `secure-vault.js` with no outside libraries, using the browser's own Web Crypto.

### Files

| File | What it is |
|---|---|
| `index.html` | The page: vault, tasks, About, Contact |
| `secure-vault.js` | The crypto: key derivation, encrypt and decrypt, storage, old task migration |
| `script.js` | The vault and task list interface |
| `style.css` | Styling |
| `assets/` | The screenshots used in this README |

### How to run

Open `index.html` in a browser. No install and no build step, and every current browser ships Web Crypto.

To serve it locally instead:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

To see it online, turn on GitHub Pages under Settings → Pages and pick the `main` branch and the root folder.

### Screenshots

First run, no vault yet: you choose the passphrase and create it.

![Creating the vault for the first time](assets/vault-create.png)

With the vault open: the tasks are listed, and each one is stored encrypted.

![The open vault with tasks in it](assets/vault-open.png)

On a phone, 390px wide:

![The app on a phone](assets/mobile.png)

### What is not here

- **No server and no accounts:** the vault lives in this one browser, and does not sync between devices.
- **No passphrase recovery:** lose it and the stored tasks cannot be opened again.
- **Tasks are readable while the vault is open:** anyone at the same machine while it is unlocked, or a script running on the page, can read them at that moment.
- **The Contact form is markup only:** no handler and no server receives the message.
- **No editing of task text:** you can add, delete and complete, but not rewrite an existing task.
