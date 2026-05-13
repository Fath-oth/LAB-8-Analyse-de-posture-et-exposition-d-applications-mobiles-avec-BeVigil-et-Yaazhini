# 🔍 Notes d'Analyse Statique — Yaazhini

**Référence :** LAB-MOBSEC-2025-001 | Phase 2  
**Outil :** Yaazhini v1.0.4 (analyse statique Android)  
**Date d'analyse :** 2025-05-10 au 2025-05-11  
**Analyste :** Othmane Fath  
**APK analysé :** `MyTestApp.apk` (SHA-256: `a3f9c2e1b4d07a85f3c2918e7b6d4a0f1c3e5b7d9a2f4c6e8b0d2a4f6c8e0b2d`)

---

## 1. Présentation de Yaazhini

**Yaazhini** est un outil d'analyse statique offline pour applications Android. Il décompile l'APK, analyse le `AndroidManifest.xml`, les fichiers DEX et les ressources afin d'identifier des patterns de sécurité problématiques. Contrairement aux plateformes cloud, Yaazhini fonctionne entièrement en local, ce qui est adapté aux environnements sans accès Internet ou aux données sensibles.

**Commande d'analyse :**
```powershell
# Lancement via interface graphique Windows
# Fichier > Open APK > MyTestApp.apk
# Analyse complète lancée : 2025-05-10 14:23:11
```

---

## 2. Résumé des Résultats

| Sévérité  | Nombre de findings |
|-----------|--------------------|
| 🔴 Critique | 2               |
| 🟠 Élevé    | 3               |
| 🟡 Moyen    | 4               |
| 🟢 Faible   | 2               |
| ⚪ Info     | 5               |
| **Total**   | **16**          |

---

## 3. Findings Détaillés

---

### 🔴 FINDING #1 — Clé API Google Maps Hardcodée

**Identifiant :** YAZ-001  
**Sévérité :** Critique  
**Catégorie :** Gestion des secrets — CWE-312 (Cleartext Storage of Sensitive Information)  
**Référence OWASP MASVS :** MSTG-STORAGE-14 / MASVS-STORAGE-2  

**Localisation :**
```
res/values/strings.xml → ligne 42
```

**Preuve (extrait obfusqué) :**
```xml
<!-- strings.xml -->
<string name="google_maps_key">AIzaSy[MASQUÉ]kP3xLmN9vQ</string>
```

**Classe Java associée :**
```java
// MapsActivity.java — ligne 67
String apiKey = getString(R.string.google_maps_key);
// Clé utilisée directement sans chiffrement ni protection
```

**Analyse :** La clé API Google Maps est stockée en texte clair dans les ressources de l'application. Toute personne ayant accès à l'APK (qui est un simple fichier ZIP) peut extraire cette ressource avec `apktool d MyTestApp.apk` et récupérer la valeur en clair. Cette clé permet d'effectuer des appels Google Maps API au nom du développeur, entraînant potentiellement des frais financiers non autorisés ou une révocation du service.

**Impact :** Vol de quota API, frais financiers, perturbation du service cartographique.

---

### 🔴 FINDING #2 — Mode Debug Activé en Production

**Identifiant :** YAZ-002  
**Sévérité :** Critique  
**Catégorie :** Configuration Android — CWE-489 (Active Debug Code)  
**Référence OWASP MASVS :** MSTG-RESILIENCE-2 / MASVS-RESILIENCE-2  

**Localisation :**
```
AndroidManifest.xml → ligne 8
```

**Preuve :**
```xml
<application
    android:name=".MyApplication"
    android:label="MyTestApp"
    android:debuggable="true"
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:theme="@style/AppTheme">
```

**Analyse :** L'attribut `android:debuggable="true"` permet à tout processus sur l'appareil de s'attacher au debugger de l'application via ADB, même sur des appareils non rootés. Un attaquant ayant un accès physique ou USB à l'appareil peut :
- Utiliser `adb jdwp` pour lister les processus déboguables
- Attacher un debugger et inspecter la mémoire à la volée
- Extraire des tokens, mots de passe et données sensibles depuis la heap
- Modifier le flux d'exécution de l'application en temps réel

