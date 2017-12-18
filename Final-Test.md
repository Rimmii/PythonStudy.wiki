# Class

```Python
class MyString:
    def __init__ (self, str):
        self.str = str
    def __truediv__ (self, sep):
        return self.str.split(sep)
    def __rtruediv__(self, seq):
        return self.str.split(seq)

m = MyString("abcdabcabcdbcd")

print(m/"b")
print("b"/m)

#출력
#['a', 'cda', 'ca', 'cd', 'cd']
#['a', 'cda', 'ca', 'cd', 'cd']
#결과값 같음
```

truediv는 나누기(/) 실행하면 자동으로 나옴. 문자열 m 중에 b에서 짜름. b는 삭제됨.  
rtruediv는 똑같이 나누기가 맞긴 한데, b를 문자열 m으로 나눌 때 실행됨. 결과값 어차피 같음.  


```Python
class Vector:
    def __init__(self, x, y, z):
        self.x = x
        self.y = y
        self.z = z

    def show(self):
        print(self.x, "i + ", self.y, "j + ", self.z, "k")

    def __mul__(self, other):
        result = self.x * other.x + self.y * other.y + self.z * other.z
        return result

    def __rmul__(self, other):
        xx = self.x * other
        yy = self.y * other
        zz = self.z * other
        V = Vector(xx, yy, zz)
        return V

A = Vector(1, 2, 0)
B = Vector(3, -1, 2)
A.show() # 결과값 : 1 i +  2 j +  0 k

n = A * B  # mul 돌아감
p = 3 * A  # rmul 돌아감
print(n)   # 결과값 : 1
p.show()   # 결과값 : 3 i +  6 j +  0 k

```

벡터와 벡터를 곱할 경우, mul 함수가 돌아가서 두개의 내적 값이 나옴.  
숫자와 벡터를 곱한다 하면, rmul 이 돌아감. 순서가 바뀌었기 때문에 rmul이 돌아가서 정수배 벡터가 출력됨.  
만약 A * 3하면, 순서가 바뀌지는 않아서 mul이 돌아가는데, 3은 vector가 아니기 때문에 오류남. 숫자는 x, y, z 를 지원할 수 없다고.

# restriction enzyme

NCBI genbank에서 insulin의 염기서열을 가져와, "sequence.txt" 파일에 저장했다.


```
# sequence.txt

>M57671.1 Octodon degus insulin mRNA, complete cds
GCATTCTGAGGCATTCTCTAACAGGTTCTCGACCCTCCGCCATGGCCCCGTGGATGCATCTCCTCACCGT
GCTGGCCCTGCTGGCCCTCTGGGGACCCAACTCTGTTCAGGCCTATTCCAGCCAGCACCTGTGCGGCTCC
AACCTAGTGGAGGCACTGTACATGACATGTGGACGGAGTGGCTTCTATAGACCCCACGACCGCCGAGAGC
TGGAGGACCTCCAGGTGGAGCAGGCAGAACTGGGTCTGGAGGCAGGCGGCCTGCAGCCTTCGGCCCTGGA
GATGATTCTGCAGAAGCGCGGCATTGTGGATCAGTGCTGTAATAACATTTGCACATTTAACCAGCTGCAG
AACTACTGCAATGTCCCTTAGACACCTGCCTTGGGCCTGGCCTGCTGCTCTGCCCTGGCAACCAATAAAC
CCCTTGAATGAG

```

이것을 read모드로 읽어와서, 첫 줄의 쓸모없는 줄을 제거하기 위해 for문을 돌렸다.  
그런 다음, split을 이용해서 fragment를 만들어주었다.

```Python
f = open("sequence.txt", "r") # 읽기 모드로 불러왔다. 생략가능하다.
s = ''                        # 여기다 fragment를 저장한다.

for line in f:
    if line[0] == ">" :
        continue              # 첫 줄의 쓸모없는 것을 지워준다. 넘어가란 뜻이다.
    s += line.rstrip()        # 라인 하나하나를 받아와서 저장한다. 공백 없애면서 쭈우욱 저장됨.

f.close()                     # 파일은 꼭 닫는다. 충돌하면 답없음.

L = s.split("ACT")            # ACT를 자르는 제한효소. ACT 보이면 잘라버린다. (ACT는 삭제시킴)

print("sequence = ", s)
print("fragments = ", L)
print("Number of fragments : ", len(L))

```

