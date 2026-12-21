# Critérios de evidência e prontidão

**Estado deste documento:** proposta de governança documental.  
**Responsável pelo projeto:** Adriano Gomes da Silva.  
**Apoio:** ChatGPT (GPT-6), sob orientação e aprovação humanas.

## Finalidade

Estabelecer critérios verificáveis para distinguir intenção, documentação, implementação, teste, validação parcial e operação. Estes critérios complementam a Governança e o Roteiro; não substituem aprovação humana nem auditorias especializadas.

## Regra central

Uma afirmação sobre o projeto deve indicar, quando aplicável:

- **Objeto:** qual componente, versão, ambiente ou decisão está sendo descrito.
- **Estado:** ideia, proposta, em desenvolvimento, em teste, validado parcialmente, em operação ou suspenso/encerrado.
- **Evidência:** commit, execução de teste, relatório, configuração observada ou registro verificável.
- **Data:** quando a evidência foi produzida ou consultada.
- **Limite:** o que a evidência não demonstra.
- **Responsável:** quem revisou e quem aprovou a decisão.

A ausência de evidência significa **não verificado**, não sucesso nem falha presumida.

## Portões de prontidão

| Portão | Evidência mínima | O que permite afirmar | O que não permite afirmar |
|---|---|---|---|
| G0 — Ideia registrada | Descrição datada, origem e limites | A ideia foi registrada | Viabilidade ou implementação |
| G1 — Proposta definida | Problema, público, objetivo, alternativas, riscos e critérios de aceitação | Existe uma proposta delimitada | Aprovação, integração ou resultado |
| G2 — Projeto técnico | Arquitetura, interfaces, dados, permissões, dependências e plano de reversão | O desenho técnico foi especificado | Sistema funcional |
| G3 — Implementação | Código/documentação versionados e ambiente identificável | Existe implementação no escopo indicado | Teste aprovado ou segurança comprovada |
| G4 — Teste executado | Procedimento, versão, ambiente, resultado e falhas registrados | Os testes descritos foram executados | Validação fora das condições testadas |
| G5 — Validação parcial | Critérios definidos atendidos, revisão e limitações explícitas | Os critérios específicos foram atendidos | Certificação, segurança absoluta ou aptidão industrial geral |
| G6 — Operação | Aprovação humana, responsáveis, monitoramento, suporte, recuperação e gestão de incidentes | O componente está em operação no ambiente declarado | Disponibilidade ou conformidade além do que foi medido |

Os portões podem ser aplicados a cada componente separadamente. Um projeto pode conter módulos em estados diferentes.

## Registro mínimo de teste

Todo teste relevante deve registrar:

1. Identificador e objetivo.
2. Repositório, commit e versão.
3. Ambiente e dependências.
4. Dados utilizados e sua classificação (sintéticos, teste ou reais).
5. Procedimento reproduzível.
6. Resultado observado, incluindo falhas.
7. Critério de aprovação e resultado por critério.
8. Limitações, riscos residuais e responsável pela revisão.

Não converter contagem de testes aprovados em afirmação genérica de segurança. Não tratar deployment bem-sucedido como prova de funcionamento correto, acessibilidade, desempenho ou segurança.

## Portão específico para integrações

Uma integração entre GENIALIDADE, GENIALIDADE CORE, GENIALIDADE-PRATA, ICEH, Cloudflare, GitHub ou qualquer outro componente só pode ser marcada como **ativa** depois de documentar:

- necessidade concreta e benefício esperado;
- sistemas de origem e destino;
- contrato/interface e fluxo de dados;
- permissões e princípio do menor privilégio;
- classificação, retenção e exclusão dos dados;
- tratamento de erros, indisponibilidade e duplicidade;
- testes reproduzíveis e critérios de aceitação;
- plano de desligamento e reversão;
- aprovação humana registrada.

Até então, usar os termos **possibilidade**, **hipótese** ou **proposta de integração**. Uma conexão de hospedagem GitHub–Cloudflare não significa integração funcional entre os projetos do ecossistema.

## Portão para o primeiro piloto

Antes de iniciar um piloto da Quinta Revolução Industrial, registrar e aprovar:

- problema real e pessoas afetadas;
- escopo e exclusões;
- resultado observável e indicadores;
- dados necessários, fonte, base legal e minimização;
- riscos humanos, técnicos, de segurança e privacidade;
- acessibilidade e sustentabilidade pertinentes;
- ambiente isolado e plano de reversão;
- critérios de parar, corrigir ou continuar.

A finalidade deve ser civil, pacífica, científica, educativa ou social. Aplicações militares ou bélicas estão fora do escopo definido pela política do projeto.

## Estado inicial conhecido

Na revisão documental que motivou esta proposta:

- o repositório dedicado e os documentos-semente estão publicados;
- o primeiro problema/piloto permanece não definido;
- o mapa descreve relações potenciais e mantém os projetos independentes;
- há evidências específicas registradas para a trilha educativa quântica, mas elas não demonstram integração industrial;
- não foi identificada implantação Cloudflare própria do repositório guarda-chuva Quinta Revolução Industrial.

Este retrato é uma referência documental, não uma auditoria completa de todos os serviços, permissões, ambientes ou repositórios.

## Revisão e mudança

Alterações destes critérios devem preservar o histórico Git e registrar motivo, evidência, impacto e aprovação. Nenhum portão é avançado automaticamente por commit, publicação, execução isolada ou intenção.

---
**Autoria e responsabilidade do projeto:** Adriano Gomes da Silva.  
**Apoio de organização e desenvolvimento:** ChatGPT (GPT-6), sob orientação humana.
