# Teste com Técnica do Funil — Fluxo “Home → Lista de Ocorrências → Detalhe da Ocorrência”

## 1. Tela(s) analisada(s)

**Tela(s) / fluxo analisado(s):**  
**Fluxo operacional de consulta** — acessar os **detalhes de uma ocorrência** a partir da tela inicial:
1) **Tela inicial (Home)** — entrada do sistema e acesso ao módulo **Ocorrências**  
2) **Tela de listagem de ocorrências** — seleção de uma ocorrência ativa  
3) **Tela de detalhes da ocorrência (objetivo do fluxo)** — visualização de bases e recursos alocados + ações operacionais

**Print da tela ou fluxo do projeto:**  

<div align="center">
  <small><strong style="font-size: 12px;">Figura 1: Tela inicial</strong></small><br>
   <img src="./tela.jpeg"/><br>
  <small style="margin-top: 4px; font-size: 10px;">Fonte: Material produzido pelos autores (2026).</small><br>
</div>

<div align="center">
  <small><strong style="font-size: 12px;">Figura 2: Listagem de ocorrências</strong></small><br>
   <img src="./lista.jpeg"/><br>
  <small style="margin-top: 4px; font-size: 10px;">Fonte: Material produzido pelos autores (2026).</small><br>
</div>

<div align="center">
  <small><strong style="font-size: 12px;">Figura 3: Tela de detalhes da ocorrência</strong></small><br>
   <img src="./detalhes.jpeg"/><br>
  <small style="margin-top: 4px; font-size: 10px;">Fonte: Material produzido pelos autores (2026).</small><br>
</div>

**Contexto:**  
Este teste avalia a jornada do **operador da central** ao **consultar ocorrências ativas** e **abrir o detalhamento de uma ocorrência específica**, para entender rapidamente **o status** e **os recursos alocados** (bases e tipos de recursos) antes de tomar ações como **pausar** ou **finalizar** a ocorrência.

---

## 2. Tipo de teste

**Tipo de teste:**  
- [x] Tarefa  
- [ ] Conteúdo  
- [ ] Visualização  

**O que será testado:**  
Verificar se o usuário consegue **navegar sem dúvidas** da **Home** até a **tela de Detalhes da Ocorrência**, entendendo:
- qual botão inicia o caminho correto (**Ocorrências**);
- como selecionar uma ocorrência na lista (título/ID/nível/status);
- se, ao chegar no detalhe, ele reconhece que está no lugar certo e consegue **interpretar a alocação** apresentada.

---

## 3. Conjunto de perguntas

### Perguntas na lógica do funil

**Pergunta 1 — abertura (mais ampla):**  
O que você entende que este sistema permite fazer a partir da tela inicial?

**Pergunta 2 — exploração inicial:**  
Ao olhar a tela inicial, qual ação você faria para **consultar ocorrências em andamento**? Por quê?

**Pergunta 3 — foco no objetivo da tarefa (navegação):**  
Agora, imagine que você precisa **abrir os detalhes de uma ocorrência ativa**. Mostre o caminho que você faria a partir da Home (onde você clicaria primeiro e depois).

**Pergunta 4 — aprofundamento (seleção na lista):**  
Na lista de ocorrências, quais informações te ajudam a escolher a ocorrência certa (ex.: título, ID, nível, status, data)?  
O que você espera que aconteça quando você clicar em uma ocorrência da lista?

**Pergunta 5 — fechamento (validação no detalhe):**  
Ao chegar na tela de detalhes, o que te confirma que você está vendo **os detalhes corretos**?  
Há algo que gerou dúvida ou te impediria de confiar nessa tela (ex.: entender “bases e recursos alocados”, números por tipo, ações de pausar/finalizar)?

---

## 4. Objetivo do teste

Confirmar que o usuário:
1) identifica rapidamente o caminho correto na **Home** para consultar ocorrências;  
2) consegue **selecionar** uma ocorrência na listagem com base nas informações exibidas;  
3) chega ao **Detalhe da Ocorrência** e compreende, sem ambiguidade, que ali estão **as bases e os recursos alocados** para aquela ocorrência.

---

## 5. Ação ou entendimento esperado

O usuário deve conseguir, de forma natural e sem auxílio:
- clicar em **“Ocorrências”** na Home para abrir a listagem;
- na lista, identificar uma ocorrência e **acessar seu detalhe** ao selecionar o item;
- na tela de detalhes, compreender que:
  - está visualizando a ocorrência selecionada;
  - a seção **“Bases e recursos alocados”** mostra a distribuição por base e por tipo de recurso;
  - as ações **Voltar**, **Pausar** e **Finalizar ocorrência** são opções operacionais relacionadas ao andamento do atendimento.