```
출력값

sequence =  GCATTCTGAGGCATTCTCTAACAGGTTCTCGACCCTCCGCCATGGCCCCGTGGATGCATCTCCTCACCGTGCTGGCCCTGCTGGCCCTCTGGGGACCCAACTCTGTTCAGGCCTATTCCAGCCAGCACCTGTGCGGCTCCAACCTAGTGGAGGCACTGTACATGACATGTGGACGGAGTGGCTTCTATAGACCCCACGACCGCCGAGAGCTGGAGGACCTCCAGGTGGAGCAGGCAGAACTGGGTCTGGAGGCAGGCGGCCTGCAGCCTTCGGCCCTGGAGATGATTCTGCAGAAGCGCGGCATTGTGGATCAGTGCTGTAATAACATTTGCACATTTAACCAGCTGCAGAACTACTGCAATGTCCCTTAGACACCTGCCTTGGGCCTGGCCTGCTGCTCTGCCCTGGCAACCAATAAACCCCTTGAATGAG
fragments =  ['GCATTCTGAGGCATTCTCTAACAGGTTCTCGACCCTCCGCCATGGCCCCGTGGATGCATCTCCTCACCGTGCTGGCCCTGCTGGCCCTCTGGGGACCCA', 'CTGTTCAGGCCTATTCCAGCCAGCACCTGTGCGGCTCCAACCTAGTGGAGGC', 'GTACATGACATGTGGACGGAGTGGCTTCTATAGACCCCACGACCGCCGAGAGCTGGAGGACCTCCAGGTGGAGCAGGCAGA', 'GGGTCTGGAGGCAGGCGGCCTGCAGCCTTCGGCCCTGGAGATGATTCTGCAGAAGCGCGGCATTGTGGATCAGTGCTGTAATAACATTTGCACATTTAACCAGCTGCAGA', '', 'GCAATGTCCCTTAGACACCTGCCTTGGGCCTGGCCTGCTGCTCTGCCCTGGCAACCAATAAACCCCTTGAATGAG']
Number of fragments :  6

```

하지만 만약에, ACT가 아니라 ACT 또는 AGT로 자르고 싶으면 어떻게 해야할까?
이럴때, 정규표현식을 사용한다. re 모듈을 불러와서 사용한다.

```Python
import re                       # re 모듈 불러온다.

f = open("sequence.txt", "r")   # 똑같이 파일을 열고,
s = ''                          # s도 지정한다.

for line in f:
    if line[0] == ">" :
        continue                
    s += line.rstrip()

f.close()

L = re.split("A[CG]T", s)       # A[CG]T 를 이용한다. C 혹은 G라는 의미로 [CG]를 사용했다.

print("sequence = ", s)
print("fragments = ", L)
print("Number of fragments : ", len(L))

```

```
출력값

sequence =  GCATTCTGAGGCATTCTCTAACAGGTTCTCGACCCTCCGCCATGGCCCCGTGGATGCATCTCCTCACCGTGCTGGCCCTGCTGGCCCTCTGGGGACCCAACTCTGTTCAGGCCTATTCCAGCCAGCACCTGTGCGGCTCCAACCTAGTGGAGGCACTGTACATGACATGTGGACGGAGTGGCTTCTATAGACCCCACGACCGCCGAGAGCTGGAGGACCTCCAGGTGGAGCAGGCAGAACTGGGTCTGGAGGCAGGCGGCCTGCAGCCTTCGGCCCTGGAGATGATTCTGCAGAAGCGCGGCATTGTGGATCAGTGCTGTAATAACATTTGCACATTTAACCAGCTGCAGAACTACTGCAATGTCCCTTAGACACCTGCCTTGGGCCTGGCCTGCTGCTCTGCCCTGGCAACCAATAAACCCCTTGAATGAG
fragments =  ['GCATTCTGAGGCATTCTCTAACAGGTTCTCGACCCTCCGCCATGGCCCCGTGGATGCATCTCCTCACCGTGCTGGCCCTGCTGGCCCTCTGGGGACCCA', 'CTGTTCAGGCCTATTCCAGCCAGCACCTGTGCGGCTCCAACCT', 'GGAGGC', 'GTACATGACATGTGGACGG', 'GGCTTCTATAGACCCCACGACCGCCGAGAGCTGGAGGACCTCCAGGTGGAGCAGGCAGA', 'GGGTCTGGAGGCAGGCGGCCTGCAGCCTTCGGCCCTGGAGATGATTCTGCAGAAGCGCGGCATTGTGGATC', 'GCTGTAATAACATTTGCACATTTAACCAGCTGCAGA', '', 'GCAATGTCCCTTAGACACCTGCCTTGGGCCTGGCCTGCTGCTCTGCCCTGGCAACCAATAAACCCCTTGAATGAG']
Number of fragments :  9
```

