name: Машина не отвечает
about: Блоки не находятся, таймауты, «по проводам тишина»
labels: поддержка
body:
  - type: input
    id: car
    attributes:
      label: Автомобиль
      placeholder: Scenic II, год, двигатель
    validations:
      required: true
  - type: textarea
    id: tried
    attributes:
      label: Что уже пробовано
      value: |
        - зажигание включено, адаптер определяется в Windows
        - «Открыть адаптер» — версии получены
        - «Послушать шину» — что показала (кадры, ID, «тишина»)
        - «Найти блоки» — найдено ноль / найдены такие-то
  - type: textarea
    id: log
    attributes:
      label: Журнал: последние 30-40 строк
      description: обязательно включите первые строки — там скорость шины и READ_VBATT
  - type: input
    id: pins
    attributes:
      label: Напряжение на 16-м пине, если измеряли
      placeholder: "READ_VBATT из журнала или мультиметр"
