# Модификации [платы SLS](https://modkam.ru/?p=1342) для Xiaomi шлюза

Мне очень понравилась идея выкинуть из шлюза Xiaomi (v1/v2) бестолковую плату и превратить его во что-то более вменяемое ([подробности тут](https://modkam.ru/?p=1342)).

Время не стоит на месте - появляются альтернативные модули cc2538, становятся доступными модули cc2652p. Но идея мне все еще нравится :) Поэтому было решено реверснуть герберы оригинальной платы с целью поддержки новых модулей.

Все платы проверены с прошивкой [SLS](https://github.com/slsys). Работоспособность карты памяти не проверена - нет поддержки в прошивке.

Общую для всех плат схему можно [посмотреть здесь](https://raw.githubusercontent.com/egony/MODKAM-XIAOMI-GATEWAY/main/images/MiGate_Egony_rev1.0_sch.png).

## Плата для модулей cc2652p Ebyte

Про модули Ebyte можно почитать на странице [координатора v4](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki) для этих модулей.

![](https://github.com/egony/MODKAM-XIAOMI-GATEWAY/blob/main/images/MiGate_Egony_rev1.2_E72_top_.jpg)
![](https://github.com/egony/MODKAM-XIAOMI-GATEWAY/blob/main/images/MiGate_Egony_rev1.2_E72_bottom_.jpg)

Обратите внимание на соединение антенного контакта модуля с платой - нужно точно совместить контакт с отверстием в плате и пропаять. Дорожки антенны на модуле следует перерезать.

[Герберы](https://github.com/egony/MODKAM-XIAOMI-GATEWAY/raw/main/files/MiGate_Egony_rev1.2_e72_gerber.zip) этой платы.

## Плата для модулей cc2652p/cc1352p RF-STAR

Про модули RF-STAR можно почитать на странице [координатора v4](https://github.com/egony/cc2652p_cc1352p_RF-STAR/wiki) для этих модулей.

![](https://github.com/egony/MODKAM-XIAOMI-GATEWAY/blob/main/images/MiGate_Egony_rev1.0_RF-STAR_top_.jpg)

[Герберы](https://github.com/egony/MODKAM-XIAOMI-GATEWAY/raw/main/files/MiGate_Egony_rev1.0_RF-STAR_gerber.zip) этой платы.

Для модуля RF-STAR также создана плата с IPX разъемом (для модулей без него). Герберы [здесь](https://github.com/egony/MODKAM-XIAOMI-GATEWAY/raw/main/files/MiGate_Egony_rev1.3_RF-STAR_gerber_UNTESTED.zip). Плату с IPX НЕ ПРОВЕРЯЛ.

## Плата для альтернативных модулей сс2538

Функционально не отличается от оригинальной платы, но используются альтернативные модули cc2538+cc2592 [типа этих](https://aliexpress.ru/item/4000848221784.html).

![](https://github.com/egony/MODKAM-XIAOMI-GATEWAY/blob/main/images/MiGate_Egony_rev1.0_alt_top_.jpg)

