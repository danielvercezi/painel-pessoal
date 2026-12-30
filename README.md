# Painel Pessoal

Um painel pessoal que reúne agenda, metas, saúde e finanças no mesmo lugar, ligado à sua Google Agenda ou ao seu Outlook. Ele fica na sua conta do Claude e funciona no computador e no celular.

Bônus dos alunos da [Biblioteca Executiva](https://analyticscorp.com.br/), da Corp Analytics.

![Aba Hoje, com dados de exemplo](imagens/hoje.jpg)

## Antes de começar

- **Assinatura do Claude: no mínimo o plano Pro.** O plano gratuito não publica o painel.
- **Aplicativo do Claude no computador**, na aba **Code**: [baixar](https://claude.ai/download).
- **Para ligar a agenda:** conecte antes o **Google Calendar** ou o **Microsoft 365** em [Conectores](https://claude.ai/customize/connectors).

A montagem usa uma parte considerável do limite do plano Pro. Prefira começar quando o limite estiver livre.

## Como montar o seu

1. Abra o aplicativo do Claude no computador e entre na aba **Code**.
2. Escolha uma pasta vazia, por exemplo "Painel Pessoal".
3. Cole esta frase:

```text
Quero montar o meu Painel Pessoal. Baixe os arquivos de https://github.com/danielvercezi/painel-pessoal, leia o GUIA-DO-CLAUDE.md e siga o passo a passo: faça o questionário comigo, preencha o painel e publique na minha conta, só para mim.
```

4. Responda ao questionário. São seis blocos, e qualquer pergunta pode ser pulada. Para pensar com calma, leia antes o [questionário](QUESTIONARIO.md).
5. Confirme o resumo e abra o link que o Claude entregar.

## O que o painel faz

| Aba | O que reúne |
|---|---|
| **Hoje** | Agenda do dia, água, treino, atividades e livros. Escreva "dentista terça 16h" e o compromisso vai para o dia e a hora certos |
| **Mês** | Calendário por ano, mês ou semana, inteiro na tela do computador. Pessoal em roxo e trabalho em azul. Escreva "férias 15/03 até 29/03" e o período vira uma faixa só. Arraste um compromisso para outro dia e a agenda muda junto |
| **Plano** | Missão, valores, roda da vida e metas do ano, de 5 e de 10 anos, cada uma com o seu plano de ação |
| **Saúde** | Treino, cargas, água, peso e medidas. As metas avançam com o que você anota |
| **Finanças** | Receitas, dívidas, despesas, saldo e investimentos, mês a mês, com fórmulas que se editam como em planilha |

![Aba Mês](imagens/mes.jpg)

![Aba Finanças](imagens/financas.jpg)

As imagens usam dados de exemplo. No painel, o que ainda é exemplo aparece com aviso e pode ser limpo com um clique.

## No celular

<img src="imagens/celular.jpg" alt="Hoje, Mês e Saúde no celular" width="720">

Abra o mesmo link no **navegador** do celular, com a mesma conta do Claude. O que você marca em um aparelho aparece no outro. Pelo menu do navegador, "Adicionar à tela de início" cria um atalho.

## Agendas

- **Google Agenda:** o painel lê, cria, muda e exclui compromissos. A cor de pessoal ou trabalho também vai para a agenda.
- **Outlook pessoal ou da empresa:** usa o conector Microsoft 365. Na conta da empresa, o administrador precisa liberar. Compromissos que se repetem são criados no próprio Outlook. A cor de pessoal ou trabalho fica só no painel.
- **Sem agenda:** os compromissos ficam guardados no painel.

Na primeira abertura, o Claude pede a sua permissão para usar a agenda.

## Privacidade

- O painel nasce privado, na sua conta. Quem criou este modelo não tem acesso aos seus dados.
- As respostas do questionário ficam escritas na página. Se você compartilhar o link, quem abrir poderá vê-las.
- O que você muda depois no painel fica na sua área particular da conta.
- Em **Ajustes**, você salva e restaura um backup quando quiser.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `painel-pessoal.html` | O painel pronto, com dados de exemplo |
| `GUIA-DO-CLAUDE.md` | O passo a passo que o Claude segue |
| `QUESTIONARIO.md` | As perguntas, para ler ou responder antes |
