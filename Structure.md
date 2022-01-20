# Pages
## Primary
- Auth
- Home
- TV Shows
- Movies
- My List
- Search
- Title. Отображается [MyPreviewModal](#MyPreviewModal) с конкретным тайтлом (фоном под окном идет предыдущая страница).
- Account
- Error page

## Secondary
(опционально)
- New & Popular
- Manage profiles
- Audio and Subtitles (Поиск)
- Audio Description (Поиск)
- Help Center (Отдельный портал. FAQ с поиском, обратная связь, информация о компании, правила и т. п.)
- Gift Cards (Активация подарочной карты)
- Media Center (Отдельный портал. Новости и поиск по анонсам на несколько месяцев вперед)
- Investor Relations (Портал для инвесторов, похоже на корпоративный сайт)
- Jobs (Портал для соискателей)
- Terms of Use (страница - часть Help Center)
- Privacy (страница - часть Help Center)
- Legal Notices (страница - часть Help Center)
- Cookie Preferences
- Corporate Information (страница - часть Help Center)
- Contact Us (страница - часть Help Center)

# Views
- Auth
- Browse
  - Home (personal feed)
  - My list (favorite)
  - Genre (categories, tags, other props, etc)
  - Person (cast, creator, etc)
- Search (text search)
- Error

# Components structure
- [MyHeader](#MyHeader)
  - [MyNavigation](#MyNavigation)
    - [MyDropdownMenu](#MyDropdownMenu)
  - [MySearch](#MySearch)
  - [MyProfileMenu](#MyProfileMenu)
    - [MyDropdownMenu](#MyDropdownMenu)
  - [MyNotifications](#MyNotifications)
    - [MyDropdownMenu](#MyDropdownMenu)
- [MyBillboard](#MyBillboard)
  - [MyBillboardPlayer](#MyBillboardPlayer)
- [MySlider](#MySlider)
  - [MyMiniCard](#MyMiniCard)
  - [MySliderHandle](#MySliderHandle)
- [MyPreviewModal](#MyPreviewModal)
  - [MyTrailerPlayer](#MyTrailerPlayer)
  - [MyEpisodeList](#MyEpisodeList)
  - [MyCardList](#MyCardList)
    - [MyCard](#MyCard)
- [MyFilter](#MyFilter)
- [MyViewSwitcher](#MyViewSwitcher)
- [MyMiniCardList](#MyMiniCardList)
  - [MyMiniCard](#MyMiniCard)
- [MyVideoPlayer](#MyVideoPlayer)
- [MyFooter](#MyFooter)


# Components
## MyHeader
Лого, навигация, профиль-выпадайка, поиск, уведомления. Fixed.

## MyNavigation
Навигация в хедере. На маленьких экранах превращается в выпадайку (+[MyDropdownMenu](#MyDropdownMenu)).
Разделы: главная, сериалы, фильмы, новое и популярное, мой лист (избранное).

## MySearch
Строка поиска. Сужается-расширяется. После ввода текста перекидывает на страницу поиска.

## MyProfileMenu
Меню-выпадайка профиля (+[MyDropdownMenu](#MyDropdownMenu)). Профили, аккаунт, логаут и т. п.

## MyNotifications
Выпадайка оповещений (+[MyDropdownMenu](#MyDropdownMenu)). Содержит список тайтлов с картинкой и ссылкой на страницу title.

## MyBillboard
Контейнер в начале страницы с резиновыми видеоплеером ([MyBillboardPlayer](#MyBillboardPlayer)) и горизонтальным постером на фоне. еще содержит аннотацию, кнопки навигации.

## MyBillboardPlayer
Видеоплеер, проигрывающий трейлеры. Видео проигрывается, если видно пользователю и ставится на паузу, если нет (и, из-за политики безопасности хрома, если пользователь уже взаимодействовал со страницей).

## MySlider
Один из основных компонентов. Горизонтальный слайдер изображений. Есть не-интерактивная пагинация. Прокручивается по кругу. Есть заголовок-ссылка на раздел по теме. Есть анимация-скелетон при подгрузке.

## MySliderHandle
Стрелка в слайдере

## MyMiniCard
Карточка с изображением (превью) в составе [MySlider](#MySlider). Есть индикатор просмотренности.

## MyPreviewModal
Один из основных компонентов. По сути это "страница" фильма или сериала. Модальное окно, которое может быть в двух режимах:

- Мини-карточка, которая всплывает на месте изображения в слайдере, на которое наведен курсор. Содержит: картинку/трейлер ([MyTrailerPlayer](#MyTrailerPlayer)), название, теги, всякие метки и несколько кнопок со связанным функционалом. Среди кнопок есть такая, при нажатии на которую модальное окно переходит в другой режим - разворачивается почти на весь экран.
- Окно почти на весь экран (поля по бокам и отступ сверху небольшой). Может прокручиваться вниз, содержит бэкдроп, а прокрутка его находится на краю самой страницы.
  - Верхняя часть содержит все то же, что и в мини-режиме, но подробнее и крупнее. По сути - аннотация. Можно закрыть - вернется обратно в картинку в слайдере.
  - Нижняя часть содержит:
    - cписок эпизодов ([MyEpisodeList](#MyEpisodeList));
    - блок "More Like This" ([MyCardList](#MyCardList)).

## MyTrailerPlayer
Мини-карточка. Превью с трейлером / картинкой.

## MyEpisodeList
Список эпизодов с аннотациями, временем и т. п, можно переключать между сезонами.

## MyCardList
Список карточек с аннотациями, названиями, изображением.

## MyFilter
Выпадайка со списком, по которому фильтруется текущий раздел (на страницах категорий / тегов, например в разделе Movies у заголовка раздела).

## MyViewSwitcher
Свитчер между способами отображения (списком без слайдеров / стандартным списком слайдеров). В случае "без слайдеров" можно еще выбрать способ сортировки (справа на странице категорий / тегов).

## MyMiniCardList
Отображается в режиме отображения "без слайдеров" нас страницах категорий / тегов. Каждая строка списка по сути выглядит как строка слайдера, но без его функционала (кроме функционала появления модалок при наведении курсора). Бесконечная прокрутка.

## MyDropdownMenu
Общий компонент для выпадаек.

## MyVideoPlayer 
Самое главное. Сам видеоплеер. На всю страницу, резиновый. Аннотация всплывает если поставить ан паузу и убрать фокус.

## MyFooter
Стандартный подвал: подробная навигация, соцсети, правила, копирайты и т. д.