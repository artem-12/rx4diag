name: Не вижу адаптер
about: Адаптер не появляется в списке, ошибка загрузки DLL
labels: поддержка
body:
  - type: input
    id: os
    attributes:
      label: Версия Windows
      placeholder: Windows 11 Pro 23H2
    validations:
      required: true
  - type: input
    id: adapter
    attributes:
      label: Адаптер и как ставился драйвер
      placeholder: Tactrix Openport 2.0, установщик Tactrix / setup_driver.ps1 / вручную
    validations:
      required: true
  - type: textarea
    id: what
    attributes:
      label: Что происходит
      description: пусто в списке, пункт есть но не открывается, код ошибки загрузки
    validations:
      required: true
  - type: textarea
    id: env
    attributes:
      label: Вывод check_env.ps1
      description: powershell -NoProfile -ExecutionPolicy Bypass -File .\check_env.ps1
  - type: textarea
    id: log
    attributes:
      label: Начало журнала rx4diag
      description: первые 20-30 строк — там видно, какую DLL программа открыла
