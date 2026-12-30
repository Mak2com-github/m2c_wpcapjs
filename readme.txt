=== CapJS Integration by Mak2com ===
Contributors: mak2com
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 8.0
Stable tag: 2.1.4

Intègre le captcha CapJS (auto-hébergé) sur les formulaires WordPress : Ninja Forms, Contact Form 7 et WooCommerce.

== Description ==

CapJS Integration relie vos formulaires à votre propre instance CapJS, sans service tiers ni suivi. Réglages dans Réglages > CapJS : licence, adresse du serveur CapJS, clé du site et clé secrète.

L'extension est fournie sous licence mak2com : la clé se génère sur licences.mak2com.fr et se saisit dans Réglages > CapJS. Elle donne droit au captcha et aux mises à jour automatiques. Fin de licence, ou absence de clé : le captcha est désactivé (il n'est plus affiché ni vérifié), les formulaires du site restent utilisables sans captcha, et la licence renouvelée le rétablit aussitôt. Développement et recette (.local, .test, dev., staging., preprod., recette.) fonctionnent sans clé.

Le serveur de licences reçoit la clé, l'adresse du site et les versions de l'extension, de WordPress et de PHP, au plus une fois par semaine. Pour ne jamais le contacter pour les mises à jour : define( 'M2C_CAPJS_DISABLE_UPDATES', true ); dans wp-config.php.

Données traitées par l'instance Cap : lors de la vérification d'un jeton, une instance Cap récente (capd 4.0.21 et suivantes) enregistre l'adresse IP, la localisation et le réseau du visiteur, et conserve ces événements selon sa propre configuration (par défaut sans limite de durée depuis capd 4.0.20). L'extension n'enregistre rien de tel sur le site. Consigne de réglage de l'instance et texte d'information RGPD : README.md, section « Données personnelles et RGPD ».

== Changelog ==

= 2.1.4 =
* Correctif WooCommerce : avec l'option « Avis produits » cochée, le captcha n'était jamais affiché et tous les avis étaient refusés (« Veuillez valider le captcha »). Le widget s'affiche désormais juste avant le bouton d'envoi du formulaire d'avis, pour les visiteurs comme pour les clients connectés, avec un thème classique ou un thème de blocs, et seulement sur les produits.
* Les réponses aux avis publiées depuis l'administration ne sont plus bloquées par le captcha.

= 2.1.3 =
* Compatibilité vérifiée avec WordPress 7.2, désormais indiquée dans la fiche de mise à jour. Aucun changement de fonctionnement.

= 2.1.2 =
* Correctif Ninja Forms : avec un thème de blocs (FSE), un formulaire contenant le champ CapJS ne s'affichait plus du tout (« SyntaxError: Invalid or unexpected token » dans la console). WordPress transformait les « && » du gabarit du champ en « &#038;&#038; ». Le gabarit est désormais imprimé en pied de page, comme ceux de Ninja Forms, et une seule fois par page.

= 2.1.1 =
* Documentation : section « Données personnelles et RGPD » (données traitées par l'instance Cap, durée de conservation à régler, texte d'information à reprendre, consigne de réglage de l'instance avant toute montée en capd 4.x). Aucun changement de code.

= 2.1.0 =
* Formulaires codés en dur (modèles du thème, blocs HTML, constructeurs de pages) : le shortcode [capjs_widget] affiche le widget CapJS dans le formulaire (même configuration, mêmes traductions WPML et mêmes scripts en pied de page que les autres intégrations), et la fonction m2c_capjs_verify_request() vérifie le jeton dans le traitement du formulaire. Comme ailleurs, sans configuration ou sans licence valide, le widget n'est pas affiché et la vérification réussit : le formulaire reste utilisable sans captcha.

= 2.0.2 =
* Accessibilité : le lien « Cap » du widget (vers trycap.dev), qui s'ouvre dans un nouvel onglet, le signale désormais dans son nom accessible et son titre (« Sécurisé par Cap (s'ouvre dans une nouvelle fenêtre) », traduisible dans WPML : chaîne credits_label du contexte capjs-integration) ; il portait un libellé anglais sans aucune indication.
* Vie privée : un clic sur ce lien ne transmet plus l'adresse de la page, le domaine ni le référent à trycap.dev.

= 2.0.1 =
* Administration redessinée aux couleurs de mak2com (même charte que M2C User Guide et M2C Cookies Banner) : en-tête, cartes, pastille d'état de la licence, boutons et cases à cocher ; libellés reliés à leurs champs.
* Adresse du serveur CapJS préremplie : https://captcha.mak2com.fr (nouvelle instance de l'agence) ; sans effet sur un site où une adresse est déjà enregistrée.

= 2.0.0 =
* Licence mak2com : clé à activer dans Réglages > CapJS (générée sur licences.mak2com.fr), vérifiée hors ligne et confirmée chaque semaine.
* Mises à jour automatiques réservées aux sites sous licence valide.
* Fin de licence ou absence de clé : le captcha est désactivé (formulaires utilisables sans captcha), avec un avertissement dans l'administration ; une licence renouvelée le rétablit aussitôt.
* Site déjà configuré avant la 2.0.0 : délai de reprise de 30 jours pour saisir la clé, le captcha continue de fonctionner pendant ce délai.
* Dossier de l'extension conservé à la mise à jour, même installée depuis une archive GitHub.

= 1.5.0 =
* Mises à jour proposées automatiquement par M2C Licences, sans clé de licence (remplacé par la licence en 2.0.0).

= 1.4.2 =
* Langue du widget et libellés traduisibles avec WPML.
* Scripts chargés seulement sur les pages qui affichent un champ protégé.
* Contraste de la case à cocher (RGAA).
