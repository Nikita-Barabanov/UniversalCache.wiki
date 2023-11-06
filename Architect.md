# Архитектура и аспекты реализации

![Pasted image 20231031102553](https://github.com/Nikita-Barabanov/UniversalCache/assets/108832418/c280e456-d370-4417-8b9c-2989c97e8eae)

- `univ_cache` – модуль для пользователя, содержит декораторы для указания исходников и процедур (целей?)
	- `def relation(func: callable) -> callable` – декоратор для отметки связей между целями, получает информацию из сигнатуры и аннотаций
	- `def origin(func: callable) -> callable` – декоратор для отметки процедуры получения исходника (имя функции == имя исходника в аннотациях других зависимостей?)
	- `def target(func: callable) -> callable` – аналог `origin`, для отметки целей в результате зависимости 
	- `def make(target: str)` – make для пользователя по имени цели
- `parse` – составляет/дополняет по информации от universal_cache граф зависимостей
	- `def parse(func: callable) -> Node(UniversalCache), Edge(ProcedureCache), Node(UniversalCache)`
	- ...
- `topology` – проверка отсутствия циклов в графе (ругаемся и не работаем?), топологическая сортировка   
	- `def correct_check()`
	- `def topological_sort()`
	- `def get_order(target: Node | UniversalCache)`
- `store` – модуль для работы с БД (храним зависимости в БД?)
	- `store_edge`
	- `store_node`
	- `get_edge`
	- `get_node`
	- …
- `make` – запуск процедур для получения актуальных целей
	- `def make(target: Node | UniversalCache)`
- `clean` – чистит историю по запросу пользователя, удаляет ненужные данные/историю в случае указания целей  
	- `def clean()`
	- `def delete_history()`

# Объектная модель
- Родительский класс всех кэшируемых объектов – UniversalCache, в нем хранятся ID (hash), timestamp (самый актуальный), history (dict[timestamp: UniversalCache])
- SourceCache(UniversalCache) – content (?)
- GeneratedCache(UniversalCache) – content (?), predecessors (list[SourceCache | GeneratedCache])
- ProcedureCache(UniversalCache) – predecessors (list[SourceCache | GeneratedCache]), successors (list[SourceCache | GeneratedCache])
Edge, Node?

# Предложения по реализации
- [NetworkX](https://networkx.org/) умеет все, что только хочется. Вершинами могут быть любые хэшируемые объекты (хэш не должен зависеть от содержимого вершины, для HWorker это понятно – задание/номер/студент. Как выглядит в общем виде? Имя параметра?), а с ребрами можно ассоциировать вообще любой объект. Умеет в [топологическую сортировку](https://networkx.org/documentation/latest/reference/algorithms/generated/networkx.algorithms.dag.topological_sort.html), и красивую