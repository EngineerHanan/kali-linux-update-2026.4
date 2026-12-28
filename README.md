# kali-linux-update-2026.4
      تحديث جديد وأدوات تستحق التجربة في عالم الأمن السيبراني!

  بتاريخ 24 ديسمبر 2026 أصدر فريق Kali Linux  الإصدار الجديد (2026.4)، ويعتمد نظام Kali Linux على نموذج Rolling Release، لذلك تصل تحديثات الحزم والأدوات بشكل مستمر، ولا يعني تحديث الحزم بالضرورة الانتقال فوراً إلى إصدار رئيسي جديد ويركز هذا الإصدار بصورة أساسية على تحديثات الحزم والأمان وتحسين تجربة سطح المكتب، مع إضافة خمس أدوات إلى مستودعات Kali الشبكية. لا يعني ذلك أن الأدوات الخمس تُثبّت تلقائياً على كل جهاز؛ يمكن تثبيت كل أداة عند الحاجة..
.
ماذا تشمل هذه التحديثات:
•	تحديثات أمنية (Security Updates) لعدد من مكونات النظام والحزم البرمجية في الشبكات ومدير الملفات.
•	تحسين تجربة سطح المكتب (GNOME 51) وأداء وتسجيل الشاشة.
•	تحديث النواة (Linux Kernel 7.2.15).
•	تحديثات شملت 148 حزمة برمجية (Package Updates).
•	تحسينات لدعم الشاشات الدائرية وبعض أجهزة الساعات الذكية (Kali NetHunter)، إلى جانب تحسينات أدوات اختبار أمن الشبكات اللاسلكية.

ما هي الأدوات الجديدة:

CryptoLyzer:

أداة لتحليل بروتوكولات وإعدادات التشفير. يمكن أن تساعد في فهم البروتوكولات والخوارزميات والإعدادات التي يدعمها خادم تملكينه أو لديك تصريح بتقييمه.

استخدامها:
تحليل بروتوكولات وإعدادات التشفير مثل TLS وSSL وSSH وDNSSEC، إضافة إلى إعدادات HTTP وسجلات DNSفي مرحلة  Security Assessment

تثبيت الحزمة:
```bash
sudo apt install python3-cryptolyzer
```
اسم الأمر التنفيذي هو `cryptolyze`:
```bash
cryptolyze --help
```
مثال لفحص إصدارات TLS على خادم مصرح باختباره:
```bash
cryptolyze tls versions your-authorized-domain.example

Koi: 
Koi هو Reverse Shell Handler يدعم إدارة أكثر من جلسة. وهو ليس ماسحاً لاكتشاف ثغرات الويب، ولا يلزم عادةً في اختبارات Bug Bounty الاعتيادية.

استخدامها:
مستمع وإدارة عدة جلسات Reverse Shell، مع خصائص لإدارة الجلسات ومراجعة سجلاتها  في اختبارات مصرح بها في مرحلة Post-Exploitation

تثبيت الأداة وعرض المساعدة:
```bash
sudo apt install koi
koi --help

Rekono: 
هي منصة لأتمتة اكتشاف وتحليل Attack Surface. تستخدم في دعم مراحل   Reconnaissance وجمع المعلومات عن الأصول الرقمية ضمن النطاق المصرح به.

استخدامها:
 في مرحلة أتمتة أجزاء من التقييم الأمني وربط نتائج أدوات اكتشاف الأصول والفحص والبحث عن الثغرات Reconnaissance وSecurity Assessment

التثبيت:
```bash
sudo apt install rekono
```
عرض الأوامر المتاحة:
```bash
rekono --help
```
بدء المنصة:
```bash
rekono start
```
التحقق من حالة الخدمات:
```bash
rekono status
```
إيقافها:
```bash
rekono stop

Scrappy: 
تستخرج الأداة معلومات من ملفات PDF، مثل البيانات الوصفية والكلمات المتكررة والكلمات ذات Entropy مرتفع. وقد تُستخدم النتائج لتكوين قوائم كلمات مخصصة، ولذلك يجب التعامل مع المستندات والنتائج بحذر.

استخدامها:
تحليل ملفات PDF من حيث البيانات الوصفية وتكرار الكلمات وEntropyفي مرحلة ، وإنتاج قوائم كلمات مخصصة Document Analysis / Wordlist Preparation  

التثبيت:
```bash
sudo apt install scrappy
```
عرض المساعدة:
```bash
scrappy --help
```
مثال لتحليل البيانات الوصفية لملف PDF تملكينه أو لديك تصريح بتحليله:
```bash
scrappy -f sample.pdf -m metadata -o metadata.txt
```
مثال لاستخراج الكلمات الأكثر تكراراً:
```bash
scrappy -f sample.pdf -m word-frequency -o frequent-words.txt

Zeditor: 
محرر أكواد عالي الأداء يتضمن ميزات مثل تمييز الصياغة، ودعم Language Server Protocol، والتكامل مع Git والطرفية، والتعاون الفوري، وميزات مساعدة بالذكاء الاصطناعي.
استخدامها:
محرر أكواد يدعم ميزات التطوير والتكامل مع Git والطرفية والتعاون الفوري
Development / Reporting Support

التثبيت:
```bash
sudo apt install zeditor
```
فتح مجلد مشروع:
```bash
zeditor \~/web-assessments


خطوات تحديث Kali Linux:

1- تحديث مستودعات الحزم 

```bash
sudo apt update

2- تحديث النظام والحزم 

```bash
sudo apt full-upgrade -y

3- إعادة تشغيل النظام عند الحاجة 

```bash
sudo reboot

4- التحقق من الإصدار 

```bash
grep VERSION /etc/os-release

5- وللتحقق من إصدار Kernel

```bash
 uname -r


لماذا تستحق هذه الأدوات التجربة؟ لمختصي الأمن السيبراني، فإن قيمة أدوات Kali لا تكمن في عددها، بل في فهم آلية عملها، وتحليل نتائجها، والتحقق من الثغرات الأمنية التي قد تكشف عنها.

المصادر:
https://www.bleepingcomputer.com/news/security/kali-linux-20264-released-with-5-new-tools-gnome-51/
https://www.kali.org/blog/kali-linux-2026.4-release/





