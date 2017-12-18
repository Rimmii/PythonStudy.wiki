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

truediv는 나누기(/) 실행하면 자동으로 나옴. 문자열 m 중에 b에서 짜름. b는 삭제
/rtruediv는 똑같이 나누기가 맞긴 한데, b를 문자열 m으로 나눌 때 실행됨. 결과값 어차피 같음.