# ContasZap PDF

Aplicativo web em **HTML, CSS (Tailwind CSS) e JavaScript** para cadastrar contas recebidas pelo WhatsApp, transcrever fotos de comprovantes/mensagens, filtrar por banco e data, selecionar quais contas pagar/imprimir e gerar relatórios prontos para impressão ou **Salvar como PDF (A4)**.

## Funcionalidades

* **Cadastro rápido, colagem de mensagem e transcrição por foto:** Preencha manualmente, cole o texto do WhatsApp ou envie/tire uma foto para transcrever e preencher os campos automaticamente.
* **Filtros e seleção de bancos para impressão:** Filtre por banco, período de datas (incluindo atalhos *Hoje*, *Ontem* e *Últimos 7 dias*) ou busca por texto, e marque/desmarque bancos inteiros ou contas individuais.
* **Folha A4 para impressão / PDF:** Agrupamento por banco (com subtotais por banco e por data) ou por data, ordenações variadas, modo compacto, opção de fonte grande para nome e conta, caixa de conferência `[ ]` e cópia de resumo para WhatsApp.
* **Armazenamento local e backup JSON:** Os dados ficam salvos no `localStorage` do navegador com opção de **Exportar JSON** e **Importar JSON**.

## Como colocar no GitHub e publicar no GitHub Pages

1. Crie um novo repositório no **GitHub** (ex.: `contaszap-pdf`).
2. Envie o arquivo `index.html` e o `README.md` para a raiz do repositório.
3. Para acessar online pelo navegador ou celular, vá em **Settings > Pages**, escolha a branch principal (`main`) e a pasta `/ (root)` e salve.