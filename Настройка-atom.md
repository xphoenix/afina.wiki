# Atom
Рассказываю как сделать из atom среду разработки С++. Не все, наверное, умеют vim/emacs, а разные там Clion и VScode мне не нравятся, т.к либо за деньги (sic!) либо от Microsoft (sic! sic!).

# Overview
Среда разработки умеет всякие полезные штуки, вроде автодополнения, компиляции на лету и прочее разное. Новый модный тренд (от Microsoft! Но должны же они были сделать хоть ЧТО-ТО хорошее), это отселить все знания о коде в отдельный сервер (http://langserver.org) и дать редактору доступ до него.

В нашем случае будет использовать ```ccls```. Это сервер, который индексирует C++ код, написан на основе ```clang```. Для корректной работы, компилятору/индексатору нужно знать КАК собирать каждый из файлов. Без настроек компиляции (ключей препроцессора, include путей, и.т.д) С++ превращается в тыкву.

К счастью, ```cmake``` умеет генерировать описание того, как нужно собирать каждый отдельный файл проекта: ```-DCMAKE_EXPORT_COMPILE_COMMANDS=y``` вот эта опция сгенерирует ```build/compile_commands.json```. Проблема в том, что там нет инструкций для заголовочных файлов и их редактирование превращается в боль. Поэтому оригинальный файл пропускаем через ```compdb```, который добавляет инструкции компиляции для файлов ```.h```.

```Cmake``` позаботится о том, чтобы переконфигурировать проект при каждом изменении скриптов сборки, а вот о том, чтобы не забыть вызвать compdb нужно заботится самому. Чтобы этого не делать, написан скрипт ```gnerate_compile_commands.sh```, а ccls проинструктирован читать команды компиляции из вывода этого скрипта

# По пунктам
- Ставим atom https://atom.io,
  - [archlinux] Есть в репах
- Ставим ccls https://github.com/MaskRay/ccls
  - [archlinux] Есть в AUR
- Ставим combpdb https://github.com/Sarcasm/compdb
  - [archlinux] Есть в AUR
- Собираем проект по wiki и проверяем, что есть файл ```build/compile_commands.json```
- Открываем ```atom``` и ставим пакеты
  - https://atom.io/packages/atom-ide-ui: Превращает UI атома в IDE
  - https://atom.io/packages/ide-ccls: Учит atom обращается к ccls во время работы как IDE
  - https://atom.io/packages/project-manager: Добавляет в atom концепцию "проектов"
  - https://atom.io/packages/file-icons: Добавляет иконки к файлам
  - https://github.com/andrew-d-jackson/atom-clang-format: форматирует код
- Добавляет проект afina:
  - ```ctrl+shift+P```: ```Edit projects```
  - В открывшийся cjson добавляем:
```
    {
        title: "afina"
        group: "[техносфера][c++]"
        paths: [
            "/home/<...project path...>/afina"
        ]
    }
```
  - Теперь в atom можно нажать ```atl+shift+P```, выбрать проект ```afina``` и открыть его
- ```ide-ccls``` не умеет себя нормально настраивать, поэтому немножко исправим его исходники (Я ведь говорил, нужно уметь на ВСЕМ кодить, включая ```JavaScript``` ;-) )
  - открываем любимым редактором ```~/.atom/packages/ide-ccls/lib/main.js```
  - находим функцию ```startServerProcess (projectPath, process)``` (у меня это строчка 116)
  - находим инициализацию переменной init (у меня строчка 121)
  - меняем код:
```
# Было
    var init = {}
# Стало
    var init = {

            "compilationDatabaseCommand":"./generate_compile_database.sh",
            "index": {"blacklist": [".*"],"whitelist":["src/*","include/*","mock/*","utest/*"]}
    };
```
- Перезапускаем atom
- Открываем проект
- Открываем любой cpp файл
- В консоли смотрим что ccls запустился (ps auxw | grep ccls)
```
][andrphi@andrphi ~]$ ps auxw | grep ccls
andrphi   8521  0.0  0.0   6588  2360 pts/0    S+   14:11   0:00 grep ccls
andrphi  11190  2.0  3.2 2451620 535300 tty2   Sl+  Feb22  55:11 ccls -log-file=build/ccls.log -init={"compilationDatabaseCommand":"./generate_compile_database.sh","index":{"blacklist":[".*"],"whitelist":["src/*","include/*","mock/*","utest/*"]}}
```