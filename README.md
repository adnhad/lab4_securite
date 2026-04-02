
# Titre : Analyse statique de l'application Owasp uncrackabke level1 
## Date : 20/03/2026
### Analyste : Adnan Hadrou
### APK : uncrackable_level1.apk
### Provenance : owasp
### Outils utilisés : JADX GUI v1.5.5, dex2jar v2.4, JD-GUI v1.6.6

Cette analyse statique a revele plusieurs vulnerabilites potentielles dans l'application OWASP Uncrackaable-level1 .Les principales preoccuparions concernent le stockage des donnees sensible en clair , l'abscence d'une obfuscation robuste cce qui facilite la retro ingenierie et la presence des mecanisme d'anti-debugginf countournables.
Le niveau de risque globale est evalue comme moyen .Comme actions qu' on peut prendre il y'a : 

### . Renforcement de l'obfuscation du code pour compliquer l'analyse statique 
### . Eviter le Harcoding des secrets 
### . Ameliorer les protections anti-debugging 

Constat 1 : Secret sensible stocké en clair
Sévérité : Élevée
Description : L’analyse du code a révélé la présence d’une valeur secrète directement codée en dur dans l’application. Cette information est accessible via rétro-ingénierie du fichier .dex, ce qui permet à un attaquant de contourner la logique de validation.
Localisation : Classe sg.vantagepoint.uncrackable1.a → méthode de vérification 
Impact potentiel : Un attaquant peut extraire le secret, contourner le mécanisme de protection et accéder aux fonctionnalités protégées sans authentification légitime.

Constat 2 : Mécanisme anti-debugging contournable
Sévérité : Moyenne
Description : L’application implémente des contrôles basiques pour détecter le debugging ou un environnement compromis (root, instrumentation). Cependant, ces contrôles sont simples et peuvent être désactivés ou contournés via modification du code ou instrumentation dynamique.
Localisation : Classe sg.vantagepoint.uncrackable1.b , méthodes liées aux vérifications d’environnement (c(), a(), etc.)
Impact potentiel : Un attaquant peut analyser dynamiquement l’application, observer son comportement interne et extraire des informations sensibles.

Constat 3 : Absence d’obfuscation robuste
Sévérité : Moyenne
Description : Le code de l’application reste globalement compréhensible après décompilation. Les mécanismes d’obfuscation sont faibles, ce qui facilite l’analyse statique et la compréhension de la logique métier.
Localisation : Ensemble du code décompilé (classes.dex)
Impact potentiel : Réduction significative de l’effort nécessaire pour rétro-concevoir l’application et identifier ses failles.

## reverse engineering en utilisant JADX
![](images/verification_zip.png)
![](images/listerContenu.png)
![](images/calculeHash.png)
### analyse du manifest et String.xml
### analyse du manifest et String.xml
![](images/manifestJADX.png)
![](images/StringJadx.png)
### Recherche des mots cles
![](images/searchSecret.png)
![](images/SearchDebug.png)
![](images/SearchDev.png)
![](images/SearchIo.png)

## reverse engineering en utilisant Jd_UI et DEX2JAR 
![](images/generationDex.png)
![](images/DexToJar.png)
![](images/jd_UI.png)
## Comparaison entre JADX et Jd_UI
![](images/jd_UiClass.png)
![](images/Jadx_class.png)

