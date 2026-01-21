Установка: 
1. Сделать пустую тему https://underscores.me/
2. Установить тему на wp
3. Скопировать в тему файлы из папка costom_files
4. Добавить в файл {тема}/finction.php "require get_template_directory() . '/inc/custom-function.php';" (без кавычек)
5. В админке wp зайти Настройки - Постоянные ссылки ({SITE_URL}/wp-admin/options-permalink.php) и нажать сохранить

Установка полной темы: 
1. Скачать архив full_theme.zip
2. Распаковать архив с темой в wp-content/themes
3. Активировать тему alarioshin_test_rostest
4. В админке wp зайти Настройки - Постоянные ссылки ({SITE_URL}/wp-admin/options-permalink.php) и нажать сохранить

Администрирование контена:

Управление контентом осуществляется через боковое меню WordPress:

1. Доктора (Custom Post Type):
Управление карточками врачей: {SITE_URL}/wp-admin/edit.php?post_type=doctors
2. Специализации (Taxonomy):
Настройка специальностей: {SITE_URL}/wp-admin/edit-tags.php?taxonomy=specialization&post_type=doctors
3. Города (Taxonomy):
Управление городами присутствия: {SITE_URL}/wp-admin/edit-tags.php?taxonomy=city&post_type=doctors


Структура файлов (добавленных или измененных)

1. archive-doctors.php — Основной шаблон архива (вывод фильтров и постов).
2. single.php — Шаблон детальной страницы записи.
3. inc/custom-function.php — кастомные функции.
5. js/script.js — jq скрипты.
6. style.css — Стили оформления карточек, пагинации и состояний фильтра.

Особенности и ответы на вопросы в задании

1. Между таксономиями логика И
2. Между значениями одной таксономии логика ИЛИ
3. Значания таксономий в url в кирилице выбраны, потому что фильтрованные страницы доступны по прямой ссылке и если изменятся id значений таксономии и url будет вида "http://localhost/wp/doctors/?specialization=5", то не будут отраженны корректные карточки врачей. При url вида "http://localhost/wp/doctors/?specialization=%D0%93%D0%BB%D0%B0%D0%B7%D0%B0" фильтр будет работать корректно
4. Город (slug: city) выбрано non-hierarchical (как теги) из-за структуры (к городам не нужно дочерних объектов)
   

Видео с работой фильтра video.mp4

   








   
