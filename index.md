---
title: Capture Page — Règles de confidentialité
lang: fr
---

# Capture Page — Règles de confidentialité

Dernière mise à jour : 20 décembre 2026

**Capture Page ne collecte, ne transmet et ne vend aucune donnée.** L'extension n'envoie aucune
requête réseau, ne contient aucun traceur et ne demande aucun compte.

## Ce qui est enregistré, et où

- Vos captures (images, vignette, adresse et titre de la page, date, annotations) sont stockées
  dans le navigateur (IndexedDB), sur votre appareil uniquement. Seules les 30 dernières sont
  conservées.
- Vos réglages (pré-défilement, résolution, format d'export, dernières couleurs…) sont enregistrés
  avec `chrome.storage.sync` : si la synchronisation de Chrome est activée, Chrome les copie sur vos
  autres appareils. Aucune capture n'y figure.

## Ce que l'extension ne fait jamais

- Envoyer vos captures, vos annotations ou l'adresse des pages visitées à un serveur, quel qu'il soit.
- Mesurer votre utilisation, afficher de la publicité ou partager des données avec des tiers.
- Charger du code à distance : tout le code est inclus dans l'extension.

## Pourquoi ces permissions

| Permission | Utilisation |
| --- | --- |
| `activeTab` | Accéder à l'onglet affiché, uniquement quand vous lancez une capture. |
| `debugger` | Capturer toute la hauteur de la page, y compris la partie hors écran. Chrome affiche alors un bandeau ; il disparaît à la fin de la capture. |
| `scripting` | Préparer la page (chargement des images différées) et afficher la sélection de zone ou d'élément. |
| `storage`, `unlimitedStorage` | Enregistrer vos réglages et vos captures sur votre appareil, sans limite de taille. |
| `downloads` | Enregistrer les fichiers PNG, JPG ou PDF que vous exportez. |
| `clipboardWrite` | Copier l'image dans le presse-papiers quand vous cliquez sur « Copier ». |
| `contextMenus` | Proposer les modes de capture dans le menu du clic droit. |

## Supprimer vos données

Dans « Mes captures », supprimez une capture ou toutes à la fois. Désinstaller l'extension efface
toutes ses données.

---

# Capture Page — Privacy policy (English)

**Capture Page does not collect, send or sell any data.** The extension makes no network requests,
contains no trackers and requires no account. Captures (images, thumbnail, page address and title,
date, annotations) are stored in the browser (IndexedDB) on your device only; the last 30 are kept.
Settings are saved with `chrome.storage.sync`, which Chrome may sync to your other devices; no
capture is included. To delete your data, use “Delete all” in “My captures”, or uninstall the
extension.
