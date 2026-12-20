# Arquitetura de visão — Inteligência coordenada, segurança autodefensiva e robótica

**Programa:** GENIALIDADE — Quinta Revolução Industrial  
**Responsável pelo projeto:** Adriano Gomes da Silva  
**Estado:** visão arquitetural inicial para estudo e revisão; não implementada, não aprovada como sistema operacional e não validada em ambiente industrial.  
**Finalidade:** civil, pacífica, científica, produtiva e educativa.

## 1. Visão principal

A proposta é construir, por etapas, um ecossistema tecnológico coordenado no qual robôs, sistemas industriais, serviços digitais e várias inteligências artificiais cooperem sob uma arquitetura comum.

A GENIALIDADE pretende desenvolver uma inteligência coordenadora própria, com base de conhecimento governada e agentes especialistas. Uma camada defensiva acompanha a integridade do ecossistema. Um agente adversário de avaliação testa continuamente as defesas, mas exclusivamente em ambientes próprios, isolados e autorizados.

A expressão **auto evolução** significa melhoria contínua por observação, diagnóstico, propostas, experimentos reproduzíveis, revisão e implantação controlada. Não significa que um agente possa reescrever a si mesmo, alterar permissões ou modificar sistemas de produção sem autorização.

A expressão **autodefesa** significa detectar, conter, recuperar e aprender com incidentes. Não significa retaliar, invadir ou atacar sistemas externos.

## 2. Princípios inegociáveis

1. **Finalidade civil e pacífica:** nenhuma função, integração, adaptação ou teste voltado a fins militares ou bélicos.
2. **Pessoas acima da automação:** segurança física, dignidade, acessibilidade e supervisão humana fazem parte dos requisitos.
3. **Privilégio mínimo:** cada agente recebe apenas os dados, ferramentas e permissões estritamente necessários à sua função.
4. **Separação entre decisão e execução:** a IA pode analisar e recomendar; controles determinísticos e políticas autorizadas decidem se uma ação é permitida.
5. **Isolamento por domínio:** laboratório adversário, desenvolvimento, teste e produção não compartilham credenciais nem caminhos de execução irrestritos.
6. **Rastreabilidade:** decisões relevantes, entradas, versões, permissões, testes e alterações devem gerar registros protegidos.
7. **Falha segura:** diante de incerteza, perda de comunicação ou comportamento anômalo, o sistema deve reduzir autonomia ou entrar em estado seguro.
8. **Reversibilidade:** atualizações devem ter versão, validação, implantação gradual e procedimento testado de retorno.
9. **Evidência antes de alegação:** ideia, protótipo, teste, piloto e operação real são estados distintos.
10. **Sem autonomia ilimitada:** nenhum agente recebe acesso universal, recursão infinita, orçamento ilimitado ou poder irrestrito de alterar outros agentes.

## 3. Visão em camadas

### Camada A — Operação física e digital

- Robôs e equipamentos automatizados.
- Sensores e sistemas de medição.
- Interfaces de operação e supervisão.
- Sistemas de manutenção, qualidade e logística.
- Gateways industriais e sistemas de borda.

A integração com equipamentos físicos é uma fase futura e de risco elevado. Exige estudo de segurança funcional, análise de perigos, validação dos controles e profissionais habilitados. A IA não substitui intertravamentos, parada de emergência, proteções físicas ou procedimentos operacionais.

### Camada B — Infraestrutura e dados

- Serviços de identidade, autenticação e autorização.
- Rede segmentada por ambiente e criticidade.
- Cofre de segredos e gestão de chaves.
- Base de dados operacional e base de conhecimento.
- Catálogo de dados, origem, qualidade, retenção e classificação.
- Logs protegidos, monitoramento, backup e recuperação.
- Serviços de execução isolada para tarefas e agentes.

A base de conhecimento não é uma memória livre compartilhada por todos. O acesso é segmentado por finalidade, classificação, organização e necessidade. Conteúdo externo é tratado como dado não confiável, não como instrução de controle.

