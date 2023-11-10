## Примеры из HWorker

- `Versioned` означает надобность хранения всех версий объекта, если находится в аннотации возвращаемого типа
- `Versioned[type, -1]` означает работу с последней версией объекта (эквивалентно просто `type`, работаем с последней версией по умолчанию)
- `Versioned[type, 0]` означает работу с первой версией объекта (нужно например в валидаторе посещаемости)
- `Versioned[type, ...]` означает, что процедура работает со всеми версиями объекта

```python
def download() -> list[Versioned[Homework]]:
	...

def get_solutions(hw: Homework) -> Versioned[Solution]:
	...

@mapping("hw": "{0}", "return": "{0}_check{inc}")
def get_checks(hw: Homework) -> list[Check]:
        ...

@mapping("solution": "{1}", "check": "{2}", "return": "{1}{2}")
def runtime(solution: Solution, check: Check) -> CheckResult:
	...

def validate(solution: Solution) -> CheckResult:
	...

def attendance_validate(solution: Versioned[Solution, 0]) -> CheckResult:
	...

def custom_validate(solution: Versioned[Solution, ...]) -> CheckResult:
	...

def score(check_results: list[CheckResult]) -> Score:
	...

def final_score(scores: list[Score]) -> FinalScore:
	...
```

У каждого объекта, используемого в функциях описания рецептов должен быть id, определенный пользователем или выбранный по умолчанию, в id не может быть фигурных скобок, они используются в синтаксисе.

- `@mapping` - декоратор для указания вида id объектов рецепта

```python
@mapping("solution": "{1}", "check": "{2}", "return": "{1}{2}")
def runtime(solution: Solution, check: Check) -> CheckResult:
	...
```

```python
@mapping("src": "{}.c", "return": "{}.o") # здесь декоратор необязателен
def compile(src: file_c) -> file_o:
        ...
```

UnivFile класс обертка для работы с файлами, дополнительная проверка суффикса имени дочернего класса == суффиксу id конкретного файла (пути к нему) при запуске. Для объектов вида `file_` `mapping` с суффиксами применяется автоматически, так что в примере выше декоратор писать необязательно

Возможна замена декоратора на ту же информацию в докстринге функции:

```python
def runtime(solution: Solution, check: Check) -> CheckResult:
        ```
        Функция запуска runtime теста
        :param solution: -
        :id solution: {1}
        :param check: -
        :id check: {2}
        :return: -
        :id return: {1}{2}
        ```
	...
```

- `{inc}` - означает счетчик в id, увеличивающийся с каждым объектом в рецепте

```python
@mapping("hw": "{0}", "return": "{0}_check{inc}")
def get_checks(hw: Homework) -> list[Check]:
        ...
```

## Примеры с указанием конкретных исходников (устарело)

- `@sources` декоратор для явного указания объектов, к которым применяется функция, как `@parametrize` из `pytest`

```python
# Компилируем first_c, second_c и third_c
@sources("src", [(first_c, ), (second_c), (third_c, )])
def compile(src: c_file) -> o_file:
	...
```

- `@targets` явно обозначает цели для пользователя

```python
@targets([(first_o, ), (second_o, ), (third_o, )])
@sources("src", [(first_c, ), (second_c), (third_c, )])
def compile(src: c_file) -> o_file:
	...

>>> univmake compile
>>> ...
```

- `@clean` переопределение функции очистки

```python
@clean
def cool_clean():
	...

>>> univmake clean
```

- `@depends` указание зависимости вручную

```python
def venv():
	...

@depends(venv)
def python_project():
	...
```

- `UnivFile` класс обертка для работы с файлами, дополнительная проверка префикс имени дочернего класса == суффиксу конкретного файла при запуске  
## Примеры из Make (устарело)

```make
html: source
    sphinx-build -b html source build

clean:
    rm -rf build
```

```python
@sources("source", [(my_precious_docs, ), ])
def html(source: directory) -> html_file:
	...
```

```make
output.tar.gz: file1.txt file2.txt
    tar -czf output.tar.gz file1.txt file2.txt

clean:
    rm -f output.tar.gz
```

```python
@sources("file1, file2", [(fileobj1, fileobj2), ])
def output_tar_gz(file1: txt_file, file2: txt_file) -> tar_gz_file:
	...
```

```make
all: venv
    . venv/bin/activate; python my_script.py

venv:
    python3 -m venv venv
    . venv/bin/activate; pip install -r requirements.txt

clean:
    rm -rf venv __pycache__
```

```python
def venv():
	...

@depends(venv)
def python_project():
	...

```