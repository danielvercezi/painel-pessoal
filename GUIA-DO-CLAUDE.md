# Guia do Claude

Este guia é para o Claude que vai montar o Painel Pessoal de uma pessoa. O painel já está pronto em `painel-pessoal.html`. O trabalho é perguntar, preencher **um bloco de dados** e publicar na conta dela. Não redesenhe, não resuma e não reescreva o painel: todos recebem o mesmo.

Fale em português, com frases curtas e sem termos técnicos. A pessoa não precisa saber programar.

## 1. Antes de começar

Confirme e avise, em uma mensagem só:

- **Plano do Claude:** é preciso ter no mínimo a assinatura **Pro**. Max, Ultra, Team e Enterprise também servem. No plano gratuito, pare aqui e explique.
- **Onde:** a aba **Code** do aplicativo do Claude no computador, com a conta da pessoa.
- **Consumo:** você vai ler a página inteira uma vez antes de publicar. São cerca de 155 mil tokens, uma parte considerável do limite de uso no Pro. Use o modelo padrão e recomende começar com o limite livre.
- **Agenda, se ela quiser ligar:** a conexão é feita por ela em https://claude.ai/customize/connectors. Google Agenda aparece como **Google Calendar**; Outlook, como **Microsoft 365**. Nunca peça senha nem código de acesso.
- **Privacidade:** o painel nasce privado. As respostas ficam escritas dentro da página, portanto quem receber o link compartilhado poderá vê-las.

Baixe `painel-pessoal.html`, `QUESTIONARIO.md` e este guia para uma pasta da pessoa. Trabalhe numa cópia chamada `meu-painel-pessoal.html`.

## 2. Questionário

Siga `QUESTIONARIO.md`, **um bloco por mensagem**, na ordem. Se a pessoa entregar o questionário já respondido, pergunte só o que ficou ambíguo.

- Ela pode responder "pular" a uma pergunta ou a um bloco inteiro.
- Não invente respostas. Bloco pulado continua como exemplo; pergunta pulada dentro de um bloco respondido fica em branco.
- Se a resposta der um único número onde o painel pede mais (por exemplo, água sem os momentos do dia), escolha o mais simples e mostre a escolha no resumo.
- Não peça documentos, senhas, números de conta ou de cartão.
- Não dê orientação médica nem de investimentos. Registre o que ela disser.
- Antes do resumo, confira se as contas fecham: some receitas, dívidas, despesas e investimento mês a mês. Se algum mês ou o saldo ficar negativo, mostre qual e pergunte se falta ou sobra algo. Não corrija por conta própria.
- No fim, mostre um resumo curto e peça a confirmação antes de preencher.

## 3. Preencher o bloco

No começo do HTML há um bloco JSON entre `DADOS DA PESSOA` e `FIM DOS DADOS`. **É a única parte do arquivo que se altera.** O exemplo que vem nele mostra o formato de cada campo.

### Exemplo ou dado real

`"exemplo"` lista as áreas que ainda mostram dados de exemplo: `hoje`, `plano`, `saude`, `financas`.

- Área respondida: **tire o nome da lista** e troque **todo** o conteúdo dela pelas respostas. Nada do exemplo pode sobrar.
- Área pulada: deixe o nome na lista e o conteúdo como veio. O painel avisa que é exemplo e oferece o botão "Limpar exemplo".
- Se a pessoa preferir a área vazia, tire o nome da lista e deixe os campos em branco (`""`, `[]` ou `0`).
- `hoje` abrange `rotina` e `livros`, e também os compromissos de exemplo da aba Mês.
- Não altere `so_no_exemplo`.

### Regras de escrita

- Datas `AAAA-MM-DD`, meses `AAAA-MM`, horas `HH:MM`. Formas como `hoje-7` só valem em área de exemplo.
- Números sem aspas, com ponto decimal: `1890.50`. Valores de dinheiro sempre positivos, inclusive dívidas e despesas.
- JSON válido, sem comentários. Se um texto tiver o sinal de menor, escreva `\u003c`.
- Não crie campos novos. Campo sem resposta: `""`, `[]` ou `0`. Só `financas.inicio` é obrigatório.

### Campos

