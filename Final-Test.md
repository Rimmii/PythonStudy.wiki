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
A.show()

n = A * B  #mul 돌아감
p = 3 * A  #rmul 돌아감
print(n)
p.show()

```