# Version anglaise — Dream Tafsir by Houssen

> Référence pour les prochaines sessions. Dernière mise à jour : 03/12/2026.

## 1. Statut

- Décision validée : créer une version anglaise du site de services.
- Dossier retenu : `/en/` (et non `/eng/`).
- Squelette technique créé : `en/index.html` et `en/privacy.html`.
- **Traduction du corps terminée** pour les deux pages anglaises (première passe).
- **Version anglaise publiée** le 03/12/2026 : `noindex` retiré de `en/index.html`, sélecteur `FR | EN` ajouté sur la page française, `sitemap.xml` et `robots.txt` créés.
- **Relecture native par Houssen reste souhaitable** après publication ; la relecture religieuse des duas reste prioritaire.
- `noindex, nofollow` est conservé uniquement sur `en/privacy.html` (page interne).
- La page française d'origine n'a reçu que les ajouts de lancement (hreflang, canonical, sélecteur de langue).

## 2. Décisions validées

| Sujet | Décision |
|---|---|
| Dossier | `/en/` |
| Nom anglais de la chaîne | **Dream Tafsir by Houssen** |
| Lien YouTube | https://www.youtube.com/@DreamTafsirByHoussen |
| Nom officiel | **Houssen Mohsinaly** (orthographe de la pièce d'identité) |
| Devise | **Dollar américain (USD)** |
| Page Afrique | Abandonnée pour le moment |
| CSS / JS | Dupliqués dans chaque page, pas de fichier partagé |
| Relecture | Différée : Houssen relira quand le projet sera avancé |
| Pages au lancement | `index.html` + `privacy.html` (privée, `noindex`) |
| `tasbeeh.html` | Reporté, priorité basse |
| `index-prototype.html` | Ne pas traduire |

## 3. Arborescence

```text
/
├── index.html                 (FR, inchangé)
├── afrique.html               (FR, inchangé)
├── privacy.html               (FR, inchangé)
├── profil.jpg                 (partagé)
├── robots.txt                 (à créer au lancement)
├── sitemap.xml                (à créer au lancement)
└── en/
    ├── index.html             (traduit, en attente de relecture)
    └── privacy.html           (traduit, en attente de relecture)
```

## 4. État des pages anglaises

### `en/index.html`

Déjà fait :

- `<html lang="en">` ;
- `title` et `meta description` en anglais ;
- Open Graph anglais (`og:locale`, `og:url`, `og:image` absolue, `og:site_name`) ;
- `canonical` et `hreflang` fr / en / x-default ;
- `noindex, nofollow` temporaire ;
- sélecteur de langue `EN | FR` en haut à droite ;
- onglet Afrique retiré (page abandonnée pour le moment) ;
- image pointant vers `../profil.jpg` ;
- CSS et JS dupliqués à l'identique ;
- corps de page entièrement traduit (en-tête, 4 onglets, offres, diagnostic, 26 duas, formation, FAQ, paiement, pied de page) ;
- prix convertis en USD avec les mêmes montants numériques ;
- messages WhatsApp pré-remplis traduits et encodés ;
- liens de paiement remplacés par les versions anglaises (US/EN) ;
- `data-keywords`, `data-title`, `placeholder`, `title`, `alt`, modales, `alert()` et commentaires traduits.

Reste à faire :

- relecture native de l'anglais par Houssen (post-publication) ;
- relecture religieuse des traductions des duas (repartir de l'arabe si besoin) ;
- vérifier en ligne le sélecteur de langue et l'indexation.

### `en/privacy.html`

Déjà fait :

- `<html lang="en">` ;
- `title` et `meta description` en anglais ;
- `noindex, nofollow` ;
- corps traduit (objet, données, partage, jetons, cookies, révocation, contact) ;
- nom de marque adapté en « Dream Tafsir by Houssen ».

Reste à faire :

- relecture native ;
- confirmer si cette page reste la référence OAuth ou seulement une copie anglaise.

## 5. Orthographe et marque

- Toujours écrire **Houssen Mohsinaly**.
- Toujours écrire **Dream Tafsir by Houssen** pour la marque anglaise.
- Le nom français de la chaîne reste « Rêve en Islam ».
- Le lien YouTube anglais est `https://www.youtube.com/@DreamTafsirByHoussen`.

## 6. Règles de traduction

### À ne pas traduire

- le texte arabe ;
- les noms propres ;
- la structure des offres ;
- les références islamiques ;
- la photo.

### À adapter

- les prix : euros → dollars américains ;
- les dates : `12 août 2026` → `August 12, 2026` ;
- les liens de paiement : versions anglaises de Western Union, Remitly, TapTap Send ;
- les messages WhatsApp : texte anglais, correctement encodé dans l'URL ;
- les mots-clés de recherche : ajouter les synonymes anglais ;
- les unités et formats : `24–48h`, `€`, etc.

### Glossaire validé

| Français | Anglais |
|---|---|
| interprétation des rêves | dream interpretation |
| invocation | supplication / du'a |
| dhikr | dhikr (remembrance of Allah) |
| Sihr | sihr (sorcery) |
| mauvais œil | evil eye ('ayn) |
| roqya | ruqya |
| Rizq | rizq (provision) |
| Barakat | barakah (blessing) |
| diagnostic spirituel | spiritual assessment |
| Trésors Spirituels | Spiritual Treasures |
| Formation | Training / Course |
| Rêve Unique | Single Dream |
| Pack 3 Rêves | 3-Dream Pack |
| Pack 5 Rêves | 5-Dream Pack |
| Offre Fidélité | Loyalty Offer |
| Budget limité | Limited budget |

### Ton

- chaleureux, direct, respectueux ;
- pas de langage de voyance ni de sensationnalisme ;
- insister sur l'authenticité islamique et l'autonomie du croyant ;
- anglais naturel, pas de traduction littérale du français.

### Prudence religieuse

Les 26 traductions de duas ne doivent pas être faites à partir du français. Repartir du texte arabe et utiliser une traduction anglaise reconnue, ou faire relire par une personne qualifiée. C'est le point le plus sensible du projet.

## 7. Grille tarifaire USD — VALIDÉE (1:1)

La devise est le dollar américain. Décision : **conserver les mêmes montants numériques que la page française**, en remplaçant simplement `€` par `$`. Pas de conversion au taux du jour.

| Offre FR | Prix FR | Prix USD |
|---|---:|---:|
| Rêve Unique | 8 € | **$8** |
| Pack 3 Rêves | 18 € | **$18** |
| Pack 5 Rêves | 30 € | **$30** |
| Pack 4 Rêves fidélité | 20 € | **$20** |
| Diagnostic complet | 55 € | **$55** |
| Diagnostic + suivi 14 jours | 85 € | **$85** |
| Formation Niveau 1 | 67 € | **$67** |
| Formation Niveau 2 | 67 € | **$67** |
| Pack Formation 1 + 2 | 119 € | **$119** |
| Formation Niveau 3 | 67 € | **$67** |

Les mentions dérivées suivent la même règle : « 5 € par rêve » → « $5 per dream », « économisez 6 € » → « save $6 », options de soutien +5/+10/+20 € → +$5/+$10/+$20.

## 8. Plan de travail

### Phase 0 — Décisions et glossaire

- [x] Dossier `/en/`
- [x] Nom de marque
- [x] Devise USD
- [x] Abandon de la page Afrique
- [x] Duplication CSS/JS
- [x] Orthographe du nom
- [x] Grille tarifaire USD exacte (1:1 avec les montants FR)
- [ ] Relecture religieuse des duas

### Phase 1 — Squelette technique

- [x] Créer `en/index.html`
- [x] Créer `en/privacy.html`
- [x] `lang="en"`
- [x] Métadonnées anglaises
- [x] `hreflang` et `canonical`
- [x] Sélecteur de langue
- [x] Chemin `../profil.jpg`
- [x] `noindex` temporaire
- [x] Traduire le corps des pages

### Phase 2 — Traduction éditoriale

- [x] En-tête, bio, badges
- [x] Onglets et contenus
- [x] Offres et prix USD
- [x] Diagnostic
- [x] 26 cartes d'invocations (première passe)
- [x] Formation
- [x] Témoignages et FAQ
- [x] Modales, `alert()`, `title`, `alt`
- [x] Messages WhatsApp
- [x] `data-keywords`
- [x] Page confidentialité

### Phase 3 — Adaptation fonctionnelle

- [x] Liens de paiement anglais
- [x] Vérifier les liens WhatsApp (texte décodé et ASCII)
- [ ] Vérifier les ancres internes
- [ ] Vérifier la recherche et le menu des 26 duas
- [ ] Vérifier le compteur de dhikr

### Phase 4 — SEO et lancement

- [x] Créer `sitemap.xml`
- [x] Créer `robots.txt`
- [x] Vérifier `hreflang` et `canonical` (FR + EN)
- [x] Retirer `noindex` de `en/index.html`
- [x] Ajouter le sélecteur `FR | EN` sur la page française
- [x] Déployer sur `main`
- [ ] Déclarer le site dans Google Search Console
- [ ] Ajouter le lien dans la chaîne YouTube anglaise

## 9. Checklist de contrôle avant lancement

- [x] Aucun texte français visible dans `/en/` (audit automatique).
- [x] Tous les prix sont en USD et cohérents (1:1 avec les montants FR).
- [x] Les liens de paiement ouvrent des pages anglaises.
- [x] Les messages WhatsApp sont en anglais et encodés.
- [ ] Relecture native de l'anglais (post-publication).
- [ ] Relecture religieuse des duas.
- [x] Les 4 onglets fonctionnent.
- [x] La recherche anglaise filtre correctement (`marriage` → mariage, harmonie).
- [x] Le menu des 26 duas fonctionne.
- [x] Le compteur de dhikr et sa modale fonctionnent.
- [ ] Le sélecteur de langue fonctionne dans les deux sens (à revérifier en ligne).
- [x] `hreflang` et `canonical` sont valides.
- [x] `noindex` a été retiré de `en/index.html`.
- [x] `en/privacy.html` reste `noindex`.
- [x] Test mobile 360 px et 390 px (aucun débordement horizontal).
- [ ] Test desktop.
- [ ] Aucun lien cassé.

## 10. Points de vigilance

- **Les duas sont une première passe** : ne pas considérer la traduction comme définitive sans relecture religieuse.
- **Page interne** : `en/privacy.html` reste `noindex` et exclue du sitemap.
- **Pas de redirection automatique** selon la langue du navigateur.
- **La page Afrique est abandonnée en anglais** : ne pas créer `en/africa.html` pour l'instant.
- **Le copyright** de la page FR affiche 2025 ; la version EN affiche 2026, à harmoniser.
- **La mention tarifaire** « À partir du 12 août 2026 » est déjà dépassée ; à reformuler.
- **Les liens de paiement** doivent rester sur les locales US/EN, pas `/fr/fr/`.

## 11. Commandes utiles

Prévisualisation locale depuis la racine du dépôt :

```bash
python3 -m http.server 8000
```

Puis ouvrir :

- FR : http://localhost:8000/
- EN : http://localhost:8000/en/

Les deux pages anglaises sont accessibles ; seule `en/privacy.html` reste en `noindex`.

## 12. Prochaine étape recommandée

1. Relire `en/index.html` et `en/privacy.html` (anglais naturel, ton, exactitude).
2. Faire relire les traductions des duas par une personne qualifiée.
3. Vérifier en ligne les 4 onglets, la recherche, le menu des 26 duas, le compteur et le sélecteur FR/EN.
4. Déclarer le site dans Google Search Console et soumettre `sitemap.xml`.
5. Ajouter le lien du site dans la chaîne YouTube anglaise.

## 13. Notes de la première passe de traduction

Choix assumés :

- « Diagnostic » → **Assessment** (onglet et service), pour éviter le côté médical.
- « Invocations » → **Supplications** (onglet), « dua » conservé dans les titres.
- « Trésors Spirituels » → **Spiritual Treasures**.
- « Rêve Unique » → **Single Dream** ; packs → **3-Dream Pack**, **5-Dream Pack**, **4-Dream Pack**.
- « Tarif fidélité / tarifs préservés » → **Loyalty Offer / Existing Rates**.
- Les montants sont identiques au FR, avec `$` au lieu de `€` (voir section 7).
- Les liens TapTap Send pointent vers la page d'accueil (`taptapsend.com`), faute de page pays EN stable ; Western Union et Remitly utilisent les locales US/EN.

Points à faire relire en priorité :

1. **Dua 15 (mariage)** : le texte arabe fourni demande une « épouse » (`زَوْجَةً طَيِّبَةً`), ce qui ne correspond pas au verset 3:38 (`ذُرِّيَّةً طَيِّبَةً`, une descendance). La traduction anglaise suit le texte arabe affiché ; à corriger côté arabe ou côté français d'abord.
2. **Dua 18 (harmonie conjugale)** : l'arabe affiché omet `وَذُرِّيَّاتِنَا` (« et nos descendants ») par rapport au verset 25:74. La traduction suit le texte affiché ; à harmoniser.
3. **Compteur de dhikr** : la clé `localStorage` reste `global_counter`, donc le compteur est partagé entre les pages FR et EN du même domaine. À décider : partage voulu ou clé `global_counter_en`.
4. **Copyright** : la page EN affiche 2026, la page FR affiche encore 2025 ; à harmoniser au lancement.
5. **Mention tarifaire** : « From August 12, 2026 » est déjà une date passée ; à reformuler ou retirer avant publication.
6. **Deux patches religieux** : les traductions des duas restent une première passe, à valider par une personne qualifiée.
