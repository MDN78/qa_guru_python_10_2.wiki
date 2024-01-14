# Fixture
Если говорить просто, то фикстура — отдельная функция, которая запускается в определенный момент теста. Фикстуры могут быть полезны для подготовки тестовых данных или окружения.

## Before Each
Для использования фикстур необходимо отдельной строкой импортировать в проект pytest и использовать декораторы. Вызываются фикстуры отдельно в необходимых местах кода.

```
import pytest

@pytest.fixture()
def before_each():
    print("Called before each test")

def test_first(before_each):
    assert 1 == 1
```

`before_each()` — перед каждым тестом

Для удобства консольного вывода можно использовать следующую конструкцию, которая помогает точно убедиться, что фикстура была вызвана:
```
import pytest

@pytest.fixture()
def before_each(request):
    print("Called before each test " + request.node.name)
```

## Before All
Кроме фикстуры, которая запускается перед каждым отдельным тестом, предусмотрена фикстура для запуска перед всеми тестами сразу:
```
@pytest.fixture(scope='session', autouse=True)
def before_all(request):
    print("Called before al tests " + request.node.name)
```
`autouse` позволяет неявно запускать фикстуру для всех тестов без необходимости вызывать ее отдельно в каждом тесте

## Цепочка вызовов фикстур
Вызов фикстур может быть вложенным. К примеру:
```
@pytest.fixture()
def driver():
    pass

@pytest.fixture()
def config():
    pass

@pytest.fixture()
def firefox(driver, config):
    return ""
```

В примере выше фикстура `firefox` зависит от `driver` и `config`. При вызове первой будут вызываться и зависимости.








