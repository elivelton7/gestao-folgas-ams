# 📘 Manual do Usuário — Gestão de Folgas, Banco de Horas e Férias (Time AMS)

Este manual descreve de forma prática como utilizar todos os módulos do sistema de **Gestão de Folgas, Banco de Horas e Programação de Férias do Time AMS**, incluindo as funcionalidades de **Saldo de Horas com Projeção**, **Filtros Multi-Equipe Persistentes** e **Relatórios por E-mail Segmentados por Equipe**.

---

## 1. 🔐 Acesso ao Sistema e Perfis de Usuário

Na tela inicial de login, você pode selecionar o perfil desejado clicando diretamente no botão do perfil ou digitando o usuário, seguido da respectiva senha:

| Perfil | Usuário | Senha | Permissões |
| :--- | :--- | :--- | :--- |
| **Administrador** | `AMS-ADM` | `AMS2026AMS` | **Acesso Total:** Cadastra, edita e exclui folgas e férias; agenda múltiplas folgas direto pela tela de Saldo de Horas; gerencia equipes e colaboradores; importa planilha de Banco de Horas do RH; unifica cadastros duplicados e configura relatórios por e-mail. |
| **Consulta (Leitura)** | `AMS-CLICK` | `ams@2026` | **Somente Leitura:** Visualiza o quadro de folgas, o menu de saldo de horas (com projeções futuras) e a programação de férias; utiliza todos os filtros multi-equipe/período e exporta relatórios para Excel (`.csv`). |

> **Dica:** Sua sessão e suas preferências de filtros permanecem salvas no navegador até que você clique no botão **Sair** (ícone de saída no canto superior direito).

---

## 2. 🧭 Barra Superior (Navegação Principal)

No topo da tela, você encontra os controles globais do sistema:

1. **Seletor de Módulo (`Folgas` | `Saldo de Horas` | `Férias`):** Alterna instantaneamente entre:
   - **Folgas:** Registro e consulta do Quadro de Folgas.
   - **Saldo de Horas:** Visão consolidada do Banco de Horas com projeção pós-folgas e lançamento rápido em lote.
   - **Férias:** Agendamento e acompanhamento da Programação de Férias.
2. **Ícone de Gestão (`👥` — *Apenas `AMS-ADM`*):** Abre a central de **Gestão de Equipes, Colaboradores e Banco de Horas** (edição de saldos, importação de planilha do RH e unificação de colaboradores).
3. **Ícone de Relatórios por E-mail (`✉️` — *Apenas `AMS-ADM`*):** Abre a configuração de disparos automáticos e envio imediato de relatórios por e-mail segmentados por equipe.
4. **Alternador de Tema (`🌙` / `☀️`):** Alterna entre o **Modo Claro** e o **Modo Escuro**.
5. **Indicador de Status (`●`):** Ponto verde indicando que o banco de dados na nuvem está conectado e sincronizado em tempo real.
6. **Perfil Conectado e Botão Sair:** Exibe se você está logado como `AMS-ADM` ou `AMS-CLICK` e permite encerrar a sessão.

---

## 3. 🔍 Filtros Multi-Equipe, Persistência Automática e Botão Refresh (`↻`)

Em todas as grades do sistema (**Quadro de Folgas**, **Saldo de Horas**, **Programação de Férias** e **Gestão de Colaboradores**), você conta com controles avançados de filtragem:

- **Filtro de Múltipla Escolha por Equipe:**
  - Ao clicar no botão **`Time:`**, você pode marcar **uma, duas ou várias equipes ao mesmo tempo** (ex.: filtrar apenas *Iveco* e *Stellantis* simultaneamente).
  - Use o botão **`Limpar`** no topo da lista ou o **`×`** no botão do filtro para voltar a exibir **Todos os Times**.
- **Persistência Automática no Navegador:**
  - Suas escolhas de filtros (equipes selecionadas, aba ativa, janela de período e ordenação) ficam **salvas automaticamente no seu navegador**.
  - Se você fechar a página ou alternar entre menus e voltar depois, o sistema manterá exatamente os filtros que você deixou selecionados.
