# Jellyfin sur NAS UGREEN (UGOS Pro) — stack Docker

[English](README.md)

Un stack Docker prêt à coller pour **Jellyfin** sur les NAS UGREEN DXP sous UGOS Pro, avec le **transcodage
matériel Intel Quick Sync** et le **transcodage en RAM**, et l'explication de chaque réglage.

Testé sur un DXP6800 Pro (Intel Core i5-1235U, 8 Go de RAM, RAID 5 + cache SSD NVMe), avec Portainer et
l'application Docker d'UGOS.

> Projet non officiel, sans lien avec UGREEN ni Jellyfin.

## Installation

1. Créer les dossiers, par ex. `/volume1/docker/jellyfin/config` et `/volume1/docker/jellyfin/cache`.
2. En SSH, relever :
   - vos identifiants : `id` → par ex. `uid=1000(vous) gid=10(...)` ;
   - les groupes de la puce graphique : `ls -ln /dev/dri` → 4e colonne de `card0` et `renderD128`
     (44 et 105 sur UGOS).
3. Copier [`docker-compose.yml`](docker-compose.yml) et adapter les lignes marquées `ADAPT` (identifiants,
   groupes de la puce graphique, fuseau horaire, dossiers).
4. Déployer :
   - **Portainer** : Stacks → Add stack → coller → Deploy the stack ;
   - **Application Docker d'UGOS** : Projet → Créer → coller → Déployer.
5. Ouvrir `http://IP-DU-NAS:8096` et suivre l'assistant de configuration.
6. Dans **Tableau de bord → Lecture → Transcodage** :
   - *Accélération matérielle* : **Intel QuickSync (QSV)**, périphérique `/dev/dri/renderD128` ;
   - *Activer le décodage matériel pour* : cocher H264, HEVC, MPEG2, VC1, VP8, VP9, HEVC 10bit, VP9 10bit
     (et AV1 sur les Intel de 11e génération ou plus récents) ;
   - *Activer l'encodage matériel* : activé ;
   - *Activer le mappage tonal* : activé si vous lisez des vidéos HDR sur des écrans SDR ;
   - *Chemin de transcodage* : `/transcode` ;
   - *Limiter le transcodage* et *Supprimer les segments* : activés (voir plus bas).

## Pourquoi ces réglages

### Le transcodage en RAM (`tmpfs`)
```yaml
tmpfs:
  - /transcode:size=2g,mode=1777
```
Quand Jellyfin transcode, il écrit en continu des morceaux de vidéo. Par défaut, ils vont dans le dossier de
cache, donc sur le volume du NAS :
- avec un **cache SSD**, ils usent les SSD et remplissent le cache de données jetables, recopiées ensuite pour
  rien vers les disques durs ;
- sans cache, ils font travailler les **disques durs** (bruit, pas de mise en veille).

Un `tmpfs` est un dossier en RAM : plus rapide, sans usure, sans activité disque, et vidé à chaque redémarrage.

- **`size`** est une limite, pas une réservation : la RAM n'est utilisée que pendant un transcodage. Si le
  dossier est plein, la lecture s'arrête, donc gardez de la marge : **2g avec 8 Go de RAM**, **3g maximum avec
  16 Go ou plus**. Si Plex et Jellyfin tournent tous les deux avec 8 Go, gardez 2g chacun.
- **`mode=1777` est indispensable.** Docker crée le tmpfs en propriété de `root` avec les droits 755.
  Jellyfin tourne avec votre utilisateur (`user: 1000:10`) : il ne peut pas y écrire, toute lecture qui
  demande un transcodage échoue, et le conteneur peut même s'arrêter. 1777 veut dire « tout le monde peut
  écrire, chacun ne peut effacer que ses fichiers » (comme `/tmp`).
- **Limiter le transcodage** fait transcoder Jellyfin seulement un peu en avance sur ce qui est regardé, et
  **Supprimer les segments** efface ceux déjà lus. Ensemble, ils gardent le dossier petit, ce qui compte
  quand il est en RAM.
- Il faut ensuite dire à Jellyfin de l'utiliser : *Chemin de transcodage* = `/transcode`.

### Le transcodage matériel (`/dev/dri` + `group_add`)
```yaml
devices:
  - /dev/dri:/dev/dri
group_add:
  - "44"
  - "105"
```
Les DXP ont un processeur Intel avec une puce graphique intégrée (Quick Sync). Donner `/dev/dri` à Jellyfin
lui permet de décoder et d'encoder la vidéo avec cette puce : un transcodage 4K HEVC prend quelques % de
processeur au lieu de le saturer.

L'image officielle ne règle pas les droits toute seule : Jellyfin tourne avec votre utilisateur, qui n'a pas
le droit d'utiliser la puce graphique. `group_add` ajoute les groupes propriétaires de `/dev/dri/card0`
(`video`) et `/dev/dri/renderD128` (`render`). Les numéros peuvent changer d'un système à l'autre :
vérifiez-les avec `ls -ln /dev/dri`. S'ils sont faux, Jellyfin revient au processeur, ou la lecture échoue
avec une erreur FFmpeg.

### `user: "1000:10"`
L'image officielle de Jellyfin n'a pas de variables `PUID`/`PGID` : `user:` la fait tourner directement avec
vos identifiants, pour que les fichiers créés vous appartiennent et qu'elle puisse lire vos dossiers partagés.
Sur UGOS, le premier utilisateur est en général `1000` et le groupe `10` : vérifiez avec `id`. Gardez les
guillemets : sans eux, YAML peut lire `1000:10` comme un nombre.

### `network_mode: host`
La découverte automatique par les applications et le DLNA passent par des diffusions sur le réseau local, qui
ne fonctionnent qu'avec le réseau de l'hôte. L'interface web répond sur le port 8096 sans redirection de port.

### En option : les métadonnées sur un autre partage
Affiches, fonds d'écran et photos d'acteurs peuvent atteindre des dizaines de Go. Le volume `/metadata` en
commentaire les sort de `/config` (réglez ensuite *Tableau de bord → Général → Chemin des métadonnées* =
`/metadata`), par exemple pour garder petites les sauvegardes de `/volume1/docker`.

### En option : pas de mises à jour automatiques
Si vous utilisez Watchtower, l'étiquette en commentaire exclut Jellyfin des mises à jour automatiques. Une
version majeure de Jellyfin migre la base de données et peut casser des extensions : mettez à jour à la main
après avoir lu les notes de version, et sauvegardez `/config` avant.

## Bon à savoir : les tâches de nuit de Jellyfin et les disques qui grattent

Certaines tâches planifiées de Jellyfin lisent les vidéos en entier : *Extraire les images des chapitres*,
*Générer les images trickplay*, *Analyser la médiathèque*… Par défaut, plusieurs tournent la nuit. Juste après
l'ajout ou la migration d'une grosse bibliothèque, ce sont des heures de disques qui grattent et de
ventilateurs qui tournent.

Si ça vous gêne : **Tableau de bord → Tâches planifiées**, déplacez leurs déclencheurs en journée, ou
désactivez les images de chapitres et le trickplay dans les réglages de chaque bibliothèque si vous ne vous en
servez pas.

Si les disques de votre NAS grattent toutes les quelques secondes à cause du cache SSD, voir
[ugos-bcache-monitor](https://github.com/werewolf004/ugos-bcache-monitor).

## Sécurité
Gardez Jellyfin, UGOS et Portainer sur votre réseau local. Pour l'accès à distance, passez par un VPN
(WireGuard, Tailscale…) ou un proxy inverse en HTTPS, jamais par une simple redirection du port 8096.

## Licence
MIT — voir [LICENSE](LICENSE).
