# TrackIt

Aplicação web para acompanhar hábitos diários: o usuário cria uma conta, faz login e vê o progresso dos hábitos do dia.

> **Status:** em desenvolvimento. Cadastro e login já funcionam com a API. As telas de hábitos e de hoje estão com o layout pronto, mas ainda usam dados fixos. O histórico ainda não foi implementado.

## Tecnologias

- React 18 e Vite
- React Router (navegação entre as telas)
- Axios (requisições à API)
- styled-components (estilização)
- Context API (dados do usuário e progresso do dia)
- react-circular-progressbar e react-loader-spinner

## Funcionalidades

- Cadastro com e-mail, senha, nome e foto
- Login, com os campos bloqueados e um indicador de carregamento enquanto a requisição é feita
- Cabeçalho com a foto do usuário logado
- Menu inferior com o progresso do dia em formato circular
- Layout das telas de hábitos (criação com escolha dos dias da semana) e de hábitos do dia

## Páginas

| Rota | Página |
|---|---|
| `/` | Login |
| `/cadastro` | Cadastro |
| `/habitos` | Meus hábitos |
| `/hoje` | Hábitos do dia |
| `/historico` | Histórico (em breve) |

## Como rodar

```bash
git clone https://github.com/MilenaKozima/projeto11-trackit.git
cd projeto11-trackit
npm install
npm run dev
```

O Vite mostra no terminal o endereço local (normalmente `http://localhost:5173`).

A autenticação usa uma API pública de testes (`mock-api.bootcamp.respondeai.com.br`), então não é preciso rodar nenhum back-end.

## Próximos passos

- Listar, criar e apagar hábitos pela API
- Carregar os hábitos do dia e marcar como concluídos
- Calcular o progresso real do dia
- Implementar o histórico
