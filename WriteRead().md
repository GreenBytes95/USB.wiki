## Описание:

Поиск устройства по ключу.

## Функция:

`WriteRead(*USB.USB)`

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

*USB\bTX[0] = $FF
*USB\bTX[1] = $F0

if WriteRead(*USB)
  // Read *USB\bRX, Size *USB\wRX
EndIf
```