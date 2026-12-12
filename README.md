# Desenvolvimento por Abordagem Tática

O site apresenta o projeto acadêmico desenvolvido para a disciplina de **Processo de Software**. O Desenvolvimento por Abordagem Tática apresenta uma especificação de um processo simplificado para uso no PDS Corporativo baseado na abordagem iterativo-incremental. 

O site foi criado utilizando as tecnologias **HTML**, **Tailwind CSS v4** e **JavaScript**.


## Narrativa

Uma equipe especializada recebe uma missão: desenvolver uma solução tecnológica para atender a uma necessidade específica. Mas nenhuma missão começa com todas as informações disponíveis. É preciso reconhecer o terreno, definir os objetivos e elaborar estratégias.

O squad reúne diferentes especialidades. Os Infiltrados coletam informações e identificam as necessidades do cliente; a Equipe de Assalto planeja e executa o desenvolvimento e valida se cada entrega atende aos objetivos; os Coordenadores acompanham a operação, removem obstáculos e mantêm a equipe alinhada.

A missão é dividida em campanhas, cada uma com uma meta específica. Ao final de cada campanha, os resultados são avaliados e as estratégias podem ser ajustadas. Assim, campanha após campanha, a equipe constrói a solução final.

## O squad

- **Os Infiltrados (Product Owner):** coletam informações com o cliente, priorizam tarefas e podem ajustar o escopo, as metas e os objetivos da missão.
- **Equipe de Assalto (Desenvolvedores):** define a arquitetura e as tecnologias, escreve testes, implementa, testa e implanta a solução.
- **Coordenadores (Gerente):** acompanham o trabalho e ajudam a equipe a atingir suas metas. Compartilham técnicas e ferramentas, removem obstáculos e ajudam a gerenciar conflitos.

## Valores da equipe

- **Determinação:** buscar continuamente os objetivos definidos.
- **Cooperação:** apoiar colegas que estejam com dificuldades, mesmo quando não pedem ajuda.
- **Comunicação:** compartilhar ações, dificuldades e percepções ao longo do desenvolvimento.
- **Foco:** concluir as tarefas da iteração e ajudar o time a alcançar a meta.
- **Adaptabilidade:** ajustar estratégias diante de novas informações e mudanças de cenário.

## Eventos do processo

### Reconhecimento do terreno e da missão — Planejamento geral

Evento inicial, realizado com a participação do cliente. Conforme a complexidade do projeto, pode acontecer em dois momentos. No primeiro, a equipe coleta requisitos, define o escopo e identifica as principais funcionalidades. No segundo, que pode ocorrer dois ou três dias depois, apresenta protótipos e define aspectos de UX, design e identidade visual.

**Artefato:** A Missão.

### Dividir e Conquistar — Planejamento operacional

A equipe divide o projeto em campanhas de 15 dias, cada uma com uma meta que contribui para o objetivo geral.

**Artefato:** Quadro Kanban.

### A campanha — Iteração

Período de até 15 dias em que a equipe trabalha para alcançar uma meta da missão. Uma nova campanha começa quando a anterior termina ou quando sua meta é atingida, mesmo antes do prazo.

**Artefato:** Meta incrementada.

### Operação Kamikaze — Teste de fogo e CI/CD

Próxima ao fim da campanha e antes da entrega da meta, reúne o squad em um ambiente de testes para encontrar falhas antes que a solução chegue ao cliente. A equipe testa as funcionalidades, verifica se o build e os testes automatizados estão aprovados e simula a publicação e a reversão da versão, se necessário. Erros graves são corrigidos antes do encerramento da campanha; os achados são registrados para análise no Orientar-se.

**Artefato:** Diário de Operações.

### Planejamento tático — Reunião diária

Reunião de até 15 minutos para esclarecer dúvidas, sugerir soluções para impedimentos, ajustar a abordagem das tarefas quando necessário e verificar o progresso em direção à meta.

**Artefato:** Diário de Operações, com o registro das decisões.

### Orientar-se — Retrospectiva da iteração

Ao fim da campanha, a equipe avalia os resultados e define os próximos passos. Pode avançar para novas metas, modificar as metas existentes ou trabalhar em paralelo nelas. Os Infiltrados podem trazer novas informações do cliente para orientar as decisões.

**Artefato:** Plano de Campanha.

### Pedido de prioridade

Reunião extraordinária e urgente, sem horário ou data definidos. Pode envolver toda a equipe ou apenas parte dela e serve para resolver uma pendência crítica; deve ser convocada somente quando realmente necessária.

## Artefatos

- **A Missão:** descrição do software a ser desenvolvido. Quando ainda não está clara, novas informações do cliente ajudam a orientar a equipe.
- **Quadro Kanban:** visualiza o trabalho planejado, em andamento e concluído.
- **Meta incrementada:** entrega que representa uma parte funcional da missão.
- **Plano de Campanha (Sprint Backlog):** define a meta e o trabalho planejado para uma iteração.
- **Diário de Operações:** registra decisões das reuniões diárias, pedidos de prioridade e resultados da Operação Kamikaze.

## Diagrama de atividades

O diagrama representa o fluxo geral do processo: reconhecer a missão, dividir o trabalho em campanhas, executar e acompanhar cada campanha e decidir se há outras campanhas a realizar. Se houver, o fluxo retorna à campanha; caso contrário, a missão é encerrada.

## Executar localmente

Pré-requisitos: Node.js e npm. Execute os comandos na pasta que contém `package.json` e `index.html`:

```bash
npm install
npm run build
python3 -m http.server 4173
```

Depois, acesse [http://localhost:4173](http://localhost:4173). Para recompilar o CSS automaticamente durante o desenvolvimento, use `npm run watch` em outro terminal.

