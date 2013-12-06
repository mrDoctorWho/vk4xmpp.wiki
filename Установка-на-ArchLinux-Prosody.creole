Предполагается, что Prosody уже настроен и работает, порт для компонент стандартный 5347. Добавляем в его конфиг волшебные строчки про транспорт:

{{{Component "vk.hostname":
  component_secret = "secret"}}}

Заместо hostname укажите доменное имя, с которым работает Prosody, а на месте secret укажите набор символов, который нам пригодится далее, сгенерировать его можно прямо из командной строки, например:
{{{cat /dev/urandom | tr -dc "a-zA-Z0-9\~\_\-\+\!\*" | fold -w64 | head -n1}}}

Приступаем к установке самой компоненты.
Для этого нам потребуется [yaourt](https://wiki.archlinux.org/index.php/Yaourt_%28%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9%29), который помогает брать пакеты из AUR.
Производим нехитрые манипуляции командой {{{yaourt -S vk4xmpp-git}}}

Теперь переносим пример конфига в действующий: {{{mv /etc/vk4xmpp_example.conf /etc/vk4xmpp.conf}}}
Для настройки транспорта залезаем любимым редактором (например, vim) в конфиг по адресу /etc/vk4xmpp.conf

Меняем параметры согласно англоязычным комментариям и мыслям, которые изложены были выше (ищите совпадения в hostname и secret).

Пример конфига:

{{{Host = "vk.hostname"
Server = "hostname"
Port = 5347
TransportID = "vk.hostname"
Password = "secret"
DefaultStatus = 1
UseLastMessageID = 1
DefLang = "ru"
PhotoSize = "photo_100"
WhiteList = []
WatcherList = []
AdditionalAbout = ""
ConferenceServer = ""
USER_LIMIT = 0}}}