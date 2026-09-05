# 📸 Gasto na Foto

> Fotografe um comprovante e deixe a IA registrar seu gasto.

O **Gasto na Foto** é um app simples de finanças pessoais. Envie a foto de um comprovante e a inteligência artificial identifica o estabelecimento, os itens, o valor e a categoria da compra. O total é atualizado automaticamente e os registros continuam disponíveis mesmo após recarregar a página.

## Recursos

- Leitura de comprovantes por IA, sem configuração de chave de API.
- Envio de várias imagens de uma vez.
- Suporte a foto da câmera, seleção de arquivo, arrastar e soltar e colar imagens.
- Classificação automática por categoria, com emojis.
- Total de gastos e quantidade de comprovantes atualizados em tempo real.
- Visualização da foto original ao clicar no emoji do comprovante.
- Exclusão individual com opção de desfazer, ou limpeza completa da lista.
- Persistência dos dados no `localStorage` do navegador.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- [Puter.js](https://js.puter.com/v2/) — IA com visão para interpretar os comprovantes
- Google Fonts (Rubik)

## Como executar

1. Baixe ou clone este projeto.
2. Abra a pasta no VS Code.
3. Instale a extensão **Live Server**.
4. Clique com o botão direito em `index.html` e escolha **Open with Live Server**.

Também é possível abrir o arquivo `index.html` diretamente no navegador, mas um servidor local é recomendado para uma experiência mais consistente.

## Como usar

1. Clique ou toque na área com o ícone 🧾.
2. Fotografe ou selecione um ou mais comprovantes.
   - Você também pode arrastar imagens para a área de envio ou colá-las com `Ctrl + V`.
3. Aguarde a IA analisar as imagens.
4. Confira os gastos registrados e o total atualizado no topo.

Para rever o comprovante original, clique no emoji da categoria. Caso algum registro esteja errado, exclua-o pelo botão **✕** e use a opção de desfazer, se necessário.

## Categorias identificadas

| Emoji | Categoria |
| --- | --- |
| 🛒 | Mercado |
| 🚗 | Transporte |
| 🍔 | Comida |
| 💊 | Saúde |
| 🎉 | Lazer |
| 🏠 | Casa |
| 💸 | Outros |

## Estrutura do projeto

```text
.
├── index.html    # Estrutura da página, total, envio de foto e lista de gastos
├── styles.css    # Estilos e layout responsivo
└── scripts.js    # Leitura por IA, gerenciamento dos gastos e armazenamento local
```
---

## 📸 Preview

Acesse: https://gasto-na-foto-blush.vercel.app/

<img src="img/imagem do projeto.png" alt="imagem do projeto">

## Dados e privacidade

Os gastos ficam salvos apenas no armazenamento local do seu navegador (`localStorage`). Isso permite recarregar a página sem perder os registros, mas limpar os dados do site ou usar outro navegador/dispositivo remove ou isola esse histórico.

Na primeira leitura de imagem, o Puter pode solicitar a criação ou o acesso a uma conta gratuita. Antes do envio, a imagem é reduzida para agilizar a análise; a resposta recebida é validada antes de ser adicionada à lista.

## Créditos

Projeto desenvolvido na aula **Missão Programação do ZERO com IA**.
