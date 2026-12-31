# Nederlands taalpakket voor [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/dutch?color=success&label=stable)](https://packagist.org/packages/flarum-lang/dutch)
[![License](https://img.shields.io/packagist/l/flarum-lang/dutch)](https://packagist.org/packages/flarum-lang/dutch)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/dutch)](https://packagist.org/packages/flarum-lang/dutch/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/dutch)](https://packagist.org/packages/flarum-lang/dutch/stats)

Nederlandse vertalingen voor Flarum en populaire extensies ([volledige lijst](#vertaalstatus)). Vereist Flarum <!-- flarum-version-start -->`1.0.0`<!-- flarum-version-stop --> of nieuwer.

[Read in English](https://github.com/flarum-lang/dutch/blob/main/README.md)

<!-- flarum-lines-start -->

Je bekijkt het taalpakket voor **Flarum 1.x**. Welke versie je forum gebruikt, zie je op het dashboard van het beheerderspaneel.

Gebruikt je forum Flarum 2.x? [Ga naar het taalpakket voor Flarum 2.x](https://github.com/flarum-lang/dutch/tree/2.x).

<!-- flarum-lines-stop -->


## Vertalen

**[Vertaal naar het Nederlands op Weblate](https://weblate.rob006.net/languages/nl/flarum/)**

De vertalingen worden op Weblate gemaakt, je hoeft niet te kunnen programmeren of Git te kennen. Je kunt ook een pull request openen in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (branch `master`, map `translations/nl/`). Bewerk de vertaalbestanden in deze repository niet: ze worden automatisch gegenereerd en je wijzigingen zouden worden overschreven.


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

Wis na het bijwerken met Extension Manager de cache in het beheerderspaneel: open op het dashboard het menu *Hulpmiddelen* (*Tools*) en kies *Cache wissen* (*Clear Cache*).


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
| [Core](https://github.com/flarum/flarum-core) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/nl/) |
| Validation | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/nl/) |

### Officiële extensies

<!-- flarum-extensions-list-start -->

| Extensie | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/nl/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/nl/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/nl/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/nl/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/nl/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/nl/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/nl/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/nl/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/nl/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/nl/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/nl/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/nl/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/nl/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/nl/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/nl/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/nl/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/nl/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/nl/) |

<!-- flarum-extensions-list-stop -->

### Extensies van Friends of Flarum

<!-- fof-extensions-list-start -->

| Extensie | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-amazon-affiliation/nl/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/nl/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-best-answer/nl/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-blog/nl/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/nl/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-cookie-consent/nl/) |
| [`fof/custom-footer`](https://github.com/FriendsOfFlarum/custom-footer) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-custom-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-custom-footer/nl/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-group/nl/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-templates/nl/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-views/nl/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-disposable-emails/nl/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-follow-tags/nl/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-formatting/nl/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-statistics-widget/nl/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-horizon/nl/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-links/nl/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-masquerade/nl/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-warnings/nl/) |
| [`fof/nightmode`](https://github.com/FriendsOfFlarum/nightmode) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-nightmode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-nightmode/nl/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/nl/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/nl/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/nl/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-username-request/nl/) |

<!-- fof-extensions-list-stop -->

### Extensies van de community

<!-- various-extensions-list-start -->

| Extensie | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-lscache/nl/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/nl/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-my-tags/nl/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/antoinefr-money/nl/) |
| [`askvortsov/flarum-help-tags`](https://github.com/askvortsov1/flarum-help-tags) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/askvortsov-help-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-help-tags/nl/) |
| [`askvortsov/flarum-markdown-tables`](https://github.com/askvortsov1/flarum-markdown-tables) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/askvortsov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-markdown-tables/nl/) |
| [`askvortsov/flarum-pwa`](https://github.com/askvortsov1/flarum-pwa) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/askvortsov-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-pwa/nl/) |
| [`askvortsov/flarum-rich-text`](https://github.com/askvortsov1/flarum-rich-text) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/askvortsov-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-rich-text/nl/) |
| [`askvortsov/flarum-saml`](https://github.com/askvortsov1/flarum-saml) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/askvortsov-saml/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-saml/nl/) |
| [`blomstra/fontawesome`](https://github.com/blomstra/flarum-ext-fontawesome) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/blomstra-fontawesome/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-fontawesome/nl/) |
| [`clarkwinkelmann/catch-the-fish`](https://github.com/clarkwinkelmann/catch-the-fish) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-catch-the-fish/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-catch-the-fish/nl/) |
| [`clarkwinkelmann/flarum-ext-author-change`](https://github.com/clarkwinkelmann/flarum-ext-author-change) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-author-change/nl/) |
| [`clarkwinkelmann/flarum-ext-create-user-modal`](https://github.com/clarkwinkelmann/flarum-ext-create-user-modal) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-create-user-modal/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-create-user-modal/nl/) |
| [`clarkwinkelmann/flarum-ext-emojionearea`](https://github.com/clarkwinkelmann/flarum-ext-emojionearea) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-emojionearea/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-emojionearea/nl/) |
| [`clarkwinkelmann/flarum-ext-first-post-approval`](https://github.com/clarkwinkelmann/flarum-ext-first-post-approval) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-first-post-approval/nl/) |
| [`clarkwinkelmann/flarum-ext-follow-tags-prompt`](https://github.com/clarkwinkelmann/flarum-ext-follow-tags-prompt) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-follow-tags-prompt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-follow-tags-prompt/nl/) |
| [`clarkwinkelmann/flarum-ext-group-invitation`](https://github.com/clarkwinkelmann/flarum-ext-group-invitation) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-group-invitation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-invitation/nl/) |
| [`clarkwinkelmann/flarum-ext-group-list`](https://github.com/clarkwinkelmann/flarum-ext-group-list) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-group-list/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-list/nl/) |
| [`clarkwinkelmann/flarum-ext-passwordless`](https://github.com/clarkwinkelmann/flarum-ext-passwordless) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-passwordless/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-passwordless/nl/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-popular-discussion-badge/nl/) |
| [`clarkwinkelmann/flarum-ext-scratchpad`](https://github.com/clarkwinkelmann/flarum-ext-scratchpad) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-scratchpad/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-scratchpad/nl/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-who-read/nl/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-birthdays/nl/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-copy-links/nl/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-discussion-overview/nl/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-scroll-buttons/nl/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-signup-button/nl/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-silent-edit/nl/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-tag-passwords/nl/) |
| [`datlechin/flarum-usercard-uid`](https://github.com/datlechin/flarum-usercard-uid) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datlechin-usercard-uid/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-usercard-uid/nl/) |
| [`davwheat/custom-sidenav-links`](https://github.com/davwheat/flarum-ext-custom-sidenav-links) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/davwheat-custom-sidenav-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-custom-sidenav-links/nl/) |
| [`dem13n/discussion-cards`](https://github.com/Dem13n/discussion-cards) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/dem13n-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-discussion-cards/nl/) |
| [`dem13n/topic-starter-label`](https://github.com/Dem13n/topic-starter-label) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/dem13n-topic-starter-label/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-topic-starter-label/nl/) |
| [`flarumite/simple-spoilers`](https://github.com/flarumite/simple-spoilers) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flarumite-simple-spoilers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarumite-simple-spoilers/nl/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flectar-turnstile/nl/) |
| [`gtdxyz/flarum-ext-badges`](https://github.com/daocatt/flarum-ext-badges) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/gtdxyz-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-badges/nl/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-awards/nl/) |
| [`madeyedeer/flarum-pallet-theme`](https://github.com/MadEyeDeer/flarum-pallet-theme) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/madeyedeer-pallet-theme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/madeyedeer-pallet-theme/nl/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-discussion-views/nl/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-profile-views/nl/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-mybb-to-flarum/nl/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/nl/) |
| [`serakoi/flarum-hideprofile`](https://github.com/ThatKoffe/flarum-hideprofile) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/serakoi-hideprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/serakoi-hideprofile/nl/) |
| [`webbinaro/flarum-calendar`](https://github.com/eddiewebb/flarum-calendar) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/webbinaro-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-calendar/nl/) |

<!-- various-extensions-list-stop -->

### Premiumextensies

<!-- premium-extensions-list-start -->

| Extensie | Status |
| --- | --- |
| [`blomstra/payments`](https://flarum.org/extension/blomstra/payments) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/blomstra-payments/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-payments/nl/) |
| [`blomstra/readme`](https://flarum.org/extension/blomstra/readme) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/blomstra-readme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-readme/nl/) |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-backup/nl/) |
| [`datitisev/flarum-maintenance`](https://flarum.org/extension/datitisev/flarum-maintenance) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datitisev-maintenance/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-maintenance/nl/) |
| [`datitisev/flarum-webhooks-pro`](https://flarum.org/extension/datitisev/flarum-webhooks-pro) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/datitisev-webhooks-pro/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-webhooks-pro/nl/) |
| [`v17development/flarum-support`](https://flarum.org/extension/v17development/flarum-support) | [![Vertaalstatus](https://weblate.rob006.net/widgets/flarum/nl/v17development-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/v17development-support/nl/) |

<!-- premium-extensions-list-stop -->


## Dankbetuiging

Dit taalpakket maakt deel uit van het [Flarum-vertaalcollectief](https://github.com/rob006-software/flarum-translations).

De vertalingen van datums zijn afkomstig van [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/nl.js).
