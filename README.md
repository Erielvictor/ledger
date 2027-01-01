# Ledger

O Ledger é um site para controlar os gastos do mês. Você registra o que gastou e o que recebeu, e acompanha cartões, parcelas e assinaturas no mesmo lugar. Se preferir não digitar tudo, dá para importar o extrato do banco: o site lê as compras e sugere a categoria delas.

**Para testar: https://python-projects-gold.vercel.app**

Crie uma conta com e-mail ou entre com o Google. Pode inventar os gastos. Os das telas abaixo também são fictícios.

![Painel do Ledger com saldo, fatura estimada e gastos por categoria](docs/imagens/painel.png)

## O que tem no site

Além de despesas e receitas, o Ledger registra compras parceladas, transferências entre contas e tudo o que se repete todo mês. Cada categoria pode ter um limite, e o site manda um e-mail quando os gastos chegam a 80% dele e outro quando chegam a 100%.

O extrato entra por arquivo OFX ou QFX, e você revisa as sugestões antes de salvar. Há ainda os gráficos do ano, uma nota de saúde financeira do mês e um extrato mensal em PDF, enviado por e-mail.

| Importação do extrato | Saúde financeira |
| --- | --- |
| ![Transações do extrato com categoria e conta sugeridas](docs/imagens/importar-extrato.png) | ![Nota de saúde financeira e resumo do mês](docs/imagens/saude-financeira.png) |

## Como foi feito

Comecei em julho de 2026 com um arquivo Python que rodava no terminal. Era um menu de texto: cadastrava usuários e despesas e listava os gastos por categoria. No fim do mesmo mês, refiz o projeto em Django, com banco de dados e uma API.

Entre agosto e setembro, o projeto ganhou uma interface em React e virou um site. Foi quando entraram o parcelamento, as transferências, os limites, o login com Google e a primeira importação de extrato. Em outubro e novembro, fiz as despesas recorrentes, a nota de saúde financeira e os testes automatizados, e refiz as sugestões da importação e o visual.

Em dezembro, publiquei na Vercel, com o banco no Supabase. O tutorial e a página de Ajuda são dessa fase.

## O que deu mais trabalho

A importação do extrato. O banco abrevia as descrições e enche de códigos, então o site olha primeiro para o que a pessoa já confirmou antes, depois para um modelo treinado com o histórico dela e, por último, para regras por palavra-chave. Se nada disso der uma resposta confiável, a categoria fica em branco e a pessoa escolhe.

O extrato também pode trazer uma compra que você já lançou à mão. Para ela não contar duas vezes, a importação compara descrição, valor e data com o que está salvo e deixa as repetidas desmarcadas.

No cartão, o que complica é a data. Uma compra feita a partir do dia do fechamento só é cobrada na fatura seguinte, então guardo as duas: o dia da compra e o mês da cobrança.

Os e-mails de limite eu precisei mudar. Eles saíam em segundo plano, só que a hospedagem pode pausar o processo assim que o site responde, e aí o e-mail se perde. Hoje o envio acontece antes da resposta, com a despesa já salva. Se o e-mail falhar, o lançamento continua lá.

## Tecnologias

Python, Django e Django REST Framework no back-end, React e Vite no front-end. O banco é PostgreSQL, no Supabase, e o site fica na Vercel. As sugestões da importação usam scikit-learn.

## O que vem depois

Quero usar um modelo de linguagem (LLM) nas compras que o site ainda não consegue categorizar. Isso ainda está só no plano. Antes disso, preciso deixar o painel mais rápido.