- **Botão de Atualização Rápida (`↻` Refresh):**
  - Localizado ao lado do filtro de equipes e do botão de exportação Excel.
  - Permite atualizar os dados da grade com **1 clique** (caso outro gestor tenha acabado de lançar uma folga ou férias) sem precisar recarregar a página inteira do navegador.

---

## 4. 📅 Módulo 1: Quadro de Folgas

### 4.1. Como Registrar uma Nova Folga (*Perfil `AMS-ADM`*)
No painel lateral esquerdo (**Registrar Folga**):
1. **Time:** Selecione a equipe para filtrar os colaboradores ou mantenha *"Todos os Times"*.
2. **Colaborador:** Escolha o colaborador na lista (ou clique em **`+ Novo Colaborador`** para cadastrar alguém rapidamente).
   - *Observação:* Ao selecionar o colaborador, o sistema exibe imediatamente o **Saldo Hoje** (descontando folgas já usufruídas após a data-base do RH) e o **Saldo Base RH**.
3. **Data da Folga:** Selecione o dia no calendário (disponível para datas a partir de hoje).
   - **Alerta de Conflito:** Caso outro colaborador **do mesmo time** já tenha folga marcada para a mesma data, o sistema exibirá um alerta amarelo mostrando quem estará ausente, permitindo que você avalie o impacto antes de confirmar.
4. **Duração da Folga:**
   - **Dia Inteiro (`08:00`):** Opção padrão. Equivale a `08:00` horas de desconto no banco de horas quando a data da folga chegar.
   - **Parcial (Horas):** Utilize quando o colaborador for se ausentar apenas algumas horas (ex.: `02:00`, `04:00`). Você pode clicar nos botões rápidos (`1h`, `2h`, `3h`, `4h`, `6h`) ou digitar no formato `HH:MM`.
5. **Descrição / Motivo:** Informe uma justificativa curta (ex.: *"Compensação de Banco de Horas"*, *"Consulta Médica"*).
6. Clique em **Confirmar Agendamento**.

### 4.2. Consultando, Filtrando e Exportando o Quadro de Folgas
No painel principal à direita (**Quadro de Folgas**):
- **Abas `Próximas` e `Passadas`:**
  - **Próximas:** Exibe todas as folgas de **hoje em diante** (ordenadas da mais próxima para a mais distante).
  - **Passadas:** Exibe o histórico de folgas **anteriores a hoje** (ordenadas da mais recente para a mais antiga).
- **Filtros Rápidos:**
  - **Por Período:** `30 dias`, `90 dias`, `Ano Inteiro` (ano corrente completo) ou `Todas`.
  - **Por Equipe (Múltipla Escolha):** Selecione uma ou mais equipes simultaneamente.
- **Coluna `Saldo Hoje`:** Mostra em tempo real o saldo atualizado de cada colaborador em `HH:MM` (verde quando positivo, vermelho quando negativo). Passando o mouse sobre o saldo, você vê a data do último fechamento do RH.
- **Exportar para Excel (ícone de planilha verde):** Gera e baixa imediatamente uma planilha `.csv` (compatível com Microsoft Excel) contendo todos os registros da aba e filtros selecionados, incluindo o saldo de horas atual.
- **Editar ou Excluir (*Apenas `AMS-ADM`*):**
  - Clique no ícone de **lápis (`✏️`)** na linha da folga para alterar data, colaborador, tipo (integral/parcial) ou motivo.
  - Clique no ícone de **lixeira (`🗑️`)** para remover uma folga (com confirmação de segurança).

---

## 5. ⏱️ Módulo 2: Saldo de Horas & Projeção (*Novo!*)

Para acessar, clique em **Saldo de Horas** no seletor do topo da página. Este módulo foi desenhado para dar visibilidade completa do banco de horas e permitir que você já agende folgas de quem está com horas acumuladas vendo na hora como ficará o saldo projetado.

