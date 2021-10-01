# 1. 주요 문법 
- 시작 태그와 끝 태그 : <? PHP ?> 
- 확장자 : 소문자 php 
- 주석 처리 : // 라인 주석, /* 블록 주석 */, # 쉘 형식 라인 주석 
- 명령 구분 : 세미콜론(;) 
- 대소문자 구분하지 않음 
- 태그와 같이 사용 
- echo 함수 :  간단한 문자열 출력 

```php
<?php 
echo("Heoll world");
/*  주석입니다  */
?>
<h1>This is
<?php  echo(" an ")?> example.</h1>
```

# 2.기본 출력과 키워드 
﻿
## (1) print() 함수
- 기본 출력 함수
﻿- 반환 값 : 1
- 하나의 인수를 취할 수 있음

```php
<?php 
print("출력문자열")
print "출력문자열"
?>
```

## (2) echo() 함수
- 반환 값 없음
- 여러 개의 매개 변수를 취할 수 있음
- 출력 구문이 print보다 빠름

```php
<?php 
echo "a","b","c";
?>
```

## (3) print_r() 함수
- 배열 출력 함수

```php
<?php 
print_r(“출력 문자열”) 
print_r(var_name, return_output)
?>
```

## (4) 키워드
http://phpweb.hostnet.com.br/manual/kr/reserved.keywords.php

﻿﻿
## (5) 리터럴이란?
- 표현할 수 있는 수치

```
<!DOCTYPE html>
<html>
<head>
<meta charset="EUC-KR">
<title>print</title>
</head>
<body>
    <?php
	print "<h4> print 문자열 표시입니다 </h4>";
	print "<h4 style='color: red;'>print 문자열 표시입니다 </h4>"
   ?>	
   <hr>
      <?php
	print_r ( " 출력문 연습입니다01 <br>", FALSE );
	print_r ( " 출력문 연습입니다02 <br>", TRUE );
	$res = print_r ( "출력문 연습입니다03 <br>", TRUE );
	echo $res;
      ?>
      <hr>
      <?php
	echo "정수:", 10, "<br>";
	echo "한문자 :", 'a', "<br>";
	echo "문자열 : ", "abc", "<br>";
	echo "실수  :", 92.7, "<br>";
     ?>
        <hr>
</body>
</html>
```

# 3. 자료형
## (1)  변수란? 
- 변하는 수를 담는 것 

## (2)변수의 자주 사용되는 표현 
- 숫자나 문자열 같은 데이터를 포함하는 컨테이너 
- ‘변수에 값을 저장하는’, ‘할당’이라는 표현도 사용 

## (3) 변수 이름 
- 변수를 선언하게 되면 고유의 이름이 됨 
- 문법에 따른 형태로 개발자가 자유롭게 넣을 수 있음 

## (4)  PHP 변수의 이름 지정 규칙 
- 모든 변수는 $부호로 시작하고 그 뒤에 변수 이름 선언 
- 문자 또는 밑줄 문자로 시작 예) $aa ; $_abc; 
- 숫자로 시작할 수 없음 예) $5a;  X $7b;  X 
- 영어, 숫자와 밑줄 포함 : A-z, 0-9, 및 _ 
- 공백을 포함할 수 없음 

## (5) PHP 변수 선언의 예 

```
$mdata = 1;
```

-> $mdata : 1이란 값을 대입받은 변수 
-> 1: 리터럴(코드에 직접 쓰는 데이터) 

## (6)  PHP 데이터 타입 
- Integer : 정수(-2,147,483,648 ~ 2,147,483,647), 10진수, 8진수, 16진수 리터럴(int) 
- 10진수 : 일반적인 수치 (1,100,1000)
- 8진수 : 일반 수치 앞에 접두사 0을 붙임 (010,020)
- 16진수 : 접두사 0과 소문자 x를 결함 (0x10, 0x12)
- Floating point number : 실수(Float), 지수(Double) 
- String : 문자열 
- Booleans : TRUE, FALSE 
- Array : 하나의 단일 변수에 여러 값을 저장하는 배열 
- Object : class 등으로 지정하는 사용자 자료형 
- Resource 및 NULL 

```
<!-- var_dump () 함수는 데이터 타입과 값을 반환합니다  -->
    <?php
    $a_my=123;
    echo var_dump($a_my), "<br>";    //int    , float
    echo gettype($a_my), "<br><hr>";  //integer  , double 
    
    $abc='123';
    echo var_dump($abc), "<br>";
    echo gettype($abc), "<br><hr>";
    
        $a =100;
        echo var_dump($a), "<br>"; 
        
        $a = -100;
        echo var_dump($a), "<br>";
        
        $a =0100;//8진수
        echo var_dump($a), "<br>";
        
        $a =0x100;//16진수 
        echo var_dump($a), "<br>";
        
        $a =92.7;//실수 
        echo var_dump($a), "<br>";
        
        $a =TRUE;//boolean
        echo var_dump($a), "<br>";

	?>
```

# 4. 연산자
## (1) 산술연산자
$x=10; $y=2

$X + $Y (덧셈) = 12
$X - $Y (뺄셈) = 8
- $X (부호 반대) = -10
$X * $Y (곱셈) = 20
$X ** $Y (거듭제곱) = 100
$X / $Y (나눗셈) = 5
$X % $Y (나머지) = 0

## (2) 관계연산자
$x=25;$y=35;$z="35"

1) $x == $y
false
Returns true if $x is equal to $y
2) $x === $z
false
Returns true if $x is equal to $y, and they are of the same type
3) $x != $y
true
Returns true if $x is not equal to $y
4) $x <> $y
Returns true if $x is not equal to $y
5)$x !== $y
true
Returns true if $x is not equal to $y, or they are not of the same type
6)$x > $y
false
Returns true if $x is greater than $y
7) $x < $y
true
Returns true if $x is less than $y
8) $x >= $y
false
Returns true if $x is greater than or equal to $y
9) $x <= $y
true
Returns true if $x is less than or equal to $y

