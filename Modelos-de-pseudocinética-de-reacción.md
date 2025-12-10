1. Concepto:

La pseudocinética se refiere a la simplificación matemática de la cinética de una reacción química en el cual se “abrevia” la ley de velocidad real asumiendo que la concentración de uno o más reactivos permanece prácticamente constante durante el experimento. Esta aproximación permite que una reacción compleja se comporte como si fuera de orden menor o más simple, típicamente de primer orden.

La pseudocinética no modifica el mecanismo real; únicamente facilita el análisis cinético bajo condiciones experimentales específicas.

Por ejemplo: cuando una reacción global tiene una ley que depende de más de un reactivo —puede ser rate = k[A][B] — pero uno de los reactivos (digamos B) está en gran exceso y por tanto su concentración varía muy poco durante el experimento, puede tratarse como constante. En ese caso la ley aparente se reduce a:

rate=k’[A]

con k’=k[B]0​. Esta es una reacción de pseudo-primer orden.

2. Utilidad y Limitaciones

La pseudocinética es útil cuando:

2.1. Un reactivo está en gran exceso respecto a los otros:

- El reactivo en exceso no varía significativamente en el tiempo.

- Se puede tratar su concentración como una constante en la ley de velocidad.

2.2. El medio solvente participa como reactivo, por ejemplo en hidrólisis ácido o básica.

2.3. Se estudian mecanismos multietapa en los que una etapa es limitante y las otras tienen comportamiento cuasi estacionario.

2.4. Se requiere simplificar el análisis experimental, por ejemplo para determinar constantes cinéticas o aislar la influencia de un reactivo en particular.

Aunque puede llegar a ser muy útil, es importante mencionar que la pseudocinética cuenta con limitaciones en su aplicabilidad:

- Sólo es válida cuando la concentración del reactivo en exceso permanece constante, sin variaciones significativas.

- La constante aparente k’ depende de las condiciones, por lo que no describe la verdadera cinética molecular.

- No debe confundirse con el orden verdadero de la reacción.

3. Modelos Principales de pseudocinética

3.1. Pseudoprimer orden (el modelo más común)

Se aplica cuando una reacción del tipo: 
A + B → C + D

tiene B en gran exceso.

 La ley real es:

v = k[A][B]

Si [B] ≫ [A], entonces B no cambia apreciablemente y se reemplaza por una constante:

v = k[A][B] ≈ k’ [A]

donde

 k’ = k[B] es la constante de velocidad aparente o pseudoconstante.

El comportamiento cinético se vuelve de primer orden en A, aunque la reacción real sea de segundo orden.

3.2. Pseudosegundo orden

Menos común, pero aparece cuando:

- Un reactivo se mantiene constante,

- Se transforma una cinética de tercer orden en una aparente de segundo orden, o

- Se estudia adsorción química superficial (modelos cinéticos de sorción).

Ejemplo:

v = k[A][B][C]

Si [C] es constante:

v = k’[A][B] → cinética de seudosegundo orden.

3.3. Pseudocero orden

Puede aplicarse cuando:

- Un reactivo está saturado (por ejemplo, catálisis enzimática a alta concentración).

- La velocidad es independiente de la concentración del sustrato en el rango estudiado.

Ejemplo :

Enzimas trabajando en régimen de saturación:

v ≈ vmax (constante)

3.4. Modelo de pseudoestado estacionario (SSA, Steady-State Approximation)

Este modelo es fundamental en cinética de mecanismos multietapa, especialmente en:

- Cinética enzimática (modelo de Michaelis–Menten)

- Reacciones de radicales libres

- Polimerización

Se asume que la concentración de un intermedio reactivo permanece casi constante:

 d[intermedio]/dt ≈ 0

Permite obtener leyes de velocidad simplificadas para mecanismos complejos.

3.5. Pseudoequilibrio

Se emplea cuando la primera etapa de una reacción es muy rápida y establece un equilibrio previo seguido por una etapa lenta:

A + B ⇌ (rápido) C

 C → (lento) productos

El equilibrio rápido se usa para expresar la concentración de C en función de A y B. Permite simplificar el modelo a una ley de velocidad efectiva.

Fuentes:

[1] J. Eilertsen, S. Schnell y S. Walcher, “The Michaelis–Menten Reaction at Low Substrate Concentrations: Pseudo‐First‐Order Kinetics and Conditions for Timescale Separation,” Bulletin of Mathematical Biology, vol. 86, Art. no. 16, 2024. Disponible en: https://pmc.ncbi.nlm.nih.gov/articles/PMC11069484/

[2] D. Harvey, “Review of Chemical Kinetics,” en Analytical Chemistry 2.1, LibreTexts, 2016. Disponible en:[ https://chem.libretexts.org/](https://chem.libretexts.org/)

[3] N. S. Walcher et al., “A geometric analysis of the quasi-steady-state approximation in enzyme kinetics,” arXiv preprint arXiv:1509.03153, 2015. Disponible en: https://arxiv.org/abs/1509.03153

[4] “Enzymes: Basic Concepts and Kinetics,” docslib.org, capítulo 8. Disponible en:[ https://docslib.org/doc/3919362/chapter-8-enzymes-basic-concepts-and-kinetics](https://docslib.org/doc/3919362/chapter-8-enzymes-basic-concepts-and-kinetics?utm_source=chatgpt.com)
