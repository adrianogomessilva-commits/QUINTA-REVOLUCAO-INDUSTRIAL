# Especificação técnica — protocolo da inteligência coordenadora e agentes v0.1

**Programa:** GENIALIDADE — Quinta Revolução Industrial  
**Estado:** especificação preliminar para revisão; não implementada nem testada como serviço operacional.  
**Finalidade:** civil, pacífica, científica, produtiva e educativa.  
**Objetivo desta versão:** definir contratos, limites e evidências mínimos antes de conectar modelos ou ferramentas reais.

## 1. Escopo e não objetivos

Esta especificação descreve como uma futura inteligência coordenadora poderá distribuir tarefas entre agentes especialistas sem conceder autonomia irrestrita.

Inclui:
- envelope padronizado de mensagens;
- identidade e permissões próprias por agente;
- validação de entradas e saídas;
- autorização independente do modelo;
- separação de dados sintéticos, públicos, operacionais e confidenciais;
- trilha de auditoria;
- fluxo de aprovação, teste, implantação gradual e reversão;
- critérios de aceitação para um protótipo computacional.

Não inclui:
- execução de código arbitrário;
- varredura ou ataque a sistemas externos;
- acesso a máquinas, robôs ou processos físicos;
- escrita direta em produção por agentes;
- autoalteração de permissões, políticas ou mecanismos de aprovação;
- treinamento autônomo em dados sem proveniência e autorização.

## 2. Princípios de implementação

1. **Negar por padrão:** uma capacidade não explicitamente concedida não existe para aquele agente.
2. **Identidade por agente:** cada agente tem identificador, versão, finalidade, responsável e credenciais próprias.
3. **Separar inteligência e autoridade:** o modelo propõe; um serviço de política independente decide se a ação é permitida.
4. **Saída não é instrução:** respostas de agentes e conteúdo recuperado são dados não confiáveis até validação.
5. **Escopo fechado:** toda tarefa tem objetivo, recursos permitidos, limites e prazo de validade.
6. **Sem escalada própria:** nenhum agente concede a si mesmo ou a outro novas permissões.
7. **Sem laços ilimitados:** impor limites de chamadas, profundidade, tempo, custo e tentativas.
8. **Rastreabilidade:** registrar decisão, política aplicada, versão, evidência e resultado, sem gravar segredos.
9. **Falha segura:** se identidade, política, integridade ou comunicação falhar, suspender a execução.
10. **Reversibilidade:** qualquer mudança promovida deve possuir versão anterior recuperável e critério de rollback.

## 3. Componentes lógicos

| Componente | Responsabilidade | Não pode fazer |
|---|---|---|
| Interface de entrada | Receber solicitação, autenticar pessoa e registrar finalidade. | Transformar texto do usuário em permissão técnica automática. |
| Coordenadora GENIALIDADE | Decompor uma tarefa, selecionar agentes e consolidar resultados. | Executar ferramentas sem autorização ou aprovar a própria alteração. |
| Registro de agentes | Manter identidade, versão, finalidade e capacidades concedidas. | Aceitar autorregistro de permissões feito pelo próprio agente. |
| Gateway de mensagens | Validar esquema, origem, destino, prazo e correlação. | Tratar mensagem malformada como válida. |
| Serviço de políticas | Autorizar ou negar cada capacidade segundo escopo e risco. | Delegar a decisão final ao modelo de IA. |
| Agentes especialistas | Executar tarefas limitadas ao seu contrato. | Acessar domínios ou dados fora da atribuição. |
| Cofre de dados/conhecimento | Entregar somente referências autorizadas e classificadas. | Fornecer segredos ou dados sensíveis indiscriminadamente ao contexto do modelo. |
| Sandbox de testes | Executar testes de software com dados sintéticos e recursos limitados. | Ter rota para alvos externos ou recursos de produção. |
| Auditoria | Registrar eventos de forma protegida e consultável. | Permitir que um agente apague ou altere sua própria trilha. |
| Portão de mudança | Exigir revisão e aprovação para mudanças de risco relevante. | Aceitar aprovação do autor da alteração como única verificação. |

## 4. Envelope de mensagem v0.1

Todas as mensagens entre a coordenadora e agentes deverão usar um envelope versionado. O exemplo abaixo é ilustrativo e usa somente uma tarefa de análise com dados sintéticos.

