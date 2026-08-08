# 🎯 دليل التحضير الشامل — PAEP AI Engineering Admission

> هذا مرجع سريع يغطي كل أجزاء المنهج. الهدف منه إعطاؤك خريطة كاملة الآن، ثم بعد قراءته **نرجع للطريقة التفاعلية** (درس بدرس، مع اختبارات وتصحيح فعلي) لأنها الوحيدة التي تثبت الفهم فعليًا قبل اختبار حقيقي.

**مفتاح الأولويات:** 🔴 Critical | 🟠 High | 🟡 Medium | 🟢 Low

---

# 🐍 PART 1 — Python & Programming Fundamentals 🔴

## 1.1 المتغيرات وأنواع البيانات

**الفكرة:** المتغير (Variable) اسم يُشير إلى مكان في الذاكرة يخزّن قيمة. بايثون لا يحتاج تحديد النوع (Dynamically Typed).

| مصطلح EN | AR |
|---|---|
| Variable | متغير |
| Assignment | إسناد |
| Constant | ثابت |
| int / float / str / bool | عدد صحيح / عدد عشري / نص / منطقي |
| list / tuple / set / dict | قائمة / صف ثابت / مجموعة / قاموس |
| None | لا قيمة |

```python
x = 5          # int
y = 3.14       # float
name = "Ali"   # str
is_valid = True  # bool
```

**الفرق بين المجموعات:**

| البنية | قابلة للتعديل | ترتيب | تكرار مسموح | مثال استخدام |
|---|---|---|---|---|
| list | ✅ | ✅ | ✅ | قائمة مهام قابلة للتعديل |
| tuple | ❌ | ✅ | ✅ | إحداثيات ثابتة (x, y) |
| set | ✅ | ❌ | ❌ | إزالة التكرارات بسرعة |
| dict | ✅ | ✅ (من 3.7+) | مفاتيح فريدة | تخزين بيانات مرتبطة (key→value) |

## 1.2 العمليات والشروط والحلقات

```python
# Operators
5 // 2   # => 2  (قسمة صحيحة)
5 % 2    # => 1  (باقي القسمة)
5 ** 2   # => 25 (أس)

# Conditions
if x > 0:
    print("positive")
elif x == 0:
    print("zero")
else:
    print("negative")

# Loops
for i in range(0, 10, 2):   # start, stop, step
    print(i)

i = 0
while i < 5:
    i += 1
    if i == 3:
        continue   # يتخطى هذه الدورة
    if i == 4:
        break      # يوقف الحلقة كليًا
    print(i)
```

## 1.3 الدوال (Functions)

```python
def add(a, b=10):     # b قيمة افتراضية (default argument)
    return a + b

add(5)        # => 15  (يستخدم default)
add(5, 20)    # => 25

square = lambda x: x ** 2   # دالة مجهولة الاسم
```

**Scope:** المتغير المعرَّف داخل الدالة (`local`) لا يُرى خارجها. المتغير خارج كل الدوال (`global`) يُرى في كل مكان إلا إذا احتجت `global` keyword لتعديله داخل دالة.

## 1.4 Strings

```python
s = "Hello World"
s[0:5]     # "Hello"   (slicing: start:stop)
s[-1]      # "d"       (آخر حرف)
s.upper()  # "HELLO WORLD"
s.split()  # ["Hello", "World"]
f"Value: {x}"   # f-string formatting
```

## 1.5 Exceptions

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print("Error:", e)
finally:
    print("This always runs")
```

## 1.6 OOP

| مصطلح | شرح |
|---|---|
| Class | القالب/المخطط |
| Object | نسخة فعلية من الكلاس |
| `self` | يشير للكائن نفسه |
| Encapsulation | إخفاء التفاصيل الداخلية |
| Inheritance | وراثة خصائص كلاس آخر |
| Polymorphism | نفس الاسم، سلوك مختلف حسب الكلاس |
| Abstraction | إظهار الضروري فقط، إخفاء التعقيد |

```python
class Animal:
    def __init__(self, name):   # Constructor
        self.name = name

    def speak(self):
        print(f"{self.name} makes a sound")

class Dog(Animal):              # Inheritance
    def speak(self):            # Polymorphism (override)
        print(f"{self.name} barks")