### 5.1. Indicadores Resumo (Topo da Tela)
No topo do módulo, 4 cartões mostram o panorama dos colaboradores filtrados:
1. **Colaboradores:** Quantidade de pessoas exibidas no filtro atual.
2. **Total Acumulado Positivo (Hoje):** Soma de todas as horas positivas disponíveis hoje na equipe selecionada.
3. **Com Folgas Completas (8h) Disp.:** Quantos colaboradores já acumulam ao menos `+08:00h` (1 dia inteiro de folga disponível).
4. **Folgas Futuras Agendadas:** Quantidade de folgas futuras já marcadas e o total de horas que serão abatidas.

### 5.2. Entendendo as Colunas de Saldo e Projeção
A tabela de **Saldo de Horas** apresenta a evolução do saldo em 4 etapas claras:
1. **Saldo Base (RH):** O saldo oficial vindo do último fechamento do RH e sua respectiva data de referência (`Ref: DD/MM/AAAA`).
2. **Abatido até Hoje:** Total de horas de folgas que o colaborador **já usufruiu** após a Data-Base do RH até o dia de hoje.
3. **Saldo Hoje:** O saldo real do colaborador hoje ($\text{Saldo Base RH} - \text{Abatido até Hoje}$). Quando o colaborador possui 1 ou mais dias inteiros de folga disponíveis (múltiplos de `8h`), um badge azul **`Xd`** (ex.: `2d`, `6d`) aparece ao lado do saldo.
4. **Folgas Agendadas (Futuras):** Mostra o total de horas que serão descontadas por folgas futuras já programadas (ex.: `-16:00h (2 agendadas)`) e exibe os chips com as datas (ex.: `20/11 (8h)`).
   - *Dica (`AMS-ADM`):* Você pode cancelar uma folga futura diretamente clicando no **`×`** dentro do chip da data.
5. **Projeção (Pós-Folgas):** Mostra com quanto de saldo o colaborador vai ficar **após retirar todas as folgas futuras já agendadas** ($\text{Saldo Hoje} - \text{Folgas Agendadas Futuras}$).

### 5.3. Como Lançar Múltiplas Folgas Direto da Tela de Saldo (*Perfil `AMS-ADM`*)
Se você vir um colaborador com, por exemplo, **`+17:00h`** (que dá direito a 2 folgas de 8h):
1. Clique no botão **`Lançar Folga`** na última coluna da linha do colaborador.
2. Um painel azul se abrirá logo abaixo da linha do colaborador mostrando a **Simulação em Tempo Real**:
   - `Saldo Hoje` -> `Já Agendado (Futuro)` -> `Novo Lançamento` -> **`Saldo Projetado Final`**.
3. **Para lançar várias folgas de uma vez:**
   - Clique no botão **`Preencher X folgas de 8h`** no canto superior direito do painel (para abrir automaticamente os campos das folgas disponíveis) ou clique em **`+ Adicionar mais um dia de folga`**.
4. Escolha a **Data**, a **Duração** (`Dia Inteiro (08:00)` ou `Parcial` de `1h`, `2h`, `4h`, `6h`) e o **Motivo** para cada linha.
   - Se já houver outro colaborador **do mesmo time** de folga na data escolhida, um aviso amarelo (`⚠️ Conflito no mesmo time`) aparecerá ao lado da data.
5. Veja o **`Saldo Projetado Final`** atualizar instantaneamente conforme você adiciona ou altera as folgas.
6. Clique em **`Confirmar X Folga(s)`** para registrar todas de uma só vez.

---

## 6. 🏖️ Módulo 3: Programação de Férias

Para acessar, clique em **Férias** no seletor do topo da página.

