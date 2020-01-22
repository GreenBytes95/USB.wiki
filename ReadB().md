## Описание:

Чтение элемента массива Byte.

## Функция:

`ReadB(*USB.USB, Offset.l = 0)`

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

if RunB(*USB, $FF)
  Debug ReadB(*USB)
EndIf
```