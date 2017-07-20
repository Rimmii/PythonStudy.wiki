# 영속성

* 처리하고 출력하기

Chapter 3 마지막 코드를 계속 이용하였다.

man, other이라는 빈 리스트를 만든 후, line_spoken 변수에서 불필요한 공백문자를 strip()매서드로 제거했다. 그런 다음 role 값에 따라 line_spoken을 각 리스트에 추가하고, 출력하는 코드로 수정하였다.

```python
man = []
other = []

try:
    data = open('sketch.txt')

    for each_line in data:
        try:
            (role, line_spoken) = each_line.split(':', 1)
            line_spoken = line_spoken.strip()
            if role == 'Man':
                man.append(line_spoken)
            elif role == 'Other Man':
                other.append(line_spoken)

        except ValueError:
            pass

    data.close()

except IOError:
    print('The data file is missing!')


print(man)
print(other)
```

쓰기 모드로 파일을 열어, man_data.txt와 other_data.txt 파일을 생성하게끔 했다. 위의 코드 뒤에 아래 코드를 추가했다.

(w 접근 모드를 사용하면 해당 파일을 열며, 기존에 파일이 있던 경우 이전 내용이 모두 지워진다. 기존에 없는 파일을 w 모드로 열면, 먼저 파일을 만든 후 쓰기 모드로 연다.

쓰기 모드를 위해 열때는 w, 파일의 끝에 추가하기 위해서는 a, 파일의 내용을 지우지 않고 읽고 쓰기 위해 열려면 w+모드를 사용한다.)

```python
try:
    man_file = open('man_data.txt', 'w')
    other_file = open('other_data.txt', 'w')

    print(man, file = man_file)
    print(other, file = other_file)

    man_file.close()
    other_file.close()

except IOError:
    print('File error')

#작업을 다 끝낸 후, 반드시 파일을 닫아야 한다.
#파일을 닫아야 캐시에 남아 있던 데이터도 실제 파일에 써지는데, 이를 flushing이라 한다.
```

만약, 위의 코드에서 두번째 print에서 문제가 발생할 경우, except로 넘어가 IOError를 처리한다. 그 과정에서 close()는 실행되지 않는다. 이를 해결하기 위해, finally을 이용한다.

어떤 에러가 생기더라도 반드시 실행해야 하는 코드가 있다면, try문의 finally 스위트에 추가한다.

```python
try:
    man_file = open('man_data.txt', 'w')
    other_file = open('other_data.txt', 'w')

    print(man, file = man_file)
    print(other, file = other_file)

except IOError:
    print('File error')

finally:
    man_file.close()
    other_file.close()
```