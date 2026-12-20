# Proposta de piloto 01 — Painel de Eficiência de Processos e Impacto Humano

**Versão:** 0.1  
**Data do registro:** 20 de dezembro de 2026  
**Estado:** proposta para revisão humana; não aprovada, não implementada e não validada.  
**Programa:** GENIALIDADE — Quinta Revolução Industrial  
**Responsável pelo projeto:** Adriano Gomes da Silva

## 1. Objetivo

Desenhar um demonstrador digital pequeno que organize indicadores básicos de um processo produtivo e ajude uma pessoa a observar consumo de recursos, produtividade, qualidade e aspectos humanos em conjunto.

O piloto começa exclusivamente com **dados sintéticos (inventados para teste)**. Ele serve para demonstrar organização de dados, cálculos reproduzíveis, visualização e documentação. Não representa uma fábrica real, não controla equipamentos e não prova ganhos de eficiência.

## 2. Problema que o demonstrador pretende explorar

Indicadores de produção costumam ser analisados separadamente. O demonstrador pretende colocar, na mesma leitura, perguntas como:

- Quanto foi produzido por hora de operação?
- Quanta energia e água foram utilizadas por unidade aprovada?
- Qual proporção das unidades produzidas foi aprovada?
- Qual proporção do material de entrada foi registrada como perda?
- Há observações humanas ou de segurança que precisam de investigação, sem transformar pessoas em pontuações?

O painel não deve reduzir uma situação complexa a um único número de “desempenho”.

## 3. Limites do primeiro piloto

### Incluído

- Um processo fictício e um conjunto pequeno de registros por período.
- Importação inicial por CSV ou JSON, depois de definido o formato.
- Validação de campos, tipos, unidades, intervalos e dados ausentes.
- Cálculo dos indicadores descritos neste documento.
- Tabelas e gráficos simples com fórmulas transparentes.
- Identificação visível de que todos os dados são sintéticos.
- Relatório que permita reproduzir cada cálculo a partir dos valores de entrada.

### Fora do escopo

- Conexão com máquinas, sensores, PLC, SCADA ou sistemas industriais.
- Comandos de controle, automação operacional ou atuação sobre processos físicos.
- Uso de dados pessoais ou avaliação individual de trabalhadores.
- Classificação punitiva de operadores, equipes ou turnos.
- Previsões, recomendações automáticas ou alegações de inteligência artificial.
- Estimativas de emissões sem fatores de emissão documentados e apropriados.
- Alegações de economia, produtividade real, segurança certificada ou impacto comprovado.
- Integração automática com outros repositórios do ecossistema.

## 4. Modelo de dados mínimo

Cada registro representa um período de observação e contém:

| Campo | Unidade / formato | Regra |
|---|---|---|
| `period_id` | texto | Identificador não pessoal e único no conjunto |
| `process_id` | texto | Identificador do processo fictício |
| `source_type` | `synthetic`, `public` ou `approved_real` | Obrigatório; a primeira versão aceita somente `synthetic` |
| `operating_hours` | hora | Número não negativo |
| `units_total` | unidade | Total produzido, inteiro não negativo |
| `units_approved` | unidade | Inteiro entre zero e `units_total` |
| `energy_kwh` | kWh | Energia medida ou simulada, não negativa |
| `water_liters` | litro | Água medida ou simulada, não negativa |
| `material_input_kg` | kg | Material de entrada, não negativo |
| `material_loss_kg` | kg | Perda registrada, entre zero e a entrada |
| `human_context_note` | texto curto opcional | Contexto não identificável; sem nomes ou dados pessoais |

Regras de integridade: valores ausentes devem permanecer ausentes, não ser convertidos em zero. Denominadores iguais a zero tornam o indicador não calculável naquele registro. Valores negativos, unidades incompatíveis ou relações impossíveis devem gerar erro de validação, nunca correção silenciosa.

## 5. Indicadores e fórmulas

1. **Produtividade aprovada** = unidades aprovadas ÷ horas de operação.  
   Unidade: unidades aprovadas por hora.

2. **Intensidade energética** = kWh consumidos ÷ unidades aprovadas.  
   Unidade: kWh por unidade aprovada.

3. **Intensidade hídrica** = litros de água ÷ unidades aprovadas.  
   Unidade: litros por unidade aprovada.

4. **Taxa de aprovação** = unidades aprovadas ÷ unidades totais × 100.  
   Unidade: percentual.

5. **Taxa de perda de material** = kg de perda ÷ kg de entrada × 100.  
   Unidade: percentual.

Os cálculos devem manter precisão interna e arredondar apenas na apresentação. O relatório deve exibir numerador, denominador, unidade e regra de arredondamento. Comparações entre períodos só são permitidas quando processo, fronteira de medição, unidades e critérios de registro forem comparáveis.

## 6. Exemplo inteiramente sintético

Os números abaixo são fictícios e servem apenas para conferir as fórmulas. Não representam uma instalação, medição ou resultado real.

