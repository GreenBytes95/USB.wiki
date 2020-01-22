## Функции

Инициализация библиотеки.

[Init()](https://github.com/GreenBytes95/USB/wiki/Init())

Поиск устройства.

[Device(Key.l, PID.u = #PID, VID.u = #VID, TX.l = #TX, RX.l = #RX)](https://github.com/GreenBytes95/USB/wiki/Device())

Закрытие устройства.

[Close(*USB.USB)](https://github.com/GreenBytes95/USB/wiki/Close())

Ожидание и чтение пакета с устройства.

[ReadD(*USB.USB)](https://github.com/GreenBytes95/USB/wiki/ReadD())

Запись пакета в устройство.

[WriteD(*USB.USB)](https://github.com/GreenBytes95/USB/wiki/WriteD())

Запись и чтение пакета с устройства.

[WriteRead(*USB.USB)](https://github.com/GreenBytes95/USB/wiki/WriteRead())

Чтение ключа с устройства.

[GetKey(*USB.USB)](https://github.com/GreenBytes95/USB/wiki/GetKey())

Запуск функции с параметрами

[RunB(*USB.USB, Party.b, Detail1.b = $00, Detail2.b = $00, Detail3.b = $00, Detail4.b = $00, Detail5.b = $00)](https://github.com/GreenBytes95/USB/wiki/RunB())

Чтение принятого байта

[ReadB(*USB.USB, Offset.l = 0)](https://github.com/GreenBytes95/USB/wiki/ReadB())
