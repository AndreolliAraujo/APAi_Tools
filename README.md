# APAi_Tools

Diretório curado de ferramentas de IA em um único arquivo HTML (HTML + CSS + JavaScript puro, sem build e sem dependências). Os dados ficam no navegador (localStorage).

**Site:** https://andreolliaraujo.github.io/APAi_Tools/

## Como usar

- Acesse o [site publicado](https://andreolliaraujo.github.io/APAi_Tools/) (GitHub Pages, atualizado a cada push na `main`).
- Para rodar localmente, abra o `index.html` direto no navegador ou sirva a pasta com qualquer servidor estático (ex.: Live Server do VS Code na porta 5501, ou `python3 -m http.server`).
- Os arquivos `APAi-tools.html` e `ai-tools-directory.html` apenas redirecionam para o `index.html` (para manter links antigos).

## Funcionalidades

- Busca, filtros por categoria, custo e rank (tiers S/A/B/C), ordenação e favoritos.
- Visualização em tabela ou cards, tema claro/escuro.
- Deep linking: os filtros ficam na URL (`#q=...&c=...&cost=...&rank=...&fav=1`).

## Modo Editor

Ative pelo botão **Modo Editor** para adicionar, editar e excluir ferramentas. As alterações ficam salvas apenas no seu navegador.

- **Preencher IA**: usa a API do Google Gemini para sugerir empresa, categorias, descrição, custo, URL e rank. A chave é configurada em **Chave Gemini**, fica só no localStorage e é enviada diretamente à API do Google (header `x-goog-api-key`). Chaves gratuitas: [Google AI Studio](https://aistudio.google.com/).
- **Salvar / Exportar**:
  - *Exportar HTML Atualizado*: baixa um novo `index.html` com o banco atual embutido em `defaultTools`. Basta substituir o arquivo do repositório e fazer commit.
  - *Exportar/Importar JSON*: backup e restauração dos dados (registros inválidos ou duplicados são ignorados na importação).
  - *Restaurar Banco de Dados Original*: descarta as alterações locais.

## Dados

- A lista padrão fica em `defaultTools`, entre os marcadores `/* DEFAULT_TOOLS_START */` e `/* DEFAULT_TOOLS_END */` no `index.html`.
- Ao adicionar ferramentas ao `defaultTools` manualmente, incremente `DATA_VERSION` e liste os nomes novos em `DEFAULT_ADDITIONS` sob essa versão: quem já usa o app recebe só essas ferramentas, sem perder as próprias edições (ferramentas excluídas pelo usuário não voltam). O export HTML faz isso automaticamente.
- Limite: `MAX_TOOLS` (150) ferramentas.

Chaves do localStorage: `ai_tools_db`, `ai_tools_favs`, `ai_tools_data_version`, `ai_tools_removed_defaults`, `ai_tools_db_backup`, `ai_tools_view`, `ai_tools_theme`, `gemini_api_key`, `gemini_model`.

## Licença

Distribuído sob a [GNU General Public License v3.0](LICENSE).
