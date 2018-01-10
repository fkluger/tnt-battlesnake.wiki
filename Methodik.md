# Training

Das Training findet im Simulator statt, da das Training mit der echten Battlesnake-Umgebung zu lange dauert.

# Simulator
Um Erfahrungen im Umgang mit DQN zu sammeln, soll der Schwierigkeitsgrad des Simulators in folgenden Stufen anpassbar sein.

1. Einfaches _Snake_
2. _Snake_ mit statischen zufälligen Hindernissen
3. _Snake_ mit beweglichen zufälligen Hindernissen
4. _Snake_ mit beweglichen Gegnern
5. _Snake_ mit beweglichen Gegnern mit ablaufender Lebenszeit (Battlesnake)

# DQN

Es soll möglich sein, die [DQN-Erweiterungen](https://github.com/fkluger/tnt-battlesnake/wiki/Linksammlung#dqn-erweiterungen) einzeln hinzuzufügen. Damit lassen sich eventuelle Fehler in der Implementierung leichter finden.

Die folgenden Metriken sind eventuell hilfreich beim Debugging des Lernprozesses. Diese können über das [Tensorboard](https://www.tensorflow.org/get_started/summaries_and_tensorboard) visualisiert werden:

* Fehler des Q-Approximation (des DQN)
* Höhe der Q-Werte des DQN
* Episodenlänge
* Rewards pro Episode