**Commande d'exploitation PoC :**
```bash
adb jdwp                          # Liste les PIDs déboguables
adb forward tcp:8700 jdwp:<PID>   # Forward du port JDWP
jdb -attach localhost:8700         # Attache le debugger Java
```

**Impact :** Extraction de données mémoire, bypass de contrôles de sécurité, analyse comportementale facilitée.

---

### 🟠 FINDING #3 — Communication HTTP Non Chiffrée

**Identifiant :** YAZ-003  
**Sévérité :** Élevé  
**Catégorie :** Sécurité réseau — CWE-319 (Cleartext Transmission of Sensitive Information)  
**Référence OWASP MASVS :** MSTG-NETWORK-1 / MASVS-NETWORK-1  

**Localisation :**
```
src/com/example/mytestapp/network/ApiService.java → lignes 23-45
res/xml/network_security_config.xml (absent)
```

**Preuve :**
```java
// ApiService.java
private static final String BASE_URL = "http://api.mytestapp-backend.com/v1/";

public void loginUser(String username, String password, Response.Listener<JSONObject> listener) {
    String url = BASE_URL + "login";
    JSONObject params = new JSONObject();
    try {
        params.put("username", username);
        params.put("password", password); // ← Mot de passe transmis en clair via HTTP
    } catch (JSONException e) {
        e.printStackTrace();
    }
    JsonObjectRequest request = new JsonObjectRequest(Request.Method.POST, url, params, listener, errorListener);
    requestQueue.add(request);
}
```

**Analyse :** Tous les appels réseau utilisent le protocole HTTP non chiffré. Les données d'authentification (identifiant + mot de passe), les coordonnées GPS et l'historique des commandes transitent en clair sur le réseau. Sur un réseau Wi-Fi public (café, aéroport, université), une attaque MitM triviale permet d'intercepter ces données avec des outils comme Wireshark ou mitmproxy. L'absence de `network_security_config.xml` signifie qu'Android n'applique aucune restriction supplémentaire sur les connexions HTTP.

**Impact :** Vol d'identifiants, interception de données de localisation, manipulation des réponses API.

---

### 🟠 FINDING #4 — Permission Excessive : READ_SMS

**Identifiant :** YAZ-004  
**Sévérité :** Élevé  
**Catégorie :** Permissions Android — CWE-250 (Execution with Unnecessary Privileges)  
**Référence OWASP MASVS :** MSTG-PLATFORM-1 / MASVS-PLATFORM-1  

**Localisation :**
```
AndroidManifest.xml → lignes 3-6
```

**Preuve :**
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.READ_SMS" />  <!-- ⚠️ Non justifiée -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
```

**Analyse :** La permission `READ_SMS` est déclarée dans le manifeste mais **aucune fonctionnalité de l'application ne nécessite la lecture des SMS**. Cette permission est classée "dangereuse" par Android et donne accès à l'intégralité de la boîte de réception SMS de l'utilisateur, incluant potentiellement des codes OTP, messages bancaires et données personnelles. Vraisemblablement oubliée d'un développement antérieur ou d'un copier-coller, elle constitue une violation du principe de moindre privilège.

**Impact :** Accès non autorisé aux messages personnels, possibilité d'interception de codes 2FA si l'application était compromise.

---

### 🟠 FINDING #5 — Composant Android Exporté Sans Protection

**Identifiant :** YAZ-005  
**Sévérité :** Élevé  
**Catégorie :** Composants exportés — CWE-926 (Improper Export of Android Application Components)  
**Référence OWASP MASVS :** MSTG-PLATFORM-3 / MASVS-PLATFORM-2  

**Localisation :**
```
AndroidManifest.xml → lignes 15-22
```

**Preuve :**
```xml
<activity
    android:name=".OrderDetailActivity"
    android:exported="true">   <!-- ⚠️ Exporté sans permission requise -->
</activity>

<receiver
    android:name=".BootReceiver"
    android:exported="true"
    android:enabled="true">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

