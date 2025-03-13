# Apenas um criterio de entrada
## Graficos Trapezoidais
![image](https://github.com/user-attachments/assets/1e46fec4-bb2a-4349-895d-068b15181df5)
![image](https://github.com/user-attachments/assets/2cc3b1b8-1327-4824-8a97-09290e13fa72) 
### Conclusões principais

- **Regiões de transição (2–4 e 4–6–8)**  
  São as mais sensíveis, pois há sobreposição entre os conjuntos de entrada.  
  Nesses intervalos, pequenas variações em “calorias” podem resultar em combinações de regras distintas (**leve/medio** ou **medio/pesado**), gerando saídas intermediárias.

- **Faixas puras (0–2 e 8–10)**  
  São menos sensíveis, pois apenas um conjunto fuzzy domina completamente, levando a uma saída bem definida (**leve** ou **pesado**, respectivamente).

- **Sobreposição das funções de pertinência de saída**  
  - “leve”/“medio” em 4–6  
  - “medio”/“pesado” em 8–10  
  Essa sobreposição reforça a transição gradativa no valor de “peso”, evitando saltos bruscos.

Em síntese, o sistema fuzzy **suaviza** as transições entre “pouco”, “razoavel” e “bastante” calorias, refletindo-se em valores de “peso” que passam gradualmente de **“leve”** a **“medio”** e depois a **“pesado”**. As faixas onde há duas (ou até três) funções de entrada ativas simultaneamente são justamente onde o sistema é **mais sensível** a variações de “calorias”, pois qualquer pequena mudança na pertinência pode deslocar a saída para outro conjunto de “peso”.


## Graficos triangulares
![image](https://github.com/user-attachments/assets/a96cf630-04cb-4dd7-b499-e1a44a315a8b)
![image](https://github.com/user-attachments/assets/85042b0a-8292-44a6-acf5-d39959a701af) 

### Conclusões principais

### Regiões de sobreposição
- **Entre 2 e 4 calorias** (“pouco” e “razoavel”): a saída tende a misturar **“leve”** e **“medio”**.  
- **Entre 4 e 8 calorias** (“razoavel” e “bastante”): a saída tende a misturar **“medio”** e **“pesado”**.

> Nessas faixas, o sistema é mais sensível a pequenas mudanças na entrada, pois **dois conjuntos** de entrada estão ativos ao mesmo tempo.

---

### Regiões puras
- **0 a ~2 calorias**: somente **“pouco”** → **“leve”**.  
- **Acima de ~8 calorias**: somente **“bastante”** → **“pesado”**.

> Nessas faixas, a variação de calorias não altera o conjunto dominante, resultando em **pouca sensibilidade**.

---

### Transições suaves
As **funções triangulares** proporcionam **mudanças lineares** de pertinência, fazendo a saída mudar gradualmente (em vez de saltos bruscos) à medida que se atravessam os pontos de sobreposição.

---

**Em resumo**, o uso de funções triangulares deixa bem demarcados os picos de cada conjunto:
- Para calorias: **1**, **5** e **8**.  
- Para peso: **2**, **7** e **11**.

As transições lineares nas zonas de sobreposição são exatamente onde ocorrem as **maiores sensibilidades** do sistema.

## Graficos Gaussianos
![image](https://github.com/user-attachments/assets/b6105b88-9696-4172-9ece-f4a660cb05f3)
![image](https://github.com/user-attachments/assets/95616a52-8e5e-4989-b0a1-1ae2bbebe9ba)
## Conclusões

### Transições ainda mais suaves
As **funções gaussianas** não apresentam trechos lineares ou platôs. Assim, a passagem entre os conjuntos de entrada ocorre de forma **contínua** e **gradual**. Dessa forma, pequenas variações em “calorias” geram variações igualmente pequenas nos graus de pertinência, sem pontos de inflexão abruptos.

---

### Zonas de sobreposição amplas
Com **desvio padrão = 2**, cada gaussiana cobre uma **faixa considerável** do universo de discurso. Por isso, há **regiões extensas** onde dois (ou até três) conjuntos de entrada apresentam pertinência significativa. Nessas faixas, o sistema se mostra **mais sensível**, pois a saída passa a ser uma combinação das regras associadas.

---

### Faixas dominantes
- **Próximo a 0–2 calorias**: “pouco” domina → saída tende a **“leve”**.  
- **Próximo a 8–10 calorias**: “bastante” domina → saída tende a **“pesado”**.  
- **Entre esses extremos**, “razoavel” (ou sobreposições com “pouco” e “bastante”) levam a uma transição gradual rumo a **“medio”** ou **“pesado”**.

---

### Suavização final
A **sobreposição das gaussianas de saída** (leve, medio, pesado) reforça a transição gradual dos valores de “peso”. Não há saltos bruscos; a **defuzzificação** tende a fornecer valores **intermediários** quando duas regras estão simultaneamente ativas.

---

**Em suma**, as **funções gaussianas** tornam o sistema **muito mais contínuo** e **suave**, com **maior zona de mistura** entre os conjuntos. Por isso, a sensibilidade aumenta **nas faixas centrais**, onde as gaussianas se sobrepõem significativamente.

# Dois criterios de entrada

## Graficos Trapezoidais
![image](https://github.com/user-attachments/assets/bf40fb44-ae7f-495f-9a87-dba7e5d4a648)
![image](https://github.com/user-attachments/assets/1f8fb62d-bb52-4534-b8b2-bfda4429b543)
![image](https://github.com/user-attachments/assets/f1a0d0ab-bc72-4188-ac98-2a4a59ca5c98)
## Conclusões gerais 

- **Zonas de transição das funções trapezoidais** (por exemplo, 2–4, 4–6, 6–8 em cada variável) são **regiões sensíveis**, pois há **sobreposição** de conjuntos (*pouco* ↔ *razoavel* ↔ *bastante*).

- **Interações entre regras** geram ainda mais sensibilidade quando **duas ou mais regras** disparam ao mesmo tempo, especialmente:  
  - **Regra 2 (“medio”) vs. Regra 4 (“pesado”)** ao combinar  
    - (calorias = pouco + ativFisica = pouco)  
    - (calorias = bastante + ativFisica = bastante)  
  - **Regra 1 (“leve”) vs. Regra 4 (“pesado”)** ao combinar  
    - (calorias = pouco + ativFisica = bastante)  
    - Pequenas mudanças em calorias podem migrar de “pouco” para “razoavel/bastante” e alterar significativamente a saída.

- **Faixas puras** (por exemplo, calorias muito baixas < 2 e ativFisica muito alta > 6) podem ativar apenas uma regra com força total (Regra 1 → “leve”), resultando em **pouca sensibilidade**. Porém, ao **sair** dessa faixa e **entrar** em sobreposição, a sensibilidade **cresce**.

- A **defuzzificação** (geralmente por centroide) **combina** todos os graus de ativação de “leve”, “medio” e “pesado”. Quando **duas regras entram em conflito**, o resultado pode cair numa **faixa intermediária** de “peso”, **aumentando** a responsividade a pequenas mudanças nas entradas.

---

### Em resumo:
1. As **trapezoides** tornam bem definidas as **regiões centrais** (onde a pertinência é 1) e as **regiões de transição** (declives).  
2. **Quanto mais sobreposição** entre “pouco”, “razoavel” e “bastante” (para cada entrada), **maior** a sensibilidade no sistema.  
3. A presença de **duas entradas** e regras que combinam **OU/E** pode criar situações de **conflito** na saída, o que reforça a sensibilidade nas **faixas de fronteira**.

## Graficos Triangulares
![image](https://github.com/user-attachments/assets/0cb3c6f5-dfb9-4418-ad60-08699c31eeed)
![image](https://github.com/user-attachments/assets/a14d7e14-cbea-471e-9516-69267e95a2fb)
![image](https://github.com/user-attachments/assets/158bdfb7-f217-4a03-b6fd-c8b5b5e7f180)
###  Conclusões principais

1. **Transições lineares mais diretas**  
   As triangulares apresentam subidas e descidas **constantes**, sem platôs. Pequenas variações em torno dos pontos de pico (ou das fronteiras) resultam em alterações **lineares** de pertinência.

2. **Zonas de sobreposição**  
   Quando calorias e/ou ativFisica se encontram em faixas de transição (por exemplo, 2–4 ou 4–8), **dois conjuntos** podem ter pertinência significativa, ativando **várias regras** simultaneamente. Nesses casos, o sistema é **mais sensível**.

3. **Faixas puras**  
   Em regiões onde só um conjunto domina (por exemplo, calorias < 2 e ativFisica > 6, ou calorias > 8 e ativFisica < 2), a saída tende a ser bem definida (leve ou pesado) e menos sensível a pequenas flutuações.

4. **Defuzzificação**  
   Quando duas ou mais regras se ativam, a saída final é um **compromisso** (tipicamente via método do centroide). Se houver conflito (ex.: “medio” vs. “pesado”), a saída se posiciona em valores intermediários de “peso”, dependendo da **intensidade** de cada pertinência.

**Em suma**, o uso de funções **triangulares** para “calorias”, “ativFisica” e “peso” proporciona **transições lineares** e **zonas bem definidas** de sobreposição, onde a sensibilidade do sistema é maior. Já nas **faixas puras**, a dominância de um único conjunto fuzzy torna o sistema menos sensível a pequenas variações.

## Graficos Gaussianos
![image](https://github.com/user-attachments/assets/6b5f64e5-986b-42ad-8505-da9bea7e267f)
![image](https://github.com/user-attachments/assets/4ab79c1c-de2f-4cc9-b0e4-dd0ffc5014af)
![image](https://github.com/user-attachments/assets/f1556c5d-1689-40cf-8c12-6d68871e28f5)
### Conclusões Principais 

1. **Suavidade nas transições**  
   As gaussianas oferecem **transições contínuas** sem pontos de quebra. Isso significa que não há saltos bruscos no grau de pertinência.

2. **Sobreposições maiores**  
   Devido ao desvio padrão, é comum termos mais de um conjunto com pertinência considerável em uma mesma faixa de valor. Isso **aumenta** a **sensibilidade**, pois qualquer pequena variação pode alterar a intensidade relativa de cada conjunto.

3. **Faixas dominantes**  
   Mesmo com gaussianas, há pontos em que um conjunto é claramente dominante (pico). Porém, a “cauda” das outras gaussianas pode ainda ter alguma influência, mantendo um **grau de ativação** não desprezível.

4. **Conflitos e defuzzificação**  
   Quando duas (ou mais) regras disparam saídas diferentes (por ex., “medio” vs. “pesado”), o valor final de “peso” tende a ficar **no meio-termo**. Isso confere **estabilidade** ao sistema, mas também **maior sensibilidade** se a pertinência de cada conjunto variar levemente.

**Em resumo**, as **funções gaussianas** fazem o sistema **muito contínuo** e **suave**, com **extensas regiões de sobreposição** onde duas ou três regras podem ser ativadas ao mesmo tempo. Consequentemente, a **sensibilidade** é alta nas faixas centrais (onde as gaussianas se intersectam), pois qualquer variação pequena em “calorias” ou “ativFisica” pode deslocar o equilíbrio entre “leve”, “medio” e “pesado”.
