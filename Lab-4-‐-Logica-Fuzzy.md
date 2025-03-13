## Apenas um criterio de entrada
### Graficos Trapezoidais
![image](https://github.com/user-attachments/assets/1e46fec4-bb2a-4349-895d-068b15181df5)
![image](https://github.com/user-attachments/assets/2cc3b1b8-1327-4824-8a97-09290e13fa72) 
 
 1 - Regiões de transição (2–4 e 4–6–8) são as mais sensíveis, pois há sobreposição entre conjuntos de entrada. Nesses pontos, mudanças pequenas em “calorias” podem resultar em combinações de regras distintas (leve/medio ou medio/pesado), gerando saídas intermediárias.
 
 2 - Faixas puras (0–2 e 8–10) são menos sensíveis, pois apenas um conjunto fuzzy domina completamente, levando a uma saída bem definida (leve ou pesado, respectivamente). 

 3 - A sobreposição das funções de pertinência de saída (“leve”/“medio” em 4–6 e “medio”/“pesado” em 8–10) reforça essa transição gradativa no valor de peso, evitando saltos bruscos. 

Em síntese, o sistema fuzzy suaviza as transições entre “pouco”, “razoavel” e “bastante” calorias, refletindo-se em valores de “peso” que passam gradualmente de “leve” a “medio” e depois a “pesado”. As faixas onde há duas (ou até três) funções de entrada ativas simultaneamente são justamente onde o sistema é mais sensível a variações de “calorias”, pois qualquer pequena mudança na pertinência pode deslocar a saída para outro conjunto de “peso”.

### Graficos triangulares
![image](https://github.com/user-attachments/assets/a96cf630-04cb-4dd7-b499-e1a44a315a8b)
![image](https://github.com/user-attachments/assets/85042b0a-8292-44a6-acf5-d39959a701af) 

 1 - Regiões de sobreposição 

Entre 2 e 4 calorias (“pouco” e “razoavel”): saída tende a misturar “leve” e “medio”. 

Entre 4 e 8 calorias (“razoavel” e “bastante”): saída tende a misturar “medio” e “pesado”.
Nesses intervalos, o sistema é mais sensível a pequenas mudanças na entrada, pois dois conjuntos de entrada estão ativos.
