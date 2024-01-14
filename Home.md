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
