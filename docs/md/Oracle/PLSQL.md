# PLSQL
## 1. 参数定义
**建议命名方法：**

![](image/sp220405_200210.png)
- `%type` 定义一个变量，其数据类型与已经定义的某个数据变量的类型相同，或者与数据库表的某个列的数据类型相同
- `%rowtype` 返回一个记录类型, 其数据类型和数据库表的数据结构相一致。

**定义记录类型：**
1. 第一种方式：
````plsql
declare
	type emp_record_type is record(
		v_name varchar2(50),
		v_sal emp.sal%type
	);
	emp_record emp_record_type;
begin
	-- 引用记录类型元素
	dbms_output.put_line(emp_record.v_name);
end;
````
2. 第二种方式：
````plsql
declare
	emp_record emp%rowtype;
begin
end;
````

**定义表类型：**
````plsql
declare
	type emp_table_type is table of emp%rowtype index of binary_integer;
	emp_table emp_table_type;
begin
	--引用表元素
	dbms_output.put_line(emp_table(1).ename);
end;
````

**定义可变数组类型：**
````plsql
declare
	type strings is varray(10) of varchar2(20);
	stringlist strings := strings('L','D','W');
begin
	--引用可变数组元素
	dbms_output.put_line(stringlist(2));
end;
````

## 2. 表和数组属性
![](image/sp220405_200726.png)

## 3. PLSQL控制语句
**IF语句**
````plsql
begin
	if <布尔表达式> then
		--要执行的语句；
	elsif <布尔表达式> then
		--要执行的语句；
	else
		--要执行的语句；
	end if；
end;
````

**CASE语句**
````plsql
CASE selector
  WHEN expression1 THEN result1
  WHEN expression2 THEN result2
  WHEN expressionN THEN resultN
  [ ELSE resultN+1]
END CASE;
````

**循环语句**
1. 第一种
````plsql
begin
	loop
		--要执行的语句；
	exit when <布尔表达式>
	end loop;
end;
````
2. 第二种
````plsql
begin
	while <布尔表达式> loop
		--要执行的语句；
	end loop;
end;
````
3. 第三种
````plsql
begin
	for i in 1 .. 10 loop --i 递增
		--要执行的语句；
	end loop;
end;
````
````plsql
begin
	for i in reverse 1 .. 10 loop --i 递减
		--要执行的语句；
	end loop;
end;
````
4. 第四种 
FOR ALL语句只适用于dml语句
````plsql
forall i in 1 .. table.count --需要事先准备好表类型或者数组类型
	--要执行的DML语句；
````

## 4. 显示游标的声明与使用
**显示游标的声明与使用**
````plsql
declare
	v_name emp.ename%type;
	v_sal emp.sal%type;
	--游标的声明
	cursor emp_cursor is select ename,sal from emp where rownum<11;
begin
	--打开游标
	open emp_cursor;
	--提取游标
	fetch emp_cursor into v_name,v_sal;
	while emp_cersor%found loop
		dbms_output.put_line(v_ename||'---'||to_char(v_sal) );
		fetch emp_cersor INTO v_ename, v_sal;
	end loop;
	--关闭游标
	close emp_cersor;
end;
````

**参数化游标**
````plsql
DECLARE
	v_ename  emp.ename%TYPE;
	v_sal   emp.sal%TYPE;
	CURSOR c_cursor(P_sal emp.sal%type)
	IS SELECT ename, sal FROM emp WHERE sal >=P_sal;
BEGIN
	OPEN c_cursor(1000);
	FETCH c_cursor INTO v_ename, v_sal;
	WHILE c_cursor %FOUND LOOP
		DBMS_OUTPUT.PUT_LINE(v_ename||'---'||to_char(v_sal) );
		FETCH c_cursor INTO v_ename, v_sal;
	END LOOP;
CLOSE c_cursor;
END;
````

## 5. 游标的属性
![](image/sp220405_201418.png)

## 6. 游标的for循环
````plsql
DECLARE
	CURSOR emp_cursor IS SELECT empno, ename, sal FROM emp ;
BEGIN
	--隐含打开游标
	FOR v_emp IN emp_cursor LOOP
		--隐含执行一个FETCH语句
		DBMS_OUTPUT.PUT_LINE( to_char(v_emp .empno)||'---'||v_emp .ename||'---'||to_char(v_emp .sal)) ;
	--隐含监测emp_cursor %NOTFOUND
	END LOOP;
	--隐含关闭游标
END;
````

## 7. 游标变量
**使用游标变量处理不同的查询**
````plsql
declare
	v_val varchar2(10);
	v_id number;
	v_name varchar2(30);
	/*type c_n is ref cursor;*/ --常规定义游标变量
	/*c_nnn c_n;*/
	c_nnn sys_refcursor; --简单定义游标变量
