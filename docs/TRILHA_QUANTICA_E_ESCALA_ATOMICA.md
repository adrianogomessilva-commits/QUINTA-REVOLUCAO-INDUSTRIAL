# Trilha de pesquisa — Física quântica e escala atômica

**Programa relacionado:** GENIALIDADE — Quinta Revolução Industrial  
**Projeto educativo de origem:** Revolução Atômica e Quântica (GENIALIDADE-PRATA, PRATA-2026-007)  
**Estado:** trilha de pesquisa e educação em desenvolvimento; simuladores em software com 55 testes automatizados aprovados e comparação do modelo do hidrogênio com dez linhas NIST (Lyman e Balmer); sem laboratório físico ou integração industrial.

## 1. Propósito

Organizar uma trilha científica progressiva que conecte a compreensão da matéria em escala atômica aos fundamentos da física quântica e às tecnologias que usam propriedades quânticas. A finalidade é exclusivamente científica, educativa e civil, em caráter pacífico, sem desenvolvimento ou adaptação para fins militares ou bélicos.

O projeto educativo continua independente e preserva seu próprio repositório, catálogo, histórico e critérios de validação. A relação com a Quinta Revolução Industrial é uma contribuição potencial em aprendizagem, divulgação científica e simulação computacional — não uma declaração de capacidade industrial.

## 2. Duas frentes científicas conectadas

### A. Escala atômica e matéria

- Estrutura dos átomos, núcleos, elétrons e isótopos.
- Níveis de energia, transições e espectros atômicos.
- Ligações químicas, estruturas cristalinas e propriedades de materiais.
- Nanomateriais, superfícies e fenômenos em dimensões muito pequenas.
- Métodos de caracterização: espectroscopia, difração e microscopia de varredura por sonda.
- Modelagem matemática e simulações de sistemas simples.

### B. Física e tecnologias quânticas

- Estados quânticos, vetores, amplitudes e probabilidades.
- Superposição, medição, incerteza e emaranhamento.
- Qubits, portas lógicas, circuitos e modelos de computação quântica.
- Ruído, decoerência, correção de erros e limites de escalabilidade.
- Sensores quânticos, metrologia e relógios atômicos.
- Comunicação quântica, redes e criptografia pós-quântica — temas relacionados, mas tecnicamente distintos.

## 3. O que já existe

A plataforma educativa PRATA-2026-007 possui versão 1.4 com:
- fundamentos introdutórios de matéria e física quântica;
- relações de energia do fóton e de de Broglie;
- princípio da incerteza e equação de Schrödinger;
- modelo simplificado de níveis do hidrogênio;
- quatro calculadoras locais: energia de fóton, comprimento de onda de de Broglie, transição de nível do hidrogênio e limite inferior para a incerteza de momento;
- simulador de um qubit puro com portas ideais H, X, Y, Z, S e T;
- experimentos guiados H→H, H→Z→H e H→T→H, medição individual e simulação de 1.000 amostras;
- esfera de Bloch com coordenadas dinâmicas e testes de orientação do vetor;
- simulador de dois qubits com portas locais, CNOT nas duas direções, preparação do estado de Bell Φ+, medição conjunta e frequências de amostras;
- módulos matemáticos separados e testes automatizados das fórmulas, dos simuladores, das matrizes de referência, invariantes e comparação do modelo do hidrogênio com dez linhas NIST nas séries de Lyman e Balmer.

