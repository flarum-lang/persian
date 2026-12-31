# Persian language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/persian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/persian)
[![License](https://img.shields.io/packagist/l/flarum-lang/persian)](https://packagist.org/packages/flarum-lang/persian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/persian)](https://packagist.org/packages/flarum-lang/persian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/persian)](https://packagist.org/packages/flarum-lang/persian/stats)

Persian translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> or newer.

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 2.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 1.x? [Go to the language pack for Flarum 1.x](https://github.com/flarum-lang/persian/tree/master).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Persian on Weblate](https://weblate.rob006.net/languages/fa/flarum2/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (`flarum2` branch, `translations/fa/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

This language pack is maintained by [@claudiush](https://github.com/claudiush). New versions are published after a maintainer approves them, or automatically after about a week if nobody responds.

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/persian:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/persian` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/persian
php flarum cache:clear
```

Extension Manager clears the cache by itself.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/persian:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/persian/issues) or on the [forum](https://discuss.flarum.org/d/35866).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/fa/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/fa/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/fa/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/fa/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-audit/fa/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/fa/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/fa/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/fa/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/fa/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/fa/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/fa/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/fa/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/fa/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/fa/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/fa/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/fa/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/fa/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/fa/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/fa/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/fa/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/fa/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/fa/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/fa/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/fa/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/fa/) |
| [`fof/author-change`](https://github.com/FriendsOfFlarum/author-change) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-author-change/fa/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/fa/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/fa/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/fa/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/fa/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-bookmarks/fa/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/fa/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/fa/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/fa/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/fa/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/fa/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/fa/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/fa/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/fa/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/fa/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/fa/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/fa/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/fa/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/fa/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-stats-widget/fa/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/fa/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/fa/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/fa/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/fa/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/fa/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/fa/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/fa/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/fa/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mailing/fa/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/fa/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/fa/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/fa/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/fa/) |
| [`fof/news-widget`](https://github.com/FriendsOfFlarum/news-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-news-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-news-widget/fa/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/fa/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-online-users-widget/fa/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/fa/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/fa/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-prevent-necrobumping/fa/) |
| [`fof/pwa`](https://github.com/FriendsOfFlarum/pwa) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwa/fa/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/fa/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/fa/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/fa/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/fa/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/fa/) |
| [`fof/seo`](https://github.com/FriendsOfFlarum/seo) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-seo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-seo/fa/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/fa/) |
| [`fof/signature`](https://github.com/FriendsOfFlarum/signature) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-signature/fa/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/fa/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/fa/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/fa/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/fa/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/fa/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/fa/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-usercard-stats/fa/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/fa/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/fa/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/fa/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/fa/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/fa/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-prominent-post-numbers/fa/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/fa/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/fa/) |
| [`datlechin/flarum-debugbar`](https://github.com/datlechin/flarum-debugbar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-debugbar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-debugbar/fa/) |
| [`datlechin/flarum-link-clicks`](https://github.com/datlechin/flarum-link-clicks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-link-clicks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-clicks/fa/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/fa/) |
| [`datlechin/flarum-passkey`](https://github.com/datlechin/flarum-passkey) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-passkey/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-passkey/fa/) |
| [`datlechin/flarum-placements`](https://github.com/datlechin/flarum-placements) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-placements/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-placements/fa/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-pronouns/fa/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/fa/) |
| [`datlechin/flarum-simple-tour-guide`](https://github.com/datlechin/flarum-simple-tour-guide) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-simple-tour-guide/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-simple-tour-guide/fa/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/fa/) |
| [`ekumanov/flarum-ext-forum-widgets`](https://github.com/ekumanov/flarum-ext-forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ekumanov-forum-widgets/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-forum-widgets/fa/) |
| [`ernestdefoe/calendar`](https://github.com/ernestdefoe/calendar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-calendar/fa/) |
| [`ernestdefoe/connect`](https://github.com/ernestdefoe/connect) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-connect/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-connect/fa/) |
| [`ernestdefoe/digest-mail`](https://github.com/ernestdefoe/digest-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-digest-mail/fa/) |
| [`ernestdefoe/garrison`](https://github.com/ernestdefoe/garrison) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-garrison/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-garrison/fa/) |
| [`ernestdefoe/giveaways`](https://github.com/ernestdefoe/giveaways) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-giveaways/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-giveaways/fa/) |
| [`ernestdefoe/group-messages`](https://github.com/ernestdefoe/group-messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-group-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-group-messages/fa/) |
| [`ernestdefoe/hero-builder`](https://github.com/ernestdefoe/hero-builder) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-hero-builder/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-hero-builder/fa/) |
| [`ernestdefoe/importer`](https://github.com/ernestdefoe/importer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-importer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-importer/fa/) |
| [`ernestdefoe/logo-manager`](https://github.com/ernestdefoe/logo-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-logo-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-logo-manager/fa/) |
| [`ernestdefoe/opensearch`](https://github.com/ernestdefoe/opensearch) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-opensearch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-opensearch/fa/) |
| [`ernestdefoe/roleplay`](https://github.com/ernestdefoe/roleplay) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-roleplay/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-roleplay/fa/) |
| [`ernestdefoe/social-groups`](https://github.com/ernestdefoe/social-groups) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-social-groups/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-social-groups/fa/) |
| [`ernestdefoe/sticker-book`](https://github.com/ernestdefoe/sticker-book) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-sticker-book/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-sticker-book/fa/) |
| [`ernestdefoe/topic-map`](https://github.com/ernestdefoe/topic-map) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-topic-map/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-topic-map/fa/) |
| [`ernestdefoe/typesense`](https://github.com/ernestdefoe/typesense) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-typesense/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-typesense/fa/) |
| [`ernestdefoe/waymark`](https://github.com/ernestdefoe/waymark) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ernestdefoe-waymark/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-waymark/fa/) |
| [`ffans/bbcode-studio`](https://github.com/FFans/bbcode-studio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ffans-bbcode-studio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-bbcode-studio/fa/) |
| [`ffans/threadmarks`](https://github.com/FFans/threadmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ffans-threadmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-threadmarks/fa/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/fa/) |
| [`forumaker/bento`](https://github.com/forumaker/Bento) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumaker-bento/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-bento/fa/) |
| [`forumaker/friendship`](https://github.com/forumaker/Friendship) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumaker-friendship/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-friendship/fa/) |
| [`forumaker/magicdice`](https://github.com/forumaker/magicdice) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumaker-magicdice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicdice/fa/) |
| [`forumaker/magicread`](https://github.com/forumaker/magicread) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumaker-magicread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicread/fa/) |
| [`forumaker/profile-cover`](https://github.com/forumaker/Profile-Cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumaker-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-profile-cover/fa/) |
| [`forumaker/statser`](https://github.com/forumaker/Statser) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumaker-statser/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-statser/fa/) |
| [`forumaker/vk-oauth`](https://github.com/forumaker/VK-Oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumaker-vk-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-vk-oauth/fa/) |
| [`forumaker/yandex-oauth`](https://github.com/forumaker/Yandex-Oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumaker-yandex-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-yandex-oauth/fa/) |
| [`forumfortress/flarum`](https://github.com/Forum-Fortress/flarum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/forumfortress-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumfortress-flarum/fa/) |
| [`huoxin/auto-follow-discussion`](https://github.com/huoxin233/flarum-ext-auto-follow-discussion) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huoxin-auto-follow-discussion/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-auto-follow-discussion/fa/) |
| [`huoxin/filter-rule-manager`](https://github.com/huoxin233/flarum-ext-filter-rule-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huoxin-filter-rule-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-filter-rule-manager/fa/) |
| [`huoxin/money-with-history`](https://github.com/huoxin233/flarum-ext-money-with-history) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huoxin-money-with-history/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-money-with-history/fa/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-awards/fa/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/fa/) |
| [`huseyinfiliz/language-detection`](https://github.com/huseyinfiliz/language-detection) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-language-detection/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-language-detection/fa/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-leaderboard/fa/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-modern-footer/fa/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/fa/) |
| [`huseyinfiliz/rewind`](https://github.com/huseyinfiliz/rewind) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-rewind/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-rewind/fa/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-stickiest/fa/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sticky-title/fa/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-boring-avatars/fa/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/fa/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/fa/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/fa/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-reddit/fa/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/fa/) |
| [`irmmr/flarum-ext-rtl`](https://github.com/irmmr/flarum-ext-rtl) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/irmmr-rtl/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/irmmr-rtl/fa/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/fa/) |
| [`kbexit/birdseye`](https://linkrobins.com/KBExit/flarum-birdseye.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/kbexit-birdseye/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-birdseye/fa/) |
| [`kbexit/clipboard`](https://linkrobins.com/KBExit/flarum-clipboard.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/kbexit-clipboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-clipboard/fa/) |
| [`kbexit/op`](https://linkrobins.com/KBExit/flarum-op.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/kbexit-op/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-op/fa/) |
| [`kbexit/referral`](https://linkrobins.com/KBExit/flarum-referral.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/kbexit-referral/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-referral/fa/) |
| [`kbexit/shoutbox`](https://linkrobins.com/KBExit/flarum-shoutbox.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/kbexit-shoutbox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-shoutbox/fa/) |
| [`kbexit/support`](https://linkrobins.com/KBExit/flarum-support.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/kbexit-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-support/fa/) |
| [`kbexit/wiki`](https://linkrobins.com/KBExit/flarum-wiki.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/kbexit-wiki/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-wiki/fa/) |
| [`lcoy/cipher`](https://github.com/Lcoy2004/Flarum-cipher) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/lcoy-cipher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/lcoy-cipher/fa/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/fa/) |
| [`michaelbelgium/flarum-ai-autoreply`](https://github.com/MichaelBelgium/flarum-ai-autoreply) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/michaelbelgium-ai-autoreply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-ai-autoreply/fa/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/fa/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/fa/) |
| [`peopleinside/flarum-ext-antiflood`](https://github.com/PeopleInside/flarum-ext-antiflood) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/peopleinside-antiflood/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/peopleinside-antiflood/fa/) |
| [`pianotell/flarum-ext-flamoji`](https://github.com/PrimateCoder/flarum-flamoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/pianotell-flamoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/pianotell-flamoji/fa/) |
| [`prm/analytics`](https://github.com/smmpanelscripts1/prm-analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/prm-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/prm-analytics/fa/) |
| [`quasimo/flarum-ext-carousel-grids`](https://github.com/Quasimo/flarum-ext-carousel-grids) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/quasimo-carousel-grids/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/quasimo-carousel-grids/fa/) |
| [`quasimo/flarum-ext-tag-sidebar`](https://github.com/Quasimo/flarum-ext-tag-sidebar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/quasimo-tag-sidebar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/quasimo-tag-sidebar/fa/) |
| [`ralkage/flarum-ext-ad-management`](https://github.com/Ralkage/flarum-ext-ad-management) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ralkage-ad-management/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-ad-management/fa/) |
| [`ralkage/flarum-ext-civility-filter`](https://github.com/Ralkage/flarum-ext-civility-filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ralkage-civility-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-civility-filter/fa/) |
| [`ralkage/flarum-ext-linked-accounts`](https://github.com/Ralkage/flarum-ext-linked-accounts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ralkage-linked-accounts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-linked-accounts/fa/) |
| [`ralkage/flarum-ext-profile-messages`](https://github.com/Ralkage/flarum-ext-profile-messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ralkage-profile-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-profile-messages/fa/) |
| [`ramon/avocado`](https://github.com/ram0ng1/avocado) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ramon-avocado/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-avocado/fa/) |
| [`ramon/backup`](https://github.com/ram0ng1/backup) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ramon-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-backup/fa/) |
| [`ramon/chat`](https://github.com/ram0ng1/chat) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ramon-chat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-chat/fa/) |
| [`ramon/mail-reply`](https://github.com/ram0ng1/mail-reply) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ramon-mail-reply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-mail-reply/fa/) |
| [`ramon/point-system`](https://github.com/ram0ng1/point-system) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ramon-point-system/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-point-system/fa/) |
| [`ramon/stickers`](https://github.com/ram0ng1/stickers) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ramon-stickers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-stickers/fa/) |
| [`ramon/verified`](https://github.com/ram0ng1/verified) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/ramon-verified/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-verified/fa/) |
| [`resofire/digest-mail`](https://github.com/ResofireV2/digest-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/resofire-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-digest-mail/fa/) |
| [`shebaoting/flarum-avatar`](https://github.com/shebaoting/flarum-avatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/shebaoting-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-avatar/fa/) |
| [`shebaoting/flarum-dependency-collector`](https://github.com/shebaoting/flarum-dependency-collector) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/shebaoting-dependency-collector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-dependency-collector/fa/) |
| [`shebaoting/flarum-money`](https://github.com/shebaoting/flarum-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/shebaoting-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-money/fa/) |
| [`shebaoting/flarum-rss`](https://github.com/shebaoting/flarum-rss) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/shebaoting-rss/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-rss/fa/) |
| [`stezkoy/flarum-feed2forum`](https://github.com/Stezkoy/flarum-feed2forum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/stezkoy-feed2forum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-feed2forum/fa/) |
| [`stezkoy/flarum-modularis`](https://github.com/Stezkoy/flarum-modularis) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/stezkoy-modularis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-modularis/fa/) |
| [`stezkoy/flarum-pagify`](https://github.com/Stezkoy/flarum-pagify) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/stezkoy-pagify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-pagify/fa/) |
| [`stezkoy/flarum-time-of-magic`](https://github.com/Stezkoy/flarum-time-of-magic) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/stezkoy-time-of-magic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-time-of-magic/fa/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/fa/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/fa/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/fa/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/fa/) |
| [`tryhackx/flarum-advanced-pages`](https://github.com/TryHackX/flarum-advanced-pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/tryhackx-advanced-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-advanced-pages/fa/) |
| [`tryhackx/flarum-homepage-blocks`](https://github.com/TryHackX/flarum-homepage-blocks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/tryhackx-homepage-blocks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-homepage-blocks/fa/) |
| [`tryhackx/flarum-magnet-link`](https://github.com/TryHackX/flarum-magnet-link) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/tryhackx-magnet-link/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-magnet-link/fa/) |
| [`tryhackx/flarum-thumb-sliders`](https://github.com/TryHackX/flarum-thumb-sliders) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/tryhackx-thumb-sliders/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-thumb-sliders/fa/) |
| [`tryhackx/flarum-topic-rating`](https://github.com/TryHackX/flarum-topic-rating) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/tryhackx-topic-rating/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-topic-rating/fa/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-discussion-cards/fa/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-recycle-bin/fa/) |
| [`xxb5724/catch-the-fish`](https://github.com/Xiaoxiaobai5724/catch-the-fish) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/xxb5724-catch-the-fish/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/xxb5724-catch-the-fish/fa/) |
| [`yippy/flarum-ext-auth-ldap`](https://github.com/Yippy/flarum-ext-auth-ldap) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/yippy-auth-ldap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-auth-ldap/fa/) |
| [`yippy/flarum-tag-with-themes`](https://github.com/Yippy/flarum-tag-with-themes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/yippy-tag-with-themes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-tag-with-themes/fa/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/fa/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/fa/) |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/fa.js).
