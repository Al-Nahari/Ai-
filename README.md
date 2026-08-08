# 🎯 الدليل الشامل الموسّع — PAEP AI Engineering Admission

> هذا الدليل نسخة موسّعة من الملخص الأصلي في مستودع `Al-Nahari/Ai-`. الهدف: تحويل كل نقطة من "تذكير سريع" إلى **شرح كافٍ لفهم المفهوم من الصفر**، مع أمثلة إضافية، رسومات توضيحية نصية، أخطاء شائعة، وأسئلة مع إجابات نموذجية في نهاية كل قسم (بدلًا من ترك الأسئلة بلا حل).

**مفتاح الأولويات:** 🔴 Critical | 🟠 High | 🟡 Medium | 🟢 Low

**كيف تستخدم هذا الدليل:**
1. اقرأ كل قسم مرة أولى بسرعة لتكوين خريطة ذهنية.
2. ارجع وطبّق كل مثال كود بنفسك (لا تكتفِ بالقراءة).
3. حاول حل أسئلة الاختبار **قبل** النظر إلى الإجابة.
4. استخدم جدول المصطلحات في كل قسم كبطاقات مراجعة (Flashcards).

---

# 🐍 PART 1 — Python & Programming Fundamentals 🔴

## 1.1 المتغيرات وأنواع البيانات

