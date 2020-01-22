## Описание:

Вызов функции с параметрами.

## Функция:

`RunB(*USB.USB, Party.b, Detail1.b = $00, ... , Detail5.b = $00)`

**Параметры**

**USB** - Дескриптор поиска ( Device() ).

## Пример
```
XIncludeFile "..\USB.pb"

USB::Init()
*USB.USB::USB = USB::Device($010066FF)

If Not *USB
  Debug "Not USB"
Else
  Debug "Connect"
EndIf

Debug RunB(*USB, $FF)
```