Dog("Rex").speak()   # => "Rex barks"
```

### ⚠️ أخطاء شائعة
- الخلط بين `=` (إسناد) و `==` (مقارنة).
- نسيان `self` في تعريف methods داخل class.
- الاعتقاد أن `list` copy بـ `y = x` ينسخ القيم — في الحقيقة ينسخ المرجع (reference)، فتعديل y يعدّل x أيضًا.
- الخلط بين `list` (mutable) و `tuple` (immutable).

### أسئلة اختبار
1. ما ناتج: `print(type([1,2,3]))`؟
2. ما الفرق بين `append()` و `extend()` في list؟
3. لماذا `tuple` أسرع من `list` في بعض الحالات؟

---

# 🧮 PART 2 — Data Structures & Algorithms 🔴

## 2.1 بنى البيانات الأساسية

| البنية | الفكرة | Access | Insert | Search | متى تُستخدم |
|---|---|---|---|---|---|
| **Array/List** | عناصر متتالية بالذاكرة | O(1) | O(n) | O(n) | بيانات مرتبة يُصل إليها بالفهرس |
| **Linked List** | كل عنصر يشير للتالي | O(n) | O(1) | O(n) | إدراج/حذف متكرر بلا حاجة لفهرسة |
| **Stack (LIFO)** | آخر داخل = أول خارج | - | O(1) | O(n) | Undo، تقييم التعابير، Call stack |
| **Queue (FIFO)** | أول داخل = أول خارج | - | O(1) | O(n) | طوابير الانتظار، معالجة المهام |
| **Hash Table/Dict** | key → value عبر hashing | O(1) avg | O(1) avg | O(1) avg | بحث سريع جدًا |
| **Binary Tree** | كل عقدة ≤ طفلين | O(log n)* | O(log n)* | O(log n)* | تمثيل هرمي |
| **BST** | يسار أصغر، يمين أكبر | O(log n) avg | O(log n) avg | O(log n) avg | بحث/ترتيب سريع |

```python
# Stack بواسطة list
stack = []
stack.append(1)   # push
stack.pop()        # pop

# Queue بواسطة collections
from collections import deque
q = deque()
q.append(1)         # enqueue
q.popleft()          # dequeue
```

## 2.2 خوارزميات البحث

**Linear Search:** تفحص كل عنصر بالترتيب. O(n).
**Binary Search:** يتطلب مصفوفة **مرتبة**، يقسم النطاق للنصف كل مرة. O(log n).

```python
def binary_search(arr, target):
    low, high = 0, len(arr) - 1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1
```

## 2.3 خوارزميات الترتيب

| الخوارزمية | الفكرة | Time (Best) | Time (Avg/Worst) | Space |
|---|---|---|---|---|
| Bubble Sort | يقارن كل عنصرين متجاورين ويبدلهما | O(n) | O(n²) | O(1) |
| Selection Sort | يبحث عن الأصغر ويضعه بالمكان الصحيح | O(n²) | O(n²) | O(1) |
| Insertion Sort | يبني مصفوفة مرتبة عنصرًا عنصرًا | O(n) | O(n²) | O(1) |
| Merge Sort | Divide & Conquer، يقسم ثم يدمج | O(n log n) | O(n log n) | O(n) |
| Quick Sort | يختار Pivot ويقسم حوله | O(n log n) | O(n²) | O(log n) |

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    return result + left[i:] + right[j:]
```

## 2.4 Big-O — تحليل التعقيد

| الرمز | الاسم | مثال |
|---|---|---|
| O(1) | ثابت | الوصول لعنصر بمصفوفة عبر index |
| O(log n) | لوغاريتمي | Binary Search |
| O(n) | خطي | حلقة واحدة على كل العناصر |
| O(n log n) | شبه خطي | Merge Sort |
| O(n²) | تربيعي | حلقتان متداخلتان |
| O(2ⁿ) | أُسي | Recursive Fibonacci بدون تحسين |

```python
for i in range(n):        # O(n)
    for j in range(n):    # داخل حلقة أخرى => O(n²)
        print(i, j)
```