begin
	v_val := '&val';
	if v_val = 'e' then
		open c_nnn for select empno,ename from emp;
	elsif v_val = 'd' then
		open c_nnn for select deptno,dname from dept;
	else
		null;
	end if;
	loop
		fetch c_nnn into v_id,v_name;
		exit when c_nnn%notfound;
		dbms_output.put_line(v_id||','||v_name);
	end loop;
	close c_nnn;
end;
````

## 8. 创建函数
````plsql
--创建一个函数
--自动保存在数据库中
create function add2num(num1 number,num2 number)
return number
is
	v_sum number;
begin
	v_sum := num1 + num2;
	return v_sum;
end;
````
````plsql
--调用函数
declare
	v_sum number;
begin
	v_sum := add2num(3,6);
	/*v_sum:=add2num(num1=>3,num2=>6);*/
	/*v_sum:=add2num(num1=>3,6);*/
	dbms_output.put_line(v_sum);
end;
--关于函数的参数
--定义函数的时候，不要在参数的数据类型上再加长度限制
--参数可以设置默认值

--in参数，默认情况下，只接收输入，不输出
--out参数，将输入置null，会跟着输出
--inout 接收输入，也可以输出 
````

## 9. 创建存储过程
````plsql
--创建一个存储过程
--不是一个事务
create or replace procedure pro_my(money number,man1 number,man2 number)
is
begin
	update emp set sal=sal-money where empno=man1;
	update emp set sal=sal+money where empno=man2;
	commit;
end;
````
````plsql
--使用存储过程
begin
	pro_my(5, 7369, 7499);
end;
````

## 10. 创建包
````plsql
--创建包的定义
create or replace package sc_pack
is
	v_version varchar2(10) := '1.1.2';
	--根据学生的学号，统计该生的平均分
	function getAvgByNo(stuNo number) return number;
	--创建存储过程，实现增加一行成绩
	procedure addScore(stuid number,courid number,score number);
	procedure updateScore(stuid number,courid number,score number);
	procedure updateScore(stuname varchar2;);
	procedure delScore(stuid number,courid number);
end;
````
````plsql
--创建包的主体
create or replace package body sc_pack
is
	-- getAvgByNo
	function getAvgByNo(stuNo number) return number
	is
		avg_score number;
	begin
		select avg(course_score) into avg_score from score where student_id=stuNo;
		return avg_score;
	end;
	-- addScore
	procedure addScore(stuid number,courid number,score number)
	is
	begin
		insert into score values(courid,score,stuid);
		commit;
	end;
	-- updateScore
	procedure updateScore(stuid number,courid number,score number)
	is
		begin
		update score set course_score=score where student_id=stuid and course_id=courid;
		commit;
	end;
	-- delScore
	procedure delScore(stuid number,courid number)
	is
	begin
		delete score where student_id=stuid and course_id=courid;
		commit;
	end;
end;
````
````plsql
--包的使用
begin
	dbms_output.put_line(sc_pack.v_version);
	dbms_output.put_line(sc_pack.getAvgByNo(2022));
	sc_pack.addscore(2022, 1, 11);
end;
````

## 11. 创建触发器
````plsql
--当删除emp2这张表的记录时，在另一张表上修改表记录的个数
--在触发器中，DML语句不要写commit，它的commit时随着事件提交的
create or replace trigger tri_emp2_count
after
delete on emp2
begin
	update emp2_count set e_count=e_count - 1;
end;
````
````plsql
create or replace trigger tri_emp2_add
after
insert on emp2
begin
	update emp2_count set e_count=e_count + 1;
end;
````
````plsql
--多个事件的触发的情况
create or replace trigger tri_emp2_count
after
delete or insert on emp2
begin
	if deleting then
		update emp2_count set e_count=e_count - 1;
	else
		update emp2_count set e_count=e_count + 1;
	end if;
end;
````
````plsql
--oracle中的一些系统属性
--当emp2表中发生增删改操作时，记录操作者、操作类型、操作时间
create or replace trigger tr_emp2_op
after
insert or update or delete on emp2
for each row
begin
	insert into emp2_opr values(ora_login_user, sysdate, ora_dict_obj_type);
end;
````
````plsql
--关于old和new关键字,同时记录事件前和事件后的不同数据
--记录emp2表中的工资修改时间、前工资、修改后的工资
create or replace trigger tr_emp2_mod
after
update on emp2
for each row
begin
	insert into emp2_mod values(sysdate, :old.sal, :new.sal);
end;
````
````plsql
--使用触发器拦截事件
--对emp2表的DML操作只能限制在8点到18点之间
create or replace trigger tr_emp2_limit
before
insert or update or delete on emp2
begin 
	if to_char(sysdate,'hh24') < 8 or to_char(sysdate, 'hh24') > 18 then
		raise_application_error(-2000,'stop');
	end if;
