# SecureTask Pro: مهام مشفّرة في المتصفح · SecureTask Pro: encrypted tasks in the browser

[العربية](#arabic) · [English](#english)

---

<a id="arabic" name="arabic"></a>
## العربية

تطبيق مهام شغال كله جوه المتصفح، والمهام فيه بتتشفّر قبل ما تتخزن. أول مرة تفتحه بتختار عبارة سرية، والمفتاح بيتولد منها جوه الصفحة، وكل مهمة بتتخزن مشفرة بـ AES-256-GCM. من غير العبارة دي، اللي في التخزين نص مش مقروء.

### إيه اللي بيعمله

- **خزنة بعبارة سرية:** أول تشغيل بتختار عبارة 12 حرف على الأقل وتكتبها مرتين، وبعدها كل مرة تفتح الصفحة بتدخل العبارة عشان تفتح الخزنة.
- **مهام:** تضيف مهمة بزرار Add Task أو بـ Enter، تأشرها Completed، أو تحذفها. أي تعديل بيتشفّر ويتخزن على طول.
- **قفل:** زر Lock vault بيقفل الخزنة ويشيل المفتاح من الذاكرة، والمهام تفضل مشفرة على الجهاز.
- **ترحيل المهام القديمة:** لو المتصفح فيه مهام من النسخة القديمة اللي كانت بتخزن نص عادي، أول مرة تعمل خزنة بياخدها ويشفّرها ويمسح النسخة القديمة.
- **رسائل واضحة:** عبارة أقل من 12 حرف، أو العبارتين مش زي بعض، أو عبارة غلط، كل حالة ليها رسالة.
- **شكل متجاوب:** تحت 768 بكسل الهيدر بيترتب فوق بعضه والمهام بتاخد العرض كله.

### التشفير بالتفصيل

| الحاجة | التفاصيل |
|---|---|
| توليد المفتاح | PBKDF2-SHA-256 بـ 600,000 دورة، وملح عشوائي 16 بايت لكل خزنة |
| تشفير المهام | AES-256-GCM، و IV عشوائي 12 بايت لكل مهمة |
| التحقق من العبارة | نص معروف بيتخزن مشفر مع الخزنة، فالعبارة الغلط بتترفض قبل قراءة أي مهمة |
| مكان التخزين | `localStorage` تحت المفتاح `secureTaskVault.v2` |
| المفتاح نفسه | مش بيتخزن ولا بيتبعت لأي سيرفر، وبيتشال من الذاكرة عند القفل |

التشفير كله في `secure-vault.js` من غير أي مكتبة خارجية، بيستخدم Web Crypto اللي في المتصفح.

### الملفات

| الملف | إيه ده |
|---|---|
| `index.html` | الصفحة: الخزنة، المهام، About، Contact |
| `secure-vault.js` | التشفير: توليد المفتاح، التشفير والفتح، التخزين، ترحيل المهام القديمة |
| `script.js` | واجهة الخزنة وقائمة المهام |
| `style.css` | التنسيق |
| `assets/` | صور الـ README |

### طريقة التشغيل

افتح `index.html` في المتصفح. مفيش تثبيت ولا build، وكل المتصفحات الحديثة فيها Web Crypto.

لو حبيت تشغله على سيرفر محلي:

```
python3 -m http.server 8000
```

وبعدها افتح `http://localhost:8000`.

وعشان تشوفه أونلاين، فعّل GitHub Pages من Settings ← Pages واختار الفرع `main` والروت.

### الصور

أول تشغيل، مفيش خزنة: بتختار العبارة السرية وتعملها.

![إنشاء الخزنة أول مرة](assets/vault-create.png)

بعد ما تفتح الخزنة: المهام ظاهرة، وكل واحدة متخزنة مشفرة.

![الخزنة مفتوحة والمهام جواها](assets/vault-open.png)

وعلى الموبايل، عرض 390 بكسل:

![التطبيق على الموبايل](assets/mobile.png)

### إيه اللي مش موجود

- **مفيش سيرفر ومفيش حسابات:** الخزنة على المتصفح ده بس، ومش بتتزامن بين الأجهزة.
- **مفيش استرجاع للعبارة:** لو نسيتها، المهام المتخزنة مش هتتفتح تاني.
- **المهام مفتوحة وقت الفتح:** لو حد قاعد على نفس الجهاز وانت فاتح الخزنة، أو سكربت شغال على نفس الصفحة، يقدر يقراها في الوقت ده.
- **نموذج Contact موجود شكله ومش مربوط بحاجة:** مفيش handler ولا سيرفر بيستقبل الرسالة.
- **مفيش تعديل لنص مهمة:** تضيف وتحذف وتأشر، لكن مفيش تحرير لمهمة موجودة.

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
