С помощью [Docker][1] в [предыдущей статье](Компиляция-в-docker.md) можно успешно компиллировать приложение. Также можно компиллировать тестовое приложение и проверять тесты.

В _ESP-IDF_ предусмотрено также быстрое текстирование приложений в нативной среде (хосте Linux) посредством **FreeRTOS POSIX/Linux Simulator**. В статье [Running ESP-IDF Applications on Host][4] дана подробная инструкция. В текущей статье кратко приведен способ наиболее быстрого тестирования в _Docker_.

ESP-IDF Toolchain содержит образы [Docker][1]. В официальной документации [ESP-IDF есть статья о Docker и его использовани][2], настройка, работа, ограничения. Также немного [общей информации о idf Docker Container][3].

Хотя тестовое приложение имеет ряд существенных ограничений, зато предосталяет наиболее удобную и быструю отладку кода без перепрошивок. Запуск самого тестового приложения производится в том же самом docker-образе от _Espressif_.

> [!TIP]
> Компания _Espressif_ регулярно обновляет образ ESP-IDF в докере. В образ также включены утилиты `git`, `wget`, `curl`, `ruby` и `zip`.

> [!IMPORTANT]
> Все команды _docker_-а ниже настроены на запуск из корневой директории проекта (главного приложения)

Сначала рекомендуется запустить контейнер Docker в интерактивном режиме, для ручного ввода команд, запустить команду ниже из поддиректории соответствующего компонента:
```bash
docker run --rm -v .:/home/testcomp -w /home/testcomp/test-app -e HOME=/tmp -it espressif/idf
```

## 1. Очистка от прошлых сборок и кешей

Во избежании последующих ошибок сначала требуется полностью очистить директорию сборки, если ранее были компиляции. Находясь в контейнере _Docker_ выполните команду:

```bash
idf.py fullclean
```

> [!WARNING]
> Возможно команда `fullclean` окажется неудачной, тогда удалите вручную целиком поддиректорию `test-app/build`.

> [!TIP]
> Также полную очистку можно выполнить и без _Docker_-а, с помощью локально установленной _ESP-IDF_ той же командой `idf.py fullclean`.

## 2. Конфигурирование таргет-платформу linux

Сперва требуется сконфигурировать таргетовую платформу `linux` в которой будут запускаться тестовые приложения. Для этого следует выполнить команду в контейнере:

```bash
idf.py --preview set-target linux
```

> [!TIP]
> Можно обойтись и без интерактивного режима
> ```bash
> docker run --rm -v .:/home/testcomp -w /home/testcomp/test-app -e HOME=/tmp -it espressif/idf
> ```


## 3. Сборка тестового-приложения

Тестовое приложение собирается обычным способом, если из интерактивного режима `idf.py build` или _docker_-командой:

```bash
docker run --rm -v .:/home/testcomp -w /home/testcomp/test-app -e HOME=/tmp espressif/idf idf.py build
```

или через _Docker Composer_, при наличии у компонента файла `compose.yaml`:

```bash
docker compose run test_build
```

## 3. Запуск тест-приложения

Тестовое приложение можно запустить несколькими способами:

Через _Docker_:

```bash
docker run --rm -v .:/home/testcomp -w /home/testcomp/test-app -e HOME=/tmp espressif/idf idf.py monitor
```

или _Docker Composer_, при наличии у компонента файла `compose.yaml`:

```bash
docker compose run test
```

или из интерактивного режима docker-контейнера

```bash
./build/unit_test_app.elf
```

либо 

```bash
idf.py monitor
```


[1]: https://www.docker.com/ "Docker Official Page"
[2]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/idf-docker-image.html "IDF Docker Image"
[3]: https://docs.espressif.com/projects/vscode-esp-idf-extension/en/latest/additionalfeatures/docker-container.html "Running ESP-IDF Applications on Host"
[4]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/host-apps.html#component-linux-mock-support "Running ESP-IDF Applications on Host"
