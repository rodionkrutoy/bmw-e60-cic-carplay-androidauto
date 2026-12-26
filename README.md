BMW E60 M5: Android Auto и Apple CarPlay на одной флешке (CIC HIGH)

Комплект собрал @nequarScript_bot (Telegram).
Авторы программ: josemalm32 (Android Auto), wdijahah и участники (CarPlay, меню).
Использованы CarPlay и меню 2026.12.16, Android Auto 1.1.3.
Этот комплект в машине ещё не проверялся.

ПЕРЕД УСТАНОВКОЙ
- CIC HIGH (Navigation Professional, код опции 609). CCC не подходит.
- Кодировка: REMOTE_HMI = aktiv, для CarPlay ещё SVS = aktiv.
- Флешка FAT32. Зарядное устройство на аккумуляторе.
- Заранее подготовьте флешку для удаления.

УСТАНОВКА
1. Распакуйте всё из архива в корень флешки.
2. Заведите машину, дождитесь полной загрузки CIC.
3. Вставьте флешку в USB в бардачке.
4. В меню крутите шайбу iDrive. Начните с Install Android Auto и проверьте,
   что всё работает. Потом вставьте флешку снова и выберите Install CarPlay.
5. Не вынимайте флешку, пока CIC сам не перезагрузится.

CARPLAY
Для подключения iPhone нужны файлы MFi (certificate.p7b и identity.pk8).
Их в комплекте НЕТ, авторы проекта их не распространяют.
Без них CarPlay установится, но не подключится. Android Auto они не нужны.
Для беспроводного режима нужен адаптер на чипе RTL8821CU.

УДАЛЕНИЕ
Та же установочная флешка: в меню пункты Uninstall.
Если меню не открывается, используйте архив удаления.

ЕСЛИ ЧТО-ТО НЕ ТАК
Посмотрите на флешке INSTALL.TXT, INSTMENU.TXT, AAINSTALL.TXT, CPLINSTALL.TXT.

Исходный код:
https://github.com/wdijahah/bmw-cic-mmi
https://github.com/josemalm32/bmw-cic-androidauto
Только некоммерческое использование.
