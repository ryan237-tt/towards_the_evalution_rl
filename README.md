# 🏓 Towards the Evaluation of Reinforcement Learning

### Vergleich von PPO, DQN und A2C am Paddle-Ball-System

---

## 📘 Projektbeschreibung

Dieses Projekt untersucht die Leistungsfähigkeit verschiedener **Reinforcement-Learning-Algorithmen** (PPO, DQN und A2C) beim Lösen einer physikalischen Steuerungsaufgabe:
Ein **Paddle-Ball-System**, in dem ein Agent lernt, einen fallenden Ball mit einem Paddle zu treffen und oben zu halten.

Die Umgebung wurde in **Python** mithilfe des **Malbrid-Simulators** modelliert und als **Gymnasium-Environment** implementiert.
Ziel ist der Vergleich von Lernkurven, Stabilität und Effizienz der drei RL-Methoden.

---

## ⚙️ Technischer Überblick

* **Programmiersprache:** Python 3.10+
* **Frameworks:** `stable-baselines3`, `gymnasium`, `malbrid`, `matplotlib`, `pandas`
* **Algorithmen:**

  * **PPO** – stabil und robust durch Clipping
  * **DQN** – effiziente Wert-Approximation mit Replay Buffer
  * **A2C** – On-Policy-Actor-Critic-Methode (parallelisiert mit 8 Umgebungen)

---

## 🧩 Umgebung (PaddleBallEnv)

**Zustände:**
`[Ball_Position, Ball_Geschwindigkeit, Paddle_Position]`

**Aktionen:**
`0 = keine Aktion`, `1 = Springen (Paddle bewegt sich nach oben)`

**Reward-Funktion:**

* +15 bei erfolgreichem Treffer
* −5 bei falschem Schlag
* +0.5 für frühes Positionieren
* −1 … −2 für unnötige Bewegung
* Clipping in [−10, 10]

---

## 🚀 Installation & Ausführung

### 1️⃣ Abhängigkeiten installieren

```bash
pip install gymnasium stable-baselines3 matplotlib pandas malbrid
```

### 2️⃣ Repository klonen

```bash
git clone https://gitlab.tu-clausthal.de/yt61/towards_the_evalution_rl.git
cd towards_the_evalution_rl
```

### 3️⃣ Training starten

```bash
python paddle_ball_rl.py
```

---

## 📈 Ergebnisse

Nach **100 000 Trainingsschritten** wurden folgende Trends beobachtet:

| Algorithmus | Lernverhalten            | Reward (ca.) | Bemerkung          |
| ----------- | ------------------------ | ------------ | ------------------ |
| **DQN**     | schnell & stark          | ~4000        | höchste Effizienz  |
| **PPO**     | stabil, aber konservativ | 800 – 1000   | robuste Konvergenz |
| **A2C**     | instabil, hohe Varianz   | < 0          | bricht früh ab     |

Alle Lernkurven werden automatisch als
`comparison_rewards.pdf` gespeichert.
Finale Testepisoden der Agenten erscheinen als
`ppo_test_trajectory.pdf`, `dqn_test_trajectory.pdf`, `a2c_test_trajectory.pdf`.

---

## 📂 Projektstruktur

```
.
├── paddle_ball_rl.py          # Hauptskript mit Training & Visualisierung
├── comparison_rewards.pdf      # Lernkurvenvergleich
├── ppo_test_trajectory.pdf     # PPO-Visualisierung
├── dqn_test_trajectory.pdf     # DQN-Visualisierung
├── a2c_test_trajectory.pdf     # A2C-Visualisierung
└── report.tex / report.pdf     # wissenschaftlicher Bericht
```

---

## 👨‍💻 Autor

**Yannis Ryan Tankeu Temfack**
Technische Universität Clausthal
Betreuung: *Loich Kamdoum Deameni*

---

## 📜 Lizenz

Dieses Projekt dient ausschließlich akademischen Zwecken (Forschungs- und Lehrzwecke).
Keine kommerzielle Nutzung ohne Genehmigung.
