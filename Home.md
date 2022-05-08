Welcome to the ePaperClock wiki!

![Используемые модули](https://github.com/qwinmen/ePaperClock/blob/master/Wiki/Modules.PNG)

### Список модулей, применяемых в проекте:
- Arduino Nano
- Зарядка на TP4056 (без защиты)
- DS1820 для измерения температуры
- DS1302 для хронометража времени
- 4 аккумулятора 18650
- Кнопка тактовая
- Дисплей 2.9inch e-Paper module rev2.1

### Схема электрическая принципиальная:
![Схема принципиальная](https://github.com/qwinmen/ePaperClock/blob/master/Wiki/Schematic_ePaper%20clock_2022-05-07.png)

### Планируемый внешний вид, расположение элементов на экране:

![UI](https://github.com/qwinmen/ePaperClock/blob/master/Wiki/UI.PNG)

Задача выводить:
- Часы, минуты
- Разделитель
- Температуру
- Дату
- День недели

### Шрифт для дисплея
Шрифт готовился вручную, отрисовывалась каждая цифра. Для этого была написана тулза, конвертирующая пиксель в hex код, который используется в файле шрифта, например [font72.cpp](https://github.com/qwinmen/ePaperClock/blob/master/eClock/font72.cpp). Внешний вид рабочего окна тулзы:

![Тулза](https://github.com/qwinmen/ePaperClock/blob/master/Wiki/ePaperFontCreator%20tools.PNG)

Исходники расположены в репозитории [ePaperFontCreator](https://github.com/qwinmen/ePaperFontCreator)