### Camada C — Inteligência coordenadora GENIALIDADE

Responsabilidades propostas:

- Receber objetivos autorizados e decompor tarefas.
- Consultar agentes especialistas conforme necessidade.
- Controlar filas, prioridades e limites de execução.
- Verificar resultados, conflitos, incerteza e proveniência.
- Solicitar aprovação humana para decisões de alto impacto.
- Produzir explicações, relatórios e trilhas de auditoria.
- Suspender tarefas quando políticas, evidências ou limites forem violados.

A coordenadora não deve ser a única barreira de segurança. Autorização e limites críticos devem ser aplicados por serviços independentes, com regras verificáveis fora do modelo de IA.

### Camada D — Agentes especialistas

| Agente | Função proposta | Limite principal |
|---|---|---|
| Segurança defensiva | Monitorar eventos, correlacionar sinais e sugerir contenção. | Não retaliar nem executar ações fora do plano autorizado. |
| Avaliação adversária | Simular comportamentos de ataque em laboratório isolado. | Sem alvos públicos, terceiros ou produção. |
| Operações e processos | Analisar indicadores, filas, restrições e desvios. | Recomendações; controle físico só após projeto de segurança específico. |
| Manutenção | Identificar padrões e sugerir inspeções preventivas. | Não desligar ou alterar equipamento sem procedimento aprovado. |
| Qualidade | Analisar dados de qualidade e identificar anomalias. | Não ocultar incerteza nem substituir inspeção exigida. |
| Dados e conhecimento | Catalogar, validar, pesquisar e controlar proveniência. | Sem acesso transversal automático a dados sensíveis. |
| Robótica e percepção | Apoiar percepção, planejamento e diagnóstico robótico. | Respeitar zonas seguras, limites físicos e supervisão apropriada. |
| Auditoria e governança | Verificar políticas, permissões, evidências e trilhas de mudança. | Não aprovar a própria alteração que está auditando. |

Os agentes podem ser implementados com modelos diferentes. A coordenação e as políticas devem ser independentes do fornecedor do modelo, sempre que tecnicamente viável.

## 4. Agente adversário de testes — laboratório permanente

A ideia do agente adversário é importante: uma inteligência procura falhas para que a defesa aprenda antes de um atacante real. Sua operação permanente deve ocorrer apenas dentro de um **campo de testes cibernético controlado**, com cenários predefinidos e autorização documentada.

### Alvos permitidos

- Aplicações próprias em ambiente de laboratório.
- Réplicas descartáveis e dados sintéticos.
- Simuladores e serviços intencionalmente vulneráveis criados para treinamento.
- Versões de teste dos próprios agentes e de suas interfaces, desde que explicitamente incluídas no escopo.

### Limites técnicos obrigatórios

- Lista fechada de alvos permitidos, validada antes de cada execução.
- Bloqueio de rotas para a internet pública e redes de terceiros.
- Credenciais de laboratório sem acesso à produção.
- Isolamento de rede, contas, armazenamento e identidade.
- Orçamento máximo de tempo, requisições, CPU, memória e custo.
- Limite de concorrência, profundidade de chamadas e tentativas.
- Parada automática por violação de escopo, anomalia ou limite.
- Registro de cenário, versão, alvo, horário, resultado e evidência.
- Reset do laboratório depois de cada ciclo quando aplicável.
- Aprovação humana para acrescentar alvos ou classes de teste.

O agente adversário não recebe ferramentas para persistir em sistemas, ocultar sua atividade, exfiltrar dados reais, propagar-se, contornar controles de produção ou atacar terceiros. Não recebe autoridade para mudar sua própria lista de alvos.

### Ciclo de avaliação

1. Selecionar um cenário de teste aprovado.
2. Criar ou restaurar um alvo descartável.
3. Executar a avaliação dentro dos limites definidos.
4. Registrar evidência mínima e reprodutível.
5. Encerrar o agente e destruir ou restaurar o ambiente.
6. Entregar achados à defesa e à equipe responsável.
7. Corrigir em desenvolvimento, repetir o teste e documentar o resultado.
8. Só promover a correção após revisão e validação.

