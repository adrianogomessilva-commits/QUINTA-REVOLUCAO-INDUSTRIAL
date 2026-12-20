# Especificação didática — Simulador de um qubit

**Projeto de origem:** Revolução Atômica e Quântica — PRATA-2026-007  
**Programa relacionado:** GENIALIDADE — Quinta Revolução Industrial  
**Estado:** protótipo educativo em software com visualização da esfera de Bloch; não representa hardware quântico.

## 1. Objetivo

Oferecer uma experiência reproduzível para estudar a representação matemática de um sistema quântico de dois níveis, a aplicação de portas unitárias e a relação entre amplitudes e probabilidades de medição.

## 2. Estado vetorial

O simulador representa um qubit puro por:

`|ψ⟩ = α|0⟩ + β|1⟩`

onde α e β são amplitudes complexas e obedecem à normalização:

`|α|^2 + |β|^2 = 1`

Na base computacional, as probabilidades previstas são:

- `P(0) = |α|^2`
- `P(1) = |β|^2`

O módulo normaliza o estado recebido antes de aplicar portas e calcular probabilidades. Estados nulos, amplitudes não finitas e amostras inválidas são rejeitados.

## 3. Portas implementadas

As operações são matrizes unitárias ideais aplicadas ao vetor de estado.

- **Hadamard (H):** transforma `|0>` em uma superposição equilibrada e permite demonstrar interferência.
- **Pauli-X:** troca as amplitudes de `|0>` e `|1>`.
- **Pauli-Y:** aplica a transformação com fatores imaginários `i` e `-i`.
- **Pauli-Z:** inverte a fase da amplitude associada a `|1>`.
- **S:** aplica fase `i` ao componente `|1>`.
- **T:** aplica fase `e^(iπ/4)` ao componente `|1>`.

As portas são aplicadas a estados ideais, sem modelar perdas, imperfeições de hardware ou ruído ambiental.

## 4. Experimentos guiados incluídos

1. **H → H:** duas Hadamard retornam `|0>`.
2. **H → Z → H:** a mudança de fase altera a interferência e leva a `|1>`.
3. **H → T → H:** a fase relativa é convertida em probabilidades desiguais na base computacional:

   - `P(0) = (2 + √2)/4`
   - `P(1) = (2 - √2)/4`

Essas sequências são exemplos matemáticos com portas ideais e estado inicial definido como `|0>`.

## 5. Medições

### Medição individual

Uma amostra pseudoaleatória uniforme em `[0,1)` é comparada com `P(0)`. O resultado selecionado é 0 ou 1. O estado retornado é projetado no estado correspondente, simulando o postulado de medição na base computacional.

### Série de amostras

A função de múltiplas amostras repete o sorteio e retorna contagens e frequências observadas. Por padrão, a interface executa 1.000 amostras. Essa operação não altera o estado preparado.

As frequências observadas podem variar entre execuções; elas são estimativas aleatórias, não uma nova previsão teórica nem resultado experimental.

## 6. Testes automatizados

A suíte cobre:
- estado inicial e normalização;
- superposição de Hadamard;
- reversibilidade de H→H;
- interferência em H→Z→H e H→T→H;
- efeitos das portas X, Y, Z, S e T;
- medição com fonte aleatória controlável;
- frequências de uma amostra determinística;
- rejeição de estados, portas e valores aleatórios inválidos.

Comando:

```bash
node --test tests/qubit-simulator.test.mjs
```

## 7. Visualização da esfera de Bloch

O vetor de Bloch é calculado pelas amplitudes normalizadas:

- `x = 2 Re(conj(α) β)`
- `y = 2 Im(conj(α) β)`
- `z = |α|² − |β|²`

Para estados puros de um qubit, o vetor tem norma unitária, salvo pequenos erros de arredondamento numérico. A página usa uma projeção visual em duas dimensões para representar a orientação; não é uma vista tridimensional interativa nem uma imagem física.

A fase global não altera o vetor de Bloch. A fase relativa altera sua orientação e pode mudar probabilidades após outras portas, como demonstrado por H→T→H.

## 8. Limites atuais

O protótipo é limitado a um qubit puro e portas ideais. Não implementa:
- sistemas de dois ou mais qubits;
- emaranhamento;
- estados mistos e matrizes densidade;
- ruído, decoerência ou correção de erros;
- controle de hardware, calibração ou aquisição de dados experimentais;
- garantia criptográfica da fonte aleatória.

Não chamar esta ferramenta de computador quântico físico, simulador de laboratório ou demonstração experimental. Seu uso é exclusivamente educativo e civil, sem finalidade militar ou bélica.

## 9. Próximos passos técnicos

1. Comparar a implementação com uma segunda implementação independente e casos de referência.
2. Comparar a esfera de Bloch com uma implementação de referência e testar casos adicionais.
3. O modelo didático de dois qubits já está documentado separadamente em [Simulador de dois qubits e estado de Bell](SIMULADOR_DIDATICO_DE_DOIS_QUBITS.md); continuar a revisão independente de suas operações e medições.
4. Só então avaliar simulação de ruído e comparação com hardware ou plataformas de pesquisa disponíveis.
5. Documentar custo computacional e limites antes de expandir o número de qubits.

**Responsável pelo projeto:** Adriano Gomes da Silva.  
**Apoio de organização e desenvolvimento:** ChatGPT (GPT-6), sob orientação humana.
