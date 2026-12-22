# Aetherium Diagnostics

Mod de diagnostic Minecraft côté client, conçu pour fonctionner localement. Première cible : **Minecraft Java 1.20.1 + Fabric**.

> **État : alpha précoce / première implémentation.** Il s'agit d'une base fonctionnelle, pas encore du produit complet décrit dans la conception. La détection initiale des freezes et l'export local sont présents. L'attribution fiable des crashs, l'analyse approfondie des conflits Mixin, la comparaison des sessions et les portages vers les versions récentes restent à développer.

## Fonctionnalités actuelles
- Initialisation Fabric côté client uniquement.
- Touche **K** pour ouvrir l'écran de diagnostic.
- Historique circulaire en mémoire limité à 600 événements.
- Enregistrement périodique des battements du client, changements de dimension et changements d'écran.
- Watchdog indépendant qui détecte un tick client bloqué (5 secondes) et capture un thread dump JVM limité.
- Génération manuelle d'un rapport local.
- Rapports JSON et HTML autonome.
- Lecteur de rapports dans `viewer/index.html`, qui ouvre un JSON local sans l'envoyer sur Internet.
- Détection au prochain lancement d'un marqueur de session resté présent, indiquant une possible interruption anormale.

## Pas encore implémenté
- Attribution fiable d'un crash à un mod précis.
- Capture de tous les chemins de crash Minecraft. Certains crashs JVM/processus ne peuvent pas être interceptés par un mod client.
- Collecte automatique de `latest.log` (volontairement absente dans cette alpha pour préserver la confidentialité).
- Graphe détaillé des transformations Mixin.
- Interface de comparaison de sessions.
- Forge / NeoForge.
- Versions Minecraft autres que 1.20.1.
- Localisation française complète et interface finalisée.

## Prérequis
- Minecraft Java Edition 1.20.1
- Fabric Loader
- Fabric API 0.92.13+1.20.1
- Java 17

## Compilation
Le projet utilise Fabric Loom 1.6 et Gradle 8.8. Sur un ordinateur disposant d'une connexion Internet et de Java 17, exécuter `gradle build`. Le JAR est généré dans `build/libs/`.

Un workflow GitHub Actions est inclus. Après envoi du projet sur GitHub, le workflow compile le mod et publie le JAR comme artefact téléchargeable. Cela permet de développer depuis un Chromebook sans installer Java ni Gradle localement.

## Installation
Copier le JAR compilé dans le dossier `mods` de l'instance Minecraft. Fabric Loader et Fabric API pour Minecraft 1.20.1 doivent être installés.

## Données locales
Les rapports sont enregistrés dans `.minecraft/aetherium/reports/`. Chaque rapport contient `report.json` et `report.html`.

## Confidentialité
Aetherium n'envoie aucun rapport. Aucun compte ni télémétrie. Les rapports contiennent les propriétés système, les identifiants/versions des mods, l'historique des événements et, pour les freezes, les noms de threads et piles d'appels JVM. Vérifie le rapport avant de le partager : les traces et métadonnées peuvent révéler des informations locales.

## Licence
MIT. Voir `LICENSE`.
