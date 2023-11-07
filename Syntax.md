## Примеры из HWorker

- `Versioned` означает надобность хранения всех версий объекта, если находится в аннотации возвращаемого типа
- `Versioned[type, -1]` означает работу с последней версией объекта (эквивалентно просто `type`, работаем с последней версией по умолчанию)
- `Versioned[type, 0]` означает работу с первой версией объекта (нужно например в валидаторе посещаемости)
- `Versioned[type, ...]` означает, что процедура работает со всеми версиями объекта

```python
def download() -> list[Versioned[Homework]]:
	...

def make(hw: Homework) -> tuple[Versioned[Solution], list[Versioned[Check]]]:
	...

def runtime(solution: Solution) -> Versioned[CheckResult]:
	...

def validate(solution: Solution) -> Versioned[CheckResult]:
	...

def attendance_validate(solution: Versioned[Solution, 0]) -> Versioned[CheckResult]:
	...

def score(check_results: list[Versioned[CheckResult, ...]]) -> Versioned[Score]:
	...

def final_score(scores: list[Score]) -> Versioned[FinalScore]:
	...
```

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
## Примеры из Make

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