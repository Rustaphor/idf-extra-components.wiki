![Logo idf-components: Wiki](imgs/idf-components-wiki.jpg)

Добро пожаловать в раздел wiki, посвящённый компонентам системы [ESP-IDF][3]. В данном разделе содержится документация по разработке, изменению и модернизации компонентов настоящего репозитория.

Для упрощения разработки рассмотрена система сборки тестовых приложений в виртуальной среде [Docker ESP-IDF Image][1] и утилиты [Docker Compose][2]. Последняя утилита работает, если присутствует файл `compose.yaml` в директории соответствующего компонента.

В этом разделе документации представлены команды компилляции запуска тестовых приложений в среде Docker [target Linux Host][4] и в среде Docker [target QEMU][5]. Конкретный тип эмулятора определяется компонентом.



[1]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/idf-docker-image.html "Docker ESP-IDF Image Docs"
[2]: https://docs.docker.com/compose/ "Docker Compose Docs"
[3]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/index.html "ESP-IDF Docs"
[4]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/host-apps.html "Running ESP-IDF Applications on Host"
[5]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/qemu.html "ESP-IDF QEMU Emulator"
