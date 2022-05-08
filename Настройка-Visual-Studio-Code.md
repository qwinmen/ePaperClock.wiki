Стандартный Arduino IDE меня доканал, решил попробовать плагин для Visual Studio Code.
- Плагин для arduino разработки называется Arduino (Extension ID: vsciot-vscode.vscode-arduino)

![Каталоги проекта](https://github.com/qwinmen/ePaperClock/blob/master/Wiki/VisualCode%20prepare%20explorer%20window.PNG)

Каталог .vscode создается автоматически и содержит конфигурацию проекта, три файла:
- arduino.json содержит конфигурацию подключения железки Arduino к компу (порт, имя скетча, тип загрузчика).
- c_cpp_properties.json содержит конфиг редактору, где искать библиотеки, какие аргументы использовать при компиляции, какой стандарт языка.
- settings.json ничего не содержит, ну или содержит правила по отображению\сокрытию предупреждений, ошибок, т.е. конфигурация редактора.

![Строка состояний](https://github.com/qwinmen/ePaperClock/blob/master/Wiki/VisualCode%20prepare.PNG)

В нижней части главного окна проекта - строке состояний, задается содержимое файла arduino.json