### ⚠️ أخطاء شائعة
- الخلط بين O(n) و O(n²) عند وجود حلقات متداخلة تعمل على مدخلات مختلفة (أحيانًا تكون O(n*m) وليس O(n²)).
- نسيان أن Binary Search يتطلب مصفوفة مرتبة مسبقًا.
- الاعتقاد أن Quick Sort دائمًا أسرع من Merge Sort (أسوأ حالة له O(n²)).

### أسئلة اختبار
1. ما تعقيد الكود: `for i in range(n): print(i)` ثم `for j in range(n): print(j)` (حلقتان منفصلتان، ليستا متداخلتين)؟
2. متى تُفضّل Linked List على Array؟
3. رتّب: Bubble Sort, Merge Sort, Binary Search من الأبطأ للأسرع من ناحية Time Complexity.

---

# 📐 PART 3 — Mathematics for AI 🟠

## 3.1 Linear Algebra

| مصطلح | AR | مثال |
|---|---|---|
| Scalar | عدد مفرد | 5 |
| Vector | متجه (مصفوفة 1D) | [1, 2, 3] |
| Matrix | مصفوفة 2D | [[1,2],[3,4]] |
| Dot Product | الضرب النقطي | [1,2]·[3,4] = 1×3+2×4 = 11 |
| Transpose | القلب (صفوف↔أعمدة) | Aᵀ |
| Identity Matrix | مصفوفة الوحدة (قطرها 1) | [[1,0],[0,1]] |

**مثال Matrix Multiplication يدوي:**
```
A = [[1, 2],       B = [[5, 6],
     [3, 4]]            [7, 8]]

A × B = [[1×5+2×7, 1×6+2×8],   = [[19, 22],
         [3×5+4×7, 3×6+4×8]]     [43, 50]]
```
*قاعدة:* عدد أعمدة A يجب أن يساوي عدد صفوف B.

## 3.2 Calculus + Gradient Descent

**Derivative (المشتقة):** معدل تغيّر الدالة. **Gradient:** مشتقة دالة متعددة المتغيرات (اتجاه أكبر ازدياد).

**Gradient Descent خطوة بخطوة (مثال مبسط):**
لنفترض `Loss = (w - 4)²`، نريد إيجاد `w` الذي يجعل Loss أصغر ما يمكن.

```
Gradient = d(Loss)/dw = 2(w - 4)
Learning Rate = 0.1
w البداية = 0

Step 1: gradient = 2(0-4) = -8   → w = 0 - 0.1×(-8) = 0.8
Step 2: gradient = 2(0.8-4) = -6.4 → w = 0.8 - 0.1×(-6.4) = 1.44
Step 3: gradient = 2(1.44-4) = -5.12 → w = 1.44 + 0.512 = 1.952
...
يستمر w بالاقتراب تدريجيًا من 4 (القيمة المثلى)
```

**Update Rule:** `w_new = w_old - learning_rate × gradient`

## 3.3 Probability & Statistics

| مصطلح | AR | صيغة/شرح |
|---|---|---|
| Mean | الوسط الحسابي | مجموع القيم ÷ عددها |
| Median | الوسيط | القيمة الوسطى بعد الترتيب |
| Mode | المنوال | القيمة الأكثر تكرارًا |
| Variance | التباين | متوسط مربعات الفروق عن المتوسط |
| Std Deviation | الانحراف المعياري | جذر التباين |
| Conditional Probability | احتمال شرطي | P(A\|B) = P(A∩B)/P(B) |
| Bayes' Theorem | نظرية بايز | P(A\|B) = P(B\|A)×P(A) / P(B) |

**مثال:** بيانات = [2, 4, 4, 6]
- Mean = (2+4+4+6)/4 = 4
- Variance = ((2-4)²+(4-4)²+(4-4)²+(6-4)²)/4 = (4+0+0+4)/4 = 2
- Std Dev = √2 ≈ 1.41

### أسئلة اختبار
1. احسب Mean وVariance للبيانات: [1, 3, 5, 7]
2. اضرب المصفوفتين: A=[[2,0],[1,3]] × B=[[1,1],[0,1]]
3. إذا كان w=2، Loss=(w-5)², Learning Rate=0.5، ما قيمة w بعد خطوة Gradient Descent واحدة؟

---

# 🗄️ PART 4 — Database & SQL 🔴

## 4.1 أساسيات SQL