A validação mais recente do GitHub Actions é o run 50649472640, no commit 6879ffb57b5b251290976c251bb84a18642b10a4: 55 testes automatizados aprovados, zero falhas, além das verificações de sintaxe e validação estrutural. A API Cloudflare confirmou o deployment de produção b86e22c7-2640-4ad7-aa27-cdb052216f54 (https://b86e22c7.genialidade-prata.pages.dev), associado ao commit 6879ffb57b5b251290976c251bb84a18642b10a4; a rota estável do projeto é https://genialidade-prata.pages.dev/projetos/revolucao-atomica-e-quantica/. A comparação cobre cinco linhas Lyman no vácuo e cinco linhas Balmer após conversão para ar padrão pela fórmula de Peck–Reeder usada pelo NIST ASD; cada linha tem tolerância automatizada de 0,02 Å. O cache da PWA está em v19. Esses resultados verificam o software frente aos dados e testes delimitados; não validam hardware ou experimento físico. Testes visuais manuais em navegador e Android continuam pendentes.

## 4. Sequência de desenvolvimento proposta

### Fase 1 — Base científica e didática
- Revisar definições, símbolos, unidades e domínio de validade de cada fórmula.
- Vincular cada módulo a fontes identificáveis.
- Acrescentar exercícios resolvidos e exemplos que possam ser reproduzidos.
- Distinguir aproximação didática de dado experimental de referência.

**Critério de avanço:** fórmulas, unidades, exemplos e referências revisados.

### Fase 2 — Simulações quânticas básicas
- [x] Criar um simulador didático de um qubit puro.
- [x] Mostrar amplitudes, probabilidades e o efeito das portas H, X, Y, Z, S e T.
- [x] Demonstrar interferência com sequências de portas e realizar medições simuladas.
- [x] Cobrir operações principais com testes automatizados reproduzíveis.
- [x] Comparar as portas de um e dois qubits com uma referência matricial independente: matrizes 2×2, produtos de Kronecker e matrizes 4×4 de CNOT nas duas direções.
- [x] Testar invariância sob fase global, reversibilidade das portas H/X/Y/Z/S/T, tabela verdade da CNOT nas duas direções e fronteiras exatas das medições. GitHub Actions run 50646817805: 43 testes aprovados, zero falhas.
- [x] Acrescentar visualização da esfera de Bloch e explicar a fase global e as coordenadas do estado puro.
- [x] Desenvolver um simulador separado de dois qubits e preparar o estado de Bell Φ+ com Hadamard e CNOT.
- [x] Testar CNOT nas duas direções, medição conjunta, projeção de estado e frequências de amostras.
- [ ] Comparar os simuladores com uma biblioteca quântica independente e estudar estados mistos. Esta etapa é distinta da referência matricial e das invariantes matemáticas já validadas.

**Critério de avanço:** comparação matricial e invariantes matemáticas automatizadas aprovadas; comparação com biblioteca externa, visualização manual e limites científicos revisados separadamente.

### Fase 3 — Modelos de escala atômica
- Desenvolver visualizações dos níveis de energia do hidrogênio.
- [x] Comparar o modelo não relativístico simplificado com cinco comprimentos de onda da série de Lyman tabulados pelo NIST (2→1 até 6→1), com tolerância automatizada de 0,02 Å; o NIST identifica os valores abaixo de 2000 Å como comprimentos de onda no vácuo.
- [x] Ampliar a comparação para cinco linhas Balmer (3→2 até 7→2); converter as previsões do modelo do vácuo para ar padrão com a fórmula de Peck–Reeder usada pelo NIST ASD, sem misturar meios.
- Ampliar a comparação para outras séries, níveis e efeitos que o modelo didático ainda não representa.
- Estudar, depois, potenciais unidimensionais e estados ligados em exemplos controlados.
- Registrar método numérico, condições de contorno e limitações.

**Critério de avanço:** primeira comparação Lyman documentada e testada; ampliar a cobertura espectral, explicitar correções físicas ausentes e manter os limites de validade visíveis.

### Fase 4 — Materiais e aplicações
- Investigar materiais, nanostruturas e possíveis aplicações de sensores e dispositivos.
- Fazer revisão de literatura antes de selecionar um problema técnico.
- Definir dados, requisitos, riscos, critérios de aceitação e necessidade de parceiros laboratoriais.

**Critério de avanço:** problema específico, estudo de viabilidade e plano de avaliação aprovados.

### Fase 5 — Colaboração experimental, quando possível
- Identificar laboratório ou instituição com infraestrutura adequada.
- Trabalhar com protocolos, segurança, calibração, instrumentos e supervisão técnica apropriados.
- Separar resultados de simulação de resultados medidos.

**Critério de avanço:** acordo e responsabilidades formalizados, protocolo aprovado e evidência experimental rastreável.

## 5. Limites e integridade científica

- A plataforma atual é educacional; não observa, manipula ou fabrica estruturas atômicas.
- Aplicações militares ou bélicas estão fora do escopo do projeto e de suas extensões.
- Simulação não é experimento físico.
- Um modelo de hidrogênio simplificado não substitui dados espectroscópicos de alta precisão.
- Um simulador de qubits em software não é um computador quântico físico.
- Computação quântica, sensores quânticos, comunicação quântica e criptografia pós-quântica não são sinônimos.
- Toda afirmação deve indicar fonte, data, unidade, método e limite relevante.
- Não declarar descoberta, desempenho industrial, parceria, certificação ou resultado experimental sem evidência.
- O responsável humano aprova escopo, prioridades e publicação.

## 6. Fontes de referência

- NIST — Quantum Information Science: https://www.nist.gov/quantum-information-science
- NIST — Quantum Science: https://www.nist.gov/quantum-science
- NIST — Atomic Spectra Database: https://www.nist.gov/pml/atomic-spectra-database
- NIST ASD — conversão entre comprimentos de onda no ar e no vácuo: https://physics.nist.gov/PhysRefData/ASD/Html/lineshelp.html
- Peck e Reeder (1972), *Dispersion of Air*: https://doi.org/10.1364/JOSA.62.000958
- NIST — Atomic Spectroscopy Compendium, seção 19 (série de Lyman e nota sobre comprimento de onda no vácuo): https://www.nist.gov/pml/atomic-spectroscopy-compendium-basic-ideas-notation-data-and-formulas/atomic-spectroscopy-atomic
- NIST — Atomic Scale Characterization and Manipulation Laboratory: https://www.nist.gov/pml/nanoscale-device-characterization-division/quantum-nanoelectronics-group/atomic-scale
- NIST — Fundamental Physical Constants: https://physics.nist.gov/cuu/Constants/index.html
- U.S. Department of Energy — Quantum Information Science: https://www.energy.gov/topics/quantum-information-science

## 7. Relação com o programa industrial

A Quinta Revolução Industrial GENIALIDADE é o programa guarda-chuva. Esta trilha poderá contribuir com formação, cultura científica e modelos computacionais para fins civis e pacíficos, quando as contribuições forem pertinentes e verificadas. Aplicações militares ou bélicas não serão desenvolvidas nem apoiadas. Qualquer uso civil em arquitetura industrial, sensor, material ou equipamento dependerá de uma pergunta técnica definida, revisão independente e critérios de validação próprios. Consulte a [Política de uso civil e pacífico](POLITICA_DE_USO_CIVIL_E_PACIFICO.md).

**Responsável pelo projeto:** Adriano Gomes da Silva.  
**Apoio de organização e desenvolvimento:** ChatGPT (GPT-6), sob orientação humana.