Operação 24 horas por dia significa disponibilidade e repetição de avaliações autorizadas no laboratório, não ataque contínuo a sistemas externos.

## 5. Defesa e resposta a incidentes

A camada defensiva deve combinar telemetria, detecção, análise, políticas e resposta previamente autorizada.

### Capacidades propostas

- Detecção de alterações inesperadas, comportamento anômalo e abuso de credenciais.
- Verificação de integridade de software, configurações e dependências.
- Correlação de alertas de rede, aplicações, agentes e infraestrutura.
- Revogação controlada de sessões ou credenciais comprometidas.
- Isolamento de um componente ou ambiente conforme plano aprovado.
- Continuidade por serviços redundantes e recuperação de backups verificados.
- Relatório do incidente, causa provável, impacto e ações executadas.

### Limites de resposta

- Bloquear ou isolar somente dentro das permissões previamente concedidas.
- Preservar evidências sem coletar dados pessoais desnecessários.
- Não responder ao invasor, invadir infraestrutura de terceiros ou executar retaliação.
- Ações com impacto físico, econômico, operacional ou irreversível exigem aprovação humana e procedimentos específicos.
- Deve existir mecanismo independente de desligamento seguro e recuperação.

## 6. Evolução contínua com controle de mudanças

O sistema pode identificar lacunas e propor novas versões de modelos, prompts, regras, ferramentas, dados, software e políticas.

Pipeline proposto:

1. **Observar:** coletar métricas, incidentes e feedback permitido.
2. **Diagnosticar:** distinguir evidência de hipótese e identificar incerteza.
3. **Propor:** produzir uma alteração versionada e explicar seu objetivo.
4. **Revisar:** avaliar segurança, privacidade, impacto e compatibilidade.
5. **Testar:** executar testes unitários, integração, regressão, adversariais e de desempenho em ambiente isolado.
6. **Aprovar:** obter autorização humana proporcional ao risco.
7. **Implantar gradualmente:** usar ambiente de homologação e expansão progressiva.
8. **Monitorar:** observar métricas e sinais de regressão.
9. **Reverter:** restaurar versão anterior se critérios de interrupção forem atingidos.

Nenhum agente pode, sozinho, alterar código de produção, política de acesso, modelo de confiança, limites de segurança ou a própria capacidade de aprovação. A geração de uma proposta não equivale à sua autorização.

## 7. Comunicação segura entre inteligências

- Identidade individual por agente e credenciais de curta duração quando possível.
- Autenticação mútua e integridade das mensagens.
- Contratos de entrada e saída com esquemas versionados.
- Proveniência e classificação dos dados transmitidos.
- Validação independente de respostas antes de executar ações.
- Limites de taxa, custo, repetição, profundidade e tempo.
- Proteção contra prompt injection, envenenamento de memória e instruções maliciosas em dados externos.
- Separação entre memória de trabalho, memória de projeto e dados sensíveis.
- Logs sem segredos e com controles de acesso.
- Circuit breaker para suspender comunicação entre agentes comprometidos ou anômalos.

Uma resposta de outro agente é uma informação a validar, não uma autorização.

## 8. Segurança física e robótica

Antes de conectar qualquer IA a robôs ou máquinas reais, o projeto deverá definir:

- Análise de perigos e avaliação de risco físico.
- Zonas de operação e separação entre pessoas e máquinas.
- Limites seguros de força, velocidade, alcance e energia, conforme o equipamento.
- Parada de emergência e intertravamentos independentes da IA.
- Estado seguro em perda de comunicação ou inconsistência de sensores.
- Testes em simulação e ambiente de ensaio antes de qualquer piloto real.
- Supervisão e procedimentos de intervenção humana.
- Validação por profissionais habilitados e normas aplicáveis ao setor e à jurisdição.

Nenhum algoritmo conversacional deve ser tratado como controlador de segurança certificado.