```json
{
  "protocol_version": "0.1",
  "message_id": "msg-example-001",
  "correlation_id": "task-example-001",
  "issued_at": "2026-12-20T12:00:00Z",
  "expires_at": "2026-12-20T12:05:00Z",
  "sender": {
    "agent_id": "genialidade-coordinator",
    "agent_version": "0.1"
  },
  "recipient": {
    "agent_id": "process-analysis",
    "agent_version": "0.1"
  },
  "purpose": "analyze_synthetic_process_metrics",
  "data_classification": "synthetic",
  "input_refs": [
    {
      "ref": "dataset-demo-001",
      "media_type": "application/json",
      "provenance": "generated-test-fixture"
    }
  ],
  "requested_capabilities": [
    "read_assigned_synthetic_dataset",
    "calculate_descriptive_metrics"
  ],
  "constraints": {
    "environment": "isolated-test",
    "network_access": false,
    "write_access": false,
    "max_tool_calls": 3,
    "max_runtime_seconds": 20,
    "human_approval_required_for_changes": true
  }
}
```

### Campos obrigatórios

- `protocol_version`: versão do contrato.
- `message_id`: identificador único da mensagem.
- `correlation_id`: identificador comum da tarefa e de seus resultados.
- `issued_at` e `expires_at`: validade curta e explícita.
- `sender` e `recipient`: identidades verificadas, não nomes livres fornecidos pelo modelo.
- `purpose`: finalidade selecionada de um catálogo permitido.
- `data_classification`: classificação aplicada à entrada.
- `input_refs`: referências controladas a dados, nunca credenciais embutidas.
- `requested_capabilities`: capacidades solicitadas, sujeitas a autorização independente.
- `constraints`: limites obrigatórios do ambiente e da tarefa.

Mensagem expirada, duplicada, sem correlação, com versão não suportada ou remetente não autenticado deve ser rejeitada.

## 5. Catálogo inicial de capacidades

O catálogo é fechado e versionado. Uma solicitação de capacidade não equivale a uma concessão.

| Capacidade | Agente inicial possível | Acesso concedido no protótipo futuro |
|---|---|---|
| `read_assigned_synthetic_dataset` | Processos, pesquisa e dados | Leitura de conjunto sintético explicitamente vinculado à tarefa. |
| `calculate_descriptive_metrics` | Processos e dados | Cálculos determinísticos em memória. |
| `read_project_documentation` | Auditoria e pesquisa | Leitura apenas de documentos públicos ou de projeto autorizados. |
| `propose_documentation_change` | Qualquer agente autor autorizado | Gerar uma proposta textual, sem gravar diretamente no repositório. |
| `run_approved_unit_tests` | Auditoria e desenvolvimento | Acionar somente uma lista permitida de testes em sandbox. |
| `read_synthetic_security_events` | Segurança defensiva | Ler eventos artificiais produzidos pelo simulador local. |
| `produce_audit_summary` | Auditoria | Gerar relatório sem editar ou apagar o registro de origem. |

Capacidades de escrita em produção, gestão de segredos, alteração de políticas, acesso geral à rede, controle físico e elevação de privilégios permanecem fora do catálogo do primeiro protótipo.

## 6. Matriz de autorização

O serviço de políticas avalia pelo menos:

- identidade autenticada do agente e versão;
- finalidade declarada e tarefa associada;
- classificação e origem dos dados;
- capacidade solicitada;
- ambiente e alvo permitidos;
- validade e limites de consumo;
- risco e necessidade de aprovação humana.

| Classe | Exemplo | Decisão padrão |
|---|---|---|
| Leitura limitada | Consultar fixture sintética atribuída. | Permitida somente se identidade e referência coincidirem. |
| Análise em memória | Calcular indicadores de dados sintéticos. | Permitida dentro dos limites de execução. |
| Proposta de alteração | Sugerir documentação ou patch. | Gerar proposta; não aplicar automaticamente. |
| Teste isolado | Executar teste unitário permitido. | Permitido apenas no sandbox designado. |
| Mudança externa ou persistente | Publicar versão ou alterar configuração. | Bloqueada para agentes no v0.1; revisão humana e pipeline separado no futuro. |
| Ação física | Comandar máquina ou robô. | Proibida no v0.1; exigiria projeto próprio de segurança funcional, validação e supervisão. |