**الفكرة الأساسية:** المتغير (Variable) اسم يُشير إلى مكان في الذاكرة يخزّن قيمة. بايثون لغة **Dynamically Typed** — لا تحتاج لتحديد نوع المتغير عند التصريح، لأن النوع يُحدَّد وقت التشغيل حسب القيمة المُسندة، وليس وقت الكتابة (بعكس C# أو Java).

```python
x = 5          # int
y = 3.14       # float
name = "Ali"   # str
is_valid = True  # bool

x = "الآن أصبح نصًا"  # مسموح، لأن bayithon dynamically typed
```

| مصطلح EN | AR |
|---|---|
| Variable | متغير |
| Assignment | إسناد |
| Constant | ثابت |
| int / float / str / bool | عدد صحيح / عدد عشري / نص / منطقي |
| list / tuple / set / dict | قائمة / صف ثابت / مجموعة / قاموس |
| None | لا قيمة |
| Mutable / Immutable | قابل للتغيير / غير قابل للتغيير |

**الفرق بين المجموعات (بالتفصيل):**

| البنية | قابلة للتعديل | ترتيب | تكرار مسموح | Syntax | مثال استخدام |
|---|---|---|---|---|---|
| list | ✅ | ✅ | ✅ | `[1, 2, 3]` | قائمة مهام قابلة للتعديل |
| tuple | ❌ | ✅ | ✅ | `(1, 2, 3)` | إحداثيات ثابتة (x, y) |
| set | ✅ | ❌ | ❌ | `{1, 2, 3}` | إزالة التكرارات بسرعة |
| dict | ✅ | ✅ (من 3.7+) | مفاتيح فريدة | `{"a": 1}` | تخزين بيانات مرتبطة (key→value) |

**لماذا نستخدم tuple بدل list أحيانًا؟**
- أسرع قليلًا في الإنشاء والوصول لأن بايثون يعرف أن حجمها لن يتغيّر.
- تُستخدم كـ dictionary key (لأن dict keys يجب أن تكون immutable)، بينما list لا يمكن استخدامها كمفتاح.

```python
coords = {}
coords[(0, 0)] = "origin"   # ✅ tuple كمفتاح
# coords[[0, 0]] = "origin" # ❌ TypeError: unhashable type 'list'
```

## 1.2 العمليات والشروط والحلقات

```python
# Operators
5 // 2   # => 2  (قسمة صحيحة / floor division)
5 % 2    # => 1  (باقي القسمة / modulo)
5 ** 2   # => 25 (أس / power)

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
        continue   # يتخطى هذه الدورة فقط
    if i == 4:
        break      # يوقف الحلقة كليًا
    print(i)
```

**List Comprehension (اختصار قوي جدًا وشائع في الاختبارات):**

```python
squares = [x**2 for x in range(10)]              # [0,1,4,9,...,81]
evens   = [x for x in range(20) if x % 2 == 0]   # فلترة بالشرط
pairs   = [(x, y) for x in range(3) for y in range(2)]  # حلقتان متداخلتان

# مكافئها التقليدي:
squares = []
for x in range(10):
    squares.append(x**2)
```

## 1.3 الدوال (Functions)

```python
def add(a, b=10):     # b قيمة افتراضية (default argument)
    return a + b

add(5)        # => 15  (يستخدم default)
add(5, 20)    # => 25

square = lambda x: x ** 2   # دالة مجهولة الاسم (anonymous function)

def greet(*args, **kwargs):   # args: قائمة مفتوحة، kwargs: قاموس مفتوح
    print(args)     # tuple
    print(kwargs)   # dict

greet(1, 2, name="Ali")   # args=(1,2), kwargs={'name': 'Ali'}
```

**Scope (نطاق المتغير):** المتغير المعرَّف داخل الدالة (`local`) لا يُرى خارجها. المتغير خارج كل الدوال (`global`) يُرى في كل مكان، إلا إذا احتجت `global` keyword لتعديله من داخل دالة:

```python
counter = 0
def increment():
    global counter
    counter += 1   # بدون global، ستحصل على UnboundLocalError
```

**Generators (مفهوم متقدم يظهر أحيانًا):** بدل إرجاع قائمة كاملة دفعة واحدة، `yield` يُرجع القيم واحدة تلو الأخرى، مما يوفر الذاكرة مع بيانات كبيرة.

```python
def count_up_to(n):
    i = 1
    while i <= n:
        yield i
        i += 1

for num in count_up_to(5):
    print(num)   # 1 2 3 4 5، دون تخزين القائمة كاملة بالذاكرة
```

## 1.4 Strings

```python
s = "Hello World"
s[0:5]     # "Hello"   (slicing: start:stop)
s[-1]      # "d"       (آخر حرف)
s.upper()  # "HELLO WORLD"
s.lower()  # "hello world"
s.strip()  # يزيل الفراغات من الطرفين
s.replace("World", "Python")  # "Hello Python"
s.split()  # ["Hello", "World"]
"-".join(["a", "b", "c"])  # "a-b-c"
f"Value: {x}"   # f-string formatting (الأشيع حاليًا)
```

## 1.5 Exceptions

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print("Error:", e)
except (TypeError, ValueError) as e:   # التقاط أكثر من نوع خطأ
    print("Other error:", e)
else:
    print("ينفّذ فقط إذا لم يحدث خطأ")
finally:
    print("هذا يعمل دائمًا، حدث خطأ أو لا")
```

**لماذا finally مهم؟** يُستخدم لتنظيف الموارد (إغلاق ملف، قطع اتصال قاعدة بيانات) بغض النظر عن نجاح أو فشل العملية.

## 1.6 OOP (البرمجة كائنية التوجه)

| مصطلح | شرح |
|---|---|
| Class | القالب/المخطط (Blueprint) |
| Object (Instance) | نسخة فعلية من الكلاس |
| `self` | يشير للكائن نفسه (يُمرَّر تلقائيًا) |
| Encapsulation | إخفاء التفاصيل الداخلية، كشف واجهة فقط |
| Inheritance | وراثة خصائص وسلوك كلاس آخر |
| Polymorphism | نفس اسم الدالة، سلوك مختلف حسب الكلاس |
| Abstraction | إظهار الضروري فقط، إخفاء التعقيد |

```python
class Animal:
    def __init__(self, name):   # Constructor — يُستدعى عند إنشاء الكائن
        self.name = name

    def speak(self):
        print(f"{self.name} makes a sound")

class Dog(Animal):              # Inheritance
    def speak(self):            # Polymorphism (Method Overriding)
        print(f"{self.name} barks")

class Cat(Animal):
    def speak(self):
        print(f"{self.name} meows")

animals = [Dog("Rex"), Cat("Mimi")]
for a in animals:
    a.speak()   # كل كائن يستدعي نسخته الخاصة من speak — هذا جوهر Polymorphism
```

**Encapsulation عمليًا في بايثون:**

```python
class Account:
    def __init__(self, balance):
        self._balance = balance      # اصطلاح: underscore واحد = "protected" (تنبيه فقط)
        self.__pin = "1234"          # underscore مزدوج = "private" حقيقيًا (name mangling)

    def deposit(self, amount):
        if amount > 0:
            self._balance += amount
```

### ⚠️ أخطاء شائعة
- الخلط بين `=` (إسناد) و `==` (مقارنة).
- نسيان `self` في تعريف methods داخل class.
- الاعتقاد أن `list` copy بـ `y = x` ينسخ القيم — في الحقيقة ينسخ المرجع (reference)، فتعديل `y` يعدّل `x` أيضًا. الحل: `y = x.copy()` أو `y = x[:]`.
- الخلط بين `list` (mutable) و `tuple` (immutable).
- استخدام mutable default argument مثل `def f(items=[])` — القيمة الافتراضية تُشارَك بين كل الاستدعاءات! الحل: استخدم `None` ثم أنشئ القائمة داخل الدالة.

### 📝 أسئلة اختبار + الإجابات

**س1:** ما ناتج `print(type([1,2,3]))`؟
> **الإجابة:** `<class 'list'>`

**س2:** ما الفرق بين `append()` و `extend()` في list؟
> **الإجابة:** `append(x)` يضيف `x` كعنصر واحد (حتى لو كان list)، بينما `extend(x)` يضيف كل عنصر من `x` بشكل منفصل. مثال: `[1,2].append([3,4])` → `[1,2,[3,4]]`، بينما `[1,2].extend([3,4])` → `[1,2,3,4]`.

**س3:** لماذا `tuple` أسرع من `list` في بعض الحالات؟
> **الإجابة:** لأن بايثون يعرف مسبقًا أن حجم tuple ثابت ولن يتغيّر، فلا يحتاج لحجز ذاكرة إضافية للنمو المستقبلي كما يفعل مع list.

---

# 🧮 PART 2 — Data Structures & Algorithms 🔴

## 2.1 بنى البيانات الأساسية

**لماذا هذا القسم مهم جدًا؟** اختيار بنية البيانات الخاطئة يمكن أن يحوّل خوارزمية من O(1) إلى O(n) دون أن تلاحظ، مما يبطئ النظام بشكل كارثي مع نمو البيانات.

| البنية | الفكرة | Access | Insert | Search | متى تُستخدم |
|---|---|---|---|---|---|
| **Array/List** | عناصر متتالية بالذاكرة | O(1) | O(n) | O(n) | بيانات مرتبة يُصل إليها بالفهرس |
| **Linked List** | كل عنصر يشير للتالي | O(n) | O(1) | O(n) | إدراج/حذف متكرر بلا حاجة لفهرسة |
| **Stack (LIFO)** | آخر داخل = أول خارج | - | O(1) | O(n) | Undo، تقييم التعابير، Call stack |
| **Queue (FIFO)** | أول داخل = أول خارج | - | O(1) | O(n) | طوابير الانتظار، معالجة المهام |
| **Hash Table/Dict** | key → value عبر hashing | O(1) avg | O(1) avg | O(1) avg | بحث سريع جدًا |
| **Binary Tree** | كل عقدة ≤ طفلين | O(log n)* | O(log n)* | O(log n)* | تمثيل هرمي |
| **BST** | يسار أصغر، يمين أكبر | O(log n) avg | O(log n) avg | O(log n) avg | بحث/ترتيب سريع |
| **Graph** | عُقد (Nodes) وحواف (Edges) | - | O(1) | O(V+E) | شبكات، خرائط، علاقات معقدة |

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

**كيف يعمل Hash Table داخليًا (فهم مبسّط):**
```
key "Ali" → Hash Function → رقم (مثلًا 42) → يُخزَّن في الخانة رقم 42 من المصفوفة الداخلية
```
عند التصادم (Collision) — أي أن مفتاحين مختلفين يُنتجان نفس الرقم — تُستخدم طرق مثل **Chaining** (قائمة مرتبطة داخل نفس الخانة) لحل المشكلة. هذا سبب أن الأداء O(1) هو "متوسط" (average) وليس مضمونًا دائمًا.

## 2.2 خوارزميات البحث

**Linear Search:** تفحص كل عنصر بالترتيب من البداية للنهاية. O(n). تعمل مع أي بيانات (مرتبة أو غير مرتبة).

**Binary Search:** يتطلب مصفوفة **مرتبة مسبقًا**، يقسم النطاق للنصف كل مرة، مقارنةً بالعنصر الأوسط. O(log n).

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

**تتبّع بصري لـ Binary Search:** بحث عن `7` في `[1,3,5,7,9,11,13]`:
```
[1,3,5,7,9,11,13]   low=0 high=6 mid=3 → arr[3]=7 ✅ وُجد فورًا
```
لو كنا نبحث عن `13`:
```
mid=3 → arr[3]=7 < 13 → low=4
mid=5 → arr[5]=11 < 13 → low=6
mid=6 → arr[6]=13 ✅ وُجد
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

**لماذا Merge Sort "مستقر" (Stable) بينما Quick Sort ليس دائمًا كذلك؟** Stability تعني أن العناصر المتساوية في القيمة تحافظ على ترتيبها النسبي الأصلي بعد الترتيب. هذا مهم عند ترتيب بيانات بعدة مفاتيح (مثال: ترتيب موظفين حسب القسم ثم الاسم).

## 2.4 Recursion (الاستدعاء الذاتي)

مفهوم أساسي يظهر بكثرة في الأسئلة العملية: الدالة تستدعي نفسها حتى تصل لحالة أساسية (Base Case) توقف التكرار.

```python
def factorial(n):
    if n <= 1:          # Base Case — بدونها: RecursionError (Stack Overflow)
        return 1
    return n * factorial(n - 1)   # Recursive Case

factorial(5)  # 5*4*3*2*1 = 120
```

**كل استدعاء recursive يُضاف لـ Call Stack:**
```
factorial(5)
  factorial(4)
    factorial(3)
      factorial(2)
        factorial(1) → يُرجع 1
      → يُرجع 2*1=2
    → يُرجع 3*2=6
  → يُرجع 4*6=24
→ يُرجع 5*24=120
```

## 2.5 Big-O — تحليل التعقيد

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

**قاعدة سريعة:** عند تحليل الكود، اسأل "كم مرة يتكرر الجزء الأبطأ؟" مع تجاهل الثوابت والحدود الأصغر (O(2n+5) تُبسَّط إلى O(n)).

### ⚠️ أخطاء شائعة
- الخلط بين O(n) و O(n²) عند وجود حلقات متداخلة تعمل على مدخلات مختلفة (أحيانًا تكون O(n×m) وليس O(n²)).
- نسيان أن Binary Search يتطلب مصفوفة مرتبة مسبقًا.
- الاعتقاد أن Quick Sort دائمًا أسرع من Merge Sort (أسوأ حالة له O(n²) عند اختيار Pivot سيء).
- نسيان الـ Base Case في recursion، مما يسبب Stack Overflow.

### 📝 أسئلة اختبار + الإجابات

**س1:** ما تعقيد: `for i in range(n): print(i)` ثم `for j in range(n): print(j)` (حلقتان منفصلتان، ليستا متداخلتين)؟
> **الإجابة:** O(n) + O(n) = O(2n) والتي تُبسَّط إلى **O(n)**، وليست O(n²)، لأن الحلقتين غير متداخلتين.

**س2:** متى تُفضّل Linked List على Array؟
> **الإجابة:** عندما تحتاج إدراج/حذف متكرر في بداية أو وسط البيانات (O(1) في Linked List مقابل O(n) في Array بسبب إزاحة العناصر)، وعندما لا تحتاج وصولًا عشوائيًا سريعًا بالفهرس.

**س3:** رتّب: Bubble Sort, Merge Sort, Binary Search من الأبطأ للأسرع من ناحية Time Complexity (للحالة العامة/المتوسطة).
> **الإجابة:** Bubble Sort O(n²) (الأبطأ) → Merge Sort O(n log n) → Binary Search O(log n) (الأسرع). لاحظ أن Binary Search يحل مشكلة مختلفة (بحث لا ترتيب)، لكن من ناحية النمو الزمني هو الأسرع.

---
# 📐 PART 3 — Mathematics for AI 🟠

## 3.1 Linear Algebra

**لماذا الجبر الخطي أساس الذكاء الاصطناعي؟** كل بيانات (صور، نصوص، أرقام) تُمثَّل داخل النماذج كـ Vectors و Matrices، وكل عملية تدريب (Forward Pass) هي فعليًا سلسلة من عمليات ضرب مصفوفات.

| مصطلح | AR | مثال |
|---|---|---|
| Scalar | عدد مفرد | 5 |
| Vector | متجه (مصفوفة 1D) | [1, 2, 3] |
| Matrix | مصفوفة 2D | [[1,2],[3,4]] |
| Dot Product | الضرب النقطي | [1,2]·[3,4] = 1×3+2×4 = 11 |
| Transpose | القلب (صفوف↔أعمدة) | Aᵀ |
| Identity Matrix | مصفوفة الوحدة (قطرها 1) | [[1,0],[0,1]] |
| Norm | طول المتجه | ‖[3,4]‖ = √(3²+4²) = 5 |

**مثال Matrix Multiplication يدوي:**
```
A = [[1, 2],       B = [[5, 6],
     [3, 4]]            [7, 8]]

A × B = [[1×5+2×7, 1×6+2×8],   = [[19, 22],
         [3×5+4×7, 3×6+4×8]]     [43, 50]]
```
*قاعدة:* عدد أعمدة A يجب أن يساوي عدد صفوف B. الناتج بأبعاد (صفوف A × أعمدة B).

**لماذا Dot Product مهم في ML؟** حساب `weights · inputs` هو جوهر كل Neuron في الشبكة العصبية — هو ما يجمع كل المدخلات المرجّحة بأوزانها في رقم واحد قبل تطبيق Activation Function.

## 3.2 Calculus + Gradient Descent

**Derivative (المشتقة):** معدل تغيّر الدالة عند نقطة معينة — بمعنى آخر، "ما مدى حساسية الخرج لتغيّر بسيط بالمدخل؟"

**Gradient:** تعميم المشتقة لدالة متعددة المتغيرات — متجه يشير لاتجاه أكبر ازدياد للدالة. في التعلم الآلي نتحرك **عكس** اتجاه الـ Gradient لأننا نريد **تقليل** الخطأ (Loss)، وليس زيادته.

**Gradient Descent خطوة بخطوة (مثال مبسط):**
لنفترض `Loss = (w - 4)²`، نريد إيجاد `w` الذي يجعل Loss أصغر ما يمكن (القيمة المثلى هي w=4، حيث Loss=0).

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

**تأثير Learning Rate (مفهوم يُسأل عنه كثيرًا):**
- **صغير جدًا:** التقارب بطيء جدًا، يحتاج خطوات كثيرة.
- **كبير جدًا:** قد "يتخطى" (Overshoot) النقطة المثلى ويتذبذب أو يتباعد بدل التقارب.
- **مناسب:** توازن بين السرعة والاستقرار (غالبًا يُختار بالتجربة أو عبر تقنيات مثل Learning Rate Scheduling).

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

**لماذا نستخدم Variance و Std Deviation في ML؟** لقياس مدى "تشتت" البيانات — أساس عمليات مثل Normalization (توحيد المقياس بين الـ Features المختلفة قبل التدريب).

### 📝 أسئلة اختبار + الإجابات

**س1:** احسب Mean وVariance للبيانات: [1, 3, 5, 7]
> **الإجابة:** Mean = (1+3+5+7)/4 = 4. Variance = ((1-4)²+(3-4)²+(5-4)²+(7-4)²)/4 = (9+1+1+9)/4 = **5**.

**س2:** اضرب المصفوفتين: A=[[2,0],[1,3]] × B=[[1,1],[0,1]]
> **الإجابة:**
> - الصف1: [2×1+0×0, 2×1+0×1] = [2, 2]
> - الصف2: [1×1+3×0, 1×1+3×1] = [1, 4]
> النتيجة: **[[2,2],[1,4]]**

**س3:** إذا كان w=2، Loss=(w-5)²، Learning Rate=0.5، ما قيمة w بعد خطوة Gradient Descent واحدة؟
> **الإجابة:** Gradient = 2(w-5) = 2(2-5) = -6. w_new = 2 - 0.5×(-6) = 2+3 = **5**. (بالصدفة وصلنا للقيمة المثلى مباشرة بسبب اختيار الأرقام هنا).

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

**ترتيب تنفيذ SQL الفعلي (مهم لفهم WHERE vs HAVING):**
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```
هذا يوضح لماذا `WHERE` يُطبَّق **قبل** التجميع (على الصفوف الفردية)، بينما `HAVING` يُطبَّق **بعد** `GROUP BY` (على المجموعات نفسها).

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

**تصوّر بصري:**
```
INNER JOIN:  Users ∩ Orders           (تقاطع فقط)
LEFT JOIN:   كل Users + تقاطع مع Orders
FULL OUTER:  كل Users + كل Orders
```

## 4.3 مفاهيم أساسية

- **Primary Key:** يحدد كل صف بشكل فريد، لا يقبل NULL ولا التكرار.
- **Foreign Key:** يربط جدولًا بآخر عبر Primary Key الجدول الآخر، يضمن Referential Integrity (لا يمكن إدخال `user_id` غير موجود في جدول Users).
- **Aggregate Functions:** `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.
- **NULL:** يعني "لا قيمة"، وليس صفر أو نص فارغ — لهذا `NULL = NULL` تُعيد `NULL` وليس `TRUE`، ونستخدم `IS NULL` بدل `= NULL`.
- **Normalization (تسوية قاعدة البيانات):** تقسيم الجداول لتقليل التكرار (Redundancy) ومنع تضارب البيانات. القواعد الأساسية:
  - **1NF:** كل خانة تحتوي قيمة واحدة فقط (لا قوائم داخل خانة).
  - **2NF:** لا اعتمادية جزئية (كل عمود يعتمد على المفتاح الكامل، لا جزء منه).
  - **3NF:** لا اعتمادية متعدية (عمود لا يعتمد على عمود آخر ليس مفتاحًا).
- **Index:** بنية بيانات إضافية (غالبًا شجرة B-Tree) تُسرّع البحث في عمود معيّن، على حساب مساحة تخزين إضافية وإبطاء بسيط لعمليات الإدراج/التحديث.
- **Transaction:** مجموعة عمليات تُنفَّذ كوحدة واحدة (إما تنجح كلها أو تفشل كلها) — خصائصها تُختصر بـ **ACID**: Atomicity, Consistency, Isolation, Durability.

### 📝 أسئلة اختبار + الإجابات

**س1:** اكتب استعلامًا يُرجع عدد الطلبات لكل مستخدم (اسم المستخدم + العدد).
> **الإجابة:**
> ```sql
> SELECT Users.name, COUNT(Orders.id) AS order_count
> FROM Users
> LEFT JOIN Orders ON Users.id = Orders.user_id
> GROUP BY Users.name;
> ```
> (استُخدم LEFT JOIN حتى يظهر المستخدمون بدون طلبات بعدد = 0، بدل استبعادهم).

**س2:** ما الفرق بين `WHERE` و `HAVING`؟
> **الإجابة:** `WHERE` يُصفّي الصفوف الفردية **قبل** التجميع (GROUP BY)، ولا يمكنه استخدام دوال تجميعية مثل COUNT مباشرة. `HAVING` يُصفّي المجموعات **بعد** التجميع، ويُستخدم غالبًا مع دوال تجميعية.

**س3:** متى تستخدم LEFT JOIN بدلًا من INNER JOIN؟
> **الإجابة:** عندما تريد الاحتفاظ بكل صفوف الجدول الأيسر حتى لو لم يوجد تطابق في الجدول الأيمن (مثال: عرض كل المستخدمين حتى الذين لم يقدّموا طلبات بعد).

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
| `env` / `export VAR=val` | عرض / تعيين متغيرات البيئة |
| `apt install` / `apt-get update` | تثبيت الحزم / تحديث قوائم الحزم (Debian/Ubuntu) |

**File Permissions:** `rwx` = read/write/execute، لكل من (owner, group, others). مثال: `chmod 755` = owner: rwx (7), group: r-x (5), others: r-x (5).

```
حساب الرقم: r=4, w=2, x=1
rwx = 4+2+1 = 7
r-x = 4+0+1 = 5
r-- = 4+0+0 = 4
```

**Pipes & Redirection:** `command1 | command2` يمرر مخرجات الأول كمدخلات للثاني (Pipe). `>` يكتب لملف (يستبدل المحتوى)، `>>` يضيف للنهاية دون حذف الموجود.

```bash
ps aux | grep python      # اعرض العمليات ثم فلتر على "python" فقط
echo "log entry" >> app.log   # أضف سطر لملف log دون مسح المحتوى القديم
```

### 📝 أسئلة اختبار + الإجابات

**س1:** ما الأمر لعرض آخر 10 أسطر من ملف log؟
> **الإجابة:** `tail app.log` (القيمة الافتراضية 10 أسطر)، أو `tail -n 20 app.log` لعدد مخصص.

**س2:** ما الأمر للبحث عن كلمة "error" داخل ملف باسم app.log؟
> **الإجابة:** `grep "error" app.log` — أضف `-i` لتجاهل حالة الأحرف: `grep -i "error" app.log`.

**س3:** ما الفرق بين `>` و `>>`؟
> **الإجابة:** `>` يستبدل محتوى الملف بالكامل (أو ينشئه إن لم يكن موجودًا)، بينما `>>` يضيف المحتوى الجديد في نهاية الملف دون حذف ما سبق.

---

# 🌐 PART 6 — Networking 🟢

| مصطلح | شرح |
|---|---|
| IP Address | عنوان فريد لجهاز على الشبكة |
| Port | رقم يحدد أي خدمة/تطبيق على الجهاز (مثل 80 لـ HTTP، 443 لـ HTTPS) |
| TCP | بروتوكول موثوق (يضمن وصول البيانات بالترتيب، أبطأ قليلًا) |
| UDP | بروتوكول أسرع لكن بلا ضمان وصول (يُستخدم بالبث المباشر والألعاب) |
| HTTP | بروتوكول نقل صفحات الويب (غير مشفر) |
| HTTPS | HTTP + تشفير (SSL/TLS) |
| DNS | يترجم اسم النطاق إلى IP |
| REST API | نمط تصميم واجهات برمجية عبر HTTP باستخدام الموارد (Resources) وأفعال HTTP القياسية |

**رحلة طلب HTTP:**
```
Browser → DNS (يحول اسم الموقع إلى IP) → TCP connection → HTTP Request → Server يعالج → HTTP Response → Browser يعرض الصفحة
```

**GET vs POST:** GET يطلب بيانات (لا يُغيّر شيئًا على الخادم، البيانات تظهر بالـ URL، قابل للتخزين المؤقت Cache). POST يرسل بيانات لإنشاء/تعديل شيء (البيانات بالـ body، أكثر أمانًا للبيانات الحساسة لأنها لا تظهر بالـ URL أو بسجلات المتصفح).

**TCP Three-Way Handshake (كيف يبدأ الاتصال):**
```
Client → SYN → Server
Client ← SYN-ACK ← Server
Client → ACK → Server
(الاتصال جاهز الآن لنقل البيانات)
```

### 📝 أسئلة اختبار + الإجابات

**س1:** ما الفرق الرئيسي بين TCP و UDP؟
> **الإجابة:** TCP يضمن وصول البيانات بالترتيب الصحيح ويُعيد إرسال الحزم المفقودة (موثوق لكن أبطأ)، بينما UDP يرسل البيانات دون ضمان وصولها أو ترتيبها (أسرع لكن غير موثوق) — مناسب للتطبيقات التي تتحمل فقدان بعض البيانات مقابل السرعة (بث فيديو مباشر، ألعاب أونلاين).

**س2:** لماذا HTTPS أكثر أمانًا من HTTP؟
> **الإجابة:** لأن HTTPS يُشفّر البيانات المتبادلة بين المتصفح والخادم باستخدام SSL/TLS، مما يمنع أي طرف ثالث يعترض الاتصال من قراءة أو تعديل البيانات (مثل كلمات المرور أو بيانات البطاقات).

**س3:** ما وظيفة DNS بالضبط؟
> **الإجابة:** يُترجم أسماء النطاقات المقروءة للبشر (مثل google.com) إلى عناوين IP التي تفهمها الأجهزة والشبكات فعليًا، حتى لا نحتاج لحفظ أرقام IP يدويًا.

---
# 🧠 PART 7 — Logical Reasoning 🟠

**أنواع الأسئلة الشائعة في هذا القسم:**

1. **Number Sequences (متتاليات عددية):**
   - **مثال سهل:** أكمل السلسلة: `2, 4, 6, 8, __` → فرق ثابت (+2) → **10**
   - **مثال متوسط:** أكمل السلسلة: `1, 1, 2, 3, 5, 8, __` (فيبوناتشي: كل حد = مجموع الحدّين السابقين) → **13**
   - **نصيحة:** ابحث أولًا عن: فرق ثابت (arithmetic)، نسبة ثابتة (geometric)، أو نمط تراكمي (كل حد = دالة في الحدود السابقة).

2. **Logical Syllogisms (استدلال منطقي):**
   - **مثال صعب:** إذا كان كل A هو B، وبعض B هو C، هل بالضرورة بعض A هو C؟
   - **الإجابة: لا، ليس بالضرورة.** لأن "بعض B هو C" قد يشير تحديدًا للجزء من B الذي **لا يتقاطع** مع A. فكّر بدوائر Venn: A دائرة كاملة داخل B، لكن C قد يتقاطع مع الجزء من B الذي هو خارج A تمامًا.

3. **Analogies (تناظرات):** "القطة" ترتبط بـ"الحليب" كما ترتبط "النحلة" بـ ___؟ ابحث عن نوع العلاقة أولًا (هنا: الكائن ← الشيء الذي يُنتجه/يرتبط به غذائيًا) ثم طبّقها.

4. **Combinatorics (تباديل وتوافيق) البسيطة:** في مجموعة من `n` أشخاص يتصافحون جميعًا مرة واحدة، عدد المصافحات = `n×(n-1)/2` (لأن كل شخص يصافح البقية، لكن كل مصافحة تُحسب مرة واحدة فقط بين شخصين).

### 📝 أسئلة اختبار + الإجابات

**س1:** أكمل: `3, 6, 12, 24, __`
> **الإجابة:** نمط مضاعفة (×2) → **48**

**س2:** إذا كانت "القطة" ترتبط بـ"الحليب" كما ترتبط "النحلة" بـ ___؟
> **الإجابة:** "العسل" — العلاقة هي (كائن → المنتج المرتبط به المعروف عنه).

**س3:** في مجموعة من 5 أشخاص يتصافحون جميعًا مرة واحدة مع بعضهم، كم عدد المصافحات الكلي؟
> **الإجابة:** `5×4/2 = 10` مصافحة.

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
| Deployment | نشر (وضع النظام قيد الاستخدام الفعلي) |
| Pipeline | سلسلة معالجة متتابعة الخطوات |

**نص تقني قصير للتدريب:**
> "A function takes parameters as input and returns a value as output. In machine learning, a model is trained on a dataset using features to predict a label."

**نصيحة لأسئلة القراءة التقنية:** ركّز على الأفعال الرئيسية (takes, returns, trained, predict) لأنها تحدد العلاقة السببية بين المصطلحات — هذا النمط من الأسئلة يختبر فهمك للعلاقة أكثر من حفظ الكلمات.

**أسئلة فهم + الإجابات:**

**س1:** What does a function return?
> **الإجابة:** A value as output (بناءً على النص: "returns a value as output").

**س2:** What is the relationship between "features" and "label" in this text?
> **الإجابة:** Features are the inputs used by the model to predict the label — the label is the output/target the model is trying to predict.

**س3:** Translate: "trained on a dataset"
> **الإجابة:** "تم تدريبه على مجموعة بيانات" (يشير إلى أن النموذج تعلّم أنماطه من هذه البيانات تحديدًا).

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

- **Overfitting:** النموذج يحفظ بيانات التدريب (بما فيها الضوضاء) لكن يفشل مع بيانات جديدة لم يرها من قبل — أداء ممتاز على Training لكن ضعيف على Test.
- **Underfitting:** النموذج بسيط جدًا فلا يتعلم حتى النمط الأساسي من بيانات التدريب — أداء ضعيف على الاثنين معًا.
- **طرق تقليل Overfitting:** المزيد من البيانات، Regularization (L1/L2)، Dropout (في الشبكات العصبية)، تبسيط النموذج، Early Stopping.
- **Training/Validation/Testing:** تقسيم البيانات لتدريب النموذج (Training)، ضبط إعداداته/Hyperparameters (Validation)، ثم تقييمه النهائي على بيانات لم يرها إطلاقًا (Testing).
- **Bias-Variance Tradeoff:** Bias عالٍ = افتراضات مبسّطة جدًا (Underfitting). Variance عالٍ = حساسية مفرطة لتفاصيل بيانات التدريب (Overfitting). الهدف: توازن بينهما.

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

**لماذا نحتاج Activation Function؟** بدونها، الشبكة بأكملها (مهما زاد عدد طبقاتها) تُصبح رياضيًا مكافئة لدالة خطية واحدة، وتفقد القدرة على تعلم الأنماط المعقدة غير الخطية. أشهر الدوال: `ReLU`, `Sigmoid`, `Tanh`, `Softmax` (للتصنيف متعدد الفئات في الطبقة الأخيرة).

## 9.6 مقاييس تقييم النماذج (Evaluation Metrics)

مهمة خاصة لمسائل التصنيف — لا يكفي الاعتماد على Accuracy وحدها، خصوصًا مع بيانات غير متوازنة (Imbalanced Data):

| المقياس | الصيغة | متى نستخدمه |
|---|---|---|
| Accuracy | (TP+TN) / الكل | عندما تكون الفئات متوازنة |
| Precision | TP / (TP+FP) | عندما تكلفة False Positive عالية (مثال: تصنيف بريد مهم كـ spam خطأً) |
| Recall | TP / (TP+FN) | عندما تكلفة False Negative عالية (مثال: تفويت تشخيص مرض) |
| F1-Score | 2×(Precision×Recall)/(Precision+Recall) | توازن بين Precision و Recall |

*(TP = True Positive, TN = True Negative, FP = False Positive, FN = False Negative)*

### 📝 أسئلة اختبار + الإجابات

**س1:** ما الفرق بين Supervised و Unsupervised Learning؟ أعطِ مثالًا لكل منهما.
> **الإجابة:** Supervised Learning يستخدم بيانات مُصنَّفة مسبقًا (لكل مثال إجابة صحيحة معروفة)، مثال: تصنيف البريد المزعج بناءً على أمثلة سابقة معنونة spam/not-spam. Unsupervised Learning يعمل على بيانات غير مُصنَّفة، والهدف اكتشاف أنماط أو تجمعات بنفسه، مثال: تقسيم العملاء لمجموعات متشابهة (Clustering) دون معرفة مسبقة بالفئات.

**س2:** لماذا يُعتبر Overfitting مشكلة؟ كيف نتجنبه (اذكر طريقة واحدة)؟
> **الإجابة:** لأن النموذج يحفظ تفاصيل وضوضاء بيانات التدريب بدل تعلم النمط العام، فيفشل في التعميم على بيانات جديدة رغم أدائه الممتاز على بيانات التدريب. إحدى الطرق لتجنبه: استخدام Regularization أو Early Stopping أو زيادة حجم بيانات التدريب.

**س3:** ما دور Activation Function في الشبكة العصبية؟
> **الإجابة:** تُدخل اللاخطية (Non-linearity) للشبكة، مما يسمح لها بتعلم أنماط وعلاقات معقدة بين المدخلات والمخرجات؛ بدونها تُصبح الشبكة بأكملها مكافئة لنموذج خطي بسيط بغض النظر عن عدد طبقاتها.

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
*لماذا هذا الحل O(n) وليس O(n²)؟* لأنه يستخدم Hash Table (`seen`) للتحقق من وجود المكمّل (`target - n`) في O(1) بدل حلقة داخلية بحث خطي.

**Hard:**
```python
# Fibonacci بكفاءة (Dynamic Programming / Memoization)
def fib(n, memo={}):
    if n <= 1:
        return n
    if n not in memo:
        memo[n] = fib(n-1, memo) + fib(n-2, memo)
    return memo[n]
```
*لماذا Memoization يُهم؟* الحل الـ recursive الساذج (بدون memo) تعقيده O(2ⁿ) لأنه يعيد حساب نفس القيم مرارًا؛ الـ memoization يخزّن النتائج المحسوبة مسبقًا فيصبح التعقيد O(n).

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

**Git vs GitHub:** Git هو نظام تحكم بالإصدارات (Version Control System) يعمل محليًا على جهازك ويتتبع تاريخ التعديلات. GitHub منصة سحابية لاستضافة مستودعات Git والتعاون عليها مع فريق (Pull Requests, Issues, Actions).

**سير عمل شائع (Feature Branch Workflow):**
```
git checkout -b feature/login    # إنشاء فرع جديد للميزة
# ... تعديل الكود ...
git add . && git commit -m "add login form"
git push origin feature/login
# ثم فتح Pull Request للدمج بعد المراجعة
```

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

**نصيحة:** `401 Unauthorized` تعني أن الهوية غير معروفة أصلًا (مثل عدم إرسال Token صالح)، بينما `403 Forbidden` تعني أن الهوية معروفة لكنها لا تملك الصلاحية للوصول لهذا المورد تحديدًا — فرق شائع يُسأل عنه.

---

# 🎤 PART 11 — نصائح المقابلة الشخصية

- **Tell me about yourself:** ركّز على (خلفيتك التقنية → مشروع أو إنجاز محدد → لماذا AI Engineering تحديدًا). لا تسرد سيرتك الذاتية حرفيًا.
- **Weaknesses:** اذكر ضعفًا حقيقيًا + ماذا تفعل حاليًا لتحسينه (لا تقل "أنا كمالي مفرط" — إجابة محفوظة ومكشوفة).
- **How do you work under pressure:** أعطِ مثالًا واقعيًا محددًا بدل إجابة عامة.
- **طريقة STAR للأسئلة السلوكية (Behavioral Questions):** رتّب إجابتك حول: **S**ituation (الموقف) → **T**ask (المهمة المطلوبة) → **A**ction (ما فعلته تحديدًا) → **R**esult (النتيجة، ويُفضّل برقم أو أثر ملموس). هذا الهيكل يجعل إجابتك واضحة ومقنعة بدل إجابة عامة مبعثرة.

---

# 📊 خطوتك التالية

هذا الملف مرجع موسّع للمراجعة والفهم — لكنه يبقى **قراءة**. للوصول فعليًا لمستوى اجتياز الاختبار، أنت تحتاج:

1. **اختبار تشخيصي حقيقي** — لمعرفة نقاط ضعفك الفعلية بدقة قبل أي شيء آخر.
2. **تدريب تفاعلي** — أسئلة تنتظر إجابتك، ثم تصحيح وتغذية راجعة فورية (هذا ما يبني الفهم الحقيقي، وليس القراءة السلبية).
3. **Mock Exams** تحت ضغط وقت حقيقي، لمحاكاة ظروف الاختبار الفعلي.

**قرار عملي:** أخبرني بأي جزء تريد أن نبدأ فيه بأسلوب تفاعلي (سؤال ثم تصحيح)، أو إن كنت تفضل اختبارًا تشخيصيًا شاملًا أولًا لتحديد أولويات مراجعتك.