## 9. Base própria e soberania dos dados

A expressão “base própria” compreende armazenamento e conhecimento sob governança do projeto, não uma base irrestrita que todos os agentes podem consultar.

A arquitetura deverá distinguir:

- Dados públicos e de referência.
- Dados sintéticos de testes.
- Dados operacionais.
- Dados confidenciais e pessoais, quando houver base legal e necessidade.
- Segredos técnicos e credenciais, que não devem ser colocados no contexto dos modelos.

Cada conjunto terá proprietário, finalidade, origem, qualidade, política de acesso, retenção e descarte. Backups terão proteção contra alteração e testes periódicos de restauração.

## 10. Etapas de construção

### Etapa 1 — Fundamentos digitais
Catálogo de agentes, mapa de dados, identidade, permissões, registros, políticas e modelo de ameaças. Sem controle de máquinas.

### Etapa 2 — Coordenadora e agentes em simulação
Criar um fluxo com coordenadora, agente de análise e agente auditor, todos com ferramentas limitadas e dados sintéticos.

### Etapa 3 — Laboratório adversário isolado
Criar alvos próprios descartáveis, cenários de teste autorizados, controles de saída, limites e relatórios de segurança.

### Etapa 4 — Defesa integrada
Testar detecção, contenção, recuperação e auditoria com incidentes simulados, medindo falsos positivos e falhas.

### Etapa 5 — Protótipos de robótica em simulação
Avaliar percepção, planejamento e coordenação em simuladores, com critérios de segurança física definidos.

### Etapa 6 — Piloto físico limitado
Somente após aprovação humana, análise de riscos, revisão técnica, validação independente, plano de emergência e autorização adequada.

### Etapa 7 — Operação e melhoria contínua
Monitoramento, avaliações recorrentes, atualizações graduais, recuperação testada e auditoria independente.

Nenhuma etapa se inicia automaticamente por ter sido descrita neste documento.

## 11. Indicadores de avaliação

- Taxa de detecção e taxa de falsos positivos.
- Tempo para detectar, conter e recuperar em simulações.
- Cobertura dos cenários de teste autorizados.
- Número de violações de escopo (meta: zero).
- Percentual de agentes com permissões revisadas e mínimas.
- Reprodutibilidade de avaliações e correções.
- Frequência de regressões após atualização.
- Integridade e sucesso de restauração de backups.
- Disponibilidade com estado seguro.
- Incidentes de privacidade, segurança e segurança física.
- Proporção de alterações com revisão, evidência e plano de reversão.

Métricas não devem incentivar ocultação de incidentes, testes fora do escopo ou automação insegura.

## 12. Critérios para declarar maturidade

| Estado | Evidência mínima |
|---|---|
| Visão | Conceitos e limites documentados. |
| Projeto arquitetural | Interfaces, fluxos, ameaças, permissões e decisões revisados. |
| Protótipo | Componentes executáveis em ambiente descrito. |
| Testado | Casos, resultados, falhas e versões registrados. |
| Piloto | Escopo real delimitado, autorização, controles e plano de resposta aprovados. |
| Operação | Monitoramento, responsáveis, manutenção, recuperação e auditoria contínuos. |

Não declarar “IA autônoma”, “autodefesa”, “robótica segura” ou “auto evolução” como capacidades concluídas antes de evidências adequadas.

## 13. Referências técnicas para orientar a próxima revisão

- NIST, **AI Risk Management Framework (AI RMF)**: governar, mapear, medir e gerenciar riscos ao longo do ciclo de vida. https://www.nist.gov/itl/ai-risk-management-framework
- NIST, **ARIA Evaluation Planning Manual (NIST AI 200-3, 2026)**: planejamento de avaliação combinando testes de modelos, red teaming e testes com usuários. https://doi.org/10.6028/NIST.AI.200-3
- OWASP, **AI Agent Security Cheat Sheet**: riscos e controles para agentes, ferramentas, memória, autonomia excessiva, comunicação e testes adversariais. https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html