end;
````

## 12. 动态SQL
````plsql
--将sql语句作为一个字符串，传递进来，使用execute immediate执行它
declare
	v_sql varchar2(500);
begin
	v_sql := '&sql';
	execute immediate v_sql;
	commit;
end;
````
````plsql
--使用冒号占位符的情况
declare
	v_sql varchar2(500);
	v_id number;
begin
	v_id:=&id;
	v_sql := 'insert into emp2 values(''fff'',:sal,:aa)';
	execute immediate v_sql
	using &sal,v_id;
commit;
end;
````
````plsql
--使用returning的情况
--如果DML操作带有returning语句，那么执行动态也需要加上returning。
declare
	v_sql varchar2(500);
	v_name varchar2(10);
begin
	v_sql := 'update emp set sal=10000 where empno=7369 returning ename into :1';
	execute immediate v_sql
	returning into v_name;
	dbms_output.put_line(v_name);
	commit;
end;
````
````plsql
--同时包含using和returning的动态语句
declare
	v_sql varchar2(500);
	v_id number;
	v_name varchar2(20);
	v_sal number;
begin
	v_id := &id;
	v_sql := 'insert into emp2 values(''fff'',:s,:aa) returning ename,sal into :ename,:sal';
	execute immediate v_sql
	using &sal,v_id
	returning into v_name,v_sal;
	dbms_output.put_line(v_name||','||v_sal);
	commit;
end;
````
````plsql
--动态sql处理单行查询
declare
	v_sql varchar2(500);
	v_name varchar2(50);
	v_sal number;
begin
	v_sql := 'select ename,sal from emp where empno=7369';
	execute immediate v_sql
	into v_name,v_sal;
	dbms_output.put_line(v_name||','||v_sal);
end;
````
````plsql
--动态sql处理多行查询
--需要使用游标变量
declare
	v_sql varchar2(500);
	emp_cursor sys_refcursor;
	v_name varchar2(30);
	v_sal number;
begin
	v_sql := 'select ename,sal from emp';
	open emp_cursor for v_sql;
	loop
		fetch emp_cursor into v_name,v_sal;
		exit when emp_cursor%notfound;
		dbms_output.put_line(v_name||','||v_sal);
	end loop;
	close emp_cursor;
end;
````

## 13. 异常处理
````plsql
--预定义异常
DECLARE
	v_name VARCHAR2(2);
BEGIN
	SELECT ename INTO v_name FROM emp;
	dbms_output.put_line('hello');
EXCEPTION
	WHEN too_many_rows THEN
		dbms_output.put_line('to many rows');
	WHEN OTHERS THEN
		dbms_output.put_line('error');
END;
````
````plsql
--非预定义异常
--使用others捕捉所有异常，得到异常代码
--使用异常代码定义一种异常
DECLARE
	v_num1 NUMBER := 10;
	v_num2 NUMBER := 0;
	v_result NUMBER;
	--定义异常变量并与某一异常代码捆绑在一起
	my_exce EXCEPTION;
	PRAGMA EXCEPTION_INIT(my_exce, -1476);
BEGIN
	v_result := v_num1 / v_num2;
EXCEPTION
	WHEN my_exce THEN
		dbms_output.put_line('除数不能为0');
	WHEN OTHERS THEN
		dbms_output.put_line(SQLCODE || ',' || SQLERRM);
END;
````
````plsql
--用户自定义异常
declare
	v_add number := 1;
	too_small exception;
begin
	if v_add < 1000 then
		raise too_small;
	end if;
	update emp set sal=sal+v_add where empno=7369;
	commit;
exception
	when too_small then
		dbms_output.put_line('加这么少，谁鸟你啊');
end;
````
````plsql
--使用聚合函数预先判断异常情况
--raise_application_error可以直接生成一个自定义异常
declare
	v_deptid number := 99;
	v_resu number;
begin
	select count(*) into v_resu from emp where deptno=v_deptid;
	if v_resu=0 then
		raise_application_error(-20004, 'aaa');
	end if;
EXCEPTION
	WHEN OTHERS THEN
		dbms_output.put_line(SQLCODE || ',' || SQLERRM);
end;
````
````plsql
--语句块嵌套的情况
--内部异常先被内部处理，如果内部没有处理，则传递到外部处理
--外部异常只能由外部处理
declare
	v_num1 number;
begin
	v_num1 := 10/0;
	declare
		v_num2 number;
	begin
		v_num2 := 10/2;
		dbms_output.put_line(v_num1);
	exception
		when others then
			dbms_output.put_line('内部捕捉');
	end;
exception
	when others then
		dbms_output.put_line('外部捕捉');
end;
````