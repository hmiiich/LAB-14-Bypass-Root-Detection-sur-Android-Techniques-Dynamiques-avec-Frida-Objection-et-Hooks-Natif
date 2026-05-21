rapport lab-14
1. Avertissement légal (conformité)
✅ Les tests décrits dans ce rapport ont été réalisés dans un environnement isolé, sur une application autorisée dans le cadre pédagogique du LAB 14 MLIAEdu.
Les techniques présentées ne doivent être utilisées que sur des applications/appareils pour lesquels une autorisation écrite explicite a été obtenue.

2. Objectif du laboratoire
Maîtriser les techniques dynamiques de bypass de détection de root sur Android en utilisant trois outils complémentaires :

Outil	Rôle principal
Frida	Instrumentation JavaScript bas niveau
Objection	Couche d’abstraction simplifiée
Medusa	Automatisation avec scripts préfabriqués
3. Environnement technique
Élément	Détail
PC hôte	Windows
Appareil cible	Android 10/11 (émulateur ou USB)
Outils requis	ADB, Python 3.8+, Frida, Objection, Medusa
Application cible (exemple)	jakhar.aseem.diva ou com.pwnsec.firestorm
Frida-server	Version alignée avec Frida PC
4. Étape 1 – Préparation de l’environnement
4.1 Vérifications initiales
bash
python --version
pip --version
adb devices
frida --version
4.2 Installation des outils
bash
pip install frida-tools objection
<img width="1562" height="509" alt="Screenshot 2026-05-21 172732" src="https://github.com/user-attachments/assets/d11433dd-2eba-4562-9c7e-fabcbf12c097" />

5. Étape 2 – Démarrage de Frida-server sur l’appareil
bash
adb push frida-server-17.9.1-android-x86 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
✅ Validation : frida-ps -U doit afficher les processus Android.
<img width="1496" height="1228" alt="Screenshot 2026-05-21 172758" src="https://github.com/user-attachments/assets/d2cf1c72-0ad7-4f84-89ff-fc8f4ce269c9" />

6. Étape 3 – Comprendre Frida (10 minutes – débutant)
Frida est un moteur d’instrumentation dynamique qui permet d’injecter du code JavaScript dans des applications en cours d’exécution.

Principe de base du bypass anti-root :

javascript
// Hook d'une méthode de détection de root
Java.perform(function() {
    var RootDetection = Java.use("com.example.RootChecker");
    RootDetection.isDeviceRooted.implementation = function() {
        return false; // Force le retour à "non rooté"
    };
});
7. Étape 4 – Bypass avec Frida (pas à pas)
7.1 Identifier la classe/méthode de détection root
bash
# Lister les processus
frida-ps -U

# Attacher à l'application
frida -U -n jakhar.aseem.diva
7.2 Script Frida de bypass (exemple)
javascript
Java.perform(function() {
    console.log("[*] Hooking root detection methods...");
    
    // Exemple : hook de RootBeer
    var RootBeer = Java.use("com.scottyab.rootbeer.RootBeer");
    RootBeer.isRooted.overload().implementation = function() {
        console.log("[+] isRooted() retourne false");
        return false;
    };
});
7.3 Exécution du script
bash
frida -U -n jakhar.aseem.diva -l bypass_root.js
8. Étape 5 – Bypass avec Objection (plus simple)
Objection embarque des commandes prêtes à l’emploi.
<img width="644" height="68" alt="Screenshot 2026-05-21 172900" src="https://github.com/user-attachments/assets/74644f1f-5faa-4b51-9d4d-215e4c05451a" />
<img width="519" height="171" alt="Screenshot 2026-05-21 172920" src="https://github.com/user-attachments/assets/ae7b0f47-4e6b-457f-aa26-0193240295e6" />

8.1 Attacher Objection à l’application
bash
objection -g jakhar.aseem.diva explore
8.2 Désactivation de la détection root
text
android root disable
Résultat attendu :

text
(agent) Registering job XXX. Name: root-detection-disable
8.3 Commande complémentaire (SSL Pinning)
text
android sslpinning disable
✅ Avantage : Aucune écriture de script nécessaire.

9. Étape 6 – Bypass avec Medusa (automatisation)
Medusa propose des scripts préconfigurés pour le bypass anti-root.

9.1 Lancement de Medusa
bash
medusa
9.2 Sélection du périphérique
text
Enter the index of the device to use: 3  # emulator-5554
9.3 Lancement du bypass
text
medusa> run jakhar.aseem.diva
Résultat :

text
---LOADING ANTI ROOT DETECTION SCRIPT---
Loaded 16007 classes!
10. Étape 7 – Quand préférer Magisk (masquage système)
Technique	Niveau d’action	Cas d’usage
Frida/Objection	Instrumentation (runtime)	Tests dynamiques rapides
Magisk Hide	Système (noyau)	Appareil rooté quotidien
Magisk Zygisk	Système (avancé)	Contournement détections robustes
⚠️ Limite des hooks : Certaines apps vérifient l’existence de su, frida-server, ou utilisent des checks natifs (C/C++). Dans ce cas, préférer Magisk.
<img width="1181" height="1141" alt="Screenshot 2026-05-21 173002" src="https://github.com/user-attachments/assets/0bb1ec41-c3ff-4a6f-a684-4cccc9ad23c1" />

11. Étape 8 – Dépannage complet (débutant)
Problème	Solution
frida-ps -U ne voit aucun appareil	Vérifier adb devices + redémarrer frida-server
Objection ne trouve pas l’app	Utiliser -g avec le package exact
Script Frida échoue (Java.perform)	Vérifier que l’app est en cours d’exécution
App crash après injection	Désactiver SSL Pinning avant root disable
Root détecté malgré bypass	L’app utilise des checks natifs (C/C++) → essayer Magisk
12. Étape 9 – Check‑list rapide (à cocher)
Action	✅
ADB reconnaît l’appareil	☐
Frida-server installé et lancé sur l’appareil	☐
frida-ps -U fonctionne	☐
Objection installé (pip install objection)	☐
Attachement réussi (objection -g <package> explore)	☐
Commande android root disable exécutée	☐
L’application ne détecte plus le root	☐
13. Exercices guidés (pour validation)
