## Описание:

Поиск устройства по ключу.

## Функция:

`ReadD(*USB.USB)`

**Параметры**

**USB** - Дескриптор поиска (Device()).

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

if ReadD(*USB)
  ;// Read *USB\RX, Size *USB\wRX
EndIf
```