## (3) 대입연산자
1)x = y
The left operand gets set to the value of the expression on the right

2) x += y
x = x + y

3) x -= y
x = x - y

4)x *= y
x = x * y

5)x /= y
x = x / y

6) x %= y
x = x % y

## (4) 증가/증감 연산자 
++$x / $x++ (증가 연산자) : 변수값에서  +1
--$x / $x-- (증감 연산자) : 변수값에서  -1

## (5) 논리 연산자
$x=true; $y=false

1) and : 논리식이 모두 참이면 참을 반환함. (AND 연산)
$x and $y  false 

2) or : 논리식 중에서 하나라도 참이면 참을 반환함. (OR 연산)
$x or $y true

3) xor : 논리식이 서로 다르면 참을 반환함. (XOR 연산)
$x xor $y true

4) && : 논리식이 모두 참이면 참을 반환함. (AND 연산)
$x && $y false 

5) || : 논리식 중에서 하나라도 참이면 참을 반환함. (OR 연산)
$x || $y true

6) ! : 논리식의 결과가 참이면 거짓을, 거짓이면 참을 반환함. (NOT 연산)
!$x false 

## (6) 문자열 연산자
$str="Hello"; $str2="World!"

1) . 
$str1.$str2 -> Hello World!

2).=
$str1 .= $str2
$str1 -> Hello World!

## (7) 결합 연산자 
- 결합 연산자로 두 값을 비교하여 0, 1, -1 반환 

## (8) 삼항 연산자
결과 = 조건식 ? 반환값1 : 반환값2

## (9) 비트 연산자
$x=2 ; $y=10

1) & : 대응되는 비트가 모두 1이면 1을 반환함. (비트 AND 연산)
$x & $y  -> 2

2) | : 대응되는 비트 중에서 하나라도 1이면 1을 반환함. (비트 OR 연산)
$x | $y -> 10

3) ^ : 대응되는 비트가 서로 다르면 1을 반환함. (비트 XOR 연산)
$x ^ $y -> 8

4) ~ : 비트를 1이면 0으로, 0이면 1로 반전시킴. (비트 NOT 연산)
~$y  -> -11

5) << : 지정한 수만큼 비트를 전부 왼쪽으로 이동시킴. (left shift 연산)
$y << 2  -> 40

6) >> : 부호를 유지하면서 지정한 수만큼 비트를 전부 오른쪽으로 이동시킴. (right shift 연산)
$y >> 2  -> 2

## (10) 연산자 우선순위 
증가/증감 연산자(++,--) > 논리연산자 중(!) > 산술연산자(*,/,+,-) > 비교연산자(<,=>,...) > 논리연산자 중(&&,||) > 대입연산자(+=,-=,...) > 논리 연산자 중(and,xor,or)

# 5. 조건문

```
if(조건식){
	명령문;
}

if(조건식) {
	true 명령문;
} else {
	flase 명령문;
}

if(조건식01){
	01 true 명령문;
} else if(조건식02){
	02 true 명령문;
} else {
	false 명령문;
}

switch(n){
	case label1:            
		명령문;            
		break;
	case label2:
		명령문;
		break;
	case label3:
		명령문;
		break;
	…… 
	default:
		명령문; 
		break;  
} 
```

# 6. 반복문
## (1) 반복문의 종류 
- while문 : 조건이 참으로 평가될 때까지 코드 블록 반복 
- do ~ while문 : 코드 블록이 한 번 실행된 다음 조건 평가 (조건이 true인 동안 명령문 반복) 
- for문 : 카운터가 지정된 숫자에 도달할 때까지 코드 블록 반복 
- foreach문 : 배열의 각 요소에 대한 코드 블록 반복 

```

$i = 0;
$num = 3;

while($i < $num) {
	echo "Value of i=". $i."<br />";
	$i++;
}
```
-->
Value of i=0
Value of i=1
Value of i=2

```
$i = 0;
do {
	$i++;
	echo "The number is " .$i"."<br />";
}while($i <=3);
```
--> 출력후 비교되기 때문에 4가 조건문의 false라도 먼저 출력됨
The number is 2
The number is 3
The number is 4

```
for($i=1;$i<=3;$i++){
	echo "The number is " .$i"."<br />";
}
```
-->
The number is 1
The number is 2
The number is 3

## (2) 추가 키워드
- break : 구문 중단
- continue : 구문 반복진행
- 무한루프
```
while(true){...}

for(;;){...}
```

# 7. 배열
## (1) 배열이란? 
- 하나의 변수 이름으로 여러 개의 데이터를 나열해서 대입하여 관리하는 것
## (2) 배열의 종류 
- Indexed array : 숫자로 인덱스를 관리하는 배열 
- Keynames array : 각 키가 고유 한 값을 갖는 배열 
- Multiple array : 하나 이상의 배열이 포함된 배열
## (3) Indexed array 
- 인덱스로 값을 관리하는 배열 
```
$x=array(50,40,60,8,6,"abc");
$x[0]=50
$x[1]=40
$x[2]=60
$x[3]=8
$x[4]=6
$x[5]="abc"

```
## (4) Keynames array 
- Associative arrays 
- 배열을 저장할 때 key와 value를 함께 저장하는 방법
```
$fruit["사과"] = 2000;
$fruit["귤"] = 1000;
$fruit["배"] = 5000;

$fruit = array(
	"사과" => 2000;
	"귤" => 1000;
	"배" => 5000;
);
```