Essas referências são insumos de projeto, não certificação, conformidade automática ou garantia de segurança.

## 14. Decisões ainda abertas

- Qual será o primeiro agente funcional além da coordenadora?
- Qual tecnologia de orquestração e armazenamento atende aos requisitos de portabilidade e custo?
- O laboratório adversário será baseado em máquinas virtuais, contêineres ou simulador próprio?
- Que evidências e pessoas serão exigidas para aprovar cada nível de autonomia?
- Quais requisitos setoriais e normas de segurança física se aplicam aos futuros protótipos robóticos?

**Estado final deste documento:** visão arquitetural proposta para revisão. Nenhum agente, defesa autônoma, ataque de laboratório, robô ou sistema de produção foi implementado por este registro.


## 15. GENIALIDADESYSTEM como representação institucional da visão

A página GENIALIDADESYSTEM atualmente publicada em https://genialidade-system.pages.dev/system/ deve ser entendida como **uma apresentação institucional e simbólica** da direção tecnológica da GENIALIDADE. A arte, as áreas visuais, os eixos e a linguagem de futuro ajudam a comunicar a visão e a organizar os temas; não representam, por si sós, máquinas, agentes de IA, infraestrutura, centros de dados, robôs, operações autônomas ou serviços já construídos.

O site é uma camada de apresentação do ecossistema. O repositório atualmente identificado contém páginas estáticas HTML/CSS/JavaScript, uma calculadora estatística executada no navegador e recursos de apresentação. Isso é útil como demonstração e ponto de comunicação, mas não equivale à plataforma operacional descrita neste documento.

A visão de longo prazo é muito maior que o site. Ela poderá envolver, por etapas e conforme houver capacidade técnica e recursos:

- infraestrutura computacional e de armazenamento sob governança própria;
- ambientes separados para desenvolvimento, laboratório, homologação e operação;
- identidade e permissões de agentes, serviços e pessoas;
- base de conhecimento própria, com origem, classificação, acesso e ciclo de vida dos dados;
- inteligência coordenadora e agentes especialistas cooperando por interfaces verificáveis;
- defesa cibernética, observabilidade, recuperação e laboratório adversário isolado;
- simulação, integração robótica e, somente depois de validação de segurança, possíveis unidades físicas;
- formação de equipes, procedimentos de operação, manutenção e auditoria.

Esses itens representam uma **direção arquitetural**, não uma declaração de que instalações, equipamentos, modelos próprios ou capacidades operacionais já existam. A apresentação institucional pode evoluir para mostrar a arquitetura em módulos e seus diferentes estágios, sempre distinguindo claramente:

1. **Representação:** imagem, conceito, mapa ou demonstração visual.
2. **Especificação:** requisitos, contratos, riscos e critérios documentados.
3. **Protótipo:** componente realmente construído e executável em ambiente descrito.
4. **Teste:** resultado reproduzível, com limites e evidências.
5. **Piloto:** uso delimitado, autorizado, monitorado e com plano de resposta.
6. **Operação:** serviço real com responsáveis, manutenção, segurança, continuidade e auditoria.

O site não deve sugerir que um estágio posterior já foi atingido só porque sua representação visual aparece na página. A comunicação institucional deve preservar a ambição da visão sem exagerar o que já foi construído.

**Interpretação correta:** a GENIALIDADESYSTEM é a vitrine e uma frente de desenvolvimento da iniciativa; não é a totalidade da infraestrutura futura. A Quinta Revolução Industrial GENIALIDADE é o programa mais amplo que pretende orientar essa construção gradual.


## 13. Leitura da imagem conceitual da GENIALIDADE

A arte institucional **“Genialidade: A Quinta Revolução Tecnológica”**, criada como representação visual do projeto, deve ser entendida como uma primeira síntese simbólica. Ela ajuda a comunicar a direção e a identidade da iniciativa, mas não é um desenho técnico completo, uma especificação de engenharia ou uma prova de que as capacidades ilustradas já estejam implantadas.