**Analyse :** L'activité `OrderDetailActivity` est exportée (`android:exported="true"`) sans déclaration de permission personnalisée (`android:permission`). Toute application installée sur le même appareil peut donc démarrer cette activité et potentiellement accéder aux détails de commande d'un utilisateur sans authentification préalable. Combiné au fait que l'application est en mode debug, ce vecteur d'attaque est particulièrement exploitable.

**Impact :** Accès non autorisé aux données de commande, escalade de privilège inter-application.

---

### 🟡 FINDING #6 — Stockage de Token en SharedPreferences Non Chiffré

**Identifiant :** YAZ-006  
**Sévérité :** Moyen  
**Catégorie :** Stockage de données — CWE-312  
**Référence OWASP MASVS :** MASVS-STORAGE-1  

**Preuve :**
```java
// SessionManager.java — ligne 34
SharedPreferences prefs = context.getSharedPreferences("UserSession", Context.MODE_PRIVATE);
prefs.edit().putString("auth_token", token).apply();
prefs.edit().putString("user_password", password).apply(); // ← Stockage du mot de passe !
```

**Analyse :** Les tokens d'authentification et le mot de passe utilisateur sont stockés en clair dans les SharedPreferences. Sur appareil rooté, ces fichiers sont accessibles à toute application avec privilèges root via `/data/data/com.example.mytestapp/shared_prefs/`.

---

### 🟡 FINDING #7 — Logs de Debug en Production

**Identifiant :** YAZ-007  
**Sévérité :** Moyen  
**Référence OWASP MASVS :** MASVS-STORAGE-3  

**Preuve :**
```java
// LoginActivity.java — ligne 89
Log.d("AUTH", "Login attempt: user=" + username + " pass=" + password);
Log.d("GPS", "Current location: lat=" + latitude + " lon=" + longitude);
```

**Analyse :** Des données sensibles (credentials, coordonnées GPS) sont enregistrées dans les logs Android (`logcat`). Toute application disposant de la permission `READ_LOGS` peut y accéder.

---

### 🟢 FINDING #8 — Absence de Certificate Pinning

**Identifiant :** YAZ-008  
**Sévérité :** Faible  
**Référence OWASP MASVS :** MASVS-NETWORK-2  

**Analyse :** Aucun mécanisme de certificate pinning n'est implémenté dans la configuration Volley. L'application accepte tout certificat signé par une CA de confiance du système, facilitant les attaques MitM avec un certificat frauduleux.

---

### 🟢 FINDING #9 — AllowBackup Activé

**Identifiant :** YAZ-009  
**Sévérité :** Faible  
**Référence OWASP MASVS :** MASVS-STORAGE-8  

**Preuve :**
```xml
android:allowBackup="true"
```

**Analyse :** La sauvegarde ADB est activée, permettant d'extraire les données de l'application via `adb backup` sans déverrouillage de l'appareil sur certaines versions Android.

---

## 4. Récapitulatif des Findings

| ID      | Titre                              | Sévérité  | MASVS             |
|---------|------------------------------------|-----------|-------------------|
| YAZ-001 | Clé API Google Maps hardcodée      | 🔴 Critique | MASVS-STORAGE-2  |
| YAZ-002 | android:debuggable="true"          | 🔴 Critique | MASVS-RESILIENCE-2|
| YAZ-003 | Communication HTTP non chiffrée    | 🟠 Élevé   | MASVS-NETWORK-1  |
| YAZ-004 | Permission READ_SMS excessive      | 🟠 Élevé   | MASVS-PLATFORM-1 |
| YAZ-005 | Composant Activity exporté         | 🟠 Élevé   | MASVS-PLATFORM-2 |
| YAZ-006 | Token/MDP en SharedPreferences     | 🟡 Moyen   | MASVS-STORAGE-1  |
| YAZ-007 | Logs sensibles en production       | 🟡 Moyen   | MASVS-STORAGE-3  |
| YAZ-008 | Absence de certificate pinning     | 🟢 Faible  | MASVS-NETWORK-2  |
| YAZ-009 | AllowBackup activé                 | 🟢 Faible  | MASVS-STORAGE-8  |

---

*Fin de la phase d'analyse statique Yaazhini — Passage au triage consolidé*
