# Catálogo de Filmes

Este projeto é uma aplicação web desenvolvida em React que consome dados da [OMDb API](https://www.omdbapi.com/) para exibir informações sobre filmes. A plataforma apresenta uma interface moderna e responsiva, com foco na experiência do usuário e boas práticas de desenvolvimento.

## 🚀 Funcionalidades

*   **Página Inicial**: Apresenta os filmes de forma organizada em cards.
*   **Busca de Filmes**: Permite que o usuário pesquise filmes por título.
*   **Página de Detalhes**: Exibe informações completas sobre um filme selecionado, como sinopse, diretor, roteirista, etc.
*   **Página Sobre**: Fornece uma descrição sobre o projeto.
*   **Roteamento**: Navegação fluida entre as páginas sem recarregamento, utilizando rotas dinâmicas.
*   **Internacionalização**: Estrutura preparada para múltiplos idiomas (atualmente configurado para português).

## 🛠️ Tecnologias e Lógica Aplicada

O projeto foi construído utilizando tecnologias modernas do ecossistema JavaScript e React.

*   **React**: Biblioteca principal para a construção da interface de usuário de forma componentizada.
*   **Vite**: Ferramenta de build que proporciona um ambiente de desenvolvimento rápido com Hot Module Replacement (HMR).
*   **React Router DOM**: Utilizado para gerenciar o roteamento da aplicação, permitindo a criação de uma Single-Page Application (SPA).
    *   A lógica de roteamento em `App.jsx` define as rotas principais:
        *   `/`: Página inicial (`HomePage`).
        *   `/filme/:id`: Rota dinâmica para a página de detalhes de um filme específico (`Detail`).
        *   `/sobre`: Página de informações sobre o projeto (`About`).
        *   `*`: Rota para páginas não encontradas (`NotFound`).

### Lógica de Programação

1.  **Componentização**: A aplicação é dividida em componentes reutilizáveis como `Header`, `Footer`, e `Cards`, facilitando a manutenção e escalabilidade.

2.  **Consumo de API**: A lógica para buscar dados de filmes da OMDb API está centralizada, provavelmente dentro dos componentes de página (`HomePage` e `Detail`).
    *   A busca é acionada pelo input de pesquisa do usuário.
    *   O estado de carregamento (`loading`) é gerenciado para fornecer feedback visual enquanto os dados são buscados.
    *   Tratamento de erros e casos sem resultados são exibidos ao usuário.

3.  **Gerenciamento de Estado**: O estado da aplicação (como a lista de filmes, o termo de busca e o estado de carregamento) é gerenciado internamente nos componentes React, possivelmente com hooks como `useState` e `useEffect`.

4.  **Rotas Dinâmicas**: A página de detalhes do filme é um exemplo de rota dinâmica (`/filme/:id`). O ID do filme é extraído da URL (provavelmente com o hook `useParams` do React Router) para buscar as informações específicas daquele título na API.

5.  **Internacionalização (i18n)**: O arquivo `src/locales/pt/translation.json` demonstra que o projeto foi pensado para ser multilíngue. Todos os textos da interface são centralizados, permitindo uma fácil tradução para outros idiomas no futuro.

## ⚙️ Como Executar o Projeto

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/seu-usuario/catalogo-filmes-master.git
    ```

2.  **Instale as dependências:**
    ```bash
    cd catalogo-filmes-master
    npm install
    ```

3.  **Crie um arquivo `.env` na raiz do projeto e adicione sua chave da OMDb API:**
    ```
    VITE_API_KEY=sua-chave-aqui
    ```

4.  **Inicie o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```

A aplicação estará disponível em `http://localhost:5173` (ou outra porta, se a 5173 estiver em uso).

---

*Projeto desenvolvido por Mario Oliveira.*
