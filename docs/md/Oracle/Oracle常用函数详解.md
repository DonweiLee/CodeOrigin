# oracle常用函数详解
Oracle SQL 提供了用于执行特定操作的专用函数。这些函数大大增强了 SQL 语言的功能。函数可以接受零个或者多个输入参数，并返回一个输出结果。 oracle 数据库中主要使用两种类型的函数：
1. **单行函数**：对每一个函数应用在表的记录中时，只能输入一行结果，返回一个结果，
比如：MOD(x,y)返回 x 除以 y 的余数（x 和 y 可以是两个整数，也可以是表中的整
数列）。常用的单行函数有：
Ø  字符函数：对字符串操作。
Ø  数字函数：对数字进行计算，返回一个数字。
Ø  转换函数：可以将一种数据类型转换为另外一种数据类型。
Ø  日期函数：对日期和时间进行处理。
2. **聚合函数**：聚合函数同时可以对多行数据进行操作，并返回一个结果。比如 SUM(x)
返回结果集中 x 列的总合。

## 1. 字符函数
字符函数接受字符参数，这些参数可以是表中的列，也可以是一个字符串表达式。
常用的字符函数：
![](image/sp220405_204107.png)
上面各函数的例子：
![](image/sp220405_204220.png)

## 2. 数字函数
数字函数接受数字参数，参数可以来自表中的一列，也可以是一个数字表达式。
![](image/sp220405_204323.png)
说明：
1.  **`ROUND(X[,Y])`**，四舍五入。
在缺省 y 时，默认 y=0；比如：ROUND(3.56)=4。
y 是正整数，就是四舍五入到小数点后 y 位。ROUND(5.654,2)=5.65。
y 是负整数，四舍五入到小数点左边|y|位。ROUND(351.654,-2)=400。
2.  **`TRUNC(x[,y])`**，直接截取，不四舍五入。
在缺省 y 时，默认 y=0；比如：TRUNC (3.56)=3。
Y是正整数，就是四舍五入到小数点后 y 位。TRUNC (5.654,2)=5.65。
y 是负整数，四舍五入到小数点左边|y|位。TRUNC (351.654,-2)=300。

## 3. 日期函数
日期函数对日期进行运算。常用的日期函数有：
1. **`ADD_MONTHS(d,n)`**，在某一个日期 d 上，加上指定的月数 n，返回计算后的新日期。
d 表示日期，n 表示要加的月数。
````SQL
SELECT SYSDATE,add_months(SYSDATE,5) FROM dual;
````

2. **`LAST_DAY(d)`**，返回指定日期当月的最后一天。
````SQL
SELECT SYSDATE,last_day(SYSDATE) FROM dual;
````

3. **`ROUND(d[,fmt])`**，返回一个以 fmt 为格式的四舍五入日期值， d 是日期， fmt 是格式
模型。默认 fmt 为 DDD，即月中的某一天。
	-  如果 fmt 为“YEAR”则舍入到某年的 1 月 1 日，即前半年舍去，后半年作为下一年。
	- 如果 fmt 为“MONTH”则舍入到某月的 1 日，即前月舍去，后半月作为下一月。
	- 默认为“DDD”，即月中的某一天，最靠近的天，前半天舍去，后半天作为第二天。
	- 如果 fmt 为“DAY”则舍入到最近的周的周日，即上半周舍去，下半周作为下一周周日。
````SQL
SELECT SYSDATE,ROUND(SYSDATE),ROUND(SYSDATE,'day'),ROUND(SYSDATE,'month'),ROUND(SYSDATE,'year') FROM dual;
````
与 ROUND 对应的函数时 `TRUNC(d[,fmt])`对日期的操作， TRUNC 与 ROUND 非常相似，只是不对日期进行舍入，直接截取到对应格式的第一天。

4. **`EXTRACT(fmt FROM d)`**，提取日期中的特定部分。
fmt 为：YEAR、MONTH、DAY、HOUR、MINUTE、SECOND。其中 YEAR、MONTH、DAY可以为 DATE 类型匹配，也可以与 TIMESTAMP 类型匹配；但是 HOUR、MINUTE、SECOND 必须与 TIMESTAMP 类型匹配。
HOUR 匹配的结果中没有加上时区，因此在中国运行的结果小 8 小时。
````SQL
SELECT SYSDATE "date",
 EXTRACT(YEAR FROM SYSDATE)"year",
 EXTRACT(MONTH FROM SYSDATE)"month",
 EXTRACT(DAY FROM SYSDATE)"day",
 EXTRACT(HOUR FROM SYSTIMESTAMP)"hour",
 EXTRACT(MINUTE FROM SYSTIMESTAMP)"minute",
 EXTRACT(SECOND FROM SYSTIMESTAMP)"second"
FROM dual;
````

## 4. 转换函数
转换函数将值从一种数据类型转换为另外一种数据类型。常见的转换函数有：
**`TO_CHAR(d|n[,fmt])`**
把日期和数字转换为制定格式的字符串。Fmt是格式化字符串
代码演示：TO_CHAR对日期的处理
````SQL
SELECT TO_CHAR(SYSDATE,'YYYY"年"MM"月"DD"日" HH24:MI:SS')"date" FROM dual;
````
>代码解析：
>在格式化字符串中，使用双引号对非格式化字符进行引用
>针对数字的格式化，格式化字符有：

![](image/sp220405_205532.png)
代码演示：TO_CHAR对数字的处理
````SQL
SELECT TO_CHAR(-123123.45,'L9.9EEEEPR')"date" FROM dual;
````

**`TO_DATE(X,[,fmt])`**
把一个字符串以fmt格式转换成一个日期类型

**`TO_NUMBER(X,[,fmt])`**
把一个字符串以fmt格式转换为一个数字
代码演示：TO_NUM函数
````SQL
SELECT TO_NUMBER('-$12,345.67','$99,999.99')"num" FROM dual;
````

## 5. 其它单行函数
**`NVL(X,VALUE)`**
如果X为空，返回value，否则返回X
例：对工资是2000元以下的员工，如果没发奖金，每人奖金100元
代码演示：NVL函数
````SQL
SELECT ENAME,JOB,SAL,NVL(COMM,100) FROM EMP WHERE SAL<2000;
````

**`NVL2(x,value1,value2)`**
如果x非空，返回value1，否则返回value2
例：对EMP表中工资为2000元以下的员工，如果没有奖金，则奖金为200元，如果有奖金，则在原来的奖金基础上加100元
代码演示：NVL2函数
````SQL
SELECT ENAME,JOB,SAL,NVL2(COMM,comm+100,200) "comm" FROM EMP WHERE SAL<2000;
````

## 6. 聚合函数
聚合函数同时对一组数据进行操作，返回一行结果，比如计算一组数据的总和，平均值等。
![](image/sp220405_205933.png)
例：求本月所有员工的基本工资总和
代码演示：sum函数
````SQL
SELECT SUM(sal) FROM emp;
````
例：求不同部门的平均工资
代码演示：AVG函数下的分组查询
````SQL
SELECT DEPTNO,AVG(SAL) FROM EMP GROUP BY DEPTNO;  
````