L = re.split("A[CG]T", s) 에 주목하자.  
re 모듈을 불러와서 우리는 []에 특별한 의미를 줄 수 있게 되었다.  
s를 ACT 혹은 AGT로 잘라서, L에다 저장하겠다는 의미이다. 리스트로 저장된다.


# re 모듈

```Python
import re

s = "cat and bat"
p = "[abc]at"         # aat, bat, cat
m = re.search(p, s)   # 가장 첫 번째 매치되는 것을 찾는다.

string = m.group()    # 가장 처음 매치되는 것을 찾아 문자열로 반환한다.
L = re.findall(p, s)  # 전체에서 매치되는 것을 찾아 리스트로 반환한다.

print(string)
print(L)
```

```
결과값
cat
['cat', 'bat']
```

search는 맨 처음 걸리는 하나만 찾아서 문자열로 반환하고  
match는 가장 처음부터 그 문자열이 걸리는 지 찾는다.  
만약, "3 python" 이라는 것에서 'python' 문자가 있는지를 찾는다면,  
search를 하면 python이 있으니까 python이 반환되고,  
match를 하면 가장 처음이 python의 p가 아니라 3이기 때문에 못 찾는다. 바보다


* group을 보자.

```Python
import re

s = "cat and batitoritoperitoperopt"
p = "([a-z]{3}) and ([a-z]{3})"             # group을 묶어주었다.

m = re.search(p, s)

print("The pattern matched :", m.group())   # 매치된 패턴을 반환한다.
print("Positions :", m.span())              # 어디서 매치되었는지 위치를 보여준다.
print("Group1 :", m.group(1))               # 첫번째 group이 무엇인지 알려준다.
print("Group2 :", m.group(2))               # 두번째 group이 무엇인지 알려준다.
print("Groups :", m.groups())               # 전체 group을 튜플로 반환한다.

```

```
결과값
The pattern matched : cat and bat
Positions : (0, 11)
Group1 : cat
Group2 : bat
Groups : ('cat', 'bat')
```

* OR 

문자 |를 쓰면 or을 표현할 수 있다.

```Python
import re

s = "English in England"
p = "Engl(ish|and)"       # ish 또는 and
m = re.search(p, s)
L = re.findall(p, s)

print(m.group())          # 매치된 패턴을 반환한다.
print(m.group(1))         # 첫번째 group을 무엇인지 알려준다.
print(L)                  # 매치된 전체를 리스트로 반환한다.

```

```
결과값
English
ish
['ish', 'and']            # Engl 이 생략되어있다. 짜증난다.
```

* 복잡한 좌표 찾기
지금까지 배운 것을 토대로 한번 찾아보자. 

```Python
import re

line = "ATOM   2   C  CA  . GLY A 1 1  ? -7.884  16.748 13.071  1.00 51.38 ? 1  GLY A CA  1"

if re.search("^ATOM", line):             # 맨 처음이 ATOM으로 시작하는 것을 찾겠단 의미
    print("atom line found")             # 찾았으니까, 찾았다고 알려줌
    if re.search("\s+CA\s", line):       # (공백~)CA(공백) 을 찾자는 의미
        print("CA also found")           # 또 찾았다.
        m = re.search(r"\s+(-?\d+\.\d+)\s+(-?\d+\.\d+)\s+(-?\d+\.\d+)", line)
        # 공백이 몇개가 있고, 마이너스가 있거나 없을수도 있고(-?), 숫자 몇개가 있고(\d+),
        # 소숫점이 있고(\.), 또 숫자가 몇개가 반복되고(\d+) 그런걸 세 개를 찾자는 의미. 

        print(m.groups())                # 전체 group을 튜플로 반환한다.
        print("X :", m.group(1))         # 첫 번째 group
        print("Y :", m.group(2))         # 두 번째 group
        print("Z :", m.group(3))         # 세 번째 group

```

