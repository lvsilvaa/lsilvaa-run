# lsilvaa-run

Aplicação de gestão de corrida com áreas para treinadores e alunos, autenticação e APIs.

🔗 **Demo:** https://lsilvaa-run.vercel.app

## Sobre o projeto

O **lsilvaa-run** é uma aplicação web voltada à gestão de corrida, com áreas separadas para treinadores (coach) e alunos (student). O projeto conta com autenticação de usuários e rotas de API próprias para dar suporte às funcionalidades da plataforma.

## Funcionalidades

- Área do treinador (coach) e área do aluno (student);
- Autenticação de usuários, com JWT e bcrypt;
- APIs de autenticação, treinadores, alunos, treinos (workouts), upload e integração com Strava;
- Persistência de dados com Neon Database;
- Integração com Firebase.

## Tecnologias

- Next.js
- React
- TypeScript
- Tailwind CSS
- Neon Database
- Firebase
- JWT e bcrypt

## Como executar

Clone o repositório e instale as dependências:

```bash
git clone https://github.com/lvsilvaa/lsilvaa-run.git
cd lsilvaa-run
npm install
```

Configure as variáveis de ambiente necessárias para os serviços utilizados pelo projeto (banco de dados, autenticação e integrações) em um arquivo `.env.local`. Não compartilhe credenciais reais no repositório.

Depois, inicie o servidor de desenvolvimento:

```bash
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000) no navegador.

## Autor

**Leonardo Silva**

- GitHub: https://github.com/lvsilvaa
- LinkedIn: https://www.linkedin.com/in/leonardosilva-826083231/
