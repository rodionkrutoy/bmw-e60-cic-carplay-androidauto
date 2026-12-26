# bmw-cic-connect

Android Auto и Apple CarPlay на штатном экране BMW E60 с CIC HIGH: один комплект для флешки с меню на iDrive.

Комплект собрал @nequarScript_bot (Telegram). Это сборка из чужих проектов, а не новая программа.

## Авторы
| Часть | Автор | Версия |
|---|---|---|
| Android Auto | [josemalm32](https://github.com/josemalm32/bmw-cic-androidauto) | 1.1.3 |
| CarPlay и меню | [wdijahah и участники](https://github.com/wdijahah/bmw-cic-mmi) | 2026.12.16 |

## Внимание
- В машине этот комплект не проверялся. Установка на свой риск: плагины пишутся во flash-память CIC.
- Только CIC HIGH. CCC, CIC MID и NBT не поддерживаются.
- Кодировка: `REMOTE_HMI = aktiv`, для CarPlay ещё `SVS = aktiv`.
- Сертификата Android Auto (`AAHU.CRT`, `AAHU.KEY`) и файлов Apple MFi здесь нет.

## Файлы
- `release/bmw-cic-connect-install.zip`: установка
- `release/bmw-cic-connect-uninstall.zip`: удаление
- `source/`: исходный код программ и библиотек
- `extras/russian.patch`: русское меню для AAPlugin 1.1.4-rc2; в комплект не входит, в машине не проверено
- `licenses/`: лицензии

## Установка
Инструкция лежит внутри архива (`ИНСТРУКЦИЯ.txt`).

## Лицензии
Части проекта имеют разные лицензии: GPL-3.0 (CarPlay и декодер), PolyForm Noncommercial 1.0.0
(Android Auto, меню, часть файлов CarPlay), лицензия Realtek на прошивку Wi-Fi. Комплект целиком
разрешается использовать и распространять только некоммерчески. Подробности в `licenses/NOTICE`.

Проект не связан с BMW, Apple и Google.

## English
Unofficial bundle of the Android Auto and CarPlay plugins for BMW CIC HIGH by the authors above.
Not tested in a car. Noncommercial use only. Sources are in `source/`, licences in `licenses/`.
