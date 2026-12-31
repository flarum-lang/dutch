# Nederlands taalpakket voor [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/dutch?color=success&label=stable)](https://packagist.org/packages/flarum-lang/dutch)
[![License](https://img.shields.io/packagist/l/flarum-lang/dutch)](https://packagist.org/packages/flarum-lang/dutch)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/dutch)](https://packagist.org/packages/flarum-lang/dutch/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/dutch)](https://packagist.org/packages/flarum-lang/dutch/stats)

Nederlandse vertalingen voor Flarum en populaire extensies ([volledige lijst](#vertaalstatus)). Vereist Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> of nieuwer.

[Read in English](https://github.com/flarum-lang/dutch/blob/2.x/README.md)

<!-- flarum-lines-start -->

Je bekijkt het taalpakket voor **Flarum 2.x**. Welke versie je forum gebruikt, zie je op het dashboard van het beheerderspaneel.

Gebruikt je forum Flarum 1.x? [Ga naar het taalpakket voor Flarum 1.x](https://github.com/flarum-lang/dutch/tree/main).

<!-- flarum-lines-stop -->


## Vertalen

**[Vertaal naar het Nederlands op Weblate](https://weblate.rob006.net/languages/nl/flarum2/)**

De vertalingen worden op Weblate gemaakt, je hoeft niet te kunnen programmeren of Git te kennen. Je kunt ook een pull request openen in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (branch `flarum2`, map `translations/nl/`). Bewerk de vertaalbestanden in deze repository niet: ze worden automatisch gegenereerd en je wijzigingen zouden worden overschreven.


## Beheerders

<!-- maintainers-start -->

Dit taalpakket wordt onderhouden door [@jaspervriends](https://github.com/jaspervriends), [@MichaelBelgium](https://github.com/MichaelBelgium). Nieuwe versies worden uitgebracht nadat een beheerder ze heeft goedgekeurd, of automatisch na ongeveer een week als niemand reageert.

<!-- maintainers-stop -->


## Installatie

Met [Composer](https://getcomposer.org/), in de map van je forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/dutch:*"
```

<!-- install-command-stop -->

Met [Extension Manager](https://github.com/flarum/extension-manager): zoek `flarum-lang/dutch` in het beheerderspaneel en installeer het.

Schakel daarna het taalpakket in het beheerderspaneel in. Op de pagina *Basis* (*Basics*) kun je het als standaardtaal instellen.


## Bijwerken

```console
composer update flarum-lang/dutch
php flarum cache:clear
```

Extension Manager wist de cache zelf.


## Onstabiele versie

De onstabiele versie bevat de nieuwste vertalingen, voordat ze worden gecontroleerd en uitgebracht. Installeer deze met Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/dutch:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Voer het commando uit het gedeelte [Installatie](#installatie) uit en wis de cache om terug te gaan naar stabiele versies.


## Problemen en suggesties

Meld ze op [GitHub](https://github.com/flarum-lang/dutch/issues) of op het [forum](https://discuss.flarum.org/d/18962).


## Vertaalstatus

### Flarum-kern

| Onderdeel | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/nl/) |
| Validation | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/nl/) |

### Officiële extensies

<!-- flarum-extensions-list-start -->

| Extensie | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/nl/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/nl/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/nl/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/nl/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/nl/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/nl/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/nl/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/nl/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/nl/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/nl/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/nl/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/nl/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/nl/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/nl/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/nl/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/nl/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/nl/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/nl/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/nl/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/nl/) |

<!-- flarum-extensions-list-stop -->

### Extensies van Friends of Flarum

<!-- fof-extensions-list-start -->

| Extensie | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/nl/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/nl/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/nl/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/nl/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/nl/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/nl/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/nl/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/nl/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/nl/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/nl/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/nl/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/nl/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/nl/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/nl/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/nl/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/nl/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/nl/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/nl/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/nl/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-prevent-necrobumping/nl/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/nl/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/nl/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/nl/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/nl/) |

<!-- fof-extensions-list-stop -->

### Extensies van de community

<!-- various-extensions-list-start -->

| Extensie | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/nl/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/nl/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/nl/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/nl/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/nl/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/nl/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/nl/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/nl/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/nl/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/nl/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-scroll-buttons/nl/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/nl/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/nl/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/nl/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/nl/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-awards/nl/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/nl/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/nl/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/nl/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/nl/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-mybb-to-flarum/nl/) |

<!-- various-extensions-list-stop -->

### Premiumextensies

<!-- premium-extensions-list-start -->

| Extensie | Status |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum2/nl/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/nl/) |

<!-- premium-extensions-list-stop -->


## Dankbetuiging

Dit taalpakket maakt deel uit van het [Flarum-vertaalcollectief](https://github.com/rob006-software/flarum-translations).

De vertalingen van datums zijn afkomstig van [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/nl.js).
