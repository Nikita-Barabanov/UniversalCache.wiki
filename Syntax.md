## Примеры из HWorker

- `Versioned` означает надобность хранения всех версий объекта, если находится в аннотации возвращаемого типа
- `Versioned[type, -1]` означает работу с последней версией объекта (эквивалентно просто `type`, работаем с последней версией по умолчанию)
- `Versioned[type, 0]` означает работу с первой версией объекта (нужно например в валидаторе посещаемости)
- `Versioned[type, ...]` означает, что процедура работает со всеми версиями объекта

```python
def download() -> list[Versioned[Homework]]:
	...

@mapping("hw": "{depot_prefix}.{user_ID}:{task_ID}", "return": "{user_ID}:{task_ID}")
def get_solutions(hw: Homework) -> Versioned[Solution]:
	...

@mapping("hw": "{user_ID}:{task_ID}", "return": "{user_ID}:{task_ID}/{.name}") 
# Вообще должно быть {name} вместо {inc}, нужно как-то добавить использование переменных из внутреннего scope функции, есть вариант с точкой в начале == поле объекта
def get_checks(hw: Homework) -> list[Check]:
        ...

@mapping("solution": "{solution_ID}", "checker": "{checker_ID}", "return": "runtime@{checker_ID}@{solution_ID}")
def runtime(solution: Solution, check: Check) -> CheckResult:
	...

@mapping("solution": "{solution_ID}", "return": "validate@{checker_ID}@{solution_ID}")
def validate(solution: Solution) -> CheckResult:
	...

@mapping("solution": "{solution_ID}", "return": "validate@{checker_ID}@{solution_ID}")
def attendance_validate(solution: Versioned[Solution, 0]) -> CheckResult:
	...

@mapping("solution": "{solution_ID}", "return": "validate@{checker_ID}@{solution_ID}")
def custom_validate(solution: Versioned[Solution, ...]) -> CheckResult:
	...

@mapping("check_results": "{user_ID}:{task_ID}", "return": "{user_ID}/{task_ID}/{.f_name}") 
# Опять внутренняя переменная, непонятно как лучше реализовать, есть вариант с точкой в начале == поле объекта
def score(check_results: list[CheckResult]) -> Score:
	...

# TODO
def final_score(scores: list[Score]) -> FinalScore:
	...
```

- У каждого объекта, используемого в функциях описания рецептов должен быть id, определенный пользователем или выбранный по умолчанию, в `id` не может быть фигурных скобок, они используются в синтаксисе.

- `@mapping` - декоратор для указания вида id объектов рецепта, синтаксис как в `.format`, можно ссылать в одном `id` на часть другого.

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

- `UnivFile` - класс обертка для работы с файлами, дополнительная проверка суффикса имени дочернего класса == суффиксу `id` конкретного файла (пути к нему по умолчанию) при запуске. Для объектов вида `file_` `mapping` с суффиксами применяется автоматически, так что в примере выше декоратор писать необязательно. Эквивалентно:

```python
def compile(src: file_c) -> file_o:
        ...
```

- `{inc}` - означает счетчик в `id`, увеличивающийся с каждым объектом в рецепте

```python
@mapping("hw": "{user_ID}:{task_ID}", "return": "{user_ID}:{task_ID}/{inc}")
def get_checks(hw: Homework) -> list[Check]:
        ...
```

## Альтернативный вариант

Возможна замена декоратора на ту же информацию в докстринге функции, но тогда приедтся зафиксировать один стиль оформления докстрингов:

```python
def runtime(solution: Solution, check: Check) -> CheckResult:
        """Функция запуска runtime теста

        :param solution: -
        :id solution: '{solution_ID}'
        :param check: -
        :id check: '{checker_ID}'
        :return: -
        :id return: '{runtime}@{checker_ID}@{solution_ID}'
        """
	...
```

## Примеры

```python
def archive(src: file_c) -> list[Versioned[file_zip]]:
	...
```

```python
@mapping("program": "{program_ID}", "input": "{test_ID}", "return": "output@{program_ID}@{test_ID}")
def run(program: Solution, input: Test) -> TestResult:
	...
```
```python
def venv() -> Environment:
  ...

@mapping("venv": "{}", "return": "{}@project")
def python_project(venv: Environment) -> Project:
  ...
```

```python
@mapping("docs_dir": "specific/path", "return": "my_docs")
def sphinx(docs_dir: Path) -> file_html:
  ...
```