```sql
SELECT name, age FROM Users WHERE age > 18 ORDER BY age DESC LIMIT 5;

SELECT department, COUNT(*) FROM Employees
GROUP BY department HAVING COUNT(*) > 3;

INSERT INTO Users (name, age) VALUES ('Ali', 25);
UPDATE Users SET age = 26 WHERE name = 'Ali';
DELETE FROM Users WHERE age < 0;
```

## 4.2 JOINs (الأهم في الاختبار)

جدول `Users(id, name)` وجدول `Orders(id, user_id, product)`:

| نوع الـ JOIN | يُرجع |
|---|---|
| INNER JOIN | فقط الصفوف المتطابقة في الجدولين |
| LEFT JOIN | كل صفوف الجدول الأيسر + المتطابق من الأيمن (NULL إن لم يوجد) |
| RIGHT JOIN | عكس LEFT JOIN |
| FULL OUTER JOIN | كل الصفوف من الجدولين (NULL حيث لا تطابق) |

```sql
SELECT Users.name, Orders.product
FROM Users
INNER JOIN Orders ON Users.id = Orders.user_id;
```

## 4.3 مفاهيم أساسية

- **Primary Key:** يحدد كل صف بشكل فريد.
- **Foreign Key:** يربط جدولًا بآخر عبر Primary Key الجدول الآخر.
- **Aggregate Functions:** `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.
- **NULL:** يعني "لا قيمة"، وليس صفر أو نص فارغ.

### أسئلة اختبار
1. اكتب استعلامًا يُرجع عدد الطلبات لكل مستخدم (اسم المستخدم + العدد).
2. ما الفرق بين `WHERE` و `HAVING`؟
3. متى تستخدم LEFT JOIN بدلًا من INNER JOIN؟

---

# 🐧 PART 5 — Linux 🟡

| الأمر | الوظيفة |
|---|---|
| `pwd` | طباعة المسار الحالي |
| `ls -la` | عرض الملفات (بالتفصيل، ملفات مخفية) |
| `cd` | تغيير المجلد |
| `mkdir` / `touch` | إنشاء مجلد / ملف |
| `cp` / `mv` / `rm` | نسخ / نقل-إعادة تسمية / حذف |
| `cat` / `head` / `tail` | عرض محتوى ملف (كامل / أول / آخر أسطر) |
| `grep "text" file` | البحث عن نص داخل ملف |
| `find . -name "*.py"` | البحث عن ملفات بشرط |
| `chmod 755 file` | تغيير صلاحيات الملف |
| `ps aux` / `top` | عرض العمليات الجارية |
| `kill PID` | إنهاء عملية |
| `sudo` | تنفيذ أمر بصلاحيات المدير |

**File Permissions:** `rwx` = read/write/execute، لكل من (owner, group, others). مثال: `chmod 755` = owner: rwx, group: r-x, others: r-x.

**Pipes & Redirection:** `command1 | command2` يمرر مخرجات الأول كمدخلات للثاني. `>` يكتب لملف (يستبدل)، `>>` يضيف للنهاية.

### أسئلة اختبار
1. ما الأمر لعرض آخر 10 أسطر من ملف log؟
2. ما الأمر للبحث عن كلمة "error" داخل ملف باسم app.log؟
3. ما الفرق بين `>` و `>>`؟

---

# 🌐 PART 6 — Networking 🟢

| مصطلح | شرح |
|---|---|
| IP Address | عنوان فريد لجهاز على الشبكة |
| Port | رقم يحدد أي خدمة/تطبيق على الجهاز (مثل 80 لـ HTTP) |
| TCP | بروتوكول موثوق (يضمن وصول البيانات، أبطأ) |
| UDP | بروتوكول أسرع لكن بلا ضمان وصول (يُستخدم بالبث المباشر) |
| HTTP | بروتوكول نقل صفحات الويب (غير مشفر) |
| HTTPS | HTTP + تشفير (SSL/TLS) |
| DNS | يترجم اسم النطاق إلى IP |

**رحلة طلب HTTP:**
```
Browser → DNS (يحول اسم الموقع إلى IP) → TCP connection → HTTP Request → Server يعالج → HTTP Response → Browser يعرض الصفحة
```

**GET vs POST:** GET يطلب بيانات (لا يُغيّر شيئًا، البيانات بالـ URL). POST يرسل بيانات لإنشاء/تعديل شيء (البيانات بالـ body، أكثر أمانًا للبيانات الحساسة).

### أسئلة اختبار
1. ما الفرق الرئيسي بين TCP و UDP؟
2. لماذا HTTPS أكثر أمانًا من HTTP؟
3. ما وظيفة DNS بالضبط؟

---

# 🧠 PART 7 — Logical Reasoning 🟠

**مثال سهل:** أكمل السلسلة: `2, 4, 6, 8, __`
**مثال متوسط:** أكمل السلسلة: `1, 1, 2, 3, 5, 8, __` (فيبوناتشي)
**مثال صعب:** إذا كان كل A هو B، وبعض B هو C، هل بالضرورة بعض A هو C؟ (فكّر بعناية - الإجابة: لا، ليس بالضرورة)

**نصيحة:** في أسئلة Number Sequences ابحث أولًا عن: فرق ثابت (arithmetic)، نسبة ثابتة (geometric)، أو نمط تراكمي (كل حد = مجموع سابقين).

### أسئلة اختبار
1. أكمل: `3, 6, 12, 24, __`
2. إذا كانت "القطة" ترتبط بـ"الحليب" كما ترتبط "النحلة" بـ ___ ؟
3. في مجموعة من 5 أشخاص يتصافحون جميعًا مرة واحدة مع بعضهم، كم عدد المصافحات الكلي؟

---

# 🇬🇧 PART 8 — Technical English 🟡

| EN | AR |
|---|---|
| Variable | متغير |
| Function | دالة |
| Parameter / Argument | معامل (بالتعريف) / وسيط (بالاستدعاء) |
| Loop | حلقة تكرار |
| Array | مصفوفة |
| Algorithm | خوارزمية |
| Complexity | تعقيد |
| Query | استعلام |
| Model | نموذج |
| Dataset | مجموعة بيانات |
| Training | تدريب |
| Prediction | تنبؤ |
| Feature | خاصية/ميزة |
| Label | تصنيف/تسمية |
| Loss | دالة الخسارة |
| Accuracy | الدقة |

**نص تقني قصير للتدريب:**
> "A function takes parameters as input and returns a value as output. In machine learning, a model is trained on a dataset using features to predict a label."

**أسئلة فهم:**
1. What does a function return?
2. What is the relationship between "features" and "label" in this text?
3. Translate: "trained on a dataset"

---

# 🤖 PART 9 — AI Fundamentals 🔴

## 9.1 AI vs ML vs Deep Learning

```
AI (الذكاء الاصطناعي) — المفهوم الأشمل: أي نظام يحاكي الذكاء البشري
  └─ Machine Learning — النظام يتعلم من البيانات بدل أن يُبرمَج يدويًا
        └─ Deep Learning — ML باستخدام شبكات عصبية متعددة الطبقات
