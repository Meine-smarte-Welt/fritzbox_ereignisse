[🇩🇪 Deutsch](README.md) · [🇬🇧 English](README.en.md) · [🇳🇱 Nederlands](README.nl.md) · 🇫🇷 Français · [🇪🇸 Español](README.es.md)

[![S’abonner sur YouTube](https://img.shields.io/badge/YouTube-S’abonner-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Suivre-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Suivre-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Suivre-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Lire-3b6642)](https://meinesmartewelt.de)
[![Soutenir](https://img.shields.io/badge/Soutenir-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

# FRITZ!Box Événements

Intégration Home Assistant qui affiche le **journal des événements** de la FRITZ!Box (« Système → Événements ») sous forme de capteur et de carte de tableau de bord. Les nouvelles entrées peuvent aussi être envoyées au Notification Center. Intégration sœur de [FRITZ!Box Appels](https://github.com/Meine-smarte-Welt/fritzbox_anrufe).

<p>
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=Meine-smarte-Welt&amp;repository=fritzbox_ereignisse&amp;category=integration"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Ouvrir le dépôt dans Home Assistant" height="32"></a>
</p>

![HACS](https://img.shields.io/badge/HACS-Custom-orange)

**Version 1.1.1.** État des tests : voir [Limites connues](#limites-connues). Les textes néerlandais, français et espagnols sont traduits automatiquement ; les corrections sont bienvenues. Le Notification Center est **expérimental**, mais toujours actif et marqué du badge « Expérimental » (voir [EXPERIMENTELL.md](EXPERIMENTELL.md), en allemand).

## Fonctions

- Capteur avec toutes les entrées du journal, catégories comme dans la FRITZ!Box (téléphonie, connexion Internet, appareils USB, Wi-Fi, système)
- Carte avec onglets, recherche, zoom, `read_only` et couleurs réglables
- Messages vers le Notification Center (schéma 1), activables par type de message (expérimental, désactivé par défaut)
- Affichage de la version avec indication des nouvelles versions GitHub (vérification toutes les 12 heures)
- Cinq langues : allemand, anglais, néerlandais, français, espagnol

## Prérequis

- Home Assistant 2025.8 ou plus récent
- Dans la FRITZ!Box : **Réseau domestique → Réseau → Paramètres réseau → « Autoriser l'accès pour les applications »** activé
- Un utilisateur FRITZ!Box avec le droit **« Paramètres de la FRITZ!Box »** (Système → Utilisateurs FRITZ!Box)

## Installation

**HACS :** ajoute le dépôt personnalisé `https://github.com/Meine-smarte-Welt/fritzbox_ereignisse` (catégorie Intégration), télécharge « FRITZ!Box Ereignisse » et redémarre Home Assistant.

**Manuelle :** copie `custom_components/fritzbox_ereignisse` dans `<config>/custom_components/` et redémarre Home Assistant.

## Configuration

Paramètres → Appareils et services → Ajouter une intégration → « FRITZ!Box Ereignisse ». Saisis l'hôte, le port (49000 par défaut), le nom d'utilisateur et le mot de passe. Sous « Configurer », tu règles la profondeur de l'historique (nombre ou jours) et le Notification Center.

## La carte

La carte est fournie avec l'intégration et s'enregistre elle-même comme ressource Lovelace (en mode YAML, ajoute toi-même la ressource `/fritzbox_ereignisse_files/fritzbox-ereignisse-card.js` de type `module`).

```yaml
type: custom:fritzbox-ereignisse-card
entity: sensor.fritzbox_ereignisse_ereignisse
title: FRITZ!Box Ereignisse
max_rows: 15
default_tab: alle   # alle | telefonie | internet | usb | wlan | system | settings
show_search: true
read_only: false
zoom: 100
```

Onglets : Tous, les cinq catégories et, en dernier, la roue dentée (paramètres). Chaque catégorie peut être activée ou désactivée dans l'éditeur graphique avec `show_<catégorie>` ; une au moins reste visible. Un « ↑ » sur la roue dentée signale une nouvelle version.

## Couleurs

Dans la section « Farben » de l'éditeur (sélecteur de couleur + champ texte, « réinitialiser toutes les couleurs »). Hex, `rgb()`, `hsl()`, `var(--…)` et noms de couleurs sont autorisés ; le reste est rejeté.

| Clé | Effet |
|---|---|
| `color_tab_active` | onglet actif |
| `color_row_icon` | toutes les icônes de ligne (remplace les couleurs de catégorie) |
| `color_success` / `color_warning` / `color_error` / `color_info` | statut (à jour / mise à jour ou avertissement / erreur / remarque) |
| `color_icon_alle`, `_telefonie`, `_internet`, `_usb`, `_wlan`, `_system`, `_settings` | couleur d'icône par catégorie |

## Services

Cette intégration ne fournit pas de services propres.

## Événements

`fritzbox_ereignisse_new_event` est déclenché dès qu'une nouvelle entrée apparaît dans le journal (charge utile : `entry_id`, `id`, `code`, `group`, `group_label`, `date`, `date_display`, `message`). Aucun événement n'est volontairement déclenché lors de la première récupération après le démarrage. Exemple : [`examples/automation_new_event.yaml`](examples/automation_new_event.yaml). Nouveau dans 1.1.0 : `id` est désormais toujours unique ; le numéro d'origine de la FRITZ!Box se trouve dans `code` (si présent).

## Capteurs

`sensor.fritzbox_ereignisse_ereignisse` (état = nombre d'entrées). Attributs : `events`, `groups`, `source` (`query`, `xml` ou `text`), `app` (version, état de la mise à jour) et `notification_center`. Les gros attributs ne sont **pas** enregistrés dans la base de données (corrige l'avertissement du recorder « state attributes exceed 16384 bytes »). `notification_center` n'apparaît qu'avec `experimental: true` lorsque les fonctions expérimentales sont activées.

## Notification Center

> **Expérimental.** Cette fonction est toujours active et marquée du badge « Expérimental » (coche verte : fonctionne, croix rouge : problème). Il n’y a plus d’interrupteur général ni d’option de carte `show_experimental` ; les anciennes valeurs enregistrées sont ignorées. Ce qui est envoyé se règle sous Paramètres → Appareils et services → FRITZ!Box Ereignisse → Configurer (étape « Fonctions expérimentales ») ou dans la carte (roue dentée → Notification Center) ; activé par défaut. Avant de désactiver, coupe les messages dans le Notification Center ; les messages ouverts ne sont pas fermés. Détails : [EXPERIMENTELL.md](EXPERIMENTELL.md) (en allemand).

Si le Notification Center est installé, l'intégration envoie des messages selon le schéma 1. Réglage sous « Configurer » et dans la carte (roue dentée → Notification Center, administrateurs uniquement).

| Type de message | Urgence | Par défaut |
|---|---|---|
| Connexion à la FRITZ!Box perdue (résolu dès que la récupération refonctionne) | avertissement | activé |
| Événements : Système, Connexion Internet, Appareils USB (un message par nouvelle entrée) | info | activé |
| Événements : Téléphonie, Wi-Fi | info | désactivé (beaucoup d'entrées) |

L'urgence des entrées du journal est volontairement « info », car le texte seul ne dit pas si une entrée est un problème. Sans Notification Center, rien ne se passe ; les messages sont envoyés dès son installation.

## Affichage de la version et avis de mise à jour

La version apparaît à trois endroits : carte → roue dentée → « Version de l'app », en haut de l'éditeur de carte et dans la boîte « Configurer ». Au démarrage, puis toutes les 12 heures, l'intégration interroge `api.github.com` pour la dernière version. Une version plus récente est mise en évidence en orange. Si GitHub est injoignable, « Vérification impossible » s'affiche ; le reste fonctionne normalement.

## Paramètres

- **Profondeur de l'historique :** nombre d'événements (20–500, 100 par défaut) ou nombre de jours (1–90, 30 par défaut)
- **Fonctions expérimentales :** Notification Center (interrupteur général et une ligne par type de message) ; toujours visibles, avec badge. L’onglet Réglages de la carte contient aussi retour, souhait, la liste des fonctions expérimentales et « Meine smarte Welt ».

## Sécurité

Les actions d'écriture de la carte (interrupteurs du Notification Center, « Vérifier maintenant ») passent par une action WebSocket que le backend n'autorise qu'aux administrateurs. Tous les textes de la carte sont échappés, les valeurs de couleur passent par une liste autorisée. Le diagnostic ne contient ni identifiants ni textes de messages. La FRITZ!Box utilise un certificat auto-signé ; il n'est donc pas vérifié pour le téléchargement HTTPS du journal (réseau local uniquement).

## Retour et confidentialité

- Les retours vont vers `https://feedback.meinesmartewelt.de/`. Rien n’est envoyé **qu’après ton clic** sur « Envoyer ».
- La coche verte envoie le projet, la version, la clé de la fonction et la version de Home Assistant. La fenêtre affiche d’abord exactement ces données.
- La croix rouge, « Donner un retour » et « Proposer un souhait » ouvrent la page dans une fenêtre. **La fenêtre ne charge feedback.meinesmartewelt.de qu’après un clic.** Tu peux y ajouter du texte et des images.
- Aucun nom, ID d’entité, adresse ni journal n’est envoyé automatiquement.
- Home Assistant retient dans tes données utilisateur (`frontend/user_data`, clé `fritzbox_ereignisse_feedback`) si tu as déjà donné un retour sur une fonction, pour la version actuelle seulement.
- Tickets et aide : [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).

## Limites connues

- **Non testé sur une vraie FRITZ!Box.** Seules des données simulées ont servi (analyseur XML, forme de la réponse query.lua, pont Notification Center). Aucun retour d'installations réelles de cette version pour l'instant. Indique si le problème n° 1 est corrigé sur ta box (version de FRITZ!OS, attribut `source` et journal de débogage ; il ne contient que des types et des noms de champs, pas de contenu).
- L'interaction avec un vrai Notification Center n'a pas été vérifiée, c'est pourquoi la fonction est expérimentale.
- Le problème n° 2 (« Custom element doesn't exist ») n'a pas pu être reproduit. La carte est maintenant aussi chargée par un mécanisme de repli et protégée contre un double chargement. Si cela ne suffit pas : ajoute manuellement la ressource `/fritzbox_ereignisse_files/fritzbox-ereignisse-card.js` (type module JavaScript) et recharge avec Ctrl+F5. Le problème n° 3 (404 au chargement de la carte) avait probablement la même cause : 1.1.0 n'était d'abord qu'une préversion, HACS continue donc de proposer 1.0.0. Non confirmé.
- Avec plusieurs FRITZ!Box, la roue dentée agit toujours sur la première entrée.
- La carte a été essayée dans un Chrome sans interface avec des données de test, mais pas dans un vrai Home Assistant.

## Dépannage

- **Carte introuvable :** voir ci-dessus (ajouter la ressource manuellement, Ctrl+F5).
- **Aucune entrée :** active le journal de débogage pour `custom_components.fritzbox_ereignisse` et vérifie l'attribut `source`.
- **Nouvelle fonction absente après la mise à jour :** redémarre Home Assistant, puis vide le cache du navigateur.

## Intégrité des fichiers

Chaque fichier `.py`, `.js` et `.yaml` porte sur sa première ligne un SHA-256 du fichier à partir de la ligne 2 (`tail -n +2 fichier.py | sha256sum`). Pour les fichiers JSON (sans commentaires), ce tableau couvre le fichier entier :

<!--HASHES-->
| Datei | SHA-256 |
|---|---|
| `custom_components/fritzbox_ereignisse/icons.json` | `67da9e1131e789f9c2ad831d81f8a524564790995018e9f99ec7b786ce2248ec` |
| `custom_components/fritzbox_ereignisse/manifest.json` | `bd8f4685113f825d7f0a90d8eda3a5e1f7606aeb3d57af367ae7f46bd9b0847d` |
| `custom_components/fritzbox_ereignisse/strings.json` | `8ba114c8521375312e86d8f04497c288b303ee441bb1031ab32093856c737602` |
| `custom_components/fritzbox_ereignisse/translations/de.json` | `8ba114c8521375312e86d8f04497c288b303ee441bb1031ab32093856c737602` |
| `custom_components/fritzbox_ereignisse/translations/en.json` | `2bad26c43155e0ea5f7e41801891efaf46cfc7cacc9b5c621557aee55040d293` |
| `custom_components/fritzbox_ereignisse/translations/es.json` | `fea129eb98384924ef83a722b3c064e6dad7095b618ff38bac5fbc53f3ae37f3` |
| `custom_components/fritzbox_ereignisse/translations/fr.json` | `bbfe759afc4f6fa56cf8e0522282893d27aa5002b17ca96ea30f9d83a912ff89` |
| `custom_components/fritzbox_ereignisse/translations/nl.json` | `c0bf0aaf20116bb0d7986a1c16cc04d15b41e7e667de6605def6aea4681830eb` |
| `hacs.json` | `2fd69f483cbef3d0ddf94ed48b9e44b61002e02f266481c400c61bd8b1752890` |
<!--/HASHES-->

## Historique des versions

Voir [docs/VERSIONSHISTORIE.md](docs/VERSIONSHISTORIE.md) (allemand) et les [releases](https://github.com/Meine-smarte-Welt/fritzbox_ereignisse/releases).

## Licence

MIT, voir [LICENSE](LICENSE).
