Welcome to the Poker-Sprints wiki!

# React + TypeScript + Vite
Este modelo fornece uma configuração mínima para que o React funcione no Vite com o HMR e algumas regras do ESLint. Atualmente, dois plugins oficiais estão disponíveis:
- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) usa [Babel](https://babeljs.io/) para Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) usa [SWC](https://swc.rs/) para Fast Refresh
## Expandindo a configuração do ESLint
Se você estiver desenvolvendo uma aplicação de produção, recomendamos atualizar a configuração para habilitar as regras de lint sensíveis ao tipo:
- Configure a propriedade `parserOptions` de nível superior desta forma:
```js
export default tseslint.config({
  languageOptions: {
    // other options...
    parserOptions: {
      project: ['./tsconfig.node.json', './tsconfig.app.json'],
      tsconfigRootDir: import.meta.dirname,
    },
  },
})
```
- Substitua `tseslint.configs.recommended` por `tseslint.configs.recommendedTypeChecked` ou `tseslint.configs.strictTypeChecked`
- Opcionalmente, adicione `...tseslint.configs.stylisticTypeChecked`
- Instale [eslint-plugin-react](https://github.com/jsx-eslint/eslint-plugin-react) e atualize a configuração:
```js
// eslint.config.js
import react from 'eslint-plugin-react'
export default tseslint.config({
  // Set the react version
  settings: { react: { version: '18.3' } },
  plugins: {
    // Add the react plugin
    react,
  },
  rules: {
    // other rules...
    // Enable its recommended rules
    ...react.configs.recommended.rules,
    ...react.configs['jsx-runtime'].rules,
  },
})
```
# Stack utilizada:

  - Node.js v18+
  - Vite v5
  - Dependências listadas no arquivo package.json


  - *React* com *Vite* e *TypeScript*.
  - A organização escolhida ajuda a manter o código modular, limpo e fácil de escalar, facilitando o futuro do desenvolvimento da aplicação:
    - **src/**: Contém o código-fonte da aplicação.
    - **__tests__/**: Diretório para testes unitários ou de integração.
    - **app/**: Onde pode ser centralizado o gerenciamento da aplicação, como componentes principais, configuração do roteamento ou estados globais.
    - **assets/**: Imagens, fontes e outros arquivos estáticos.
    - **components/**: Componentes reutilizáveis da UI.
    - **domain/**: Lógica de domínio, como modelos, serviços ou camadas de abstração específicas da aplicação.
    - **hooks/**: Hooks personalizados, usados para abstrair a lógica de estado ou manipulação de dados.
    - **lib/**: Funções auxiliares ou bibliotecas que podem ser compartilhadas em toda a aplicação.
    - **providers/**: Componentes que fornecem contextos ou estados globais para a aplicação, como provedores de tema ou autenticação.
    - **routes/**: Definições de rotas ou navegação.
    - **schemas/**: Definições de esquemas de validação ou interfaces de tipos, possivelmente com Zod ou outras bibliotecas de validação.
    - **services/**: Funções para interação com APIs, bancos de dados ou outras lógicas de serviço.
    - **utils/**: Funções utilitárias, como formatação de datas, cálculos, entre outros.
    - **App.tsx**: Arquivo principal da aplicação onde o componente raiz é renderizado.
    - **index.css**: Arquivo de estilos globais.
    - **main.tsx**: Ponto de entrada da aplicação (onde o ReactDOM renderiza a aplicação).
  - Utilização de bibliotecas como Radix UI, React Query, React Hook Form e TailwindCSS para um desenvolvimento eficiente e estilizado.

# Principais dependências:
  - Gerenciamento de estado: @tanstack/react-query
  - Formulários: react-hook-form e zod
  - Estilização: tailwindcss e clsx
  - Comunicação com backend: axios e socket.io-client

## Iniciando o Desenvolvimento

1. Clone o repositório.
2. Acesse a pasta do frontend: cd Poker-Sprints.
3. Configure o arquivo .env.local com as seguintes variáveis:
   - VITE_API_URL=<SUA_URL_BASE_DA_API>: URL da api do backend.
4. Instale as dependências: npm install.
5. Inicie o servidor de desenvolvimento: npm run dev.

### **Front-End: .env.local**

Crie um arquivo chamado .env.local na raiz do seu projeto front-end e adicione as variáveis abaixo:

VITE_API_URL=<SUA_URL_BASE_DA_API>


## Metodologias e Organização

- Kanban: Utilizado para gerenciar tarefas e acompanhar o progresso do projeto.
- Organização feita por módulos, garantindo escalabilidade e manutenção.

