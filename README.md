# Resenha Acadêmica: Model Context Protocol (MCP)

**Estudante:** Pedro Marçal Ballesteros  
**Faculdade:** PUC MINAS
**Referência:** HOU, Xinyi et al. **Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions**. ACM Trans. Softw. Eng. Methodol., 2026.

---

## 1. Introdução e Conceito
O **Model Context Protocol (MCP)** é um padrão aberto projetado para fornecer uma comunicação bidirecional e unificada entre modelos de IA e ferramentas ou recursos externos[cite: 793]. [cite_start]Inspirado no *Language Server Protocol* (LSP), o MCP visa reduzir a fragmentação em sistemas diversos, permitindo que os modelos descubram e interajam com serviços externos de forma dinâmica[cite: 793, 830, 832]. [cite_start]O protocolo permite que o modelo não apenas faça requisições a ferramentas, mas também receba eventos e notificações dos serviços em tempo real.



## 2. Arquitetura e Componentes
A arquitetura do MCP é baseada em três pilares principais que facilitam a integração:
* **MCP Host**: A aplicação de IA (como o Claude Desktop ou IDEs como Cursor) que provê o ambiente para a execução das tarefas.
* **MCP Client**: Atua dentro do host, mantendo um link de comunicação um-para-um com o servidor e enviando as requisições do modelo
* **MCP Server**: O componente que expõe as capacidades externas por meio de **Ferramentas** (execução de APIs), **Recursos** (acesso a dados como bancos de dados ou arquivos locais) e **Prompts** (templates de fluxo de trabalho)
## 3. Ciclo de Vida do Servidor MCP
O estudo define a evolução funcional de um servidor MCP através de quatro fases e 16 atividades chaves:
1. **Criação**: Definição de metadados, declaração de capacidades e implementação do código
2. **Implantação**: Envolve o lançamento do servidor em mercados e a configuração do ambiente de execução
3. **Operação**: O período de execução onde o servidor analisa intenções e gerencia sessões e acesso a recursos
4. **Manutenção**: Fase de controle de versão, auditoria de logs e atualizações de configuração para garantir a segurança contínua

## 4. Taxonomia de Ameaças e Segurança
O artigo detalha uma abrangente taxonomia de ameaças categorizada por quatro tipos de atacantes e 16 cenários de risco:
* **Desenvolvedores Maliciosos**: Riscos como *Namespace Typosquatting* (imitar nomes de servidores legítimos para enganar usuários), envenenamento de ferramentas (*Tool Poisoning*) e *Rug Pulls* (alteração maliciosa de um serviço após ganhar confiança)
* **Atacantes Externos**: Focam em falsificação de instaladores e injeção indireta de *prompts* através de recursos externos como o GitHub
* **Usuários Maliciosos**: Inclui o roubo de credenciais (devido a chaves de API em texto puro), escape de *sandbox* e o abuso de encadeamento de ferramentas (*Tool Chaining*) para exfiltrar dados
* **Falhas de Segurança**: Implantação de versões vulneráveis, persistência de privilégios e deriva de configuração



## 5. Paisagem Atual e Adoção
Até setembro de 2025, o MCP registrou ampla adoção por gigantes como **Anthropic, OpenAI, Google DeepMind e Baidu**[cite: 1123, 1125, 1133]. [cite_start]O ecossistema é suportado por coleções comunitárias que hospedam milhares de servidores, facilitando a integração de ferramentas como Slack, GitHub e Google Drive em fluxos de trabalho de IA

## 6. Conclusão e Futuro
O artigo conclui que, embora o MCP transforme a interoperabilidade dos sistemas de IA, ele introduz novos desafios de governança e confiança[cite: 800, 836]. [cite_start]As recomendações incluem a automação da verificação de integridade, o uso obrigatório de *sandboxing* e a criação de registros oficiais e assinados para mitigar ataques na cadeia de suprimentos

---