| Período | Horas | Total | Aprovadas | Energia (kWh) | Água (L) | Entrada (kg) | Perda (kg) |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | 8 | 1.000 | 960 | 480 | 7.200 | 520 | 26 |
| B | 8 | 1.100 | 1.034 | 620 | 9.300 | 600 | 42 |
| C | 7 | 950 | 931 | 470 | 6.517 | 500 | 15 |

| Período | Aprovadas/h | kWh/unidade | L/unidade | Aprovação | Perda de material |
|---|---:|---:|---:|---:|---:|
| A | 120,00 | 0,5000 | 7,5000 | 96,00% | 5,00% |
| B | 129,25 | 0,5996 | 8,9942 | 94,00% | 7,00% |
| C | 133,00 | 0,5048 | 7,0000 | 98,00% | 3,00% |

Exemplo de conferência para o período A: 960 ÷ 8 = 120 unidades aprovadas/h; 480 ÷ 960 = 0,5 kWh/unidade; 7.200 ÷ 960 = 7,5 L/unidade; 960 ÷ 1.000 × 100 = 96%; 26 ÷ 520 × 100 = 5%.

Não se deve concluir, a partir desta tabela fictícia, que um processo real melhorou ou que uma mudança causou um resultado.

## 7. Tratamento do impacto humano

A dimensão humana deve ser tratada como contexto e responsabilidade, não como uma nota única. A primeira versão pode aceitar observações agregadas e não identificáveis sobre ergonomia, condições de trabalho, acessibilidade, treinamento, incidentes e quase acidentes, desde que a origem e a autorização estejam claras.

Regras obrigatórias:

- Não coletar nomes, documentos, contatos, biometria ou identificadores individuais.
- Não classificar pessoas ou equipes por produtividade, incidentes ou relatos.
- Não interpretar aumento de relatos de quase acidentes automaticamente como piora: pode refletir maior confiança para comunicar riscos.
- Não substituir investigação profissional, participação dos trabalhadores ou procedimentos de segurança.
- Não usar relatos humanos como prova causal sem método e contexto adequados.

## 8. Requisitos de qualidade e critérios de aceitação propostos

O protótipo só poderá ser considerado demonstrador funcional quando:

1. Cada indicador puder ser recalculado manualmente a partir dos dados de entrada.
2. Testes automatizados cobrirem valores normais, zero, ausentes, negativos e denominadores inválidos.
3. A mesma entrada produzir os mesmos resultados, com versão do cálculo identificada.
4. Unidades e arredondamento forem exibidos sem ambiguidade.
5. Dados sintéticos forem marcados na interface e nos arquivos exportados.
6. Nenhuma falha de validação for escondida por preenchimento automático ou ajuste silencioso.
7. O painel não oferecer comandos para equipamentos nem pontuação individual de trabalhadores.
8. O relatório distinguir claramente dados de entrada, cálculos, interpretações e limitações.

Esses critérios são propostas; ainda não foram executados nem aprovados.

## 9. Arquitetura sugerida — sem escolha definitiva de tecnologia

- **Camada de dados:** CSV/JSON versionado, com dicionário de campos e unidades.
- **Validação:** regras explícitas para esquema, intervalos, ausências e consistência.
- **Núcleo de cálculo:** funções pequenas, puras e testáveis, uma por indicador.
- **Apresentação:** painel simples, acessível em celular e computador, com tabela antes de gráficos.
- **Relatório:** exportação dos valores de entrada, fórmulas, versão, data e limitações.

A tecnologia só deve ser escolhida depois da aprovação do piloto e dos requisitos. Possível reaproveitamento futuro de componentes estatísticos ou de software do ecossistema depende de inspeção, compatibilidade, autorização e testes; nenhuma integração existe neste momento.

## 10. Plano de execução por etapas

1. **Revisão:** responsável humano aprova, altera ou rejeita o problema e os limites.
2. **Especificação:** fechar esquema de dados, unidades, regras de validação e casos de teste.
3. **Implementação mínima:** criar importador de dados sintéticos, funções de cálculo e testes automatizados.
4. **Apresentação:** construir tabela e gráficos simples, com explicações e acessibilidade.
5. **Reprodução:** repetir os cálculos a partir do conjunto sintético e conferir o relatório.
6. **Decisão:** registrar evidências e decidir continuar, corrigir ou encerrar.

Qualquer passagem para dados reais exigirá nova avaliação de finalidade civil e pacífica, autorização, privacidade, segurança, direitos de uso, qualidade da medição e responsabilidade operacional.

## 11. Decisão em aberto

A proposta não escolhe definitivamente o primeiro piloto do programa. A decisão humana necessária é: **aprovar este demonstrador como primeiro piloto, pedir ajustes ou escolher outro problema**.

Até essa decisão, o estado permanece **proposta documental**. Nenhuma implementação, integração, teste de campo ou capacidade industrial é declarada.
