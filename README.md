#  Android Root Detection Bypass Lab

> Contournement de la détection de root sur Android via instrumentation dynamique avec **Medusa** et **Frida**.

---


---

##  Table des matières

1. [Prérequis](#-prérequis)
2. [Installation](#-installation)
3. [Préparation de l'émulateur](#-préparation-de-lémulateur)
4. [Partie 1 — Bypass avec Medusa](#-partie-1--bypass-avec-medusa)
5. [Partie 2 — Bypass avec Frida](#-partie-2--bypass-avec-frida)
6. [Partie 3 — Hooks natifs (Bonus)](#-partie-3--hooks-natifs-bonus)
7. [Analyse comparative](#-analyse-comparative)
8. [Conclusion](#-conclusion)

---

##  Prérequis

-
- Python 3.8+
- ADB (Android Platform Tools)
- Émulateur Android (API 30 recommandé)
- Frida + frida-tools

---

## 🔧 Installation

### 1. Installer Frida

```bash
pip install frida frida-tools
```

### 2. Vérifier l'installation

```bash
frida --version
```
<img width="445" height="53" alt="image" src="https://github.com/user-attachments/assets/90b2457b-206d-430c-b1c2-e518635844f2" />

---

## 📱 Préparation de l'émulateur

### Vérifier l'appareil connecté

```bash
adb devices
```
<img width="895" height="172" alt="image" src="https://github.com/user-attachments/assets/3b3713f4-ae99-4823-a7dc-c9a33db70878" />

### Activer le root

```bash
adb root
adb shell whoami
```
<img width="476" height="85" alt="image" src="https://github.com/user-attachments/assets/1bac6b90-8935-4745-af95-d95d4d71af1a" />


### Lancer frida-server

```bash
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell /data/local/tmp/frida-server
```
<img width="470" height="266" alt="image" src="https://github.com/user-attachments/assets/0f00133e-d405-47cc-be59-baa3301350d7" />

---

##  Partie 1 — Bypass avec Medusa

### 1. Lancer Medusa

```bash
python medusa.py
```
<img width="925" height="702" alt="image" src="https://github.com/user-attachments/assets/edc89f83-2221-4d1d-9779-bb723cab3a47" />


### 2. Choisir l'émulateur

```
emulator-5556
```

### 3. Rechercher le module root

```
search root
```

### 4. Charger le module

```
use root_detection/universal_root_detection_bypass
```
<img width="910" height="208" alt="image" src="https://github.com/user-attachments/assets/12fd0c36-3b7c-4635-a57b-ced25f89481c" />

### 5. Lancer l'application

```bash
adb -s emulator-5556 shell monkey -p owasp.mstg.uncrackable1 -c android.intent.category.LAUNCHER 1
```
<img width="447" height="271" alt="image" src="https://github.com/user-attachments/assets/0892a4f0-284c-4864-911c-b5a7330cc257" />

### 6. Attacher Medusa

```
run owasp.mstg.uncrackable1
```
<img width="473" height="380" alt="image" src="https://github.com/user-attachments/assets/80ec5cb9-84bc-40c6-8cfd-45a0f8562d23" />
### ✅ Résultat attendu

- L'application ne crash plus
- Le message *"Root detected"* disparaît

<img width="227" height="415" alt="image" src="https://github.com/user-attachments/assets/0b34645e-53a0-4f7f-ba2f-eb2abd0ed25c" />


###  Limitations de Medusa

Medusa ne gère pas bien :
- les applications multi-process
- la sélection de PID

---

##  Partie 2 — Bypass avec Frida

### Script `bypass_root.js`

```javascript
Java.perform(function () {
    console.log("[+] Script loaded");

    var Build = Java.use("android.os.Build");
    Build.TAGS.value = "release-keys";

    var File = Java.use("java.io.File");
    File.exists.implementation = function () {
        var path = this.getAbsolutePath();
        if (path.includes("su")) {
            console.log("[+] Bypass File.exists: " + path);
            return false;
        }
        return this.exists.call(this);
    };

    var Runtime = Java.use("java.lang.Runtime");
    Runtime.exec.overload("java.lang.String").implementation = function (cmd) {
        if (cmd.includes("su")) {
            console.log("[+] Blocked exec: " + cmd);
            return null;
        }
        return this.exec(cmd);
    };

    console.log("[+] Bypass ready");
});
```

### Lancer Frida

```bash
frida -D emulator-5556 -f owasp.mstg.uncrackable1 -l bypass_root.js
```

###  Résultat attendu

```
[+] Script loaded
[+] Bypass File.exists: /system/bin/su
```

<img width="508" height="367" alt="image" src="https://github.com/user-attachments/assets/d69a4cc3-bae7-4b81-90be-876502a649a2" />


---

##  Partie 3 — Hooks natifs (Bonus)

### Script `bypass_native.js`

```javascript
console.log("[+] Native hook script loaded");

setTimeout(function () {
    var libc = Process.getModuleByName("libc.so");

    libc.enumerateExports().forEach(function (exp) {
        if (exp.name.includes("open")) {
            Interceptor.attach(exp.address, {
                onEnter: function (args) {
                    try {
                        var path = args[0].readCString();
                        console.log("[+] " + exp.name + ": " + path);
                    } catch (e) {}
                }
            });

            console.log("[+] Hooked: " + exp.name);
        }
    });

}, 1000);
```

### Lancer avec les deux scripts

```bash
frida -D emulator-5556 -f owasp.mstg.uncrackable1 -l bypass_root.js -l bypass_native.js
```

<img width="413" height="407" alt="image" src="https://github.com/user-attachments/assets/214f47dc-91d9-4cc9-ba28-ccfcfe1dc180" />


---

## 📊 Analyse comparative

| Outil  | Avantage              | Limite                  |
|--------|-----------------------|-------------------------|
| Medusa | Simple, automatisé    | Peu de logs, limité     |
| Frida  | Précis, contrôle fin  | Configuration manuelle  |

---

##  Conclusion

- Le bypass root est réalisable via **instrumentation dynamique**
- Les checks Java sont les plus courants et les plus simples à contourner
- Les **hooks natifs** sont nécessaires pour des protections avancées
- **Medusa** simplifie le processus mais **Frida** offre plus de contrôle et de visibilité

---

##  
| Champ  | Valeur               |
|--------|----------------------|
|   |              |
| Lab    | Android Security     |
| Outils | Medusa / Frida / ADB |
