# Privacy / Confidentialité

*Last updated: 7 December 2026. This document describes the software; it is not legal advice.*

## English

**Sillon has no server and no analytics.** The authors collect nothing: no account, no telemetry, no crash reports, no advertising identifier. Everything you add lives in a database on your own device.

When you use a feature, the app talks **directly from your device** to the service concerned, with the credentials *you* provided:

| Service | Why | What is sent |
|---|---|---|
| Discogs | import / sync collection and wantlist, prices | your personal token, release ids, your edits (condition, notes, rating) |
| Last.fm (optional) | listening history for suggestions | your Last.fm username and API key |
| Spotify (optional) | saved albums, top artists | OAuth (PKCE) tokens, your Client ID |
| iTunes Search, Deezer | 30-second previews | artist and album names |
| Apple Maps / OpenStreetMap (Overpass) / Google Places (optional) | record-store search | the search area (approximate location or the city you typed) |

Each service has its own privacy policy and terms; they apply to what you send them.

**Secrets** (Discogs token, Spotify tokens, Google and Last.fm keys) are stored in the system **Keychain**, never in the repository, never in logs. Don't share screenshots of Settings fields.

**Local data.** Your collection is stored in the app's SwiftData database. Use *Settings → Backup* to export it. Deleting the app deletes the database.

**Location** (optional) is read only while the store map is open and is not stored. **Notifications** (optional) are generated locally.

## Français

**Sillon n'a ni serveur ni mesure d'audience.** Les auteurs ne collectent rien : pas de compte, pas de télémétrie, pas de rapports de plantage, pas d'identifiant publicitaire. Tout ce que vous ajoutez reste dans une base sur votre appareil.

Quand vous utilisez une fonction, l'app dialogue **directement depuis votre appareil** avec le service concerné, avec les identifiants que *vous* avez fournis (voir le tableau ci-dessus). Chaque service a sa propre politique de confidentialité, qui s'applique à ce que vous lui envoyez.

Les **secrets** (jeton Discogs, jetons Spotify, clés Google et Last.fm) sont conservés dans le **Trousseau** du système, jamais dans le dépôt ni dans des journaux. Ne partagez pas de captures des champs de Réglages.

Les **données locales** sont dans la base SwiftData de l'app ; *Réglages → Sauvegarde* permet de les exporter. Supprimer l'app supprime la base. La **localisation** (facultative) n'est lue que carte ouverte et n'est pas conservée. Les **notifications** sont générées localement.