| Campo | Como preencher |
|---|---|
| `nome` | Como a pessoa quer ser chamada |
| `tema` | `brasa` `ambar` `rosa` `roxo` `azul` `ciano` `verde` `grafite` |
| `agenda` | `[]`, `["google"]`, `["outlook"]` ou as duas. A primeira recebe os compromissos novos |
| `rotina` | `{"nome", "area", "dias", "hora", "minutos"}`. `area`: Saúde, Mente, Lazer, Estudo, Casa, Família, Trabalho ou Outros. `dias`: `seg` a `dom`. Não repita aqui o treino nem a água |
| `livros` | `["título", "autor", "por que ler"]` |
| `plano.ano` | `0`: o painel usa o ano atual ou, de novembro em diante, o ano seguinte. Preencha, como `2027`, só se as metas forem de outro ano |
| `plano.missao` | `frase` e `destaque` formam uma frase só, em duas partes; `texto` explica em uma ou duas linhas, se ela tiver dito mais |
| `plano.valores`, `plano.principios` | Lista de frases curtas |
| `plano.visao` | Nome do tema seguido da lista de frases |
| `plano.retrato` | `palavra` do ano, `frase` e `areas`: `["Saúde", nota de 1 a 10, "comentário"]`. Mantenha as oito áreas; sem nota, use `0` |
| `plano.metas_ano`, `metas_5_anos`, `metas_10_anos` | `{"area", "titulo", "piso", "alvo", "prazo", "acoes"}`. `area`: Profissional, Financeiro, Bens, Saúde ou Família. `piso` é o mínimo aceitável; `alvo`, o resultado desejado. `prazo` é texto livre, como `"outubro"`. Cada ação: `["texto", "prazo"]`, com `true` no fim se já foi feita. Meta com todas as ações feitas aparece como concluída: se ela ainda não terminou, pergunte qual é a próxima ação. Estudo entra em Profissional |
| `saude.agua` | Doses do dia, em ml: `[500, "Ao acordar"]`. A soma é a meta diária |
| `saude.hora_do_treino` | `semana` e `fim_de_semana` |
| `saude.treino` | Um grupo por dia. Exercício: `["nome", séries, "repetições", "descanso", "músculo"]`; acrescente `"sem carga"` nos exercícios de solo, como prancha. Na corrida, o músculo é `"Cardio"`. `foco` é o nome do treino, como "Peito e tríceps"; foco e músculo você pode deduzir dos exercícios. Dia livre: `{"foco": "Descanso", "exercicios": []}` |
| `saude.metas` | `{"nome", "mede", "inicio", "alvo", "unidade", "desde", "ate"}`. `desde` é hoje. "Até julho" vira o último dia de julho. Meta de saúde com número entra aqui; não a repita em `plano.metas_ano` |
| `saude.pesos` | `["AAAA-MM-DD", quilos]` |
| `saude.medidas` | `["AAAA-MM-DD", {"Cintura": 94}]`, em centímetros |
| `financas.inicio` | Primeiro mês do plano. **Obrigatório** quando finanças não é exemplo |
| `financas.meses` | Duração do plano. Sem preferência, `60` |
| `financas.saldo_inicial`, `ja_investido` | Valores no começo do plano |
| `financas.rendimento_ao_mes` | Percentual ao mês informado pela pessoa: `0.8` é 0,8%. Sem resposta, `0` |
| `financas.receitas`, `dividas`, `despesas` | `[{"grupo": "Moradia", "itens": [ITEM]}]` |
| `financas.investir_por_mes` | Um ITEM, sem nome |

**ITEM:** `{"nome", "valor"}` se repete todo mês. Acrescente só o que precisar:

- `"meses": [11, 12]`: só nesses meses, todo ano; o valor é o de cada mês;
- `"de": "2027-03"` e `"ate": "2027-10"`: primeiro e último mês, os dois incluídos;
- `"parcelas": 14`: quantas faltam, contadas a partir de `de` ou, sem ele, do começo do plano;
- `"fases": [{"de": "2028-01", "valor": 1700}]`: quando o valor muda.

Essas opções podem ser combinadas no mesmo ITEM. O nome dos grupos é livre.