### 6.1. Como Agendar Férias (*Perfil `AMS-ADM`*)
No painel lateral esquerdo (**Agendar Férias**):
1. **Time e Colaborador:** Selecione a equipe e o colaborador.
2. **Início das Férias:** Informe o primeiro dia de saída.
3. **Quantidade de Dias Corridos:** Digite a quantidade de dias ou clique nos atalhos rápidos (`5d`, `10d`, `15d`, `20d`, `30d`).
4. **Volta ao Trabalho (Cálculo Inteligente):**
   - O sistema calcula automaticamente a data de retorno somando os dias corridos.
   - Se o retorno cair em um **sábado ou domingo**, o sistema avança automaticamente para o **próximo dia útil (segunda-feira)** e exibe um aviso informando o ajuste.
   - Caso haja um feriado local na segunda-feira, você pode ajustar manualmente o campo **Volta ao Trabalho**.
5. **Alerta de Conflito de Período:** Se outro colaborador **do mesmo time** tiver férias que se sobreponham aos mesmos dias de ausência, um card de alerta amarelo exibirá os nomes e períodos coincidentes.
6. **Observação (Opcional):** Ex.: *"1º Período"*, *"Férias Coletivas"*.
7. Clique em **Confirmar Férias**.

### 6.2. Acompanhando as Férias (`Em Curso`, `Próximas` e `Passadas`)
No painel principal (**Programação de Férias**):
- **Em Curso:** Lista quem está de férias **neste exato momento** (`Início <= Hoje` e `Retorno > Hoje`).
- **Próximas:** Férias futuras que ainda vão começar.
- **Passadas:** Férias já concluídas (cujo dia de retorno é hoje ou anterior), respeitando os filtros `30 dias`, `90 dias`, `Ano Inteiro` ou `Todas`.
- **Filtro Multi-Equipe, Botão Refresh (`↻`) e Exportação Excel:** Funcionam da mesma forma que nos demais módulos, mantendo sua seleção de times salva no navegador.

---

## 7. ⚙️ Central de Gestão: Equipes, Colaboradores e Banco de Horas (*Apenas `AMS-ADM`*)

Clique no ícone de **Gestão (`👥`)** na barra superior para abrir o painel administrativo com **4 abas**:

### Aba 1: Saldos & Colaboradores
Lista todos os colaboradores com busca rápida por nome e **Filtro de Múltipla Escolha por Equipe**.
- **Como funciona o cálculo automático do `Saldo Hoje`?**
  $$\text{Saldo Hoje} = \text{Saldo Base RH} - \text{Folgas gozadas após a Data-Base até Hoje}$$
  - **Regra importante:** Folgas anteriores ou iguais à **Data-Base do RH** **não** são descontadas novamente (pois já estão contabilizadas no fechamento do RH). Folgas futuras (agendadas para depois de hoje) aparecem na coluna de Projeção do menu Saldo de Horas e só passam a descontar do Saldo Hoje quando o dia da folga chega.
- **Edição Rápida na Linha:** Altere a **Equipe**, o **Saldo Base RH** (ex.: `+14:30` ou `-02:15`) ou a **Data-Base RH** diretamente na tabela e clique no botão **Salvar (`💾`)** da linha.
- **Novo Colaborador:** No topo da aba, preencha Nome, Equipe, Saldo Inicial e Data-Base e clique em **Adicionar**.
- **Excluir Colaborador (`🗑️`):** Remove o colaborador caso tenha sido cadastrado por engano. Se ele possuir folgas ou férias vinculadas, o sistema avisará antes e recomendará usar a aba **Unificar Duplicados**.

### Aba 2: Importar Planilha RH (`.xlsx` / `.csv`)
Permite atualizar o banco de horas de toda a equipe de uma só vez a partir do relatório do RH:
1. **Padrão da Planilha:**
   - **Coluna A:** Nome do Colaborador
   - **Coluna B:** Saldo de Horas no formato `HH:MM` ou `HHH:MM` (aceita valores positivos ou negativos, ex.: `18:45`, `-03:20`, `112:00`).
