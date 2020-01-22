## Описание:

Поиск устройства по ключу.

## Функция:

`GetKey(*USB.USB)`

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

Debug GetKey(*USB)
```