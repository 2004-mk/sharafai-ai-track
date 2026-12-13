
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
---

## Prompt 3

### NLP — Sentiment Analysis

ضع محتوى NLP هنا

---

## Prompt 4

### Computer Vision — CNN

ضع محتوى Computer Vision هنا

---

## Prompt 5

### Deep Learning — LSTM

ضع محتوى Deep Learning هنا

