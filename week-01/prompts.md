
# Week 01 — Prompt Engineering

**Student:** Mohammad Khalil
**Track:** SharafAI AI Track

## Table of Contents

1. [OOP & Refactoring](#prompt-1)
2. [SQL & Model Comparison](#prompt-2)
3. [NLP](#prompt-3)
4. [Computer Vision](#prompt-4)
5. [Deep Learning](#prompt-5)

---

## Prompt 1

### OOP & Refactoring

Exercise 1 – OOP & Refactoring
الكود الأصلي (Original Code)
# Exercise 1 — OOP & Refactoring
# Goal: write an engineered prompt (T-C-R-E-I) that refactors this code into clean OOP.

emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
1. النسخة الضعيفة وملخص ردها (Weak Prompt)
البرومبت الضعيف:

حول الكود لـ OOP.

ملخص الرد:

حوّل النموذج القوائم المتوازية والشروط التقليدية إلى تصميم كائني التوجه، وأنشأ صنفاً مجرداً Employee وصنفين FullTimeEmployee و`PartTimeEmployee`، واستخدم الوراثة وتعدد الأشكال وأعاد تعريف calculate_salary() في كل صنف. كما فصل حساب الرواتب عن طباعتها وحافظ على نتائج الرواتب. لم يتضمن الحل Type Hints أو دالة main() أو حماية نقطة التشغيل.

الكود الناتج عن البرومبت الضعيف:
from abc import ABC, abstractmethod


class Employee(ABC):

    def __init__(self, name, hours):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self):
        pass


class FullTimeEmployee(Employee):

    def calculate_salary(self):
        return self.hours * 25 + 500


class PartTimeEmployee(Employee):

    def calculate_salary(self):
        return self.hours * 20


def print_salaries(employees):
    for employee in employees:
        print(employee.name, employee.calculate_salary())


employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150)
]

print_salaries(employees)
2. النسخة المحسنة وملخص الرد الجديد (Improved Prompt)
البرومبت المحسن:

الدور (Role): تصرف كمهندس جودة أكواد متخصص في لغة Python والبرمجة كائنية التوجه (OOP) ومبادئ SOLID.

المهمة (Task): أعد هيكلة الكود المرفق ex1_oop_salaries.py، وحوّله من أسلوب القوائم المتوازية والشروط التقليدية إلى تصميم كائني التوجه نظيف وقابل للتوسع والصيانة.

السياق والقيود (Context):
- تطبيق مبدأ المسؤولية الواحدة (Single Responsibility Principle).
- استخدام الوراثة (Inheritance).
- إنشاء صنف أساسي مجرد (Abstract Class) باسم Employee.
- تعريف دالة مجردة باسم calculate_salary().
- إنشاء صنفين باسم FullTimeEmployee و`PartTimeEmployee` يرثان من الصنف الأساسي.
- استخدام تعدد الأشكال (Polymorphism) لحساب الرواتب.
- إمكانية إضافة نوع موظف جديد مستقبلاً دون تعديل الكود القديم، وفق مبدأ Open/Closed Principle.
- المحافظة على منطق حساب الرواتب والنتائج الأصلية دون تغيير.
المرجع (References): اعتمد على الكود الأصلي المرفق، واستخدم مكتبة abc المدمجة في Python لإنشاء الصنف المجرد، دون استخدام مكتبات خارجية.

التقييم (Evaluate): تحقق من أن نتائج حساب الرواتب بعد إعادة الهيكلة مطابقة للنتائج الأصلية، وأن دالة calculate_salary() أعيد تعريفها في كلا الصنفين، وأن التصميم يحقق جميع القيود المطلوبة.

التحسين والتكرار (Iterate): راجع الحل الناتج، وحدد أي تكرار أو مخالفة لمبادئ التصميم المطلوبة، ثم حسّن الكود قبل تقديم النسخة النهائية.

صيغة المخرجات (Output Format):
1. الكود المحسن كاملاً والقابل للتشغيل.
2. جدول مقارنة قبل وبعد التحسين.
3. نتائج حساب الرواتب للتحقق من تطابقها مع النتائج الأصلية.
4. شرح مختصر لكيفية تطبيق مفاهيم OOP المطلوبة.
ملخص الرد الجديد:

حافظ الحل على التصميم الكائني للحل الأول، وأضاف Type Hints جزئية وتعليقات توضيحية ودالة main() وحماية نقطة التشغيل if __name__ == "__main__":، مما يسهل إعادة الاستخدام والاستيراد دون طباعة تلقائية. بقيت معادلات الرواتب كما هي.

الكود الناتج عن البرومبت المحسن:
from abc import ABC, abstractmethod


# Abstract Base Class
class Employee(ABC):

    def __init__(self, name: str, hours: int):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> int:
        pass


# Full-Time Employee
class FullTimeEmployee(Employee):

    def calculate_salary(self) -> int:
        return self.hours * 25 + 500


# Part-Time Employee
class PartTimeEmployee(Employee):

    def calculate_salary(self) -> int:
        return self.hours * 20


# Display Employee Salaries
def print_salaries(employees):
    for employee in employees:
        print(employee.name, employee.calculate_salary())


# Main Program
def main():
    employees = [
        FullTimeEmployee("Ahmad", 160),
        PartTimeEmployee("Sarah", 80),
        FullTimeEmployee("Omar", 150),
    ]

    print_salaries(employees)


if __name__ == "__main__":
    main()
3. ما لاحظته وما عدلته (Evaluate → Iterate)
Evaluate – التقييم
معيار المقارنة	البرومبت الضعيف	البرومبت المحسن
SRP	مطبق بفصل الحساب عن الطباعة	مطبق بالطريقة نفسها
Abstract Class	موجود	موجود
Inheritance	موجودة	موجودة
Polymorphism	موجود	موجود
Open/Closed	مطبق في منطق الحساب	مطبق في منطق الحساب
إعادة تعريف calculate_salary	في كلا الصنفين	في كلا الصنفين
Type Hints	غير موجودة	موجودة جزئياً
main	غير موجودة	موجودة
حماية نقطة التشغيل	غير موجودة	موجودة
التعليقات	غير موجودة	موجودة
قابلية الصيانة وإعادة الاستخدام	جيدة	أفضل تنظيماً
نتائج الرواتب	مطابقة	مطابقة
اختبارات assert	غير موجودة	غير موجودة
جدول المقارنة والشرح المستقل	غير موجودين في الكود المقدم	غير موجودين في الكود المقدم


كلا الحلين يستخدم Employee(ABC) و`@abstractmethod` للتجريد، ويرث الصنفان منه ويعيدان تعريف الدالة. الاستدعاء employee.calculate_salary() داخل حلقة الطباعة يحقق تعدد الأشكال. ويمكن إضافة صنف جديد دون تغيير منطق الحساب السابق، مع ضرورة إنشاء كائن من النوع الجديد عند استخدامه. الفرق الفعلي في الحل المحسن هو التنظيم والتلميحات النوعية والتعليقات وحماية التشغيل، وليس تغيير التصميم الأساسي أو التعقيد الزمني.
Iterate – التحسين والتكرار
حُسّن البرومبت الضعيف بتحديد الدور والمهمة والقيود والمراجع ومعايير التحقق وصيغة المخرجات. بعد مراجعة الحل المحسن، تبين أن الكود المقدم لا يتضمن اختبارات آلية أو جدول المقارنة أو الشرح المستقل المطلوبين. لذلك تم تطبيق تحسين إضافي في هذه المحادثة.

البرومبت الإضافي الذي اعتُمد للتجربة:

حافظ على التصميم الحالي ومنطق حساب الرواتب، وأضف اختبارات assert للتحقق من راتب كل موظف، ومثالاً يثبت إمكانية إضافة نوع موظف جديد دون تعديل الأصناف السابقة أو دالة print_salaries. أضف جدول مقارنة قبل وبعد، وجدول نتائج الرواتب، وشرحاً لمبادئ OOP المطلوبة، وشغّل الاختبارات فعلياً واذكر نتائجها. اعرض الكود والجداول والشرح مباشرة.

الكود الناتج بعد التحسين الإضافي:
from abc import ABC, abstractmethod
from collections.abc import Iterable


class Employee(ABC):
    def __init__(self, name: str, hours: int):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> int:
        pass


class FullTimeEmployee(Employee):
    def calculate_salary(self) -> int:
        return self.hours * 25 + 500


class PartTimeEmployee(Employee):
    def calculate_salary(self) -> int:
        return self.hours * 20


# Example of extension; the rate is illustrative, not an original rule.
class ContractEmployee(Employee):
    def calculate_salary(self) -> int:
        return self.hours * 30


def print_salaries(employees: Iterable[Employee]) -> None:
    for employee in employees:
        print(employee.name, employee.calculate_salary())


def run_tests() -> None:
    assert FullTimeEmployee('Ahmad', 160).calculate_salary() == 4500
    assert PartTimeEmployee('Sarah', 80).calculate_salary() == 1600
    assert FullTimeEmployee('Omar', 150).calculate_salary() == 4250
    assert ContractEmployee('Ali', 100).calculate_salary() == 3000
    print('4 salary assertions passed.')


def main() -> None:
    employees = [
        FullTimeEmployee('Ahmad', 160),
        PartTimeEmployee('Sarah', 80),
        FullTimeEmployee('Omar', 150),
    ]
    print_salaries(employees)
    run_tests()
    print('Extension example:')
    print_salaries([ContractEmployee('Ali', 100)])


if __name__ == '__main__':
    main()
نتائج التشغيل الفعلي
تم تشغيل الأكواد الأربعة في بيئة Python ضمن هذه المحادثة، ومقارنة خرج الأكواد الثلاثة الأولى آلياً والتحقق من أن الكود النهائي يحافظ على سطور الرواتب الأصلية.
الموظف	الأصلي	الضعيف	المحسن	التحسين الإضافي
Ahmad	4500	4500	4500	4500
Sarah	1600	1600	1600	1600
Omar	4250	4250	4250	4250
المجموع	10350	10350	10350	10350


Ahmad 4500
Sarah 1600
Omar 4250
4 salary assertions passed.
Extension example:
Ali 3000
نجحت اختبارات الرواتب الأربعة. الصنف ContractEmployee مثال إضافي بمعدل افتراضي قدره 30 لكل ساعة، وليس جزءاً من قواعد الرواتب الأصلية. تمت إضافة الصنف دون تعديل منطق حساب الرواتب في الأصناف السابقة أو جسم دالة الطباعة؛ وأضيفت تلميحات نوعية لتلك الدالة. خرج النسخة النهائية يحتوي على رسائل الاختبار والمثال بالإضافة إلى الرواتب الأصلية.
الجانب	الكود الأصلي	الكود النهائي
تنظيم البيانات	قوائم متوازية	كائنات مستقلة
الحساب	شروط if/else	تعدد الأشكال
التوسع	تعديل شروط الحساب	إضافة صنف فرعي
الاختبارات	لا توجد	4 اختبارات assert ناجحة
الاستيراد	ينفذ الطباعة مباشرة	محمي بنقطة تشغيل
التعقيد الزمني لطباعة الرواتب	O(N)	O(N)


4. لماذا أصبح الأمر أفضل؟ (Why is the prompt better?)
أصبح البرومبت أفضل لأنه يحدد المهمة والسياق والقيود والمراجع ومعايير التقييم وفق إطار T-C-R-E-I. أظهر التطبيق أن البرومبت الضعيف قد ينتج حلاً صحيحاً، وأن البرومبت المحسن يزيد التحكم في خصائص الحل ولا يضمن بمفرده تحقق كل المخرجات. أدى التحسين الإضافي إلى إضافة اختبارات قابلة للتنفيذ ومثال عملي على قابلية التوسع، ونجحت الاختبارات فعلياً دون تغيير حساب الرواتب الأصلية.

لم يتحسن التعقيد الزمني لعملية حساب وطباعة الرواتب؛ بقي O(N). التحسن الأساسي في التنظيم وقابلية الصيانة والتوسع والتحقق.

مثال من الكود النهائي يوضح أثر التحسين:
assert FullTimeEmployee('Ahmad', 160).calculate_salary() == 4500
assert PartTimeEmployee('Sarah', 80).calculate_salary() == 1600
assert FullTimeEmployee('Omar', 150).calculate_salary() == 4250
assert ContractEmployee('Ali', 100).calculate_salary() == 3000

---

## Prompt 2

### SQL Optimization & Model Comparison

# Exercise 2 — SQL Query Optimization

## 1. النسخة الضعيفة وملخص ردها (Weak Prompt)

**الكود الأصلي:**

```sql
-- Exercise 2 — SQL optimization
-- Tables:
--   customers(id INT PRIMARY KEY, name VARCHAR(100), city VARCHAR(50))
--   orders(id INT PRIMARY KEY, customer_id INT, total DECIMAL(10,2), created_at DATETIME)
-- orders has ~5,000,000 rows. This query is slow:

SELECT *
FROM orders
WHERE YEAR(created_at) = 2025
  AND customer_id IN (SELECT id FROM customers WHERE city = 'Damascus')
ORDER BY total DESC;

-- Goal: a faster query + the indexes it needs + a short explanation of why it is faster.
```

**البرومبت الضعيف:** خلي هالاستعلام أسرع.

**ملخص الرد:** حدد الأعمدة، واستبدل YEAR بمجال زمني وIN بربط INNER JOIN، واقترح فهرسين. أشار إلى أن JOIN ليس أسرع بالضرورة وأن EXPLAIN مطلوب للتحقق، دون تقديم أوامره كاملة.

**الكود الناتج:**

```sql
SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
CREATE INDEX idx_customers_city ON customers(city);
CREATE INDEX idx_orders_customer_date ON orders(customer_id, created_at);
```

## 2. النسخة المحسنة وملخص الرد الجديد (Improved Prompt)

**الدور:** تصرف كمهندس قواعد بيانات متخصص في MySQL وتحسين أداء استعلامات SQL (Query Optimization).

**المهمة:** أعد كتابة الاستعلام الموجود في الملف المرفق `ex2_slow_query.sql` لتحسين كفاءة تنفيذه، مع المحافظة على النتائج الأصلية.

**السياق والقيود:**
- قاعدة البيانات MySQL، وجدول orders يحتوي حوالي 5 ملايين سجل.
- استبدل YEAR(created_at) بمجال زمني باستخدام >= و <.
- استبدل SELECT * بتحديد الأعمدة المطلوبة.
- استبدل IN باستخدام JOIN أو EXISTS، مع توضيح سبب الاختيار.
- اقترح الفهارس مع توضيح سبب اختيار الأعمدة وترتيبها.
- حافظ على شروط التصفية والترتيب التنازلي حسب total.

**المراجع:** اعتمد على customers(id, name, city) وorders(id, customer_id, total, created_at).

**Evaluate:** تحقق من تكافؤ النتائج، ووضح استخدام EXPLAIN قبل وبعد التحسين، وإمكانية الاستفادة من الفهارس، ولا تفترض نسبة تحسن دون قياس.

**Iterate:** راجع الاستعلام والفهارس وحدد عمليات الفحص والترتيب غير الضرورية وحسن الحل دون تغيير النتائج.

**صيغة المخرجات:** الاستعلام المحسن، أوامر CREATE INDEX، ثلاث نقاط تشرح التحسين، وأوامر EXPLAIN.

**ملخص الرد الجديد:** أعطى الاستعلام نفسه والفهرسين نفسيهما، لكنه شرح ترتيب أعمدة الفهرس المركب، وأوضح أن تحديد كل الأعمدة لا يقلل حجم البيانات الحالي، وأن MySQL قد يحسن IN إلى خطة مشابهة لـ JOIN. قدم أوامر EXPLAIN، وشرح EXPLAIN ANALYZE، واقترح فهرس تغطية بديل مع توضيح احتمال بقاء Using filesort.

**الكود الناتج:**

```sql
SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
CREATE INDEX idx_customers_city ON customers(city);
CREATE INDEX idx_orders_customer_date ON orders(customer_id, created_at);
EXPLAIN SELECT *
FROM orders
WHERE YEAR(created_at) = 2025
  AND customer_id IN (SELECT id FROM customers WHERE city = 'Damascus')
ORDER BY total DESC;
EXPLAIN SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
-- بديل للدراسة، لا يضاف تلقائياً إلى الفهرس المركب
CREATE INDEX idx_orders_covering ON orders(customer_id, created_at, total);
```

## 3. ما لاحظته وما عدلته (Evaluate → Iterate)

### Evaluate

| المعيار | الأصلي | الضعيف | المحسن |
|---|---|---|---|
| الأعمدة | SELECT * | محددة | محددة |
| التاريخ | YEAR | مجال زمني | مجال زمني |
| الربط | IN | JOIN | JOIN |
| الفهارس | غير محددة | فهرسان مقترحان | الفهرسان مع تفسير وترشيح بديل |
| EXPLAIN | غير موجود | توصية فقط | أوامر كاملة |
| Covering Index | غير موجود | غير موجود | مقترح |
| Using filesort | غير محلل | غير محلل | موضح |
| تكافؤ النتائج | مرجع | منطقي | منطقي |
| أداء MySQL الفعلي | غير مقاس | غير مقاس | غير مقاس |

الاستعلامان المحسنان متطابقان. الفرق في جودة التفسير وقابلية التحقق، وليس في نص الاستعلام. لم تكن هناك تجربة فعلية على MySQL، لذلك طلبت اختباراً اصطناعياً ودراسة الفهارس.

### Iterate — البرومبت الإضافي

حافظ على الاستعلام المحسن وشروط التصفية والترتيب. أنشئ بيانات اختبار صغيرة في بيئة منفصلة، واختبر تكافؤ النتائج مع الحالات الحدية للتاريخ والمدن المختلفة وNULL. قارن الفهرس المركب وفهرس التغطية من حيث القراءة والكتابة والتخزين، وقدم EXPLAIN وEXPLAIN ANALYZE واشرح احتمال Using filesort. قدم توصية مشروطة، ولا تختلق قياسات أو نتائج تنفيذ.

**الكود الناتج — إعداد الاختبار (MySQL، في قاعدة جديدة مستقلة):**

```sql
CREATE DATABASE exercise2_test;
USE exercise2_test;
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(100), city VARCHAR(50)) ENGINE=InnoDB;
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, total DECIMAL(10,2), created_at DATETIME) ENGINE=InnoDB;
INSERT INTO customers VALUES
(1,'Ahmad','Damascus'), (2,'Sarah','Aleppo'), (3,'Omar','Damascus'), (4,'Ali',NULL);
INSERT INTO orders VALUES
(101,1,500,'2025-01-01 00:00:00'),
(102,1,750,'2025-06-15 12:00:00'),
(103,2,900,'2025-07-10 10:00:00'),
(104,3,300,'2024-12-31 23:59:59'),
(105,3,850,'2025-12-31 23:59:59'),
(106,1,950,'2026-01-01 00:00:00'),
(107,4,400,'2025-08-01 10:00:00'),
(108,1,600,NULL),
(109,NULL,200,'2025-05-10 09:00:00'),
(110,3,NULL,'2025-09-20 11:00:00'),
(111,99,700,'2025-03-15 12:00:00');
```

**الاستعلام النهائي:**

```sql
SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
```

**اختبار التكافؤ في MySQL:**

```sql
CREATE TEMPORARY TABLE original_results AS
SELECT *
FROM orders
WHERE YEAR(created_at) = 2025
  AND customer_id IN (SELECT id FROM customers WHERE city = 'Damascus')
;
CREATE TEMPORARY TABLE optimized_results AS
SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
;
SELECT COUNT(*) AS differences FROM original_results a
LEFT JOIN optimized_results b ON a.id=b.id
AND a.customer_id <=> b.customer_id AND a.total <=> b.total
AND a.created_at <=> b.created_at WHERE b.id IS NULL;
SELECT COUNT(*) AS differences FROM optimized_results a
LEFT JOIN original_results b ON a.id=b.id
AND a.customer_id <=> b.customer_id AND a.total <=> b.total
AND a.created_at <=> b.created_at WHERE b.id IS NULL;
```

النتيجة المتوقعة لكل عداد اختلافات هي صفر. هذه الأوامر لم تنفذ في MySQL.

**نتائج الاختبار الفعلي:** نفذت الاستعلامين في SQLite داخل الذاكرة مع محاكاة YEAR بواسطة Python. نجح اختبار تطابق الصفوف وترتيبها واختبار معرفات الطلبات المتوقعة (2/2). هذه النتيجة تثبت التطابق على العينة فقط.

| id | customer_id | total | created_at |
|---|---|---|---|
| 105 | 3 | 850.00 | 2025-12-31 23:59:59 |
| 102 | 1 | 750.00 | 2025-06-15 12:00:00 |
| 101 | 1 | 500.00 | 2025-01-01 00:00:00 |
| 110 | 3 | NULL | 2025-09-20 11:00:00 |

من أصل 11 طلباً، طابقت الشروط أربعة. عند تساوي total لا يضمن الاستعلام الأصلي ترتيباً داخلياً ثابتاً؛ لا توجد هذه الحالة في العينة.

**تجربة الفهارس على MySQL (أوامر مقترحة لم تنفذ):**

```sql
EXPLAIN SELECT *
FROM orders
WHERE YEAR(created_at) = 2025
  AND customer_id IN (SELECT id FROM customers WHERE city = 'Damascus')
ORDER BY total DESC;
EXPLAIN ANALYZE SELECT *
FROM orders
WHERE YEAR(created_at) = 2025
  AND customer_id IN (SELECT id FROM customers WHERE city = 'Damascus')
ORDER BY total DESC;
CREATE INDEX idx_customers_city ON customers(city);
CREATE INDEX idx_orders_customer_date ON orders(customer_id, created_at);
EXPLAIN SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
EXPLAIN ANALYZE SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
DROP INDEX idx_orders_customer_date ON orders;
CREATE INDEX idx_orders_covering ON orders(customer_id, created_at, total);
EXPLAIN SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
EXPLAIN ANALYZE SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
```

تنفذ الأوامر بالتسلسل على قاعدة الاختبار الجديدة فقط. يتطلب EXPLAIN ANALYZE إصدار MySQL 8.0.18 أو أحدث.

| المقارنة | Composite Index | Covering Index |
|---|---|---|
| الأعمدة | customer_id, created_at | customer_id, created_at, total |
| القراءة | قد يحتاج الرجوع للجدول | قد يغطي أعمدة orders مع id الضمني في InnoDB |
| الكتابة والتخزين | أقل نسبياً | أعلى نسبياً |
| Using filesort | محتمل | محتمل |

قد يبقى الترتيب الإضافي لأن الفهرس يبدأ بالعميل ثم التاريخ وليس total. أوصي باختبار الفهرس المركب أولاً ومقارنته بفهرس التغطية على بيانات مماثلة للإنتاج، دون الاحتفاظ بكليهما تلقائياً. لم أقس زمن التنفيذ على MySQL أو خمسة ملايين سجل.

## 4. لماذا أصبح الأمر أفضل؟ (Why is the prompt better?)

حدد البرومبت المحسن الدور ونوع قاعدة البيانات وحجم البيانات والقيود والمراجع وصيغة المخرجات ومعايير التقييم، وفق T-C-R-E-I. رغم أن البرومبت الضعيف أعطى الاستعلام نفسه، أضاف البرومبت المحسن تفسيراً أدق للفهارس وخطط التنفيذ وحدود التحسين. عالج التكرار الإضافي نقص التحقق من تكافؤ النتائج باختبار اصطناعي فعلي وأتاح خطة قابلة للتنفيذ في MySQL. لا يعني هذا إثبات زيادة السرعة؛ يلزم قياس فعلي على MySQL قبل اعتماد الفهرس النهائي.

### Exercise 2 – Model Comparison: ChatGPT vs DeepSeek


#### 1. هدف التجربة ومنهجيتها

مقارنة استجابتي ChatGPT وDeepSeek للبرومبت المحسن الخاص بتحسين استعلام SQL على MySQL، باستخدام الملف ex2_slow_query.sql الذي يصف جدول طلبات بحجم يقارب خمسة ملايين سجل.

المقارنة تخص الردين الأولين على البرومبت المحسن، وليس رد ChatGPT اللاحق على برومبت Iterate. المصدر: رد ChatGPT في المحادثة الحالية، وملف تحسين استعلام SQL بطيء - DeepSeek.pdf (الصفحات 1–4). يظهر في PDF ملف SQL وبداية البرومبت فقط؛ اعتماد تطابق نص البرومبت بالكامل مبني على وصف الطالب. إصدارات النموذجين الدقيقة غير موثقة. يظهر أن DeepSeek استعان بالبحث على الويب، لذلك ليست التجربة اختباراً مضبوطاً لجميع الظروف.

**الاستعلام الأصلي**


```sql
SELECT *
FROM orders
WHERE YEAR(created_at) = 2025
  AND customer_id IN (SELECT id FROM customers WHERE city = 'Damascus')
ORDER BY total DESC;
```


**البرومبت المشترك (ملخص)**

تصرف كمهندس MySQL، وحسّن الاستعلام مع المحافظة على النتائج والترتيب. استبدل YEAR بمجال تاريخ، وحدد الأعمدة، واستخدم JOIN أو EXISTS، واقترح الفهارس مع أسباب ترتيبها. اعرض الاستعلام وأوامر إنشاء الفهارس وثلاث نقاط شرح وأوامر EXPLAIN، ولا تدّع تحسناً رقمياً دون قياس. راجع الحل واقترح تحسينات إضافية وفق إطار T-C-R-E-I.

#### 2. رد ChatGPT


**الاستعلام المقترح**


```sql
SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
ORDER BY o.total DESC;
```


**الفهارس المقترحة**


```sql
CREATE INDEX idx_customers_city ON customers(city);
CREATE INDEX idx_orders_customer_date ON orders(customer_id, created_at);
```

واقترح دراسة فهرس تغطية بديل، لا إضافته تلقائياً إلى الفهرس السابق:

```sql
CREATE INDEX idx_orders_covering ON orders(customer_id, created_at, total);
```


**ملخص الرد**

- استبدل YEAR بنطاق زمني قابل للاستفادة من الفهرس، وشرح ترتيب أعمدة الفهرس المركب (المساواة ثم النطاق).
- أوضح أن المفتاح الأساسي customers.id يمنع تكرار الطلبات بسبب الربط، وأن JOIN ليس بالضرورة أسرع من IN.
- بيّن أن تحديد الأعمدة الأربعة كلها لا يخفض حجم البيانات مقارنة بـ SELECT * في البنية الحالية.
- قدم EXPLAIN قبل وبعد، وشرح type وkey وpossible_keys وrows وfiltered وExtra، وذكر EXPLAIN ANALYZE في MySQL 8.0.18 فأحدث.
- ناقش فهرس التغطية وتكلفة الكتابة والتخزين واحتمال بقاء Using filesort.

#### 3. رد DeepSeek


**الاستعلام الأساسي المقترح (ص 1)**


```sql
SELECT DISTINCT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
WHERE o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
  AND c.city = 'Damascus'
ORDER BY o.total DESC;
```


**الاستعلام البديل (ص 2)**


```sql
SELECT o.id, o.customer_id, o.total, o.created_at
FROM orders AS o
WHERE o.created_at >= '2025-01-01'
  AND o.created_at < '2026-01-01'
  AND EXISTS (
      SELECT 1 FROM customers AS c
      WHERE c.id = o.customer_id AND c.city = 'Damascus'
  )
ORDER BY o.total DESC;
```


**الفهارس المقترحة (ص 2)**


```sql
CREATE INDEX idx_customers_city_id ON customers(city, id);
CREATE INDEX idx_orders_created_total ON orders(created_at, total DESC);
```


**ملخص الرد**

- قدم JOIN مع DISTINCT وبديل EXISTS، وحدد الأعمدة وأزال YEAR من شرط التاريخ.
- اقترح فهرساً يبدأ بالتاريخ في جدول الطلبات، وشرح احتمال استمرار الفرز (ص 3).
- قدم ثلاث نقاط شرح وأوامر EXPLAIN قبل وبعد، وأوصى بـ EXPLAIN ANALYZE (ص 3–4).
- توقع انخفاض عدد الصفوف المفحوصة وذكر الفهارس وأنواع الوصول المتوقعة، لكن لم يعرض خطة تنفيذ فعلية.

#### 4. جدول المقارنة (Evaluate)

| المعيار | ChatGPT | DeepSeek |
|---|---|---|
| تحديد الأعمدة | الأربعة صراحة | الأربعة صراحة |
| شرط التاريخ | نطاق نصف مفتوح | النطاق نفسه |
| الربط | INNER JOIN | INNER JOIN مع DISTINCT، وبديل EXISTS |
| تكافؤ النتائج منطقياً | نعم | نعم |
| إزالة التكرار غير الضروري | لا يستخدم DISTINCT | DISTINCT زائد في الحل الأساسي |
| فهرس العملاء | (city) | (city, id) |
| فهرس الطلبات | (customer_id, created_at) | (created_at, total DESC) |
| فهرس تغطية الطلبات | مقترح بديل | الفهرس المقترح لا يغطي customer_id |
| شرح أثر SELECT * | دقيق بالنسبة للبنية الحالية | يدّعي تقليل البيانات رغم تحديد كل الأعمدة |
| EXPLAIN قبل وبعد | متوفر | متوفر |
| EXPLAIN ANALYZE | موصى به | موصى به |
| Using filesort | قد يبقى | قد يبقى؛ تفسير الذاكرة غير دقيق |
| قياس MySQL فعلي | غير منفذ | غير منفذ |



**التحليل التقني ونقاط القوة والضعف**

- DISTINCT: لا حاجة إليه لأن customers.id وorders.id مفتاحان أساسيان؛ لا يمكن لعملية الربط المعنية مضاعفة الطلب الواحد. قد يضيف إزالة تكرار غير لازمة، لكن المحسن قد يتجنبها؛ لا يمكن الجزم بتكلفة إضافية دون خطة تنفيذ. بديل EXISTS الذي قدمه DeepSeek سليم أيضاً.
- فهرس العملاء: عند استخدام InnoDB يتضمن الفهرس الثانوي المفتاح الأساسي ضمنياً، لذا فهرس (city) يكفي عادة لتغطية المدينة ومعرف العميل. التصريح بـ id في فهرس DeepSeek ليس خطأ، لكنه ليس ضرورياً لهذا الغرض.
- فهرس الطلبات: اقتراح ChatGPT ملائم عندما يكون عملاء دمشق انتقائيين ويبدأ التنفيذ من العملاء. اقتراح DeepSeek قد يكون ملائماً إذا كان نطاق السنة شديد الانتقائية ويبدأ التنفيذ من الطلبات. لا توجد إحصاءات تثبت أي الشرطين أكثر انتقائية.
- التغطية والترتيب: فهرس ChatGPT البديل يتضمن customer_id وcreated_at وtotal، ويدخل id ضمنياً في InnoDB. فهرس DeepSeek لا يحتوي customer_id ضمن الأعمدة المذكورة، وبالتالي لا يغطي الطلبات بالكامل. وجود total DESC بعد نطاق تاريخ لا يضمن ترتيباً تنازلياً عالمياً؛ كلا الردين أقر باحتمال الفرز.
- حجم البيانات: الاستعلامان يعيدان الأعمدة الأربعة الموجودة أصلاً، فلا يوفر تحديدها وحده نقل بيانات أقل. كما أن JOIN وEXISTS وIN قد تُنتج خططاً متقاربة في MySQL.
- Using filesort: خلافاً لتفسير DeepSeek في الصفحة الرابعة، لا يعني بالضرورة أن الفرز يتم في الذاكرة فقط؛ قد يستخدم ملفات مؤقتة أيضاً. لا يمكن ضمان نوع الوصول أو الفهرس المختار أو انخفاض عدد الصفوف دون قياس.
- التكافؤ: مع المفاتيح الأساسية والتواريخ العادية وفق البنية المعطاة، تعيد الحلول الطلبات نفسها. عند تساوي total لا يضمن ORDER BY ترتيباً ثابتاً بين الصفوف المتساوية في أي من الحلول.

#### 5. التحسين المقترح بعد المقارنة (Iterate)


**البرومبت الإضافي المقترح لكلا النموذجين:**

راجع الاستعلام دون DISTINCT غير الضروري، وقارن فهرساً يبدأ بمعرف العميل بفهرس يبدأ بالتاريخ. وضح متى يكون كل منهما مناسباً وفق انتقائية المدينة والسنة. لا تدّع أن تحديد الأعمدة الأربعة يقلل حجم البيانات، ولا تضمن اختفاء filesort. قدم خطة تحقق باستخدام EXPLAIN ANALYZE وميز بين النتائج المتوقعة والمقاسة.

هذا اقتراح إضافي لم يُرسل إلى DeepSeek ضمن التجربة الموثقة، وليس رداً فعلياً جديداً منه.

**خطة القياس المقترحة**

في قاعدة اختبار منفصلة على MySQL، سجّل خطة الاستعلام الأصلي ثم اختبر الاستعلامات والفهارس البديلة كل مجموعة على حدة، مع تحديث إحصاءات الجداول وتثبيت البيانات والظروف وتكرار القياس. قارن زمن التنفيذ والصفوف الفعلية والفهرس المستخدم والفرز وتكلفة الكتابة والتخزين، وتحقق من تطابق محتوى النتائج. لا توجد قياسات أداء فعلية في الردين محل المقارنة.

#### 6. الخلاصة: لماذا أصبح البرومبت أفضل؟

ساعد البرومبت المحسن على تحديد القيود والمخرجات المطلوبة من النموذجين، وأنتج حلين متكافئين منطقياً مع اقتراحات مختلفة للفهارس. أظهرت المقارنة أن جودة الشرح والتحقق لا تقل أهمية عن إنتاج استعلام صحيح.

أفضل رد ChatGPT في هذه التجربة من حيث الدقة التقنية وتجنب DISTINCT غير الضروري وتوضيح حدود التحسين، بينما يتميز DeepSeek بتقديم بديل EXISTS وفهرس يبدأ بالتاريخ يستحق الاختبار. هذا تفضيل نوعي للردين المحددين، وليس حكماً عاماً على النموذجين أو إثباتاً بأن استعلام أحدهما أسرع. يعتمد اختيار الفهرس النهائي على بيانات MySQL وخطة التنفيذ الفعلية.

---

## Prompt 3

### NLP — Sentiment Analysis

# Prompt 3 — NLP: Arabic Sentiment Analysis

## 1. النسخة الضعيفة وملخص ردها (Weak Prompt)

**البرومبت:** اكتب كود Python لتحليل المشاعر باستخدام NLP.

**ملخص الرد:** نموذج TF-IDF وLogistic Regression على عشر جمل متوازنة، مع تقسيم 80/20 دون stratify. تم تدريب المحول على التدريب فقط، فلا يوجد تسريب من TF-IDF رغم عدم استخدام Pipeline. لا توجد معالجة مسبقة صريحة أو مقاييس متعددة أو Baseline.

**الكود الناتج (أعيد تنسيقه، وأضيف سطر لطباعة فئات الاختبار للتحقق):**

```python
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

data = {'text': ['التطبيق ممتاز','الخدمة رائعة','أحب هذا المنتج','تجربة جميلة','المنتج سيئ','الخدمة سيئة','لم يعجبني التطبيق','تجربة سيئة للغاية','أنا سعيد بالخدمة','أنا غير راض عن المنتج'], 'label': ['Positive','Positive','Positive','Positive','Negative','Negative','Negative','Negative','Positive','Negative']}
df = pd.DataFrame(data)
X_train, X_test, y_train, y_test = train_test_split(df['text'], df['label'], test_size=0.2, random_state=42)
vectorizer = TfidfVectorizer()
X_train_vectors = vectorizer.fit_transform(X_train)
X_test_vectors = vectorizer.transform(X_test)
model = LogisticRegression()
model.fit(X_train_vectors, y_train)
y_pred = model.predict(X_test_vectors)
print('Accuracy:', accuracy_score(y_test, y_pred))
new_texts = ['التطبيق رائع','المنتج سيئ جداً']
for text, prediction in zip(new_texts, model.predict(vectorizer.transform(new_texts))):
    print(text, ':', prediction)
print('Test labels:', y_test.tolist())
```

**نتيجة إعادة التشغيل:** Accuracy = 0.0؛ كلا عنصري الاختبار Positive، وتوقع النموذج Negative للجملتين الجديدتين. العينة صغيرة جداً وغير ممثلة.

## 2. النسخة المحسنة وملخص الرد الجديد (Improved Prompt)

**الدور:** تصرف كمهندس ذكاء اصطناعي متخصص في معالجة اللغات الطبيعية (NLP) وتعلم الآلة (Machine Learning).

**المهمة:** أنشئ نموذجاً باستخدام Python لتصنيف النصوص العربية إلى فئتين: مشاعر إيجابية (Positive) ومشاعر سلبية (Negative).

**السياق والقيود:**
- استخدم Pandas وScikit-learn وMatplotlib.
- أنشئ مجموعة بيانات عربية اصطناعية ومتوازنة لأغراض التجربة التعليمية.
- نظف النصوص من الروابط وعلامات الترقيم والتشكيل غير الضروري مع المحافظة على كلمات النفي.
- استخدم TF-IDF وLogistic Regression.
- قسم البيانات 80% تدريب و20% اختبار باستخدام Stratified Split وrandom_state=42.
- تجنب Data Leakage باستخدام Pipeline.

**المراجع والأمثلة:**

| النص | التصنيف |
|---|---|
| التطبيق ممتاز وسهل الاستخدام | Positive |
| الخدمة سيئة جداً | Negative |
| لم يعجبني التطبيق | Negative |
| تجربة رائعة وأنصح بها | Positive |

**التقييم:** احسب Accuracy وPrecision وRecall وF1-Score، واعرض Confusion Matrix وقارن الدقة مع Majority Class Baseline. اختبر نصوصاً جديدة، ولا تختلق نتائج دون تشغيل الكود، ووضح حدود البيانات الاصطناعية الصغيرة.

**التحسين والتكرار:** حلل نقاط الضعف في النفي واللهجات العربية واقترح N-grams أو AraBERT.

**صيغة المخرجات:** كود كامل قابل للتشغيل، شرح كل مرحلة، جدول التقييم، مقارنة Baseline، أمثلة التنبؤ واقتراحات التحسين.

**ملخص الرد:** أنشأ 60 جملة (30 لكل فئة)، وطبق تنظيف النصوص وPipeline وتقسيماً متوازناً (48 تدريباً و12 اختباراً)، وقدم المقاييس ومصفوفة الالتباس ومقارنة Baseline.

**الكود الناتج:**

```python
import re
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.dummy import DummyClassifier
from sklearn.metrics import (accuracy_score, precision_score, recall_score, f1_score, confusion_matrix, ConfusionMatrixDisplay)

positive = [
    'التطبيق ممتاز وسهل الاستخدام', 'الخدمة رائعة وسريعة',
    'أحب هذا المنتج كثيرا', 'تجربة جميلة وممتعة',
    'أنا سعيد بالخدمة', 'أنصح بهذا التطبيق الممتاز',
    'جودة المنتج ممتازة', 'التوصيل سريع والتعامل رائع',
    'تجربة رائعة وأنصح بها', 'الواجهة جميلة وسهلة',
    'المنتج جيد والسعر مناسب', 'الدعم الفني ممتاز',
    'أعجبني التصميم كثيرا', 'الخدمة جيدة ومريحة',
    'أنا راض عن المنتج', 'التطبيق مفيد جدا',
    'الأداء سريع ومستقر', 'التجربة أفضل من المتوقع',
    'الفريق متعاون ومحترم', 'سأستخدم التطبيق مرة أخرى',
    'الشراء كان سهلا وممتعا', 'المنتج رائع ويستحق السعر',
    'لم أواجه أي مشكلة', 'التحديث الجديد ممتاز',
    'الموقع واضح وسهل التصفح', 'استجابة الدعم سريعة',
    'الخدمة ممتازة https://example.com', 'شكرا على التعامل الجميل',
    'البرنامج يعمل بكفاءة', 'أنا مبسوط من التجربة'
]
negative = [
    'الخدمة سيئة جداً', 'المنتج سيئ وغير مفيد',
    'لم يعجبني التطبيق', 'تجربة سيئة للغاية',
    'أنا غير راض عن المنتج', 'لا أنصح بهذا التطبيق',
    'جودة المنتج ضعيفة', 'التوصيل بطيء والتعامل سيئ',
    'التجربة محبطة ومزعجة', 'الواجهة معقدة وصعبة',
    'المنتج رديء والسعر مرتفع', 'الدعم الفني سيئ',
    'لم يعجبني التصميم', 'الخدمة بطيئة وغير مريحة',
    'أنا مستاء من المنتج', 'التطبيق غير مفيد',
    'الأداء بطيء وغير مستقر', 'التجربة أسوأ من المتوقع',
    'الفريق غير متعاون', 'لن أستخدم التطبيق مرة أخرى',
    'الشراء كان صعبا ومزعجا', 'المنتج لا يستحق السعر',
    'واجهت مشكلة كبيرة', 'التحديث الجديد سيئ',
    'الموقع مربك وصعب التصفح', 'استجابة الدعم بطيئة',
    'الخدمة سيئة https://example.org', 'التعامل غير محترم',
    'البرنامج يتوقف باستمرار', 'أنا مو مبسوط من التجربة'
]
df = pd.DataFrame({'text': positive + negative,
                   'label': ['Positive'] * len(positive) + ['Negative'] * len(negative)})

def clean_text(text):
    text = re.sub(r'https?://\S+|www\.\S+', ' ', text)
    text = re.sub(r'[\u0610-\u061a\u064b-\u065f\u0670\u06d6-\u06ed\u0640]', '', text)
    text = re.sub(r'[^\w\s]|_', ' ', text, flags=re.UNICODE)
    return ' '.join(text.split())

X_train, X_test, y_train, y_test = train_test_split(
    df['text'], df['label'], test_size=0.2, random_state=42, stratify=df['label'])

def make_model(ngram_range=(1, 1)):
    return Pipeline([
        ('tfidf', TfidfVectorizer(preprocessor=clean_text, ngram_range=ngram_range)),
        ('classifier', LogisticRegression(random_state=42, max_iter=1000))
    ])

model = make_model()
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

baseline = DummyClassifier(strategy='most_frequent')
baseline.fit(X_train.to_frame(), y_train)
baseline_pred = baseline.predict(X_test.to_frame())

def evaluate(name, predictions):
    return {'Model': name, 'Accuracy': accuracy_score(y_test, predictions),
            'Precision (macro)': precision_score(y_test, predictions, average='macro', zero_division=0),
            'Recall (macro)': recall_score(y_test, predictions, average='macro', zero_division=0),
            'F1 (macro)': f1_score(y_test, predictions, average='macro', zero_division=0)}

results = pd.DataFrame([evaluate('TF-IDF + LR', y_pred), evaluate('Majority baseline', baseline_pred)])
print('Train:', len(X_train), y_train.value_counts().to_dict())
print('Test:', len(X_test), y_test.value_counts().to_dict())
print(results.to_string(index=False, float_format=lambda x: f'{x:.4f}'))
labels = ['Negative', 'Positive']
cm = confusion_matrix(y_test, y_pred, labels=labels)
print('Confusion matrix:', cm.tolist())
print('Errors:')
for text, actual, predicted in zip(X_test, y_test, y_pred):
    if actual != predicted:
        print(text, actual, predicted, sep=' | ')
ConfusionMatrixDisplay(cm, display_labels=labels).plot(cmap='Blues')
plt.title('Arabic Sentiment Classification')
plt.tight_layout()
plt.savefig('confusion_matrix.png', dpi=150)
plt.close()

new_texts = ['التطبيق جميل ومفيد', 'الخدمة سيئة وبطيئة', 'لم يعجبني المنتج أبدا', 'كتير حلو هالتطبيق', 'الخدمة ليست جيدة', 'ما واجهت أي مشكلة']
print('New predictions:')
for text, prediction in zip(new_texts, model.predict(new_texts)):
    print(text, prediction, sep=' | ')
```

**نتائج التشغيل:** الدقة 16.67%، ومصفوفة الالتباس بترتيب Negative ثم Positive هي `[[1,5],[5,1]]`. الدقة المرجعية 50%. أخفق النموذج في عشرة من اثني عشر مثالاً.

## 3. ما لاحظته وما عدلته (Evaluate → Iterate)

### Evaluate

| المعيار | الضعيف | المحسن |
|---|---|---|
| حجم البيانات | 10 | 60 |
| تنظيف النصوص | لا | نعم |
| Stratified Split | لا | نعم |
| Pipeline | لا | نعم |
| المقاييس | Accuracy | Accuracy, Precision, Recall, F1 |
| Baseline | لا | نعم |
| Confusion Matrix | لا | نعم |
| التشغيل الفعلي | أعيد تشغيله | تم تشغيله |

لا يجوز مقارنة الدقتين مباشرة لاختلاف مجموعتي البيانات. النموذج المحسن لم يتجاوز خط الأساس. ظهر ضعف في النفي واللهجات، كما أن البيانات الاصطناعية قليلة وقد تحتوي أنماطاً متشابهة بين الفئتين.

### Iterate

**برومبت التحسين الإضافي المستخدم في هذه المحادثة:** استجابة لطلب استكمال التجربة، تم اعتماد تحسين عملي يقارن Word Unigrams وWord Bigrams وCharacter N-grams ودمج خصائص الكلمات والحروف، مع ضبط C باستخدام GridSearchCV وStratifiedKFold بأربع طيات على التدريب فقط، والمحافظة على نفس تقسيم البيانات وعرض نتائج الاختبار دون اختلاق قياسات. هذه صياغة توثيقية لخطة التنفيذ وليست رسالة مستقلة أرسلها الطالب.

**الكود بعد التحسين:**

```python
import re
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.dummy import DummyClassifier
from sklearn.metrics import (accuracy_score, precision_score, recall_score, f1_score, confusion_matrix, ConfusionMatrixDisplay)

positive = [
    'التطبيق ممتاز وسهل الاستخدام', 'الخدمة رائعة وسريعة',
    'أحب هذا المنتج كثيرا', 'تجربة جميلة وممتعة',
    'أنا سعيد بالخدمة', 'أنصح بهذا التطبيق الممتاز',
    'جودة المنتج ممتازة', 'التوصيل سريع والتعامل رائع',
    'تجربة رائعة وأنصح بها', 'الواجهة جميلة وسهلة',
    'المنتج جيد والسعر مناسب', 'الدعم الفني ممتاز',
    'أعجبني التصميم كثيرا', 'الخدمة جيدة ومريحة',
    'أنا راض عن المنتج', 'التطبيق مفيد جدا',
    'الأداء سريع ومستقر', 'التجربة أفضل من المتوقع',
    'الفريق متعاون ومحترم', 'سأستخدم التطبيق مرة أخرى',
    'الشراء كان سهلا وممتعا', 'المنتج رائع ويستحق السعر',
    'لم أواجه أي مشكلة', 'التحديث الجديد ممتاز',
    'الموقع واضح وسهل التصفح', 'استجابة الدعم سريعة',
    'الخدمة ممتازة https://example.com', 'شكرا على التعامل الجميل',
    'البرنامج يعمل بكفاءة', 'أنا مبسوط من التجربة'
]
negative = [
    'الخدمة سيئة جداً', 'المنتج سيئ وغير مفيد',
    'لم يعجبني التطبيق', 'تجربة سيئة للغاية',
    'أنا غير راض عن المنتج', 'لا أنصح بهذا التطبيق',
    'جودة المنتج ضعيفة', 'التوصيل بطيء والتعامل سيئ',
    'التجربة محبطة ومزعجة', 'الواجهة معقدة وصعبة',
    'المنتج رديء والسعر مرتفع', 'الدعم الفني سيئ',
    'لم يعجبني التصميم', 'الخدمة بطيئة وغير مريحة',
    'أنا مستاء من المنتج', 'التطبيق غير مفيد',
    'الأداء بطيء وغير مستقر', 'التجربة أسوأ من المتوقع',
    'الفريق غير متعاون', 'لن أستخدم التطبيق مرة أخرى',
    'الشراء كان صعبا ومزعجا', 'المنتج لا يستحق السعر',
    'واجهت مشكلة كبيرة', 'التحديث الجديد سيئ',
    'الموقع مربك وصعب التصفح', 'استجابة الدعم بطيئة',
    'الخدمة سيئة https://example.org', 'التعامل غير محترم',
    'البرنامج يتوقف باستمرار', 'أنا مو مبسوط من التجربة'
]
df = pd.DataFrame({'text': positive + negative,
                   'label': ['Positive'] * len(positive) + ['Negative'] * len(negative)})

def clean_text(text):
    text = re.sub(r'https?://\S+|www\.\S+', ' ', text)
    text = re.sub(r'[\u0610-\u061a\u064b-\u065f\u0670\u06d6-\u06ed\u0640]', '', text)
    text = re.sub(r'[^\w\s]|_', ' ', text, flags=re.UNICODE)
    return ' '.join(text.split())

X_train, X_test, y_train, y_test = train_test_split(
    df['text'], df['label'], test_size=0.2, random_state=42, stratify=df['label'])

def make_model(ngram_range=(1, 1)):
    return Pipeline([
        ('tfidf', TfidfVectorizer(preprocessor=clean_text, ngram_range=ngram_range)),
        ('classifier', LogisticRegression(random_state=42, max_iter=1000))
    ])

from sklearn.pipeline import FeatureUnion
from sklearn.model_selection import GridSearchCV, StratifiedKFold
from sklearn.metrics import make_scorer

# Select using training folds only, then report the same holdout for illustration.
pipe = Pipeline([('features', TfidfVectorizer(preprocessor=clean_text)),
                 ('classifier', LogisticRegression(random_state=42, max_iter=1000))])
params = [
    {'features': [TfidfVectorizer(preprocessor=clean_text, ngram_range=(1,1)), TfidfVectorizer(preprocessor=clean_text, ngram_range=(1,2)), TfidfVectorizer(preprocessor=clean_text, analyzer='char', ngram_range=(3,5)), FeatureUnion([('word', TfidfVectorizer(preprocessor=clean_text, ngram_range=(1,2))), ('char', TfidfVectorizer(preprocessor=clean_text, analyzer='char', ngram_range=(3,5)))])], 'classifier__C': [0.1, 1, 10]}
]
cv = StratifiedKFold(n_splits=4, shuffle=True, random_state=42)
search = GridSearchCV(pipe, params, cv=cv, scoring='f1_macro', error_score='raise')
search.fit(X_train, y_train)
pred = search.predict(X_test)
print('Best:', search.best_params_)
print('CV macro F1:', search.best_score_)
print('Holdout accuracy, precision, recall, F1:', accuracy_score(y_test,pred), precision_score(y_test,pred,average='macro',zero_division=0), recall_score(y_test,pred,average='macro',zero_division=0), f1_score(y_test,pred,average='macro',zero_division=0))
labels = ['Negative','Positive']
cm=confusion_matrix(y_test,pred,labels=labels)
print('Confusion:', cm.tolist())
ConfusionMatrixDisplay(cm,display_labels=labels).plot(cmap='Blues')
plt.tight_layout(); plt.savefig('confusion_matrix_iterate.png',dpi=150); plt.close()
for t,p in zip(['التطبيق جميل ومفيد','الخدمة سيئة وبطيئة','لم يعجبني المنتج أبدا','كتير حلو هالتطبيق','الخدمة ليست جيدة','ما واجهت أي مشكلة'],search.predict(['التطبيق جميل ومفيد','الخدمة سيئة وبطيئة','لم يعجبني المنتج أبدا','كتير حلو هالتطبيق','الخدمة ليست جيدة','ما واجهت أي مشكلة'])): print(t,p,sep=' | ')
```

**نتائج التنفيذ الفعلية:** جرى اختبار 12 تركيبة (4 طرق تمثيل × 3 قيم C). أفضل إعداد حسب متوسط F1 macro في التحقق المتقاطع: Character N-grams (3,5)، C=10، ومتوسط F1 = 63.78%. تم تصحيح خطأ إعداد مقياس التحقق المتقاطع (pos_label) باستخدام f1_macro قبل الحصول على النتائج الصحيحة.

| المقياس (Macro عند انطباقه) | المحسن | التحسين الإضافي | Majority Baseline |
|---|---:|---:|---:|
| Accuracy | 16.67% | 25.00% | 50.00% |
| Precision | 16.67% | 24.29% | 25.00% |
| Recall | 16.67% | 25.00% | 50.00% |
| F1 | 16.67% | 24.48% | 33.33% |

مصفوفة الالتباس بعد التحسين (الصفوف حقيقية والأعمدة متوقعة، Negative ثم Positive): `[[1,5],[4,2]]`.

| النص الجديد | التوقع البشري | المحسن | التحسين الإضافي |
|---|---|---|---|
| التطبيق جميل ومفيد | Positive | Negative | Positive |
| الخدمة سيئة وبطيئة | Negative | Negative | Negative |
| لم يعجبني المنتج أبدا | Negative | Negative | Negative |
| كتير حلو هالتطبيق | Positive | Positive | Negative |
| الخدمة ليست جيدة | Negative | Positive | Positive |
| ما واجهت أي مشكلة | Positive | Positive | Positive |

تحسن عدد الإجابات الصحيحة على الاختبار من 2 إلى 3 من أصل 12. لم يتجاوز النموذج Baseline، وظلت نتيجة الأمثلة الجديدة 4/6. اختيار الإعدادات تم على التدريب فقط، لكن إعادة استخدام اختبار سبق الاطلاع عليه تجعل النتيجة استكشافية وليست تقييماً نهائياً مستقلاً. يوصى بجمع بيانات حقيقية أكبر، وتقسيم مستقل، ودراسة AraBERT لاحقاً (لم يتم تدريبه هنا).

## 4. لماذا أصبح الأمر أفضل؟

حدد البرومبت المحسن المهمة واللغة والأدوات والقيود والمراجع ومعايير التقييم، فنتج كود أكثر تنظيماً وتقييماً أشمل. أظهر التحسين الإضافي كيف يمكن اختبار بدائل التمثيل واختيار الإعدادات دون الاعتماد مباشرة على مجموعة الاختبار. لا يضمن البرومبت الأفضل دقة أعلى، لكنه يجعل النتائج قابلة للتحقق ويكشف نقاط الضعف بوضوح.

**التشغيل المحلي:** `pip install pandas scikit-learn matplotlib`. الأكواد تعمل دون تنزيل بيانات خارجية؛ ملفات الصور تُنشأ في مجلد التشغيل.


---

## Prompt 4

### Computer Vision — CNN

# Prompt 4 — Computer Vision: MNIST CNN

## 1. النسخة الضعيفة وملخص ردها

**البرومبت:** اكتب كود Python لتصنيف الصور باستخدام CNN.

**ملخص الرد:** اختار النموذج TensorFlow/Keras ومجموعة MNIST، وطبع الصور إلى المجال [0,1]، وبنى CNN بطبقتي التفاف (32 و64 قناة) وطبقة كثيفة 128، ودرب نظرياً لخمس دورات مع Adam وbatch size=64. قدم حساب Test Accuracy وTest Loss ومثال تنبؤ. لم يتضمن مجموعة تحقق مستقلة أو بذرة ثابتة أو مقاييس متعددة. الكود لم يُشغّل هنا.

```python
import tensorflow as tf
from tensorflow.keras import layers, models
import matplotlib.pyplot as plt
import numpy as np

(X_train, y_train), (X_test, y_test) = tf.keras.datasets.mnist.load_data()
X_train = X_train.astype('float32') / 255.0
X_test = X_test.astype('float32') / 255.0
X_train = X_train.reshape(-1, 28, 28, 1)
X_test = X_test.reshape(-1, 28, 28, 1)
model = models.Sequential([
    layers.Input(shape=(28, 28, 1)),
    layers.Conv2D(32, (3, 3), activation='relu'),
    layers.MaxPooling2D((2, 2)),
    layers.Conv2D(64, (3, 3), activation='relu'),
    layers.MaxPooling2D((2, 2)),
    layers.Flatten(),
    layers.Dense(128, activation='relu'),
    layers.Dense(10, activation='softmax')
])
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
model.fit(X_train, y_train, epochs=5, batch_size=64)
test_loss, test_accuracy = model.evaluate(X_test, y_test)
print('Test Loss:', test_loss)
print('Test Accuracy:', test_accuracy)
prediction = model.predict(X_test[:1])
predicted_class = np.argmax(prediction[0])
print('Actual Class:', y_test[0])
print('Predicted Class:', predicted_class)
plt.imshow(X_test[0].squeeze(), cmap='gray')
plt.title(f'Predicted: {predicted_class}')
plt.axis('off')
plt.show()
```

## 2. النسخة المحسنة وملخص الرد الجديد

**الدور:** تصرف كمهندس ذكاء اصطناعي متخصص في الرؤية الحاسوبية (Computer Vision) والتعلم العميق (Deep Learning) والشبكات العصبية الالتفافية (CNN).

**المهمة:** أنشئ نموذجاً لتصنيف الصور باستخدام CNN ولغة Python ومكتبة PyTorch للتعرف على الأرقام المكتوبة بخط اليد باستخدام MNIST.

**السياق والقيود:** استخدم PyTorch وTorchvision وMatplotlib وScikit-learn؛ عشر فئات 0–9؛ ToTensor وNormalization؛ فصل التدريب والتحقق والاختبار؛ DataLoader؛ CrossEntropyLoss؛ Adam بمعدل 0.001؛ Batch Size=64؛ Epochs=5؛ Random Seed=42؛ دعم CPU وGPU.

**المراجع:** Input 1×28×28، Conv2D من 1 إلى 8 بقناع 3 وحشو 1، ReLU وMaxPooling بحجم 2، Conv2D من 8 إلى 16 بنفس القناع والحشو، ReLU وMaxPooling بحجم 2، Flatten وFully Connected و10 فئات.

**Evaluate:** احسب Training/Validation Loss وAccuracy وPrecision وRecall وF1 على الاختبار؛ اعرض Confusion Matrix ومنحنيات التدريب والتحقق وأمثلة صحيحة وخاطئة؛ تحقق من الأبعاد وOverfitting وUnderfitting؛ لا تختلق نتائج دون تشغيل.

**Iterate:** اقترح Data Augmentation وDropout وBatch Normalization وHyperparameter Tuning وEarly Stopping، ووضح سبب كل تحسين وكيفية قياس أثره دون اختيار الإعدادات على الاختبار.

**المخرجات:** كود كامل في ملف واحد وشرح المراحل وجدول الأبعاد ونتائج فعلية إن أمكن ورسوم التقييم وتحليل نقاط القوة والضعف واقتراحات تحسين؛ عرض الكود داخل المحادثة.

**ملخص الرد:** قدم نموذج PyTorch صغيراً، تقسيم 55000 تدريب و5000 تحقق و10000 اختبار، ومقاييس macro ورسوم منحنيات ومصفوفة الالتباس وأمثلة صحيحة وخاطئة وحفظ الأوزان. لم يتم تدريب MNIST فعلياً. الكود أدناه إعادة تنسيق للرد السابق مع المحافظة على وظائفه.

| الطبقة | الأبعاد دون batch | المعاملات |
|---|---|---:|
| Input | 1×28×28 | 0 |
| Conv1 + ReLU | 8×28×28 | 80 |
| Pool1 | 8×14×14 | 0 |
| Conv2 + ReLU | 16×14×14 | 1168 |
| Pool2 | 16×7×7 | 0 |
| Flatten | 784 | 0 |
| Linear | 10 | 7850 |
| الإجمالي | | 9098 |

```python
import random
import numpy as np
import torch
import torch.nn as nn
import torch.optim as optim
import matplotlib.pyplot as plt
from torchvision import datasets, transforms
from torch.utils.data import DataLoader, random_split
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, confusion_matrix, ConfusionMatrixDisplay

SEED = 42
BATCH_SIZE = 64
EPOCHS = 5
LEARNING_RATE = 0.001
random.seed(SEED)
np.random.seed(SEED)
torch.manual_seed(SEED)
if torch.cuda.is_available():
    torch.cuda.manual_seed_all(SEED)
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print('Device:', device)
transform = transforms.Compose([transforms.ToTensor(), transforms.Normalize((0.1307,), (0.3081,))])
full_train_dataset = datasets.MNIST(root='./data', train=True, download=True, transform=transform)
test_dataset = datasets.MNIST(root='./data', train=False, download=True, transform=transform)
train_dataset, val_dataset = random_split(full_train_dataset, [55000, 5000], generator=torch.Generator().manual_seed(SEED))
train_loader = DataLoader(train_dataset, batch_size=BATCH_SIZE, shuffle=True, generator=torch.Generator().manual_seed(SEED))
val_loader = DataLoader(val_dataset, batch_size=BATCH_SIZE, shuffle=False)
test_loader = DataLoader(test_dataset, batch_size=BATCH_SIZE, shuffle=False)

class CNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.network = nn.Sequential(nn.Conv2d(1, 8, kernel_size=3, padding=1), nn.ReLU(), nn.MaxPool2d(2), nn.Conv2d(8, 16, kernel_size=3, padding=1), nn.ReLU(), nn.MaxPool2d(2), nn.Flatten(), nn.Linear(16 * 7 * 7, 10))
    def forward(self, x):
        return self.network(x)

model = CNN().to(device)
with torch.no_grad():
    output = torch.zeros(1, 1, 28, 28).to(device)
    for layer in model.network:
        output = layer(output)
        print(layer.__class__.__name__, tuple(output.shape))
    assert output.shape == (1, 10)
print('Output dimensions are correct.')
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=LEARNING_RATE)

def run_epoch(loader, training=False):
    model.train(training)
    total_loss = correct = total = 0
    with torch.set_grad_enabled(training):
        for images, labels in loader:
            images, labels = images.to(device), labels.to(device)
            if training:
                optimizer.zero_grad()
            outputs = model(images)
            loss = criterion(outputs, labels)
            if training:
                loss.backward()
                optimizer.step()
            total_loss += loss.item() * labels.size(0)
            correct += (outputs.argmax(dim=1) == labels).sum().item()
            total += labels.size(0)
    return total_loss / total, correct / total

train_losses, val_losses, train_accuracies, val_accuracies = [], [], [], []
for epoch in range(EPOCHS):
    train_loss, train_acc = run_epoch(train_loader, training=True)
    val_loss, val_acc = run_epoch(val_loader)
    train_losses.append(train_loss); val_losses.append(val_loss)
    train_accuracies.append(train_acc); val_accuracies.append(val_acc)
    print(f'Epoch [{epoch+1}/{EPOCHS}] | Train Loss: {train_loss:.4f} | Val Loss: {val_loss:.4f} | Train Acc: {train_acc:.4f} | Val Acc: {val_acc:.4f}')
model.eval()
all_labels, all_predictions, correct_examples, wrong_examples = [], [], [], []
with torch.no_grad():
    for images, labels in test_loader:
        predictions = model(images.to(device)).argmax(dim=1).cpu()
        all_labels.extend(labels.tolist()); all_predictions.extend(predictions.tolist())
        for image, label, prediction in zip(images, labels, predictions):
            examples = correct_examples if label == prediction else wrong_examples
            if len(examples) < 5:
                examples.append((image, label.item(), prediction.item()))
print('Accuracy:', accuracy_score(all_labels, all_predictions))
for metric in [precision_score, recall_score, f1_score]:
    print(metric.__name__, metric(all_labels, all_predictions, average='macro', zero_division=0))
cm = confusion_matrix(all_labels, all_predictions, labels=list(range(10)))
ConfusionMatrixDisplay(cm, display_labels=list(range(10))).plot(cmap='Blues')
plt.tight_layout(); plt.savefig('confusion_matrix.png'); plt.show()
for a, b, name in [(train_losses, val_losses, 'loss'), (train_accuracies, val_accuracies, 'accuracy')]:
    plt.figure(figsize=(8, 5))
    plt.plot(range(1, EPOCHS+1), a, label='Training')
    plt.plot(range(1, EPOCHS+1), b, label='Validation')
    plt.xlabel('Epoch'); plt.ylabel(name); plt.legend(); plt.grid(); plt.tight_layout(); plt.savefig(name+'_curves.png'); plt.show()

def display_examples(examples, title, filename):
    if not examples:
        print('No examples available:', title); return
    plt.figure(figsize=(12, 3))
    for i, (image, actual, predicted) in enumerate(examples):
        plt.subplot(1, len(examples), i+1)
        plt.imshow((image.squeeze()*0.3081+0.1307).clamp(0,1), cmap='gray')
        plt.title(f'Actual: {actual}\nPredicted: {predicted}'); plt.axis('off')
    plt.suptitle(title); plt.tight_layout(); plt.savefig(filename); plt.show()
display_examples(correct_examples, 'Correct Predictions', 'correct_predictions.png')
display_examples(wrong_examples, 'Wrong Predictions', 'wrong_predictions.png')
torch.save(model.state_dict(), 'cnn_mnist.pth')
print('Model saved successfully.')
```

## 3. ما لاحظته وما عدلته (Evaluate → Iterate)

### Evaluate

| المعيار | الضعيف | المحسن |
|---|---|---|
| البيانات | MNIST | MNIST |
| المكتبة | TensorFlow | PyTorch |
| القنوات | 32، 64 | 8، 16 |
| عدد المعاملات النظري | 225034 | 9098 |
| التحقق المستقل | لا | نعم |
| البذرة | لا | 42 |
| الخسارة | Sparse categorical crossentropy | CrossEntropyLoss |
| مخرجات النموذج | Softmax | Logits |
| Accuracy | نعم | نعم |
| Precision/Recall/F1 | لا | macro |
| منحنيات التدريب والتحقق | لا | نعم |
| Confusion Matrix | لا | نعم |
| حفظ الأوزان | لا | نعم |
| التدريب الفعلي | لم يتم | لم يتم |

الضعيف مختصر وواضح لكنه لا يسمح بمراقبة فرط التعلم على مجموعة تحقق. المحسن يتيح تقييماً أشمل ويقلل حجم النموذج، لكن اختلاف المكتبة والبنية والتقسيم يمنع عزو أي فرق محتمل في الدقة للبرومبت وحده. لا يمكن الحكم على فرط التعلم دون منحنيات فعلية.

### Iterate — البرومبت الإضافي

حافظ على MNIST وتقسيم PyTorch والبذرة والبنية الأساسية. أنشئ نموذجاً مرجعياً وآخر يضيف Batch Normalization وDropout=0.2 وتحويلات عشوائية خفيفة على صور التدريب فقط. جرّب معدلي تعلم 0.001 و0.0005 للنسخة المحسنة، واختر النموذج حسب macro F1 على التحقق بعد استعادة أفضل أوزان وفق Validation Loss، واستخدم Early Stopping بصبر دورتين وبحد أقصى خمس دورات. لا تفتح مجموعة الاختبار حتى اختيار النموذج. اعرض المقاييس والمنحنيات واحفظ الأوزان. اختبر الأبعاد وخطوة التدريب على مدخلات اصطناعية إذا لم تتوفر MNIST، ولا تدّعِ دقة حقيقية دون تدريب.

**الكود الناتج:**

```python
import random
import copy
import numpy as np
import torch
from torch import nn
from torch.utils.data import DataLoader, Subset
from sklearn.metrics import classification_report, ConfusionMatrixDisplay, accuracy_score, f1_score
import matplotlib.pyplot as plt

SEED = 42
BATCH_SIZE = 64
EPOCHS = 5

class CNN(nn.Module):
    def __init__(self, improved=False):
        super().__init__()
        self.network = nn.Sequential(
            nn.Conv2d(1, 8, 3, padding=1),
            nn.BatchNorm2d(8) if improved else nn.Identity(),
            nn.ReLU(), nn.MaxPool2d(2),
            nn.Conv2d(8, 16, 3, padding=1),
            nn.BatchNorm2d(16) if improved else nn.Identity(),
            nn.ReLU(), nn.MaxPool2d(2), nn.Flatten(),
            nn.Dropout(0.2) if improved else nn.Identity(),
            nn.Linear(16 * 7 * 7, 10)
        )
    def forward(self, x):
        return self.network(x)


def seed_all():
    random.seed(SEED)
    np.random.seed(SEED)
    torch.manual_seed(SEED)
    if torch.cuda.is_available():
        torch.cuda.manual_seed_all(SEED)


def run_epoch(model, loader, device, optimizer=None):
    training = optimizer is not None
    model.train(training)
    criterion = nn.CrossEntropyLoss()
    loss_sum = 0.0
    ys, ps = [], []
    with torch.set_grad_enabled(training):
        for x, y in loader:
            x, y = x.to(device), y.to(device)
            if training:
                optimizer.zero_grad()
            logits = model(x)
            loss = criterion(logits, y)
            if training:
                loss.backward()
                optimizer.step()
            loss_sum += loss.item() * len(y)
            ys.extend(y.cpu().tolist())
            ps.extend(logits.argmax(1).cpu().tolist())
    return loss_sum / len(ys), accuracy_score(ys, ps), ys, ps


def fit(model, train, val, device, lr, patience):
    optimizer = torch.optim.Adam(model.parameters(), lr=lr)
    best_loss, best_state, stale = float('inf'), None, 0
    history = []
    for epoch in range(EPOCHS):
        tl, ta, _, _ = run_epoch(model, train, device, optimizer)
        vl, va, y, p = run_epoch(model, val, device)
        history.append((tl, vl, ta, va))
        print(epoch + 1, tl, vl, ta, va)
        if vl < best_loss:
            best_loss = vl
            best_state = copy.deepcopy(model.state_dict())
            stale = 0
        else:
            stale += 1
            if stale >= patience:
                break
    model.load_state_dict(best_state)
    _, _, y, p = run_epoch(model, val, device)
    return best_loss, f1_score(y, p, average='macro', zero_division=0), history


def main():
    from torchvision import datasets, transforms
    seed_all()
    device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
    standard = transforms.Compose([transforms.ToTensor(), transforms.Normalize((0.1307,), (0.3081,))])
    augmented = transforms.Compose([transforms.RandomAffine(degrees=10, translate=(0.08, 0.08)), transforms.ToTensor(), transforms.Normalize((0.1307,), (0.3081,))])
    plain = datasets.MNIST('./data', train=True, download=True, transform=standard)
    aug = datasets.MNIST('./data', train=True, download=True, transform=augmented)
    indices = torch.randperm(len(plain), generator=torch.Generator().manual_seed(SEED)).tolist()
    train_ids, val_ids = indices[:55000], indices[55000:]
    assert not set(train_ids).intersection(val_ids)
    val = DataLoader(Subset(plain, val_ids), batch_size=BATCH_SIZE)
    candidates = [(False, 0.001), (True, 0.001), (True, 0.0005)]
    results = []
    for enhanced, lr in candidates:
        seed_all()
        model = CNN(enhanced).to(device)
        train = DataLoader(Subset(aug if enhanced else plain, train_ids), batch_size=BATCH_SIZE, shuffle=True, generator=torch.Generator().manual_seed(SEED))
        vl, vf, hist = fit(model, train, val, device, lr, patience=2 if enhanced else EPOCHS)
        results.append((vf, vl, enhanced, lr, copy.deepcopy(model.state_dict()), hist))
        print('Validation:', enhanced, lr, vl, vf)
    winner = max(results, key=lambda r: (r[0], -r[1]))
    _, _, enhanced, lr, state, hist = winner
    model = CNN(enhanced).to(device)
    model.load_state_dict(state)
    test = DataLoader(datasets.MNIST('./data', train=False, download=True, transform=standard), batch_size=BATCH_SIZE)
    loss, acc, y, p = run_epoch(model, test, device)
    print('Selected:', enhanced, lr, 'Test loss:', loss, 'Accuracy:', acc)
    print(classification_report(y, p, labels=list(range(10)), digits=4, zero_division=0))
    ConfusionMatrixDisplay.from_predictions(y, p, labels=list(range(10)))
    plt.tight_layout(); plt.savefig('iterate_confusion.png'); plt.close()
    fig, axes = plt.subplots(1, 2, figsize=(10, 4))
    h = np.array(hist)
    for ax, cols, title in [(axes[0], (0, 1), 'Loss'), (axes[1], (2, 3), 'Accuracy')]:
        ax.plot(range(1, len(h)+1), h[:, cols[0]], label='Train')
        ax.plot(range(1, len(h)+1), h[:, cols[1]], label='Validation')
        ax.set_title(title); ax.legend()
    fig.tight_layout(); fig.savefig('iterate_curves.png'); plt.close(fig)
    torch.save(model.state_dict(), 'cnn_selected.pth')

if __name__ == '__main__':
    main()
```

### نتائج التحقق الفعلي وحدود التجربة

تم فحص الصياغة البرمجية للملفات الثلاثة باستخدام py_compile. نُفذ اختبار مصغر على CPU باستخدام PyTorch ومدخلات اصطناعية عشوائية (16 صورة ووسوم اصطناعية):

| الاختبار | النموذج المرجعي | نسخة BatchNorm/Dropout |
|---|---|---|
| أبعاد المخرجات (16,10) | نجح | نجح |
| حساب خسارة منتهية | نجح | نجح |
| تحديث أوزان الالتفاف بعد التدريب | نجح | نجح |
| عدد المعاملات | 9098 | 9146 |

TensorFlow غير مثبت في بيئة التنفيذ الحالية. لم يتم تشغيل التدريب الكامل على MNIST ولا اختبار تحميل البيانات أو التحويلات أو توليد الرسوم فعلياً؛ الاختبار الاصطناعي لا يقيس دقة التصنيف. جميع قيم Accuracy وPrecision وRecall وF1 على MNIST غير مقاسة. الكود يقارن المرشحين على مجموعة التحقق فقط ويختبر الفائز مرة واحدة؛ لا يمكن تحديد أثر كل إضافة منفردة دون تجارب ablation مستقلة. البذرة تساعد على التكرار ولا تضمن تطابق النتائج على كل الأجهزة.

| التحسين | الهدف |
|---|---|
| RandomAffine للتدريب فقط | تنويع الصور |
| BatchNorm | تحسين استقرار التدريب المحتمل |
| Dropout | الحد من فرط التعلم المحتمل |
| Early Stopping | منع الاستمرار بعد توقف تحسن validation loss |
| Learning rate tuning | اختيار الإعداد وفق التحقق |

## 4. لماذا أصبح الأمر أفضل؟

حدد البرومبت المحسن المهمة والبيانات والمكتبات والبنية والإعدادات والمخرجات ومعايير التقييم باستخدام T-C-R-E-I، مما أدى إلى كود أكثر تنظيماً وقابلية للتقييم. أضاف التكرار تجربة مقارنة مضبوطة نسبياً على بيانات التحقق، واختباراً فعلياً لأبعاد النموذج وتحديث أوزانه. لا تثبت التجربة أن النموذج المحسن أكثر دقة؛ يلزم تشغيل MNIST قبل استخلاص هذا الحكم.

### التشغيل المحلي

```bash
pip install tensorflow numpy matplotlib
python weak.py
pip install torch torchvision scikit-learn numpy matplotlib
python improved.py
python iterate.py
```

يتطلب تنزيل MNIST أول مرة اتصالاً بالإنترنت. الرسوم والأوزان تنتج عند التشغيل الناجح فقط.

---

## Prompt 5

### Deep Learning — LSTM

# Prompt 5 — Deep Learning: Time Series Forecasting Using LSTM

## 1. النسخة الضعيفة وملخص ردها (Weak Prompt)

**البرومبت الضعيف:** اكتب كود Python للتنبؤ بالسلاسل الزمنية باستخدام LSTM.

**ملخص الرد:** أنشأ النموذج سلسلة Sin من 1000 قيمة، وطبعها باستخدام MinMaxScaler قبل التقسيم، ثم أنشأ نوافذ بطول 30 وقسمها زمنياً 80/20. استخدم LSTM بـ50 وحدة وDense(1)، وAdam وMSE، وعرض التنبؤات. لا توجد مجموعة تحقق أو مقارنة Baseline. التطبيع قبل التقسيم يمثل تسريباً منهجياً للمعلومات. لم يُشغّل النموذج فعلياً.

**الكود الناتج (مع تنسيق مختصر مكافئ):**

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.preprocessing import MinMaxScaler
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense

time = np.arange(0, 1000)
data = np.sin(time * 0.02)
scaler = MinMaxScaler(feature_range=(0, 1))
data_scaled = scaler.fit_transform(data.reshape(-1, 1))
def create_sequences(data, window_size):
    X, y = [], []
    for i in range(len(data) - window_size):
        X.append(data[i:i + window_size])
        y.append(data[i + window_size])
    return np.array(X), np.array(y)
window_size = 30
X, y = create_sequences(data_scaled, window_size)
train_size = int(len(X) * 0.8)
X_train, X_test = X[:train_size], X[train_size:]
y_train, y_test = y[:train_size], y[train_size:]
model = Sequential([LSTM(50, activation='tanh', input_shape=(window_size, 1)), Dense(1)])
model.compile(optimizer='adam', loss='mean_squared_error')
model.fit(X_train, y_train, epochs=20, batch_size=32)
print('Test Loss:', model.evaluate(X_test, y_test))
predictions = scaler.inverse_transform(model.predict(X_test))
y_test = scaler.inverse_transform(y_test)
plt.figure(figsize=(12, 5))
plt.plot(y_test, label='Actual Values')
plt.plot(predictions, label='Predicted Values')
plt.xlabel('Time'); plt.ylabel('Value'); plt.title('Time Series Forecasting Using LSTM'); plt.legend(); plt.show()
```

## 2. النسخة المحسنة وملخص الرد الجديد (Improved Prompt)

**الدور:** تصرف كمهندس ذكاء اصطناعي متخصص في التعلم العميق وتحليل السلاسل الزمنية والشبكات العصبية LSTM.

**المهمة:** أنشئ نموذجاً باستخدام Python وTensorFlow/Keras للتنبؤ بدرجة الحرارة في اليوم التالي بالاعتماد على بيانات آخر 30 يوماً باستخدام LSTM.

**السياق والقيود:**
- استخدم NumPy وPandas وTensorFlow/Keras وMatplotlib وScikit-learn.
- أنشئ بيانات اصطناعية يومية لمدة ثلاث سنوات تتضمن الموسمية والضوضاء.
- استخدم MinMaxScaler ودربه على التدريب فقط.
- استخدم Sliding Window بطول 30، وتقسيماً زمنياً 70/15/15 دون خلط.
- استخدم Adam بمعدل 0.001 وMSE وBatch Size=32 و50 Epochs كحد أقصى.
- استخدم Early Stopping مع استعادة أفضل أوزان وبذرة عشوائية 42.

**المراجع والأمثلة:** Input (30,1)، LSTM 64 مع return_sequences=True، Dropout 0.2، LSTM 32، Dense 1. المسألة Regression.

**Evaluate:** احسب Training/Validation Loss، وMAE وMSE وRMSE وR² على المقياس الأصلي، وارسم منحنيات التدريب والقيم الحقيقية والمتوقعة. قارن مع Naive Baseline (اليوم السابق)، وتحقق من الأبعاد ومنع Data Leakage، وحلل Overfitting وUnderfitting وحدود البيانات الاصطناعية. لا تختلق نتائج غير مقاسة.

**Iterate:** اقترح تغيير النافذة والوحدات والطبقات وDropout والخصائص الموسمية وضبط المعاملات والمقارنة مع GRU. استخدم التحقق فقط لاختيار الإعدادات.

**المخرجات:** كود كامل، شرح، جدول أبعاد ومقاييس فعلية إن أمكن، مقارنة Baseline، رسوم وتحليل وتحسينات. عرض الكود داخل المحادثة.

**ملخص الرد الجديد:** قدم سلسلة حرارة موسمية من 1096 يوماً، وفصل البيانات حسب تاريخ الهدف، ودرب Scaler على التدريب وحده، واستخدم LSTM مزدوجة وDropout وEarly Stopping، ومقاييس على المقياس الأصلي ونموذجاً مرجعياً. جهز رسوم وحفظ النموذج وScaler. لم يتوفر TensorFlow للتدريب.

**الكود المحسن:** النسخة التالية إعادة تنظيم مكافئة للكود السابق في دوال قابلة لإعادة الاستخدام، لتمكين تجربة التحسين الإضافي. ليست نسخاً حرفياً للرد السابق. تشمل التنبؤ والحفظ والرسوم.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

SEED = 42
WINDOW_SIZE = 30
BATCH_SIZE = 32
EPOCHS = 50
LEARNING_RATE = 0.001

def generate_data():
    dates = pd.date_range('2023-01-01', '2025-12-31', freq='D')
    time = np.arange(len(dates))
    temperature = 20 + 10*np.sin(2*np.pi*(time-100)/365.25) + np.random.default_rng(SEED).normal(0,1.5,len(dates))
    return pd.DataFrame({'Date': dates, 'Temperature': temperature})

def prepare(df, window=30, seasonal=False):
    values = df.Temperature.to_numpy().reshape(-1,1)
    train_end, val_end = int(len(values)*.70), int(len(values)*.85)
    scaler = MinMaxScaler().fit(values[:train_end])
    scaled = scaler.transform(values)
    features = scaled
    if seasonal:
        t = np.arange(len(values))
        features = np.column_stack([scaled, np.sin(2*np.pi*t/365.25), np.cos(2*np.pi*t/365.25)])
    indices = np.arange(window,len(values))
    X = np.array([features[i-window:i] for i in indices], dtype=np.float32)
    y = scaled[indices].astype(np.float32)
    masks = [indices<train_end, (indices>=train_end)&(indices<val_end), indices>=val_end]
    splits = [(X[m],y[m],indices[m]) for m in masks]
    assert scaler.n_samples_seen_ == train_end
    assert splits[0][2].max() < splits[1][2].min() <= splits[1][2].max() < splits[2][2].min()
    assert X.shape[1:] == (window,features.shape[1])
    return values, scaler, splits, features

def metrics(actual,predicted):
    mse = mean_squared_error(actual,predicted)
    return {'MAE':mean_absolute_error(actual,predicted),'MSE':mse,'RMSE':np.sqrt(mse),'R2':r2_score(actual,predicted)}

def build_model(window=30, n_features=1, units=(64,32), dropout=.2, lr=.001, kind='LSTM'):
    import tensorflow as tf
    RNN = tf.keras.layers.LSTM if kind=='LSTM' else tf.keras.layers.GRU
    model = tf.keras.Sequential([tf.keras.Input(shape=(window,n_features)),RNN(units[0],return_sequences=True),tf.keras.layers.Dropout(dropout),RNN(units[1]),tf.keras.layers.Dense(1)])
    model.compile(optimizer=tf.keras.optimizers.Adam(lr),loss='mse')
    assert tuple(model(np.zeros((1,window,n_features),dtype=np.float32)).shape)==(1,1)
    return model

def fit_model(model, train, val):
    import tensorflow as tf
    return model.fit(train[0],train[1],validation_data=(val[0],val[1]),epochs=EPOCHS,batch_size=BATCH_SIZE,shuffle=False,callbacks=[tf.keras.callbacks.EarlyStopping(monitor='val_loss',patience=7,restore_best_weights=True)],verbose=1)

def plot_results(df, indices, actual, predictions, baseline, history):
    plt.figure(figsize=(12,4)); plt.plot(df.Date,df.Temperature); plt.ylabel('Temperature (C)'); plt.tight_layout(); plt.savefig('temperature_dataset.png'); plt.close()
    plt.figure(); plt.plot(history.history['loss'],label='Training'); plt.plot(history.history['val_loss'],label='Validation'); plt.xlabel('Epoch (zero based)'); plt.ylabel('Normalized MSE'); plt.legend(); plt.tight_layout(); plt.savefig('loss_curves.png'); plt.close()
    plt.figure(figsize=(12,5)); plt.plot(df.Date.iloc[indices],actual,label='Actual'); plt.plot(df.Date.iloc[indices],predictions,label='Model'); plt.plot(df.Date.iloc[indices],baseline,label='Naive',alpha=.6); plt.legend(); plt.ylabel('Temperature (C)'); plt.tight_layout(); plt.savefig('temperature_predictions.png'); plt.close()

def main():
    import tensorflow as tf
    import joblib
    tf.keras.utils.set_random_seed(SEED)
    df = generate_data()
    values,scaler,(train,val,test),features=prepare(df)
    model=build_model(); model.summary()
    history=fit_model(model,train,val)
    X,y,indices=test
    actual=values[indices].ravel()
    predictions=scaler.inverse_transform(model.predict(X,verbose=0)).ravel()
    baseline=values[indices-1].ravel()
    results=pd.DataFrame([metrics(actual,predictions),metrics(actual,baseline)],index=['LSTM','Naive Baseline'])
    print(results); results.to_csv('evaluation_results.csv')
    print('Best epoch:',np.argmin(history.history['val_loss'])+1)
    pd.DataFrame({'Date':df.Date.iloc[indices].to_numpy(),'Actual':actual,'LSTM':predictions,'Baseline':baseline}).to_csv('predictions.csv',index=False)
    plot_results(df,indices,actual,predictions,baseline,history)
    next_scaled=model.predict(features[-WINDOW_SIZE:].reshape(1,WINDOW_SIZE,1),verbose=0)
    print('Next synthetic day:',scaler.inverse_transform(next_scaled)[0,0])
    model.save('temperature_lstm.keras'); joblib.dump(scaler,'temperature_scaler.pkl')

if __name__=='__main__':
    main()
```

## 3. ما لاحظته وما عدلته (Evaluate → Iterate)

### Evaluate

| المعيار | الضعيف | المحسن |
|---|---|---|
| البيانات | Sin، 1000 | حرارة موسمية وضوضاء، 1096 |
| التقسيم | 80/20 | 70/15/15 |
| التطبيع | كامل البيانات | التدريب فقط |
| LSTM | 50 | 64 ثم 32 |
| المعاملات النظرية | 10451 | 29345 |
| Dropout | لا | 0.2 |
| Early Stopping | لا | نعم |
| المقاييس | MSE مطبع | MAE/MSE/RMSE/R² أصلية |
| Baseline | لا | نعم |
| Validation | لا | نعم |
| التدريب الفعلي | لم ينفذ | لم ينفذ |

المقارنة تتعلق بجودة المنهجية، وليست مقارنة أداء عددية لأن البيانات مختلفة. نموذج اليوم السابق يستخدم القيمة الفعلية السابقة، تماماً كما يسمح بروتوكول التنبؤ ليوم واحد. لا يمثل ذلك توقعاً متعدد الأيام دون ملاحظات جديدة.

### Iterate — البرومبت الإضافي

حافظ على بيانات الحرارة والتقسيم الزمني والبذرة. قارن النموذج الأساسي مع نافذة 60، ووحدات أصغر، وDropout 0.3، ومعدل تعلم 0.0005، وإضافة sin/cos للموسمية، وGRU. اختر أفضل نموذج وفق Validation RMSE على نفس تواريخ التحقق، وأعد أوزانه ثم قيّمه وحده على الاختبار مع Naive Baseline. تحقق من عدم التسريب والأبعاد وشغّل ما تسمح به البيئة دون اختلاق نتائج. احتفظ بأفضل أوزان وارسم المنحنيات.

**الكود الناتج (iterate.py، يعتمد على improved.py في المجلد نفسه):**

```python
import numpy as np
import pandas as pd
from improved import generate_data, prepare, build_model, fit_model, metrics, plot_results, SEED

# One-factor variants plus GRU. Selection uses only validation targets.
CANDIDATES = [
    ('base',30,(64,32),.2,.001,False,'LSTM'),
    ('window60',60,(64,32),.2,.001,False,'LSTM'),
    ('smaller',30,(32,16),.2,.001,False,'LSTM'),
    ('dropout30',30,(64,32),.3,.001,False,'LSTM'),
    ('lr0005',30,(64,32),.2,.0005,False,'LSTM'),
    ('seasonal',30,(64,32),.2,.001,True,'LSTM'),
    ('gru',30,(64,32),.2,.001,False,'GRU'),
]

def main():
    import tensorflow as tf
    import joblib
    df=generate_data(); scores=[]; best=None; common_dates=None
    for name,window,units,dropout,lr,seasonal,kind in CANDIDATES:
        tf.keras.backend.clear_session(); tf.keras.utils.set_random_seed(SEED)
        values,scaler,(train,val,test),_=prepare(df,window,seasonal)
        if common_dates is None: common_dates=val[2].copy()
        assert np.array_equal(common_dates,val[2])
        model=build_model(window,train[0].shape[-1],units,dropout,lr,kind)
        history=fit_model(model,train,val)
        pred=scaler.inverse_transform(model.predict(val[0],verbose=0)).ravel()
        score=metrics(values[val[2]].ravel(),pred)['RMSE']
        scores.append({'Candidate':name,'Validation RMSE':score})
        if best is None or score<best[0]:
            best=(score,name,model.get_weights(),(window,units,dropout,lr,seasonal,kind),history)
    pd.DataFrame(scores).to_csv('validation_comparison.csv',index=False)
    print(pd.DataFrame(scores))
    score,name,weights,config,history=best
    window,units,dropout,lr,seasonal,kind=config
    values,scaler,(_,_,test),_=prepare(df,window,seasonal)
    model=build_model(window,test[0].shape[-1],units,dropout,lr,kind)
    model.set_weights(weights)
    # Only the validation-selected candidate is evaluated on test.
    indices=test[2]; actual=values[indices].ravel()
    pred=scaler.inverse_transform(model.predict(test[0],verbose=0)).ravel()
    baseline=values[indices-1].ravel()
    results=pd.DataFrame([metrics(actual,pred),metrics(actual,baseline)],index=[name,'Naive Baseline'])
    print(results); results.to_csv('selected_test_results.csv')
    plot_results(df,indices,actual,pred,baseline,history)
    model.save('selected_model.keras'); joblib.dump(scaler,'selected_scaler.pkl')

if __name__=='__main__': main()
```

### نتائج التنفيذ الفعلي

تم التحقق في البيئة الحالية من أن TensorFlow غير مثبتة. لم يتم تشغيل تدريب LSTM أو GRU، ولا اختيار أفضل إعداد فعلياً. تم تنفيذ فحص صياغة ملفات Python الثلاثة باستخدام py_compile بنجاح؛ وهذا ليس اختباراً لتدريب الشبكة. نجحت ثمانية إعدادات للمعالجة المسبقة (نوافذ 15 و30 و60 و90، مع الموسمية ودونها) في اختبارات الأبعاد، وتطابق تواريخ التحقق والاختبار، وتطابق آخر قيمة مدخلة مع اليوم السابق، وفصل الأهداف وتدريب scaler على التدريب فقط. الاختبارات ضمن بيانات اصطناعية محددة.

| القسم | عدد النوافذ (30 يوماً) | الأبعاد |
|---|---:|---|
| Training | 737 | (737,30,1) |
| Validation | 164 | (164,30,1) |
| Test | 165 | (165,30,1) |

| المقياس | Naive Baseline (فعلي) | LSTM | GRU |
|---|---:|---|---|
| MAE | 1.5640 | غير مقاس | غير مقاس |
| MSE | 3.9192 | غير مقاس | غير مقاس |
| RMSE | 1.9797 | غير مقاس | غير مقاس |
| R² | 0.9163 | غير مقاس | غير مقاس |

![Actual temperatures and naive baseline](baseline_predictions.png)

لا يمكن تشخيص Overfitting/Underfitting أو تحديد النموذج الأفضل دون منحنيات ونتائج التدريب. البيانات الاصطناعية منتظمة نسبياً ولا تمثل الطقس الحقيقي بكامل تعقيده. لا يصح اعتماد هذه النتائج كتوقعات جوية حقيقية. تجربة التكرار مصممة لاختيار النموذج عبر التحقق، لا الاختبار؛ يفضل استخدام اختبار مستقل جديد إذا تكررت القرارات بناء على نتائج الاختبار السابقة.

## 4. لماذا أصبح الأمر أفضل؟ (Why is the prompt better?)

حدد البرومبت المحسن الدور والمهمة والسياق والمراجع والتقييم والتحسين والمخرجات وفق T-C-R-E-I. عالج تسريب معلومات المستقبل، وأتاح تقييم النموذج على المقياس الأصلي ومقارنته بمرجع بسيط. أضاف التكرار تجربة منظمة لسبعة إعدادات على تواريخ تحقق موحدة، مع اختيار نموذج واحد قبل التقييم النهائي. لا يضمن البرومبت الأفضل دقة أعلى، بل يوفر منهجية أفضل للتحقق ويكشف حدود التنفيذ. يلزم تدريب النماذج في بيئة TensorFlow قبل أي ادعاء تفوق.

### التشغيل المحلي

```bash
pip install tensorflow numpy pandas matplotlib scikit-learn joblib
python improved.py
python iterate.py
```

يمكن تشغيل weak.py لإعادة تجربة الرد الأول، مع الانتباه إلى مشكلة التطبيع. لا تحتاج البيانات إلى تنزيل خارجي.

