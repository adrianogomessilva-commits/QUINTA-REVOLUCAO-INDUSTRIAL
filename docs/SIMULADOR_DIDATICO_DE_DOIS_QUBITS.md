# Especificação didática — Simulador de dois qubits e estado de Bell

**Projeto de origem:** Revolução Atômica e Quântica — PRATA-2026-007  
**Programa relacionado:** GENIALIDADE — Quinta Revolução Industrial  
**Estado:** protótipo educativo em software; não representa hardware quântico ou experimento físico.

## 1. Objetivo

Estender o estudo de um qubit para um sistema composto por dois qubits, introduzindo portas controladas, estado de Bell, probabilidades conjuntas e medições correlacionadas.

## 2. Convenção de estado e base

O simulador representa um estado puro por quatro amplitudes complexas, nesta ordem:

`|ψ⟩ = α₀₀|00⟩ + α₀₁|01⟩ + α₁₀|10⟩ + α₁₁|11⟩`

O primeiro bit identifica o qubit 1; o segundo bit identifica o qubit 2. A normalização exige:

`|α₀₀|² + |α₀₁|² + |α₁₀|² + |α₁₁|² = 1`

As probabilidades de medição na base computacional são os módulos quadrados das amplitudes correspondentes.

## 3. Operações disponíveis

- Portas ideais H, X, Y, Z, S e T aplicadas separadamente a qualquer um dos dois qubits.
- CNOT com direção configurável: o qubit de controle determina se o alvo é invertido.
- Reinicialização do estado conjunto em `|00>`.
- Preparação guiada do estado de Bell `Φ+ = (|00> + |11>)/√2`.

## 4. Experimento de Bell

A sequência de preparação implementada é:

1. Começar em `|00>`.
2. Aplicar Hadamard ao qubit 1.
3. Aplicar CNOT com o qubit 1 como controle e o qubit 2 como alvo.

O estado resultante é:

`|Φ+⟩ = (|00⟩ + |11⟩)/√2`

Na base computacional, o modelo prevê:
- `P(00) = 1/2`
- `P(11) = 1/2`
- `P(01) = 0`
- `P(10) = 0`

Uma medição conjunta simulada projeta o estado no resultado selecionado. Em séries repetidas, os resultados 00 e 11 aparecem conforme as probabilidades do estado preparado.

**Cuidado de interpretação:** observar resultados correlacionados em uma única base, por si só, não demonstra experimentalmente emaranhamento. A plataforma conhece o estado porque ele foi preparado pelo modelo; uma certificação experimental exigiria protocolo de medição apropriado e dados físicos.

## 5. Medição e amostragem

A medição conjunta escolhe um dos quatro resultados usando uma amostra pseudoaleatória em `[0,1)`, ponderada pelas probabilidades do estado. O estado resultante fica projetado no vetor de base correspondente.

A simulação de várias medições calcula contagens e frequências observadas para 00, 01, 10 e 11. A amostragem repetida não altera o estado preparado.

## 6. Testes automatizados

A suíte cobre:
- estado inicial e normalização;
- portas locais em ambos os qubits;
- CNOT nas duas direções;
- preparação do estado de Bell Φ+;
- normalização após operações unitárias;
- medição individual do sistema composto e colapso;
- correlação das amostras no estado de Bell;
- rejeição de estados, portas, qubits e amostras inválidos.

Comando:

```bash
node --test tests/two-qubit-simulator.test.mjs
```

**Verificação da implementação v1.4:** GitHub Actions run 50644224867, commit 77135d78bd5331844f607870d5b5c032ce2d78d8, conclusão success; 33 testes totais da plataforma passaram. Cloudflare Pages deployment a968ca68-af81-4770-a1e9-6ec8f6e5b003 concluiu a etapa de deploy com success. Esses registros confirmam testes automatizados e publicação do software, não validam equipamento físico nem um resultado experimental.

## 7. Comparação matricial independente

Foi acrescentada ao repositório GENIALIDADE-PRATA a suíte `tests/quantum-reference-validation.test.mjs`. Ela compara os resultados dos simuladores com uma implementação matemática separada, baseada em matrizes explícitas:

- matrizes 2×2 para H, X, Y, Z, S e T no simulador de um qubit;
- produtos de Kronecker para aplicar cada porta localmente ao primeiro ou ao segundo qubit;
- matrizes 4×4 independentes para CNOT nas duas direções;
- vários vetores de entrada com amplitudes complexas e comparação numérica com tolerância explícita.

O GitHub Actions run `50646000305`, commit `78636f407d0ac0e7930f14d0e89f2b517ebfb1a6`, concluiu com sucesso: 37 testes passaram e nenhum falhou. Esta é uma comparação matemática independente por matrizes, não uma comparação com uma biblioteca quântica externa nem uma validação experimental.

## 8. Limites atuais

O modelo é limitado a dois qubits puros e portas ideais. Não implementa:
- mais de dois qubits;
- estados mistos e matrizes densidade;
- decoerência, ruído de portas ou erros de leitura;
- correção de erros quânticos;
- fontes físicas de fótons, íons, circuitos supercondutores ou outro hardware;
- protocolo experimental para certificar emaranhamento;
- gerador de números aleatórios certificado para uso criptográfico.

O protótipo é um simulador matemático educativo. Não é computador quântico, laboratório ou demonstração física.

## 9. Próximos passos

1. Comparar a implementação com uma biblioteca quântica independente e documentar eventuais diferenças.
2. Adicionar outros estados de Bell e exercícios guiados.
3. Desenvolver testes de separabilidade e medidas em bases alternativas.
4. Estudar estados mistos e ruído somente após documentar o modelo puro.
5. Aumentar o número de qubits apenas com análise de complexidade, testes e limites computacionais.

**Responsável pelo projeto:** Adriano Gomes da Silva.  
**Apoio de organização e desenvolvimento:** ChatGPT (GPT-6), sob orientação humana.

## Finalidade civil e pacífica

Este simulador é um recurso matemático e educativo para compreender estados de dois qubits, portas ideais, CNOT, correlações e medição. Seu uso é exclusivamente civil, científico e educativo. Não desenvolver, adaptar, integrar ou validar aplicações militares ou bélicas. Consulte a [Política de uso civil e pacífico](POLITICA_DE_USO_CIVIL_E_PACIFICO.md).
