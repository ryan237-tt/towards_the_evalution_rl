# Towards the Evaluation of Reinforcement Learning
## Vergleich von PPO, DQN und A2C am Paddle-Ball-System

## Projektbeschreibung

Dieses Projekt untersucht die Leistungsfähigkeit der Reinforcement-Learning-Algorithmen PPO, DQN und A2C bei der Lösung eines physikalischen Steuerungsproblems. Das zugrunde liegende Paddle-Ball-System erfordert, dass ein Agent einen fallenden Ball mit einem Paddle trifft und ihn möglichst lange im oberen Bereich hält.

Die Umgebung wurde in Python mithilfe des Malbrid-Simulators modelliert und als Gymnasium-Environment implementiert. Ziel ist der Vergleich von Lernverhalten, Stabilität und Effizienz der drei Methoden.

## Technischer Überblick

**Programmiersprache:** Python 3.10+  
**Bibliotheken:** `stable-baselines3`, `gymnasium`, `malbrid`, `matplotlib`, `pandas`

**Untersuchte Algorithmen:**
- PPO: On-Policy-Verfahren mit Clipping
- DQN: Wertbasiertes Off-Policy-Lernen mit Replay Buffer
- A2C: On-Policy-Actor-Critic-Ansatz mit parallelen Umgebungen

## Umgebung (PaddleBallEnv)

**Zustandsvariablen:**  
`[Ball_Position, Ball_Geschwindigkeit, Paddle_Position]`

**Aktionen:**  
`0 = keine Aktion`  
`1 = Paddle nach oben bewegen`

**Reward-Funktion:**
- +15 bei korrektem Schlag  
- −5 bei Fehlversuch  
- +0.5 für frühes Positionieren  
- −1 bis −2 für unnötige Bewegungen  
- Clipping auf [−10, 10]

## Installation und Ausführung

### 1. Abhängigkeiten installieren

```bash
pip install gymnasium stable-baselines3 matplotlib pandas malbrid
