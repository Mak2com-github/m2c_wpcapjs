# 🧩 CapJS Integration Plugin for WordPress

**CapJS Integration** est un plugin WordPress développé par [Mak2com](https://mak2com.fr) pour intégrer le captcha open-source [CapJS](https://capjs.js.org) sur les sites WordPress sans dépendance à Google reCAPTCHA.

---

## 🚀 Fonctionnalités

- Intégration **native** du widget CapJS sur les formulaires WordPress
- **Support Ninja Forms** avec champ personnalisé glisser-déposer
- **Support Contact Form 7** avec validation automatique
- **Support WooCommerce** pour protéger les formulaires d'inscription, connexion, checkout et avis produits
- Page d'administration pour configurer les clés CapJS (`site key` et `secret key`)
- Validation serveur du `cap-token` via votre instance CapJS self-hosted
- Code léger, sans tracking, 100 % open-source
- Compatible avec les formulaires AJAX
- Libellés du widget traduisibles avec WPML, sans dépendance obligatoire à WPML
- Scripts chargés uniquement lorsqu'une intégration prépare ou affiche un champ CapJS

## Licence et mises à jour automatiques (2.0.0)

L'extension est fournie **sous licence mak2com**, comme M2C Boost SEO et M2C Cookies Banner. La clé se génère sur **licences.mak2com.fr** (fiche du client, « Émettre une licence », produit « M2C CapJS ») et se saisit dans **Réglages → CapJS → Licence**, ou dans `wp-config.php` : `define( 'M2CCJ_LICENSE_KEY', 'M2CCJ-…' );`.

| Situation | Captcha | Mises à jour |
|---|---|---|
| Licence valide | actif | oui |
| Développement ou recette (`.local`, `.test`, `dev.`, `staging.`, `preprod.`, `recette.`, `test.`, `demo.`, adresses IP) | actif sans clé | avec une clé |
| Site déjà configuré avant la 2.0.0, sans clé encore saisie : **délai de reprise de 30 jours** | actif jusqu'à la fin du délai | non |
| **Licence terminée** (expirée, suspendue, révoquée, d'un autre domaine, clé retirée), délai de reprise écoulé sans clé, nouveau site en production sans clé, clé illisible | **désactivé** : aucun captcha affiché ni vérifié ; les formulaires restent utilisables sans captcha ; avertissement dans l'administration | non |

- **Règle de CapJS** : le captcha ne fonctionne qu'avec une licence valide. Quand la licence prend fin, il est **désactivé** (les formulaires du site restent utilisables, simplement sans captcha) ; une licence renouvelée ou réactivée le rétablit aussitôt. Une panne du serveur de licences ne change jamais l'état.
- **Vérification** : la signature Ed25519 de la clé est contrôlée hors ligne ; le serveur confirme (révocation, suspension) au plus une fois par semaine (une fois par jour si la licence pose problème), par une tâche planifiée, **jamais pendant l'affichage d'une page**. À l'expiration inscrite dans la clé, le captcha se désactive sans attendre le serveur.
- **Ce qui est transmis** à `licences.mak2com.fr` : clé de licence, adresse du site (hôte), versions de l'extension, de WordPress et de PHP. Jamais de réglage ni de clé CapJS.
- **Mises à jour** : proposées dans **Extensions** et **Tableau de bord → Mises à jour** de WordPress (le bouton d'activation automatique de WordPress fonctionne). `define( 'M2C_CAPJS_DISABLE_UPDATES', true );` coupe tout appel de mise à jour.
- **Dossier d'installation** : l'archive contient `m2c_wpcapjs/` ; il est renommé à la volée comme le dossier réellement installé (ex. `m2c_wpcapjs-main`).
- **Remplacement de la 1.x par la 2.0.0** : remplacer le dossier ou téléverser le zip, puis saisir la clé **dans les 30 jours** : les réglages (serveur, clés, WooCommerce, WPML) sont conservés et le captcha continue de fonctionner pendant ce délai ; passé ce délai sans clé, il est désactivé.

### Publier une version

1. Mettre à jour `Version:` dans `m2c-wpcapjs.php`, `M2C_CAPJS_VERSION` (même fichier), `Stable tag` et le journal de `readme.txt` (un test le vérifie ; M2C Licences refuse une archive dont les numéros diffèrent).
2. **Clé publique** : `includes/license.php`, fonction `m2c_capjs_license_public_key()`, doit contenir la clé publique du produit (fiche du produit sur licences.mak2com.fr). L'action GitHub refuse de publier tant que la valeur d'attente `REMPLACER_PAR…` est présente.
3. Fusionner, puis publier une **release GitHub** dont le tag est `v` suivi de la version (`v2.0.0`). L'action `.github/workflows/publier-licences.yml` construit le zip (dossier `m2c_wpcapjs/`, fichiers de développement exclus par `.gitattributes`) et l'envoie à M2C Licences, qui le propose aux sites sous licence valide.
4. Prérequis : produit « M2C CapJS » créé sur M2C Licences (identifiant `m2c_wpcapjs`, préfixes `M2CCJ-` et `CJ`, **case « Extension sans licence » décochée**, paire de clés générée) et secret `M2C_LICENCES_TOKEN` du dépôt = jeton de publication de ce produit.

### Tests

```powershell
php -d extension=sodium tests/regression.php
php -d extension=sodium tests/wordpress-assets.php D:/Dev/ecovance
```

---

## Formulaires codés en dur (2.1.0)

Pour un formulaire qui n'est ni Ninja Forms, ni Contact Form 7, ni WooCommerce (modèle du thème, bloc HTML, constructeur de pages), deux éléments, avec la même configuration que les autres intégrations (Réglages → CapJS : serveur, clé du site, clé secrète) :

1. **Afficher le widget** dans le `<form>` : shortcode `[capjs_widget]` (ou `[capjs_widget id="mon-widget"]`), ou en PHP `echo m2c_capjs_render_widget();`. Le widget ajoute lui-même un champ caché `cap-token` au formulaire quand la vérification est terminée. Les scripts se chargent en pied de page, uniquement sur les pages qui affichent le widget ; les libellés viennent de WPML comme ailleurs.
2. **Vérifier le jeton dans le traitement du formulaire**, avant toute action (le nonce du formulaire reste à votre charge) :

   ```php
   if ( ! m2c_capjs_verify_request() ) {
       // Afficher « Veuillez valider le captcha. » et s'arrêter.
   }
   ```

   `m2c_capjs_verify_request( 'autre-champ' )` lit un autre nom de champ ; `m2c_capjs_verify_token( $jeton )` vérifie un jeton déjà récupéré (formulaire envoyé en AJAX). Un jeton est à usage unique : ne le vérifier qu'une fois.

**Règle de CapJS** : sans configuration ou sans licence valide, le captcha est désactivé, donc le widget n'est pas affiché **et** `m2c_capjs_verify_request()` renvoie `true` : le formulaire reste utilisable sans captcha. Une erreur du serveur CapJS ou une réponse illisible refuse le jeton (comme pour les autres intégrations). Le shortcode ne traite pas le formulaire : sans l'appel de l'étape 2, le captcha n'a aucun effet.

---

## Version 1.4.2 — adaptations intégrées

Les adaptations développées pour EcoVance font désormais partie du code du plugin : langue du widget, traductions des trois libellés et chargement conditionnel pour Contact Form 7, Ninja Forms et WooCommerce. La bordure de case contrastée est également incluse. Version préparée localement, sans publication automatique.

Dans **WPML → Traduction des chaînes**, utiliser le contexte `capjs-integration` et les noms existants `widget_human_label`, `verification_complete`, `verification_failed`, et depuis la 2.0.2 `credits_label` (nom accessible du lien « Cap » du widget, qui s'ouvre dans une nouvelle fenêtre : à traduire avec la mention de la nouvelle fenêtre, en gardant le mot « Cap »). Ces identifiants sont conservés pour réutiliser les traductions déjà enregistrées. Un rechargement de l'administration suffit à enregistrer les chaînes. Sans WPML, les textes français historiques sont conservés et la langue technique du composant vient de la locale WordPress.

Les scripts sont demandés au rendu du tag `[capjs]`, à la préparation du champ Ninja Forms ou au rendu d'un formulaire WooCommerce dont la protection est activée. Ils restent en pied de page avec leurs dépendances déclarées ; plusieurs widgets partagent les mêmes scripts. Une page sans champ protégé ne charge aucun script CapJS. Le petit style de contraste inline peut rester présent si une intégration est active et configurée ; il n'ajoute aucune requête CSS.

Les réglages existants, la validation serveur et les réinitialisations des tokens sont conservés. Le traducteur de secours ignore une traduction identique à son texte source pour éviter une boucle de mutations.

### Contrôles locaux

```powershell
php tests/regression.php
node --test tests/translation.test.cjs
php tests/wordpress-assets.php D:/Dev/ecovance
```

Le dernier argument désigne une copie locale de WordPress. Ce test utilise les vraies classes `WP_Scripts` sans charger `wp-config.php` ni démarrer WordPress. Les autres API, les traductions WPML et les réponses captcha sont simulées ; aucun accès à une base, envoi de formulaire ou appel réseau n'est effectué. Une recette sur le site cible avec ses extensions et son cache reste nécessaire avant diffusion.

---

## ⚙️ Installation

### 1️⃣ Pré-requis

- WordPress ≥ 6.0
- PHP ≥ 8.0
- Une instance **CapJS** accessible (ex. `https://capjs.domaine.com`)
- Votre instance CapJS doit être fonctionnelle avant l'installation du plugin

### 2️⃣ Installation du plugin

1. Téléversez ou clonez le plugin dans le dossier :
   ```bash
   /wp-content/plugins/m2c_wpcapjs
   ```

2. Activez le plugin depuis l'interface d'administration WordPress

3. Allez dans **Réglages → CapJS Integration**

4. Configurez vos paramètres :
   - **URL du serveur CapJS** : L'URL de votre instance CapJS (ex. `https://capjs.domaine.com`)
   - **Site Key** : Votre clé publique CapJS
   - **Secret Key** : Votre clé secrète CapJS

---

## Données personnelles et RGPD

**Ce que fait l'extension** : elle n'enregistre aucune donnée de visiteur sur le site. Elle affiche le widget, transmet le jeton à l'instance Cap (`POST {serveur}/{clé}/siteverify`) et accepte ou refuse la soumission.

**Ce que fait l'instance Cap** (capd, hébergée par l'agence ou le client) : depuis capd **4.0.21**, la vérification d'un jeton enregistre l'**adresse IP, la localisation et le réseau du visiteur** (et non plus ceux du serveur du site). Depuis capd **4.0.20**, les événements sont **conservés sans limite de durée par défaut** ; seules les IP de plus de 60 jours sont raccourcies (/24 en IPv4, /48 en IPv6). Ces données sont des données personnelles : l'agence ou le client est responsable de leur durée de conservation et de leur information.

### Réglages de l'instance avant toute montée en 4.x

À faire dans le tableau de bord de l'instance (ou par variable d'environnement), puis à contrôler après chaque mise à jour de capd :

| Sujet | Réglage capd | Valeur conseillée |
|---|---|---|
| Durée de conservation des événements | Paramètres > Analytique (`analytics.retentionDays`) | courte, par exemple **30 jours** (0 à 3650 ; ne pas laisser « sans limite ») |
| Anonymisation des IP | `analytics.anonymizeDays` et `analytics.ipMode` | `truncate` (IP tronquée) ou `none` ; anonymiser tôt |
| Journal des défis | `analytics.logChallenges` | désactivé si inutile |
| Stockage des événements | variable `ANALYTICS` | `off` si les statistiques ne servent pas |
| Télémétrie sortante (vérification quotidienne, « statistiques d'usage anonymes » envoyées à `updates.trycap.dev`, depuis 4.0.19) | variable `CAP_UPDATE_CHECK=false`, ou Paramètres > mises à jour (`updateCheck.enabled`) | **coupée** ; la variable verrouille le réglage |
| Serveur MCP `/mcp` (OAuth, depuis 4.0.19) | pas d'interrupteur documenté : il exige une connexion | ne créer aucune clé d'API ni application connectée ; au besoin, bloquer `/mcp` au niveau du serveur web (nginx / Plesk) |

Contrôles après réglage : une vérification de jeton de test, puis l'onglet Événements (IP tronquée ou absente) ; la sortie du conteneur ne doit plus citer « Checking trycap.dev ».

### Texte d'information à reprendre (politique de confidentialité du site)

> Nos formulaires sont protégés par un captcha auto-hébergé (Cap), sans service tiers. Lorsque vous validez le captcha, votre adresse IP, votre localisation approximative et votre réseau de connexion sont traités par notre serveur pour détecter les envois automatisés (intérêt légitime : sécurité des formulaires). Ces données sont conservées au maximum **[durée réglée, ex. 30 jours]**, avec adresse IP tronquée **[le cas échéant]**, et ne sont ni vendues ni transmises à des tiers. Vous pouvez exercer vos droits d'accès, de rectification et d'effacement auprès de **[contact du responsable]**.

Adapter les passages entre crochets à la configuration réelle de l'instance ; le texte doit refléter la durée effectivement réglée.

---

## 🎯 Utilisation

### Avec Ninja Forms

#### Ajouter le captcha à un formulaire

1. Ouvrez le **constructeur de formulaire Ninja Forms**
2. Dans la liste des champs, cherchez **"CapJS Captcha"** (section "Divers")
3. **Glissez-déposez** le champ où vous voulez qu'il apparaisse dans votre formulaire
4. Configurez les options du champ :
   - **Label** : Texte affiché au-dessus du captcha
   - **Thème** : Clair ou Sombre
5. Enregistrez le formulaire

#### Fonctionnement

- Le captcha s'affiche automatiquement à l'endroit où vous avez placé le champ
- La soumission du formulaire est **bloquée** tant que l'utilisateur n'a pas validé le captcha
- Le token est automatiquement envoyé avec les données du formulaire
- La validation côté serveur se fait automatiquement

---

### Avec Contact Form 7

#### Ajouter le captcha à un formulaire

1. Ouvrez le **formulaire Contact Form 7** que vous souhaitez protéger
2. Dans l'éditeur de formulaire, ajoutez le shortcode :
   ```
   [capjs]
   ```
3. Placez-le où vous voulez qu'il apparaisse (généralement avant le bouton de soumission)
4. Enregistrez le formulaire

#### Options du shortcode

Le shortcode `[capjs]` supporte une option de thème :

- `[capjs]` - Thème clair (par défaut)
- `[capjs dark]` - Thème sombre

#### Fonctionnement

- Le captcha s'affiche automatiquement à l'emplacement du shortcode
- La soumission du formulaire est **bloquée** tant que l'utilisateur n'a pas validé le captcha
- Le token est automatiquement envoyé avec les données du formulaire
- La validation côté serveur se fait automatiquement
- En cas d'échec, un message d'erreur s'affiche : *"La validation du captcha a échoué. Veuillez réessayer."*

---

### Avec WooCommerce

#### Formulaires protégés

Lorsque WooCommerce est installé et activé, CapJS peut protéger les formulaires suivants :

1. **Formulaire d'inscription** (`/my-account/register`) - **Activé par défaut**
2. **Formulaire de connexion** (`/my-account/login`) - **Activé par défaut**
3. **Formulaire de paiement/checkout** (`/checkout`) - **Désactivé par défaut**
4. **Formulaire d'avis produit** (sur les pages produits) - **Désactivé par défaut**

#### Configuration WooCommerce

Depuis la version **1.4.0**, vous pouvez activer/désactiver sélectivement la protection sur chaque formulaire WooCommerce.

Allez dans **Réglages → CapJS** et configurez la section **"Protection WooCommerce"** :

- ✅ **Formulaire de connexion** : Recommandé pour la sécurité des comptes utilisateurs
- ✅ **Formulaire d'inscription** : Recommandé pour prévenir le spam et les inscriptions frauduleuses
- ⚠️ **Formulaire de paiement (checkout)** : Désactivé par défaut pour éviter les problèmes de compatibilité avec les checkouts multi-étapes
- ℹ️ **Avis produits** : Protection optionnelle contre les faux avis

#### ⚠️ Compatibilité checkout multi-étapes

Si vous utilisez un plugin de checkout multi-étapes (ex: WooCommerce Multistep Checkout, Checkout Manager, etc.), il est **fortement recommandé** de **désactiver la protection sur le checkout**.

**Pourquoi ?**
Le widget CapJS peut ne pas persister entre les différentes étapes du checkout, ce qui empêche la validation finale de la commande.

**Solution :**
1. Allez dans **Réglages → CapJS**
2. Dans la section **Protection WooCommerce**, décochez **"Formulaire de paiement (checkout)"**
3. Enregistrez les modifications

Les formulaires de connexion et d'inscription resteront protégés, assurant la sécurité sans impacter le tunnel de paiement

#### Fonctionnement

- Le captcha s'affiche automatiquement avant le bouton de soumission
- La soumission du formulaire est **bloquée** tant que l'utilisateur n'a pas validé le captcha
- Le token est automatiquement envoyé avec les données du formulaire
- La validation côté serveur se fait automatiquement
- Compatible avec les mises à jour AJAX de WooCommerce (checkout dynamique)

#### Personnalisation

Pour personnaliser l'apparence du widget dans WooCommerce, ajoutez du CSS ciblant `.capjs-woocommerce` :

```css
.capjs-woocommerce cap-widget {
    margin: 20px 0;
    padding: 15px;
    background: #f9f9f9;
    border: 1px solid #ddd;
    border-radius: 4px;
}
```

#### Test et validation

Pour tester l'intégration WooCommerce :

1. **Formulaire d'inscription** :
   - Aller sur `/my-account/` (déconnecté)
   - Vérifier que le widget s'affiche dans le formulaire d'inscription
   - Tenter de s'inscrire sans valider → Doit échouer avec message d'erreur
   - Valider le captcha et s'inscrire → Doit réussir

2. **Formulaire de connexion** :
   - Se déconnecter et aller sur `/my-account/`
   - Vérifier que le widget s'affiche
   - Tester la validation

3. **Formulaire de checkout** :
   - Ajouter un produit au panier et aller sur `/checkout/`
   - Vérifier que le widget s'affiche
   - Tester avec et sans validation du captcha
   - Vérifier la compatibilité avec les mises à jour AJAX

4. **Formulaire d'avis produit** :
   - Cocher **Avis produits** dans **Réglages → CapJS**, puis aller sur une page produit, déconnecté puis connecté
   - Vérifier que le widget s'affiche juste avant le bouton d'envoi du formulaire d'avis (et pas sur un article)
   - Envoyer un avis sans valider → Doit échouer (erreur 403)
   - Valider le captcha et envoyer → Doit réussir
   - Répondre à un avis depuis **Produits → Avis** → Doit réussir sans captcha

---

## 🔒 Validation du captcha

### Côté client (JavaScript)

**Ninja Forms :**
- Le champ écoute l'événement `before:submit`
- Si le captcha n'est pas validé, la soumission est annulée
- Un message d'erreur s'affiche : *"Veuillez valider le captcha avant de soumettre le formulaire."*

**Contact Form 7 :**
- Le captcha écoute l'événement `wpcf7submit`
- Le token est automatiquement ajouté au formulaire avant la soumission
- En cas de validation échouée, le formulaire affiche l'erreur retournée par le serveur

**WooCommerce :**
- Le token est mis à jour régulièrement via un intervalle JavaScript
- Lors de la soumission, le token est vérifié avant l'envoi
- Compatible avec l'événement `checkout_place_order` pour le formulaire de paiement
- Gère automatiquement les mises à jour AJAX du checkout

### Côté serveur (PHP)

**Ninja Forms :**
- La méthode `validate()` du champ CapJS est appelée par Ninja Forms lors du traitement de la soumission
- Le token correspond à la valeur du champ (mise à jour par le JavaScript)
- Une requête est envoyée au serveur CapJS pour valider le token
- En cas d'échec, une erreur est ajoutée au formulaire

**Contact Form 7 :**
- Le filtre `wpcf7_spam` vérifie la présence du shortcode `[capjs]`
- Le token `cap-token` (ou le champ caché `_wpcf7_capjs_token`) est extrait des données POST
- Une requête est envoyée au serveur CapJS pour valider le token
- En cas d'échec, la soumission est marquée comme spam et bloquée

**WooCommerce :**
- Filtres de validation pour chaque type de formulaire :
  - `woocommerce_registration_errors` pour l'inscription
  - `woocommerce_process_login_errors` pour la connexion
  - `preprocess_comment` pour les avis produits (sauf réponses publiées depuis l'administration) ; le widget est ajouté par le filtre `comment_form_submit_field`
  - `woocommerce_after_checkout_validation` pour le checkout
- Le token `capjs_wc_token` est extrait des données POST
- Une requête est envoyée au serveur CapJS pour valider le token
- En cas d'échec, une erreur est ajoutée et la soumission est bloquée

---

## 🎨 Personnalisation

### Modifier le style du widget

Ajoutez du CSS personnalisé à votre thème :

```css
.capjs-widget-container {
    margin: 20px 0;
}

.capjs-widget {
    padding: 20px;
    border: 2px solid #0073aa;
    border-radius: 8px;
    background: #fff;
}
```

---

## 🐛 Débogage

### Logs dans la console

Ouvrez la console du navigateur (F12) pour voir les logs :

```
[CapJS] Widget initialisé pour le champ 123
[CapJS] Token généré: capjs_token_abc123
[CapJS] Validation avant soumission: true capjs_token_abc123
[CapJS] Token ajouté à la soumission: capjs_token_abc123
```

### Le widget ne s'affiche pas

1. Vérifiez que la **Site Key** est configurée dans les réglages
2. Vérifiez que **Ninja Forms**, **Contact Form 7** ou **WooCommerce** est bien installé et activé
3. Pour Contact Form 7, vérifiez que le shortcode `[capjs]` est présent dans le formulaire
4. Pour WooCommerce, vérifiez que vous êtes sur une page compatible (my-account, checkout, produit)
5. Vérifiez la console pour les erreurs JavaScript
6. Videz le cache de WordPress

### La validation échoue

1. Vérifiez que l'**URL du serveur CapJS** est correcte
2. Vérifiez que le serveur CapJS est accessible
3. Vérifiez que la **Secret Key** est correcte
4. Regardez les logs de la console réseau (onglet Network / Réseau)
5. Activez `WP_DEBUG` et vérifiez le fichier `wp-content/debug.log`

### Le widget disparaît après une mise à jour AJAX (WooCommerce)

1. Vérifiez que le script `capjs-woocommerce.js` est bien chargé
2. Ouvrez la console développeur et activez le mode debug en modifiant `capjs-woocommerce.js` (ligne 10 : `var DEBUG = true;`)
3. Vérifiez que les événements WooCommerce sont bien écoutés (`updated_checkout`, `wc_fragments_refreshed`)

### Le checkout WooCommerce est bloqué avec un checkout multi-étapes

**Symptômes :**
- Le widget CapJS s'affiche sur la première étape du checkout
- À l'étape finale, le formulaire est rejeté avec une erreur "Veuillez valider le captcha"
- Le widget n'est pas visible sur l'étape finale

**Solution :**
1. Allez dans **Réglages → CapJS**
2. Dans la section **Protection WooCommerce**, décochez **"Formulaire de paiement (checkout)"**
3. Enregistrez les modifications
4. Videz le cache WordPress si nécessaire
5. Testez une nouvelle commande

**Vérification :**
- Le widget ne doit plus apparaître sur le checkout
- La commande doit passer sans erreur de captcha
- Les formulaires de connexion/inscription restent protégés

**Note :** Si vous n'utilisez PAS de checkout multi-étapes et souhaitez protéger le checkout, vous pouvez réactiver cette option en toute sécurité.

---

## 📁 Structure des fichiers

```
m2c_wpcapjs/
├── m2c-wpcapjs.php                         # Fichier principal du plugin
├── admin/
│   ├── settings-page.php                   # Page d'administration
│   └── license-section.php                 # Écran de licence (Réglages > CapJS)
├── includes/
│   ├── enqueue.php                         # Chargement des assets + template Ninja Forms
│   ├── license.php                         # Licence mak2com : clé signée, vérification en ligne, états
│   ├── updater.php                         # Mises à jour depuis M2C Licences (licence valide)
│   ├── ninja-forms/
│   │   └── field-capjs.php                 # Définition et validation du champ Ninja Forms
│   ├── contact-form-7/
│   │   ├── capjs-cf7.php                   # Intégration Contact Form 7
│   │   └── service.php                     # Service CapJS pour CF7
│   └── woocommerce/
│       └── capjs-woocommerce.php           # Intégration WooCommerce
├── assets/
│   └── js/
│       ├── capjs-custom.js                 # Traduction du widget
│       ├── capjs-cf7.js                    # Logique Contact Form 7
│       └── capjs-woocommerce.js            # Logique WooCommerce
├── readme.txt                              # Version stable et journal (lus par M2C Licences)
└── README.md                                # Ce fichier
```

---

## ❓ Questions fréquentes

**Q : Puis-je avoir plusieurs captchas dans un même formulaire ?**
R : Non, un seul captcha CapJS par formulaire est nécessaire et suffisant.

**Q : Le captcha fonctionne-t-il avec les champs conditionnels de Ninja Forms ?**
R : Oui, le champ CapJS est compatible avec Ninja Forms Conditionals.

**Q : Puis-je personnaliser l'apparence du captcha dans Contact Form 7 ?**
R : Oui, utilisez les options `theme` et `label` dans le shortcode, ou ajoutez du CSS personnalisé ciblant `.capjs-widget-container`.

**Q : Puis-je personnaliser l'apparence du captcha dans WooCommerce ?**
R : Oui, ajoutez du CSS personnalisé ciblant `.capjs-woocommerce cap-widget` dans votre thème.

**Q : Puis-je personnaliser le message d'erreur ?**
R : Oui, modifiez les chaînes dans les fichiers d'intégration :
- Ninja Forms : `field-capjs.php` et le script inline dans `enqueue.php`
- Contact Form 7 : `capjs-cf7.php`
- WooCommerce : `capjs-woocommerce.php`

**Q : Le captcha fonctionne-t-il en AJAX ?**
R : Oui, Ninja Forms et WooCommerce utilisent AJAX et le plugin CapJS est totalement compatible avec ces systèmes.

**Q : Puis-je désactiver CapJS sur certains formulaires WooCommerce ?**
R : Oui ! Depuis la version 1.4.0, vous pouvez activer/désactiver sélectivement chaque formulaire WooCommerce dans **Réglages → CapJS → Protection WooCommerce**. Cette fonctionnalité est particulièrement utile pour les sites utilisant des checkouts multi-étapes.

**Q : Pourquoi la protection checkout est-elle désactivée par défaut ?**
R : Les checkouts multi-étapes et certains plugins de paiement peuvent avoir des problèmes de compatibilité avec le widget CapJS. Pour éviter de bloquer les commandes par défaut, cette protection est optionnelle. Les formulaires de connexion et d'inscription restent protégés par défaut pour assurer la sécurité.

**Q : Le plugin fonctionne-t-il avec d'autres constructeurs de formulaires ?**
R : Actuellement, le plugin supporte **Ninja Forms**, **Contact Form 7** et **WooCommerce**. D'autres intégrations (Gravity Forms, Elementor Forms) sont prévues.

**Q : Dois-je héberger moi-même CapJS ?**
R : Oui, ce plugin nécessite une instance CapJS self-hosted accessible via HTTPS.

---

## 🔄 Mises à jour et support

- **Licence et mises à jour** : clé générée sur licences.mak2com.fr, mises à jour proposées dans WordPress (section ci-dessus « Licence et mises à jour automatiques »)
- **Documentation CapJS** : [capjs.js.org](https://capjs.js.org)
- **Support** : [Mak2com](https://mak2com.fr)
- **GitHub** : Issues et contributions bienvenues

---

## 📝 Licence

Ce plugin est open-source et distribué sous licence MIT.

**Développé avec ❤️ par [Mak2com](https://mak2com.fr)**
