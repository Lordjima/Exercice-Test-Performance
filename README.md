# 🧠 TP — EXERCICES AVANCÉS PERFORMANCE TESTING

## 🎯 Objectif
Comprendre et distinguer :
- Load Testing
- Stress Testing
- Spike Testing
- Soak Testing

---

# 🔥 EXERCICE 1 — ANALYSE SCÉNARIO

## Contexte
Tu développes une application de quiz.

- 200 utilisateurs en temps normal  
- 2 000 utilisateurs le soir  
- 10 000 utilisateurs lors d’un live  

---

### Questions

**1. Quel test permet de valider le fonctionnement normal ?**  
Réponse :  
Justification :

---

**2. Quel test permet de connaître la limite du système ?**  
Réponse :  
Justification :

---

**3. Quel test simule un afflux massif soudain (live) ?**  
Réponse :  
Justification :

---

**4. Quel test permet de vérifier la stabilité sur toute une soirée ?**  
Réponse :  
Justification :

---

# 🔥 EXERCICE 2 — ANALYSE DE PERFORMANCE

## Données

- Temps moyen : 120 ms  
- P95 : 900 ms  
- P99 : 2000 ms  

---

### Questions

**1. L’application est-elle performante ?**  
Réponse :  

Pourquoi :  

---

**2. Quel est le problème principal ?**  
Réponse :

---

**3. Que signifie le P95 ?**  
Réponse :

---

# 🔥 EXERCICE 3 — ASSOCIATION

Associe chaque test à son type :

| Test | Description | Type |
|------|------------|------|
| A | 100 users pendant 10 sec | |
| B | 10 000 users progressivement | |
| C | 100 → 5000 users en 1 sec | |
| D | 200 users pendant 3h | |

---

**Bonus :**  
Quel test est le plus dangereux ?  
Réponse :  
Pourquoi :

---

# 🔥 EXERCICE 4 — DEBUG

## Résultats

- 100 users → OK  
- 500 users → OK  
- 1000 users → OK  
- 2000 users → crash  

---

### Questions

**1. Quel type de test est réalisé ?**  
Réponse :

---

**2. Quelle est la limite du système ?**  
Réponse :

---

**3. Propose 2 solutions :**  
-  
-  

---

# 🔥 EXERCICE 5 — PIÈGE

## Contexte

- Test A : 300 users pendant 10 min  
- Test B : 300 users pendant 5 heures  

---

### Questions

**1. Type du test A ?**  
Réponse :

---

**2. Type du test B ?**  
Réponse :

---

**3. Pourquoi ils sont différents ?**  
Réponse :

---

# 🔥 EXERCICE 6 — CAS RÉEL

## Contexte

Un site crash après 1 heure d’utilisation.

---

### Questions

**1. Quel test aurait pu détecter ça ?**  
Réponse :

---

**2. Quel problème probable ?**  
Réponse :

---

**3. Pourquoi un load test ne suffit pas ?**  
Réponse :

---

# 🔥 EXERCICE 7 — CONCEPTION

Crée tes propres scénarios :

---

**1. Load test :**  
Réponse :

---

**2. Stress test :**  
Réponse :

---

**3. Spike test :**  
Réponse :

---

**4. Soak test :**  
Réponse :

---

# 🧠 RAPPEL

| Type | Définition rapide |
|------|------------------|
| Load | charge normale |
| Stress | limite du système |
| Spike | pic brutal |
| Soak | durée longue |

---

# 🎯 CONSEIL

Pose-toi toujours ces questions :

- Est-ce une charge normale ? → Load  
- Est-ce qu’on pousse ? → Stress  
- Est-ce que ça monte d’un coup ? → Spike  
- Est-ce que c’est long ? → Soak  

---
