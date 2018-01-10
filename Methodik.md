# Training

Das Training findet im Simulator statt, da das Training mit der echten Battlesnake-Umgebung zu lange dauert.

Der Algorithmus sieht wie folgt aus. Eine `experience` ist hier ein Tupel `(state, action, reward, next_state, terminal)`.
```
1. Initialize empty replay memory and random Q-Network.
2. Perform forward-pass of the current state through the Q-Network.
3. Either perform a random action or perform the action with the highest computed Q-Value.
    - This depends on the used exploration strategy (Epsilon-greedy or NoisyNets).
4. Store experience in replay memory.
5. Sample one experience from replay memory.
6. Fit the Q-Network to the experience.
7. Repeat 2-6 till Q-Network converges.
```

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

* Fehler der Q-Approximation (des DQN)
* Höhe der Q-Werte des DQN
* Episodenlänge
* Rewards pro Episode