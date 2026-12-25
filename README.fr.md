# minitalk

[English](README.md) | Français

Un client et un serveur en C : le client envoie un message texte au serveur en n'utilisant que les signaux `SIGUSR1` et `SIGUSR2`.

## Contexte

C'est un projet du cursus de l'école 42. Le dépôt contient sa propre petite bibliothèque `ft_printf` dans `ft_printf/`.

## Fonctionnement

Le serveur affiche son identifiant de processus (PID) et attend. Le client prend ce PID et un message, et envoie le message octet par octet, 8 bits par octet, en commençant par le bit de poids faible. `SIGUSR1` vaut 1 et `SIGUSR2` vaut 0.

L'échange est cadencé par des acquittements. Après chaque bit, le client attend dans une boucle que le serveur lui renvoie `SIGUSR1`.

Côté serveur, le gestionnaire de signaux, installé avec `sigaction` et `SA_SIGINFO`, enregistre le bit et le PID de l'émetteur dans un seul entier global : le PID est stocké en positif pour un 1 et en négatif pour un 0. La boucle principale le lit, ajoute le bit, affiche l'octet dès qu'elle a 8 bits, puis envoie l'acquittement. Si le PID de l'émetteur change, l'octet incomplet est abandonné.

## Dépendances

- Un compilateur C accessible sous le nom `cc`
- `make`
- `ar`
- Un système avec les signaux POSIX

## Compilation et utilisation

```sh
make
```

Cette commande produit `client` et `server`. `make clean` supprime le répertoire `obj/`, `make fclean` supprime aussi les exécutables et la bibliothèque, et `make re` recompile tout.

Lancer le serveur dans un premier terminal. Il affiche une bannière suivie de son PID.

```sh
./server
```

Dans un second terminal, lancer le client avec ce PID et le message en un seul argument. Remplacer `12345` par le PID affiché par le serveur.

```sh
./client 12345 "Hello, world!"
```

Le serveur affiche `Hello, world!` sans ajouter de retour à la ligne. Le client affiche son propre PID et se termine une fois le dernier bit acquitté. Ctrl+C arrête le serveur.

Lancé sans exactement deux arguments, le client affiche sa ligne d'usage.

```sh
./client
```