2. **Passo 1 — Informe a Data-Base do Fechamento do RH:** Campo obrigatório que define até qual data o RH contabilizou as horas da planilha.
3. **Passo 2 — Selecione o Arquivo (`.xlsx`, `.xls` ou `.csv`):**
   - O sistema analisa os nomes automaticamente (ignorando acentos e maiúsculas/minúsculas).
   - **Colaboradores já cadastrados:** São vinculados automaticamente (`Vinculado`).
   - **Colaboradores novos na planilha:** Ficam marcados como **`✨ Criar novo colaborador`** (você pode escolher a equipe na própria linha) — ou, se a pessoa já existir no sistema com um nome abreviado/diferente, basta selecioná-la na lista suspensa da linha! Ao fazer isso, o sistema **atualiza o nome do colaborador para o nome oficial da planilha do RH** e atualiza seu saldo sem gerar duplicidade.
4. **Passo 3 — Aplicar Saldos:** Clique em **Aplicar Saldos** para salvar todas as atualizações e novos cadastros de uma só vez.

### Aba 3: Unificar Duplicados (Merge)
Ideal para corrigir casos em que um mesmo colaborador acabou ficando com dois cadastros (por exemplo, um cadastrado manualmente com nome curto e outro criado na importação da planilha com o nome completo):
1. **Cadastro que será REMOVIDO (Origem):** Selecione o registro duplicado que deseja eliminar.
2. **Cadastro Principal que será MANTIDO (Destino):** Selecione o registro oficial que permanecerá no sistema.
3. **Opções Inteligentes:**
   - Você pode manter o nome do cadastro principal ou adotar o nome completo do registro de origem.
   - Se o destino estiver *"Sem Equipe"*, ele herda automaticamente a equipe do registro antigo.
   - Você escolhe qual **Saldo Base RH** deseja preservar.
4. Clique em **Unificar Cadastros Agora**: Todas as folgas e férias do registro antigo são transferidas para o colaborador principal sem perder nenhum histórico, e a duplicata é removida.

### Aba 4: Equipes
- Cadastre novas equipes digitando o nome (ex.: `SAP`, `Stellantis`, `Manufatura`) e clicando em **Criar Equipe**.
- Visualize quantos colaboradores estão vinculados a cada time.

---

## 8. ✉️ Relatórios Automatizados por E-mail com Filtro por Equipe (*Apenas `AMS-ADM`*)

Clique no ícone de **E-mail (`✉️`)** na barra superior para gerenciar o envio de resumos de folgas e saldos:

1. **Adicionar Destinatário:**
   - Informe o **Nome** e o **E-mail**.
   - **Frequência de Envio:**
     - **Diário (08:00):** Envia todos os dias às 08h da manhã (horário de Brasília).
     - **Semanal (Seg 08:00):** Envia todas as segundas-feiras às 08h.
     - **Tempo Real (Imediato):** Dispara um e-mail automaticamente sempre que uma nova folga é cadastrada.
   - **Equipes do Relatório (Múltipla Escolha):**
     - Escolha quais equipes esse destinatário deseja receber no relatório (ex.: selecionar apenas *Iveco* e *Stellantis* para o Tech Lead responsável por essas duas contas) ou mantenha **Todos os Times** para visão global.
2. **Alterar Equipes, Ativar / Pausar ou Excluir:**
   - Na lista de destinatários cadastrados, você pode **alterar a qualquer momento quais equipes cada pessoa recebe** clicando diretamente no seletor de equipes da linha do destinatário.
   - Também é possível pausar temporariamente o envio clicando no status **Ativo/Pausado** ou remover o destinatário (`🗑️`).
3. **Prévia e Disparo Manual:**
   - Clique em **Ver Prévia do E-mail** para inspecionar o conteúdo que será enviado.
   - Clique no ícone de **Avião de Papel (`✈️`)** ao lado de um destinatário para enviar um relatório avulso naquele instante (respeitando o filtro de equipes configurado para ele), ou em **Disparar p/ Todos Ativos** para enviar imediatamente a toda a lista ativa.
