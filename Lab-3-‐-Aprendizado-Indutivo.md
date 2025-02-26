# Critério Provas
![image](https://github.com/user-attachments/assets/ff0da110-1a4a-4eac-b50c-09da05183f69)
![image](https://github.com/user-attachments/assets/5455064b-c85f-4e4a-b980-ca01278395a5)
## 1. Árvore de Decisão:  
A figura da árvore de decisão mostra como o modelo Decision Tree está classificando os alunos entre “Aprovado” e “Reprovado” com base nos atributos:

 - P1: Nota da primeira prova  
 - P2: Nota da segunda prova  
 - PercFalta: Percentual de faltas
### Estrutura e Interpretação
 - Raiz (nó inicial):
O primeiro critério de divisão (split) é P2 <= 4.5, com um total de 307 amostras. A árvore escolhe essa variável porque, estatisticamente, ela oferece a melhor separação entre os alunos aprovados e reprovados.

 - Nós seguintes:
A árvore vai se ramificando, utilizando principalmente os atributos P2 e PercFalta (e em alguns pontos, P1) para separar os dados. Cada divisão reduz a entropia, isto é, aumenta a pureza dos nós filhos em relação à classe.

 - Folhas (nós terminais):
Quando a árvore chega a um nó onde todas (ou quase todas) as instâncias pertencem a uma única classe, ela define esse nó como terminal. Nesse ponto, o modelo prevê sempre a mesma classe para qualquer nova instância que caia nesse caminho de decisão.
  
## 2. Matriz Confusão:  
A matriz confusão apresentou resultados esperados, acertando as previsões com 71 aprovados e 234 reprovados  

# Partidas de Tenis
![image](https://github.com/user-attachments/assets/0a7f3c45-17db-4000-bfdc-8cb15db75a81)
![image](https://github.com/user-attachments/assets/f66f701e-8c74-403d-8f3c-c17519a85cbf)
## 1. Árvore de Decisão  
A imagem da árvore de decisão mostra como o algoritmo classifica as instâncias entre “SIM” e “NAO" com base nos atributos:  
 - Tempo
 - Temperatura
 - Umidade
 - Vento  
### Estrutura e Interpretação  
 - Nó Raiz (Umidade):
O primeiro atributo escolhido para dividir os dados foi Umidade (por exemplo, se é Alta ou Normal). Isso significa que a umidade tem grande poder de separação entre jogar ou não.

 - Divisões Subsequentes:

   - Após verificar a Umidade, a árvore avalia Tempo (Sol, Nublado ou Chuva) e Vento (Fraco ou Forte).  
   - Geralmente, “Nublado” está muito associado à classe “SIM”, enquanto “Sol” e “Chuva” podem variar conforme outras condições (Umidade, Vento, etc.).  
 - Nós Finais (Folhas):
Quando a árvore atinge um nó em que todas (ou quase todas) as instâncias pertencem a uma mesma classe, ela para de se ramificar. Nesse dataset, cada nó terminal classifica como SIM ou NAO, de acordo com as condições climáticas que levaram até ali.
## 2. Matriz Confusão:  
A matriz confusão apresentou resultados esperados, acertando as previsões com 5 SIM e 9 NAO