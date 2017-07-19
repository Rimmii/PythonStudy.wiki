# 리스트 처리하기

* 리스트 예시

```python
movies = ["The Holy Grail", 1975, "Terry Jones & Terry Gilliam", 91, ["Graham Chapman", ["Michael Palin", "John Cleese", "Terry Gilliam", "Eric Idle",
"Terry Jones"]]]
```

* 2개의 인자를 이용한 함수

the_list와 level을 이용해, 각 리스트의 단계를 들여쓰기로 구분이 가능하게 했다.

isinstance()는 특정 형의 데이터를 갖고 있는지 확인하는 내장함수이다. (이 경우 list = True인지 확인)

```python
def print_lol(the_list, level):
    for each_item in the_list:
        if isinstance(each_item, list):
            print_lol(each_item, level+1)
        else:
            for tab_stop in range(level):
                print("\t", end='')
            print(each_item)
```


* 3개의 인자를 이용한 함수

indent를 이용해, 사용자가 원할 때만 들여쓰기를 하도록 설정했다.

indent의 초기값을 False로 설정해둔 후, 함수를 실행할 때 인자2에 True를 설정해 선택적으로 들여쓰기가 가능하도록 했다.
인자3에 값을 넣어, 들여쓰기를 시작할 위치를 설정했다.
이 때, 인자2에 기본값을 설정했을 경우, 인자3에도 기본값을 설정해야 한다.

```python
def print_lol(the_list, indent = False, level = 0):
    for each_item in the_list:
        if isinstance(each_item, list):
            print_lol(each_item, indent, level+1)
        else:
            if indent:
                for tab_stop in range(level):
                    print("\t", end='')
            print(each_item)



# 3번 들여쓴 후 리스트를 단계에 따라 들여쓰기 한다
print_lol(movies, True, 3)

# 들여쓰기 없이 리스트를 나열한다.
print_lol(movies)
```