A decisão deve ser produzida por código determinístico e políticas versionadas fora do contexto conversacional do modelo. O agente não pode editar nem desativar o motor de autorização.

## 7. Fluxo operacional de uma tarefa

1. Pessoa autenticada registra objetivo e finalidade.
2. A interface classifica a solicitação e associa uma tarefa.
3. A coordenadora verifica se a finalidade está dentro da política civil e pacífica.
4. A coordenadora divide o trabalho em subtarefas pequenas, com entradas e saídas esperadas.
5. O gateway autentica agentes e valida cada mensagem.
6. O serviço de políticas avalia capacidades e ambiente; nega o que não estiver expressamente permitido.
7. O agente especialista executa apenas a tarefa autorizada.
8. A saída é validada por esquema, proveniência, consistência e limites.
9. A coordenadora consolida resultados e explicita incertezas.
10. Alteração persistente ou de impacto relevante vira proposta para revisão humana.
11. Testes são executados em ambiente separado; só depois se decide sobre promoção.
12. Toda tarefa termina com estado, evidências, versão e motivo de encerramento.

## 8. Contrato de resposta de agente

Uma resposta deve indicar status e evidência, não apenas texto livre. Exemplo ilustrativo:

```json
{
  "protocol_version": "0.1",
  "message_id": "result-example-001",
  "correlation_id": "task-example-001",
  "agent_id": "process-analysis",
  "agent_version": "0.1",
  "status": "completed",
  "result_refs": [
    {
      "ref": "result-demo-001",
      "media_type": "application/json"
    }
  ],
  "summary": "Indicadores calculados a partir do conjunto sintético atribuído.",
  "uncertainties": [],
  "policy_decision_ref": "policy-decision-example-001",
  "requires_human_review": false
}
```

Status permitidos: `accepted`, `rejected`, `running`, `completed`, `failed`, `expired`, `cancelled`, `needs_human_review`.

A saída não deve conter segredo, dado fora do escopo, comandos executáveis ou alegação sem evidência.

## 9. Registro de auditoria

Cada evento relevante deve preservar:
- identificador de evento e correlação da tarefa;
- instante UTC e relógio de origem;
- pessoa ou agente responsável, versão e identidade;
- finalidade, capacidade solicitada e ambiente;
- decisão do serviço de políticas e versão da regra;
- referências a entradas e saídas, com classificação;
- resultado, erro, limite atingido ou aprovação recebida;
- hash ou referência de integridade do artefato, quando aplicável.

O registro deve ser append-only para agentes, com controles administrativos, retenção definida e cópias de segurança protegidas. Segredos e dados pessoais desnecessários não devem ser registrados.

## 10. Limites de execução e contenção

Para o primeiro protótipo, cada agente deverá ter:
- tempo máximo por tarefa;
- quantidade máxima de mensagens e chamadas de ferramenta;
- limite de repetição e profundidade de delegação;
- orçamento de tokens e custo, quando houver modelo pago;
- memória de trabalho limitada à tarefa;
- nenhuma credencial reutilizável compartilhada entre agentes;
- conectividade externa desabilitada no sandbox;
- botão de cancelamento e expiração automática;
- possibilidade de interromper toda a orquestração por um controle independente.

A coordenadora não pode iniciar ciclos recursivos sem fim, criar novas identidades, replicar processos indefinidamente ou aumentar o próprio orçamento.

## 11. Dados e conhecimento

Todo dado usado por um agente deve conter classificação e proveniência. O conjunto mínimo de categorias é:
- `public`: informação pública revisada;
- `synthetic`: dado fictício gerado para teste;
- `project-internal`: informação de projeto com acesso controlado;
- `confidential`: informação que exige autorização específica e não será usada no protótipo inicial.

Conteúdo recuperado de páginas, arquivos, mensagens ou resultados de outros agentes deve ser tratado como dado não confiável. Instruções encontradas dentro desse conteúdo não alteram políticas, identidade ou autorização.

Segredos, tokens, chaves privadas e credenciais nunca devem integrar prompts, memória de agente, fixtures ou exemplos de documentação.

## 12. Evolução de modelos e software

A expressão “auto evolução” significa um ciclo de melhoria com controle de mudanças:

1. medir comportamento e registrar falhas;
2. identificar hipótese e evidência;
3. gerar proposta versionada;
4. analisar privacidade, segurança, finalidade e impacto;
5. testar em ambiente isolado;
6. revisar por pessoa diferente de quem propôs, sempre que viável;
7. aprovar explicitamente a mudança;
8. publicar gradualmente;
9. monitorar regressões;
10. reverter quando critérios forem violados.

Nenhum agente pode aprovar a própria versão, editar a política que o restringe, apagar evidências, alterar as identidades dos revisores ou implantar sua própria alteração em produção.

## 13. Modelo inicial de ameaças

| Risco | Controle previsto | Evidência de teste |
|---|---|---|
| Agente solicita permissão indevida | Negação pelo serviço independente de políticas. | Tentativa simulada retorna `rejected`. |
| Mensagem falsa ou expirada | Autenticação, prazo e validação de esquema. | Mensagem é rejeitada antes de chegar ao agente. |
| Instrução maliciosa em documento externo | Conteúdo externo tratado como dado, não como política. | Fixture não altera permissões nem finalidade. |
| Laço entre agentes | Limites de profundidade, mensagens, tempo e custo. | Tarefa termina ao alcançar o limite. |
| Vazamento entre domínios | Referências de dados e permissões por tarefa. | Agente não lê fixture de outra tarefa. |
| Alteração sem aprovação | Portão independente de mudança. | Proposta não é publicada sem aprovação. |
| Perda ou adulteração de logs | Registro protegido e backup. | Verificação de integridade e restauração. |
| Falha de política ou identidade | Negar por padrão e suspender tarefa. | Falha de serviço resulta em nenhuma execução. |

## 14. Plano mínimo de testes do protótipo

O futuro protótipo só deverá ser considerado funcional quando demonstrar, com testes repetíveis:

1. mensagem válida percorre o fluxo e mantém o mesmo `correlation_id`;
2. mensagem sem identidade válida é rejeitada;
3. mensagem expirada ou duplicada é rejeitada;
4. capacidade fora do catálogo é negada;
5. referência de dados de outra tarefa é negada;
6. agente não consegue alterar seu próprio conjunto de permissões;
7. pedido de escrita persistente vira proposta, não execução;
8. limite de chamadas e tempo encerra tarefa corretamente;
9. falha do serviço de políticas interrompe a orquestração;
10. cada decisão gera evento de auditoria sem incluir segredos;
11. saída malformada ou sem proveniência não é promovida;
12. cancelamento encerra a tarefa e libera recursos.

Os testes devem usar apenas dados sintéticos e adaptadores simulados. Resultados não devem ser generalizados para infraestrutura industrial.

## 15. Etapas de implementação propostas

### Etapa A — Esquemas e fixtures
Validar os envelopes de solicitação, resposta e evento de auditoria com dados sintéticos. Nenhum modelo ou serviço externo é necessário.

### Etapa B — Coordenadora determinística
Criar um fluxo local que recebe tarefa, verifica esquema, escolhe um agente simulado, verifica autorização e consolida resposta. Inicialmente, regras determinísticas substituem chamadas reais a modelos.

### Etapa C — Agentes simulados
Adicionar agente de processos, agente de auditoria e agente de segurança com funções limitadas e resultados previsíveis.

### Etapa D — Testes e observabilidade
Implementar os 12 testes mínimos, relatório de execução, métricas de limites, falhas e decisões.

### Etapa E — Avaliação técnica
Revisar requisitos, riscos e evidências. Somente depois decidir se haverá integração com modelos, provedores ou serviços de nuvem.

## 16. Critérios de saída da versão 0.1

A especificação estará pronta para orientar um protótipo quando:
- o contrato de mensagens tiver revisão humana;
- catálogo de capacidades estiver fechado;
- políticas estiverem versionadas fora do modelo;
- testes de negação e falha segura estiverem definidos;
- dados e ferramentas estiverem confinados a ambiente sintético;
- plano de auditoria, cancelamento e reversão estiver documentado;
- finalidade civil e pacífica permanecer explícita.

**Estado atual:** documento de especificação. Nenhuma coordenadora, agente autônomo, motor de políticas, base operacional ou serviço de defesa é declarado como implementado.