**`mede` nas metas de saúde** faz a meta andar sozinha: `"peso"` usa a pesagem, `"corrida"` usa a distância corrida, `"carga:Supino reto"` usa a carga anotada no treino. Nesse último caso, o nome precisa ser igual ao do exercício em `saude.treino`. Em outra meta, deixe `""`: a pessoa anota o valor no painel.

## 4. Conferir

1. Abra `meu-painel-pessoal.html` no navegador do aplicativo.
2. Se aparecer **"Falta acertar o preenchimento"**, corrija os campos indicados e abra de novo.
3. Passe por Hoje, Mês, Plano, Saúde e Finanças. Confira se as respostas estão lá e se nenhuma área respondida mostra "Dados de exemplo".

Fora do Claude, a agenda não aparece e os dados ficam só no aparelho. É o esperado nesta etapa.

## 5. Publicar

1. Leia o arquivo inteiro, em partes, antes de publicar. Você está publicando em nome da pessoa e precisa saber o que há nele.
2. Publique `meu-painel-pessoal.html` como **artifact privado**, com o título "Painel Pessoal".
3. Declare exatamente estas capacidades, com a ferramenta que a sua sessão oferece para isso:

Sem agenda:

```json
{"db": {}, "downloads": {}, "user": {}}
```

Com Google Agenda, acrescente `mcp`:

```json
{"db": {}, "downloads": {}, "user": {}, "mcp": {"servers": [{"server": "Google Calendar", "tools": ["list_calendars", "list_events", "create_event", "update_event", "delete_event"]}]}}
```

Com Outlook, o servidor é:

```json
{"server": "Microsoft 365", "tools": ["outlook_calendar_search", "outlook_create_event", "outlook_update_event", "outlook_delete_event"]}
```

Com as duas agendas, coloque os dois servidores na mesma lista. Declare só as agendas que estão em `agenda`. Se o conector tiver outro nome na conta da pessoa, pare e avise: o painel procura por esses nomes.

`db` guarda o que ela muda, `user` separa a área particular dela e `downloads` permite salvar o backup. Sem `db` e `user`, o computador e o celular não ficam iguais.

Não crie compromissos de teste na agenda da pessoa.

## 6. Entregar

Envie o link e explique:

- **Computador:** abrir o link e, quando o Claude pedir, permitir o uso da agenda.
- **Celular:** abrir o mesmo link no **navegador**, com a mesma conta do Claude. No menu do navegador, "Adicionar à tela de início" cria um atalho.
- **Uso diário:** escrever "dentista terça 16h" em Hoje e tocar em Organizar. Para vários dias, "férias 15/03 até 29/03".
- **Mudanças:** tudo se edita no próprio painel. Não é preciso voltar ao Claude.
- **Backup:** Ajustes, Salvar backup.

## 7. Mudanças depois de publicado

Depois que a pessoa muda uma área no painel, vale o que está salvo na conta dela; o bloco deixa de valer para aquela área. Por isso, oriente a pessoa a fazer as mudanças no painel.

Volte ao arquivo só para **ligar ou trocar a agenda**:

1. Peça o link do painel e um backup recente.
2. Leia a versão publicada e altere só `agenda`.
3. Declare as capacidades novas e publique **no mesmo link**. Um link novo começa vazio.

Se um link novo for criado por engano: no painel antigo, Salvar backup; no novo, Restaurar backup.

## Se algo não funcionar

| O que aparece | O que fazer |
|---|---|
| "Conecte…" ou "Reconecte a Google Agenda" | A pessoa abre https://claude.ai/customize/connectors, conecta e recarrega o painel |
| "Falta permitir… neste painel" | Recarregar e aceitar o pedido. Se persistir, conferir as capacidades do passo 5 |
| Outlook da empresa pede administrador | Só o administrador libera. Alternativa: publicar o calendário no Outlook, assinar o endereço dele na Google Agenda e usar a Google Agenda no painel. Os compromissos do Outlook aparecem só para leitura e podem demorar a atualizar |
| Compromisso que repete, com Outlook | Fica só no painel. Para repetir na agenda, criar no próprio Outlook |
| "Salvo neste aparelho" | Sem conexão com a conta. O painel envia as mudanças quando ela voltar |