```

## 9.2 أنواع التعلم

| النوع | الفكرة | مثال |
|---|---|---|
| Supervised Learning | تعلّم من بيانات مع إجابات صحيحة (labels) | تصنيف بريد Spam/Not Spam |
| Unsupervised Learning | تعلّم من بيانات بلا labels، اكتشاف أنماط | تجميع العملاء (Clustering) |
| Reinforcement Learning | تعلّم عبر تجربة وخطأ ومكافآت | تدريب روبوت على المشي |

## 9.3 مفاهيم أساسية

- **Overfitting:** النموذج يحفظ بيانات التدريب لكن يفشل مع بيانات جديدة.
- **Underfitting:** النموذج بسيط جدًا فلا يتعلم حتى النمط من بيانات التدريب.
- **Training/Validation/Testing:** تقسيم البيانات لتدريب النموذج، ضبط إعداداته، ثم تقييمه النهائي.

## 9.4 الخوارزميات الأساسية

| الخوارزمية | تحل أي مشكلة؟ | متى تُستخدم |
|---|---|---|
| Linear Regression | التنبؤ بقيمة رقمية مستمرة | توقع سعر بيت |
| Logistic Regression | التصنيف الثنائي (0/1) | هل البريد spam أم لا |
| Decision Tree | تصنيف/انحدار عبر أسئلة متسلسلة | قرارات قابلة للتفسير |
| K-Means | تجميع البيانات بلا labels | تقسيم العملاء لفئات |
| Neural Networks | مشاكل معقدة غير خطية | التعرف على الصور، NLP |

## 9.5 الشبكات العصبية

```
Input Layer → Hidden Layer(s) → Output Layer