```
결과값
atom line found
CA also found
('-7.884', '16.748', '13.071')
X : -7.884
Y : 16.748
Z : 13.071
```

* sub % subn

```Python
import re

s = "aaabab"
result = re.sub("a+", "cd", s)      # s에서 a가 반복되는 것을 찾아서 cd로 바꾸겠다.
result_n = re.subn("a+", "cd", s)   # s에서 a가 반복되는 것을 찾아서 cd로 바꾸겠다 + 횟수

print(result)
print(result_n)

```

```
결과값
cdbcdb
('cdbcdb', 2)    # 튜플
```

* 저장하기 싫을 때 '?'

```Python
import re

m = re.search(r"(ab)+(\w+)", "ababcd")
# ab를 찾긴 하는데, 그게 저장됨.
print(m.group())
print(m.groups())

m = re.search(r"(?:ab)+(\w+)", "ababcd")
# ab를 찾긴 하지만 저장되지 않고 넘어감.
print(m.group())
print(m.groups())
# group1이 cd가 되어버림 (?) 뭔말

```

```
결과값
ababcd
('ab', 'cd')

ababcd
('cd',)
```
group으로 인식하지 말고 넘어가라는 의미 정도

* 숫자 찾기

```Python
import re

line = "   -5.23  1.2   3.4"
p = r"(-?\d+\.\d+)\s+(-?\d+\.\d+)\s+(-?\d+\.\d+)"
# 마이너스 존재 가능하고(-?), 숫자 하나 이상(\d+), 점 있고(\.), 숫자 하나 이상(\d+),
# 여백 몇개 있고(\s+) 이게 세번 반복됨.

m = re.search(p, line)

print(m.groups())
```

```
결과값
('-5.23', '1.2', '3.4')
```

* 숫자 찾을 때 정수가 있을 경우 + group의 혼란
```Python
import re

line = "  5.23   1   3.4"
k = r"(-?\d+(?:\.\d+)?) +(-?\d+(?:\.\d+)?) +(-?\d+(?:\.\d+)?)"
# 각 group 사이 ':?'는 이 group을 저장하지 말라는 의미.
# 무시하고 지나가라

m = re.search(k, line)

print("X =", m.group(1))
print("Y =", m.group(2))
print("Z =", m.group(3))
print(m.groups())
print(m.group())
```
```
결과값
X = 5.23
Y = 1
Z = 3.4
('5.23', '1', '3.4')
5.23   1   3.4
```

만약, ':?'를 삭제한다면?
```Python
import re

line = "  5.23   1   3.4"
k = r"(-?\d+(\.\d+)?) +(-?\d+(\.\d+)?) +(-?\d+(\.\d+)?)"
# 앞 예제에서 ':?'를 삭제시켜봄.

m = re.search(k, line)

print("X =", m.group(1))
print("Y =", m.group(2))
print("Z =", m.group(3))
print(m.groups())
print(m.group())

```
```
결과값
X = 5.23
Y = .23
Z = 1
('5.23', '.23', '1', None, '3.4', '.4')
5.23   1   3.4
```

결과값이 이상하게 출력된다. group(2)에서 갑자기 .23이라는 혼란스러운 결과가 출력된다.  
':?'를 지웠기 때문에, (-?\d+(\.\d+)?) 안의 (\.\d+)를 group으로 인식해버린다.  
따라서,  
group(1)은 (-?\d+(\.\d+)?)인 5.23,
group(2)은 그 안의 (\.\d+)인 .23 이 출력된 것이다.  
실제 매치된 패턴에는 영향을 끼치지 않지만, group에서 혼란이 생긴다.