A leitura arquitetural dos elementos visuais é:

| Elemento da arte | Significado dentro do programa | Tradução técnica proposta |
|---|---|---|
| Cérebro luminoso e rede de conexões | Inteligência coordenadora e cooperação entre inteligências. | Orquestração, agentes especialistas, contratos de mensagens, identidade por agente, validação e auditoria. |
| Arquitetura quântica | Pesquisa e educação em tecnologias quânticas. | Simuladores didáticos, estudos, experimentos computacionais reproduzíveis e validação científica. Não implica hardware quântico próprio. |
| Escala atômica | Pesquisa científica sobre matéria e fenômenos microscópicos. | Modelagem, dados científicos e simulação educativa. Não implica manipulação física de átomos ou instalações experimentais. |
| Escudo e segurança de redes | Proteção contínua do ecossistema digital. | Identidade, menor privilégio, segmentação, detecção, contenção autorizada, recuperação e laboratório adversário isolado. |
| Cidade e proteção social | Tecnologia a serviço das pessoas e da sociedade. | Segurança do trabalho, acessibilidade, sustentabilidade, privacidade e avaliação de consequências humanas. |
| “Proteger a vida. Preservar infraestruturas. Promover a paz. Desenvolver o futuro.” | Princípio orientador da iniciativa. | Finalidade civil, pacífica, científica, produtiva e educativa; segurança humana e responsabilidade como requisitos de projeto. |

**A imagem é uma pincelada da visão, não o seu teto.** A arquitetura real deverá evoluir muito além do pôster, incorporando requisitos, interfaces, infraestrutura, operação, equipes, ensaios, validação e governança conforme cada etapa se tornar viável.

## 14. Relação com o demonstrador web

Foi preparada uma demonstração navegável da arquitetura no repositório institucional GENIALIDADE:

- [PR #6 — Demonstrador interativo da Quinta Revolução Industrial](https://github.com/adrianogomessilva-commits/genialidade/pull/6)
- Caminho proposto no site: `/quinta-revolucao/`
- A demonstração apresenta a coordenadora, seis agentes especialistas, quatro pilares da arte institucional, etapas de maturidade e três cenários locais de segurança simulada.

O demonstrador é uma interface estática com JavaScript executado no navegador. Seus eventos e indicadores são fictícios; ele não executa modelos de IA, não realiza testes cibernéticos reais, não se conecta a redes externas e não controla máquinas ou robôs. A prévia do Cloudflare Pages é destinada à revisão, sem alterar a publicação de produção.

Essa separação preserva a ambição de longo prazo e, ao mesmo tempo, permite mostrar progresso concreto sem declarar como existente aquilo que ainda está em projeto.


## 15. Visão de escala e infraestrutura de longo prazo

A ambição do programa GENIALIDADE é de um ecossistema tecnológico de grande escala, que não se confunde com o site institucional nem com o demonstrador atualmente publicado. A visão de longo prazo pode incluir infraestrutura própria distribuída, centros de computação, capacidade de pesquisa quântica, robótica, unidades automatizadas, instalações científicas e produtivas e uma rede de serviços coordenados.

### 15.1 Domínios de capacidade desejados

| Domínio | Visão de longo prazo | Fundamentos e condições |
|---|---|---|
| Infraestrutura computacional | Centros de dados, servidores, armazenamento, redes e capacidade de processamento sob governança própria. | Projeto elétrico e térmico, conectividade, segurança física e lógica, redundância, operação, manutenção, custo total e recuperação. |
| Computação avançada | Clusters de alto desempenho, aceleradores especializados e pesquisa para eventual capacidade quântica própria. | Pesquisa científica, seleção de arquitetura, equipe especializada, refrigeração e controle ambiental quando aplicável, validação independente e viabilidade econômica. |
| Inteligência artificial | Coordenadora GENIALIDADE, agentes especialistas, modelos próprios ou adaptados e bases de conhecimento governadas. | Dados com proveniência, direitos de uso, avaliação de modelos, isolamento de agentes, observabilidade e políticas verificáveis. |
| Segurança digital | Centro integrado de defesa e resiliência, com avaliação adversária recorrente em laboratório autorizado. | Segmentação, identidade, privilégio mínimo, monitoramento, contenção, resposta a incidentes, recuperação e exercício contínuo. |
| Robótica | Pesquisa, prototipagem e eventual operação de frotas robóticas para tarefas produtivas, logísticas, científicas e de inspeção. | Simulação, análise de perigos, segurança funcional, intertravamentos e parada de emergência independentes dos modelos de IA. |
| Instalações de pesquisa | Laboratórios de software, IA, robótica, computação quântica, materiais e estudos em escala microscópica. | Instrumentação, instalações adequadas, calibração, biossegurança ou outras disciplinas quando aplicáveis, protocolos, equipe e reprodutibilidade. |
| Unidades automatizadas | Oficinas, células de produção, instalações-piloto e, se comprovada viabilidade, unidades altamente automatizadas. | Engenharia de processos, avaliação de impacto, participação dos trabalhadores, manutenção, segurança física e autorização regulatória. |
| Rede integrada | Conexão de centros computacionais, laboratórios e instalações em diferentes locais. | Governança distribuída, redes privadas, identidade por domínio, tolerância a falhas, continuidade local e coordenação com limites explícitos. |
| Sustentabilidade e impacto social | Eficiência de energia e materiais, proteção humana, acessibilidade e avaliação dos efeitos sociais. | Indicadores transparentes, dados confiáveis, avaliação independente e prestação de contas. |

### 15.2 Arquitetura física e digital em escala

A evolução poderá ser organizada em seis planos interdependentes:

1. **Campus computacional:** energia, refrigeração, conectividade, servidores, armazenamento, redes, segurança física, continuidade e recuperação.
2. **Plano de computação avançada:** HPC, aceleradores e pesquisa quântica, sem presumir que um computador quântico próprio seja tecnicamente ou economicamente imediato.
3. **Plano de inteligência:** modelos, agentes, orquestração, bases de conhecimento, avaliação e governança.
4. **Plano de segurança:** proteção digital e física, gestão de identidade, resposta a incidentes e laboratório adversário isolado.
5. **Plano de automação física:** robôs, sensores, sistemas de transporte, células automatizadas e unidades produtivas, sempre com controles de segurança independentes da IA.
6. **Plano de rede de unidades:** instalações coordenadas, operação local, gestão distribuída e padrões comuns de interoperabilidade.

### 15.3 Crescimento por capacidade comprovada

A escala não será reduzida ao tamanho de um protótipo. O protótipo é apenas uma forma de testar e comunicar partes da visão. A expansão deverá ocorrer por módulos, conforme disponibilidade de recursos, evidência técnica, capacidade operacional, equipe, energia, segurança, manutenção e viabilidade financeira.

A ordem não precisa ser uma linha única: pesquisa quântica, software, segurança e robótica podem avançar em trilhas paralelas, desde que cada trilha tenha limites, critérios e revisão próprios.

### 15.4 O que não deve ser confundido

- Um pôster ou mapa é **representação**.
- Um documento de arquitetura é **especificação**.
- Um simulador ou software executável é **protótipo**.
- Um resultado repetido e documentado é **teste validado**.
- Uma instalação delimitada e autorizada é **piloto**.
- Um centro computacional, laboratório ou unidade produtiva operando com equipe, manutenção e governança é **infraestrutura operacional**.

Não declarar servidores, computadores quânticos, robôs, laboratórios ou unidades próprias como existentes antes que sua aquisição, construção, comissionamento e operação tenham evidências verificáveis.

### 15.5 Finalidade e compromisso

A visão de escala permanece civil, pacífica, científica, produtiva e educativa. Segurança, proteção da vida, dignidade humana, privacidade, sustentabilidade e supervisão responsável devem acompanhar o crescimento desde o desenho inicial até a operação.
