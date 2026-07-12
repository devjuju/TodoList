# 📈 Audit de qualité du code

## 📌 Contexte

Audit réalisé sur la version originale de l'application ToDo & Co avant implémentation des améliorations demandées.

Version auditée :

- Projet original OpenClassrooms
- Symfony : 3.1 (version initiale)

---

## ⚙️ Outil utilisé

- Codacy
- Analyse réalisée sur la version initiale du projet

---

## 📊 Résultats globaux

| Indicateur          | Résultat       | Observation                       |
| ------------------- | -------------- | --------------------------------- |
| Grade global        | **B**          | Qualité correcte mais améliorable |
| Issues              | **114**        | Dette technique présente          |
| Issues/kLoC         | **37**         | Au-dessus de l'objectif qualité   |
| Duplication         | **0 %**        | Excellent                         |
| Complexité          | **3 %**        | Faible complexité                 |
| Couverture de tests | Non disponible | Aucun rapport fourni              |

---

## 📄 Fichiers analysés

### 1️⃣ `web/config.php` (Grade D)

22 anomalies détectées.

Les principales concernent :

- utilisation directe de `$\_SERVER`
- absence de validation des entrées
- accès à des variables potentiellement inexistantes

Exemple détecté :

```php
$_SERVER['REMOTE_ADDR']
```

Codacy recommande :

> Vérifier l'existence de l'index avec `isset()` ou `empty()` avant d'utiliser la variable `$_SERVER['REMOTE_ADDR']`.

### 🔍 Analyse

Ce fichier fait partie du projet Symfony Standard Edition.

Il s'agit d'un fichier de diagnostic généré automatiquement par Symfony.

Les problèmes détectés ne proviennent pas d'un développement métier mais d'un code devenu obsolète.

Ils ne seront donc pas corrigés, car ils disparaîtront lors de la migration vers une version plus récente de Symfony.

---

### 2️⃣ `web/app_dev.php` (Grade D)

14 anomalies.

Codacy relève principalement :

- validation insuffisante des entrées
- accès direct aux variables globales

Là encore, il s'agit du front controller fourni par Symfony.

---

### 3️⃣ `web/app.php` (Grade D)

5 anomalies.

On retrouve notamment :

```text
require statement detected
```

Ce point est signalé par Codacy mais correspond au fonctionnement normal d'un front controller Symfony 3.

Il ne constitue pas une anomalie fonctionnelle du projet ToDo & Co.

---

## 📦 Dépendances vulnérables

C'est le point le plus important de l'audit.

Codacy détecte plusieurs vulnérabilités dans les dépendances.

Par exemple :

### 🎼 Symfony 3.1.6

```text
CVE-2019-10913
```

Cette version est ancienne et comporte des vulnérabilités connues.

La recommandation est une mise à jour vers une version plus récente.

---

### ✉️ SwiftMailer 5.4.3

Plusieurs CVE sont détectées :

- CVE-2024-28859
- CVE-2016-10074

Ces vulnérabilités concernent la bibliothèque de gestion des emails.

### 🔍 Analyse

Ces problèmes représentent la majorité des 110 anomalies de sécurité.

Ils sont principalement dus :

- à l'ancienneté du framework Symfony ;
- aux dépendances utilisées dans le MVP.

Ils justifient pleinement la migration technique réalisée dans le projet.

---

## 💼 Code métier

Point intéressant :

Les classes métier obtiennent de bien meilleurs résultats.

Par exemple :

| Fichier                | Grade |
| ---------------------- | ----- |
| User.php               | A     |
| SecurityController.php | B     |
| UserType.php           | B     |
| TaskType.php           | C     |

Cela montre que les problèmes proviennent davantage de l'infrastructure du projet que du code métier lui-même.

---

## 🛠️ Dette technique identifiée

Je présenterais un tableau comme celui-ci.

| Dette technique                          | Impact     | Priorité |
| ---------------------------------------- | ---------- | -------- |
| Dépendances obsolètes                    | Très élevé | Haute    |
| Symfony 3.1 non maintenu                 | Très élevé | Haute    |
| Vulnérabilités connues (CVE)             | Très élevé | Haute    |
| Fichiers standards Symfony vieillissants | Moyen      | Moyenne  |
| Couverture de tests inexistante          | Élevé      | Haute    |

---

## Conclusion

Une conclusion possible serait :

> L'audit réalisé avec Codacy montre que le projet ToDo & Co présente une qualité globale satisfaisante (grade B), avec une faible complexité et aucune duplication de code. En revanche, la majorité des anomalies détectées concerne la sécurité des dépendances utilisées par le projet. Les fichiers les moins bien notés appartiennent principalement à l'infrastructure de Symfony Standard Edition (front controllers et fichiers de configuration), tandis que le code métier présente une meilleure qualité. Ces résultats confirment que la principale dette technique du projet réside dans l'obsolescence du framework Symfony 3.1 et de ses bibliothèques, ce qui justifie les travaux de migration et de modernisation entrepris par la suite.
