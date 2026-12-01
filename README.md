# PrazoControl - Calculadora & Configurações

Sistema estático em HTML, CSS e JavaScript puro para cálculo de prazos processuais (CPC/2015 e Lei nº 11.419/2006), hospedado no **GitHub Pages**.

## Como funciona a sincronização de Feriados e Recessos

Todos os usuários que acessam o sistema carregam automaticamente a lista oficial publicada no arquivo **`feriados.json`** na raiz do repositório.

### Fluxo para o Administrador publicar novos feriados/recessos para todos:
1. Acesse o sistema e entre no painel **Configurações** (senha padrão inicial: `admin123`).
2. Cadastre os novos feriados ou períodos de recesso (eles ficam salvos como **Rascunho Local** no seu navegador para você testar nos cálculos).
3. Clique em **Exportar feriados.json (GitHub)** para baixar o arquivo `feriados.json` atualizado.
4. No seu repositório do GitHub (`gtsistemastech-web/calculadora_prazo`), envie/substitua o arquivo `feriados.json` na branch `main`.
5. Após a publicação do GitHub Pages (alguns segundos), qualquer pessoa em qualquer computador passará a carregar os novos feriados automaticamente.

> **Dica:** Você também pode editar o arquivo `feriados.json` diretamente pelo editor web do GitHub caso queira fazer ajustes rápidos.

## Estrutura de Arquivos
- `index.html` — Estrutura da Calculadora e do Painel Administrativo
- `styles.css` — Estilos, modo claro/escuro e responsividade
- `app.js` — Motor de cálculo (CPC/2015, Gauss Computus, sincronização com `feriados.json`)
- `feriados.json` — Base pública oficial de feriados extras e recessos carregada por todos os usuários
