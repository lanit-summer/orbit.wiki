1. скачиваем gtest
2. генерируем solution для компиляции этой библиотеки через CMake, открываем его в студии
3. в проекте 'gtest' меняем CodeGeneration-RuntimeLibrary на /MDd
4. собираем solution для gtest и если все ок, закрываем его
5. создаем пустой проект для Orbit
6. меняем Solution Platform на x64 (если 64 битная windows сотит)
5. меняем Configuration Type на Static Library (.lib)
6. добавляем .h в заголовки и .cpp в исходники
7. функцию main нужно закомментировать или удалить
8. добавляем к текущему solution проект для тестов, например OrbitTest
9. в нем тоже выставляем x64
10. добавляем в его additional include directories хедеры из gtest и из проекта Orbit
11. добавляем в его References проект Orbit
12. пишем в нем код для тестирования
13. собираем все решение и запускаем проект с тестами