كل Neuron: output = Activation( Σ(weight × input) + bias )

Forward Propagation: البيانات تمر من الإدخال للإخراج، تُحسب Prediction
Loss: الفرق بين Prediction والقيمة الصحيحة
Backpropagation: الخطأ يُعاد توزيعه للخلف لتحديث Weights عبر Gradient Descent
```

### أسئلة اختبار
1. ما الفرق بين Supervised و Unsupervised Learning؟ أعطِ مثالًا لكل منهما.
2. لماذا يُعتبر Overfitting مشكلة؟ كيف نتجنبه (اذكر طريقة واحدة)؟
3. ما دور Activation Function في الشبكة العصبية؟

---

# 💻 PART 10 — Practical Prep

## 10.1 مسائل برمجة (Easy → Hard)

**Easy:**
```python
# Reverse a string
def reverse_string(s):
    return s[::-1]

# Check palindrome
def is_palindrome(s):
    return s == s[::-1]
```

**Medium:**
```python
# Two Sum
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        if target - n in seen:
            return [seen[target - n], i]
        seen[n] = i
```

**Hard:**
```python
# Fibonacci بكفاءة (Dynamic Programming)
def fib(n, memo={}):
    if n <= 1:
        return n
    if n not in memo:
        memo[n] = fib(n-1, memo) + fib(n-2, memo)
    return memo[n]
```

## 10.2 Git الأساسي

| الأمر | الوظيفة |
|---|---|
| `git init` | إنشاء repo جديد |
| `git clone <url>` | نسخ repo موجود |
| `git status` | حالة الملفات الحالية |
| `git add .` | تجهيز التعديلات للـ commit |
| `git commit -m "msg"` | حفظ التعديلات |
| `git push` / `git pull` | رفع/سحب التعديلات من remote |
| `git branch` / `git checkout -b name` | عرض/إنشاء فروع |
| `git merge` | دمج فرع بآخر |

**Git vs GitHub:** Git هو نظام تحكم بالإصدارات (يعمل محليًا). GitHub منصة سحابية لاستضافة مستودعات Git والتعاون عليها.

## 10.3 APIs

```python
# مثال FastAPI بسيط
from fastapi import FastAPI
app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id, "name": "Ali"}
```

| HTTP Method | الاستخدام |
|---|---|
| GET | جلب بيانات |
| POST | إنشاء مورد جديد |
| PUT | تحديث كامل لمورد |
| PATCH | تحديث جزئي |
| DELETE | حذف مورد |

**Status Codes:** `200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`, `500 Server Error`.

---

# 🎤 PART 11 — نصائح المقابلة الشخصية

- **Tell me about yourself:** ركّز على (خلفيتك التقنية → مشروع أو إنجاز محدد → لماذا AI Engineering تحديدًا). لا تسرد سيرتك الذاتية حرفيًا.
- **Weaknesses:** اذكر ضعفًا حقيقيًا + ماذا تفعل حاليًا لتحسينه (لا تقل "أنا كمالي مفرط" — إجابة محفوظة ومكشوفة).
- **How do you work under pressure:** أعطِ مثالًا واقعيًا محددًا بدل إجابة عامة.

---

# 📊 خطوتك التالية

هذا الملف مرجع للمراجعة السريعة فقط. للوصول فعليًا لمستوى اجتياز الاختبار، أنت تحتاج:

1. **اختبار تشخيصي حقيقي** (الذي بدأناه) — لمعرفة نقاط ضعفك الفعلية بدقة.
2. **تدريب تفاعلي** — أسئلة تنتظر إجابتك، ثم تصحيح وتغذية راجعة (هذا ما يبني الفهم الحقيقي وليس القراءة السلبية).
3. **Mock Exams** تحت ضغط وقت حقيقي.

**قرار عملي الآن:** هل تريد أن نكمل الاختبار التشخيصي من حيث توقفنا (الأسئلة 2-20 في Python)، أم نبدأ مباشرة بدرس تفاعلي في أول موضوع 🔴 Critical؟
