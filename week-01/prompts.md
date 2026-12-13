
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

ضع محتوى exercise2.md والمقارنة هنا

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

