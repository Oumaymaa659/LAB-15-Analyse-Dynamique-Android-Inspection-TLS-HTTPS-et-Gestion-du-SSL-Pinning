# LAB 15 – Analyse Dynamique Android : Inspection TLS/HTTPS et Gestion du SSL Pinning

**Auteur :** Oumayma Benhilal  
**Cours :** Sécurité des applications mobiles  

> [!CAUTION]
> **Avertissement éthique**
> Utilisez ces techniques uniquement dans un cadre légal (tests sur vos propres apps/appareils, formation, audit autorisé). Le contournement de l’SSL pinning vise l’inspection de trafic à des fins de sécurité. N’exposez pas des données réelles, et ne déployez pas ces méthodes en production.

## Objectifs du lab

- Mettre en place un proxy (Burp Suite, OWASP ZAP) pour inspecter le trafic HTTPS.
- Comprendre le SSL pinning et son rôle dans la sécurisation des communications.
- Utiliser Frida pour contourner le SSL pinning (Java et natif).
- Valider l’interception du trafic et rédiger un rapport.

## Prérequis
- Émulateur Android rooté ou appareil physique rooté.
- Frida installé sur PC et `frida-server` déployé sur l’appareil.
- Outil proxy (Burp Suite Community / ZAP) installé et configuré (proxy sur 127.0.0.1:8080).
- Application cible avec SSL pinning.
- Navigateur ou outil pour télécharger le certificat CA du proxy.

---

## Déroulement du Lab

### Étape 1 – Installer Frida (PC) et démarrer frida-server (Android)
La première chose à faire est de s'assurer de la bonne connectivité ADB avec notre appareil Android :

![Vérification de la connectivité ADB](images/step1_adb.png)

Puis, nous nous assurons que `frida-server` est lancé en tâche de fond sur l'appareil (après avoir effectué un `adb push` du binaire) et listons les processus pour confirmer que tout fonctionne :

![Listage des processus via frida-ps](images/step1_frida_ps.png)

### Étape 2 – Mettre en place le proxy et le certificat CA
Pour intercepter le trafic TLS standard, nous devons configurer Android pour qu'il route son trafic vers notre machine hôte, et installer le certificat d'Autorité de Certification (CA) de notre Proxy (ex: Burp Suite).
1. Configurer le proxy Wi-Fi Android vers l'IP de votre machine hôte (port `8080`).
2. Exporter le certificat CA de Burp (au format `.der` ou `.crt`).
3. Transférer ce certificat sur l'appareil (`adb push cert.der /sdcard/`).
4. L'installer via les paramètres Android : **Sécurité > Installer un certificat > Certificat CA**.

### Étape 3 – Lancer l’app cible sous Frida
Une fois le proxy en place, les requêtes d'une application classique fonctionneront. Mais si l'application implémente du *SSL Pinning*, elle refusera le certificat de Burp et affichera une erreur réseau.
Nous démarrons alors l'application en y attachant Frida pour manipuler ce comportement au runtime :

![Test d'instrumentation de base sous Frida](images/step3_frida_basic.png)

### Étape 4 – Script « universel » Java pour bypass SSL pinning
Le SSL Pinning vérifie que le certificat présenté par le serveur correspond à une valeur "épinglée" dans le code de l'application. Pour contourner cela, nous injectons un script Frida qui surcharge les méthodes Java de validation de certificats (comme `X509TrustManager` ou `SSLContext`).

Un script "universel" (souvent tiré du dépôt de Frida Codeshare) permet de patcher automatiquement la majorité des implémentations standards :

![Application du script Universal SSL Bypass](images/step4_universal_script.png)

Comme le montre la capture, les méthodes `TrustManagerImpl` et `SSLContext.init` sont patchées avec succès.

### Étape 5 – Variantes et cibles spécifiques
Certaines applications n'utilisent pas les API réseaux standards d'Android, mais embarquent leurs propres librairies (comme OkHttp, Retrofit, ou Volley).
Frida permet d'énumérer en mémoire les classes SSL chargées par l'application pour cibler précisément la bonne implémentation :

![Énumération des classes SSL chargées](images/step5_ssl_classes.png)

Une fois la librairie identifiée, on peut ajuster notre script JavaScript (ex: supprimer les intercepteurs réseaux de OkHttp via `.addNetworkInterceptor`).

### Étape 6 – Cas avancé : pinning natif (BoringSSL/OpenSSL)
Les applications hautement sécurisées (jeux, banques, frameworks multiplateformes comme Flutter) implémentent souvent leur propre logique de vérification SSL dans des librairies compilées en C/C++ (`.so`), comme `libssl.so` ou des versions customisées de BoringSSL.

Dans ce cas, les hooks Java ne servent à rien. Nous devons utiliser `Interceptor.attach` pour surcharger directement les fonctions natives en mémoire (comme `SSL_CTX_set_custom_verify`).

![Hook massif sur les fonctions de libssl.so](images/step6_native_hook.png)

L'image illustre le placement de handlers automatiques sur des dizaines de fonctions cryptographiques bas niveau.

### Étape 7 – Validation et livrables
Si le script de bypass est efficace, l'application s'affichera normalement sur le téléphone (sans erreur réseau), et les requêtes/réponses API apparaîtront en clair dans l'historique HTTP de Burp Suite !

---

## Dépannage (FAQ)

- **Erreur : SSL handshake failed / APP CERTIFICATE validation failed** : 
  Le pinning n'est pas contourné. L'application utilise probablement un framework non couvert par votre script "universel" (comme Flutter ou Xamarin). Cherchez un script Frida spécifique à ce framework.
- **Erreur : frida-server not found** : 
  Avez-vous bien donné les droits `chmod +x` au binaire sur l'appareil et l'avez-vous lancé via `su` ?
- **Le trafic n'apparaît pas dans Burp** : 
  Vérifiez que le proxy Wi-Fi Android est bien configuré vers l'IP locale de votre PC, et que votre pare-feu Windows ne bloque pas le port 8080.

## Bonnes pratiques
- **Nettoyage** : Supprimez le certificat CA de Burp des paramètres Android une fois le lab terminé pour ne pas compromettre la sécurité de l'appareil.
- **Environnement de test** : Ne laissez pas `frida-server` tourner inutilement.
- **Éthique** : Utilisez toujours un émulateur dédié à l'audit. N'inspectez jamais de trafic personnel (réseaux sociaux, banque perso) avec un proxy configuré de la sorte.

---

## Conclusion personnelle
Ce laboratoire démontre la "fragilité" des mécanismes de sécurité côté client. Bien que le SSL Pinning soit essentiel pour se protéger des attaques de type Man-in-the-Middle (MitM) basiques, il ne résiste pas à un attaquant qui possède un accès physique et root à l'appareil. 
La difficulté principale rencontrée lors des audits réels réside souvent dans l'identification de la *bonne* fonction à hooker (surtout lors de l'utilisation de librairies natives obsolusquées), justifiant l'utilisation d'outils d'exploration dynamiques.

[Lien vers le dépôt GitHub](https://github.com/Oumaymaa659/LAB-15-Analyse-Dynamique-Android-Inspection-TLS-HTTPS-et-Gestion-du-SSL-Pinning)
