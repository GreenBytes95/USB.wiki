## Описание:

Поиск устройства по ключу.

## Функция:

`Device(Key.l, PID.u = #PID, VID.u = #VID, TX.l = #TX, RX.l = #RX)`

**Параметры**

**Key** - Ключ устройства.

**PID** - PID — идентификатор устройства.

**VID** - VID — идентификатор производителя.

**TX** - Размер выходного буфера.

**RX** - Размер входного буфера.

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
```