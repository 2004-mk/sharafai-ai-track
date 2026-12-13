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
