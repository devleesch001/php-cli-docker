# php-cli-docker

Un wrapper qui permet d'exécuter PHP via Docker sans installation locale de PHP.

## Description

Ce projet fournit un script bash qui encapsule l'exécution de PHP dans un conteneur Docker. Lorsque vous exécutez la commande `php`, elle lance automatiquement un conteneur Docker avec l'image officielle PHP, évitant ainsi d'avoir à installer PHP directement sur votre système.

### Fonctionnalités

- Exécute PHP 8.4 par défaut (configurable via `$PHP_VERSION`)
- Monte automatiquement votre répertoire home
- Préserve l'utilisateur courant (pas d'exécution en root)
- Utilise le réseau host pour une communication transparente
- Conteneur éphémère (supprimé automatiquement après exécution)

## Installation (Debian/Ubuntu)

1. Rendre le script exécutable et configurer l'alternative :
```bash
sudo update-alternatives --install /usr/local/bin/php php /usr/local/bin/php-docker 10
```

2. Installer Composer (optionnel) :
```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php --install-dir=$HOME/.local/bin --filename=composer
rm composer-setup.php
export PATH="$HOME/.local/bin:$PATH"
```

## Utilisation

Utilisez simplement `php` comme d'habitude :
```bash
php -v
php script.php
php -r "echo 'Hello World';"
```

Pour utiliser une version différente de PHP :
```bash
PHP_VERSION=8.3 php script.php
```


