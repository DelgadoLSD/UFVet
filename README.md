<p align="center">
  <img src="frontend/public/compartilhar.jpg" alt="Página inicial do UFVet: Seu pet pode salvar uma vida! Quando um cão ou gato precisa de sangue, cada minuto conta." width="720">
</p>

# UFVet

**Um portal web que ajuda tutores de cães e gatos que precisam de uma transfusão de sangue a encontrar doadores voluntários.**

**No ar:** [ufvet.onrender.com](https://ufvet.onrender.com)

## Por que existe

Em Viçosa (MG) não há banco de sangue para cães e gatos: o sangue é coletado na hora, quando surge um animal que precisa dele. Quando os doadores conhecidos do hospital não podem ajudar, o tutor do animal doente procura voluntários em grupos de redes sociais, e quem aparece chega ao hospital sem nenhuma informação conhecida, como o tipo sanguíneo. Se o voluntário não puder doar, o tempo e o custo dos exames se perdem.

O UFVet reúne num só lugar os tutores dispostos a ajudar e guarda os dados de saúde que um veterinário já conferiu, para que a próxima emergência comece com mais informação.

## Como funciona

1. **O tutor cadastra o seu animal como doador**, com fotos, peso, idade e exames.
2. **Um veterinário confere os dados** e registra a validação, assinada com nome e CRMV e válida por um ano. O tipo sanguíneo só aparece no perfil depois que um veterinário confirma a tipagem.
3. **Quem precisa de sangue procura doadores**, mesmo sem ter conta, por espécie, tipo sanguíneo, cidade e bairro. Os animais que atendem a mais critérios de doação aparecem primeiro, mas nenhum é excluído: o veterinário avalia cada caso, e o tutor do doador decide se doa.
4. **O contato fica protegido.** O telefone e o e-mail dos doadores só aparecem para veterinários e para os tutores que um veterinário liberou, por até sete dias.

A página inicial também explica a doação: quem pode doar, como é o procedimento e os mitos mais comuns.

## Quem usa

| Perfil                | O que faz                                                                                |
| --------------------- | ---------------------------------------------------------------------------------------- |
| Visitante (sem conta) | Lê sobre a doação e procura doadores, sem ver os contatos                                |
| Tutor                 | Cadastra os animais, envia os exames e pede a um veterinário o acesso aos contatos       |
| Veterinário           | Entra por convite da instituição, valida doadores, registra doações e libera os contatos |

## Situação

O portal foi publicado em outubro de 2026 e avaliado em novembro por 34 tutores, que deram a ele a nota média de 91,8 de 100 na _System Usability Scale_ (SUS), um questionário padrão para medir a facilidade de uso de um sistema. O foco está em Viçosa e região, mas o cadastro aceita qualquer cidade do Brasil.

O UFVet é o Trabalho de Conclusão de Curso de Ciência da Computação da Universidade Federal de Viçosa (UFV) e ainda não está em uso oficial pelo Hospital Veterinário da UFV.

## Experimente

- **No site publicado**, dá para ler a página inicial e usar a busca sem criar conta. Como a busca já tem animais de pessoas reais, pedimos que não sejam cadastrados animais de teste por lá.
- **Para ver todas as funções**, inclusive as do veterinário, rode a cópia local abaixo, que já vem com contas e animais de exemplo.

## Rodar no seu computador

Precisa do [Node.js](https://nodejs.org) 22.18 ou mais novo e do [PostgreSQL](https://www.postgresql.org).

Primeiro, a API:

```bash
git clone https://github.com/DelgadoLSD/UFVet.git
cd UFVet/backend
npm install
cp .env.example .env   # preencha a senha do PostgreSQL e gere as três chaves (as instruções estão no arquivo)
npm run db:migrate     # cria o banco e as tabelas
npm run db:generate    # prepara o acesso ao banco
npm run db:seed        # cadastra o Hospital Veterinário da UFV
npm run db:exemplos    # cria contas e animais de exemplo
npm run dev            # liga a API em http://localhost:3000/api
```

Depois, em outro terminal, o site:

```bash
cd UFVet/frontend
npm install
npm run dev            # abre o site em http://localhost:5173
```

Todas as contas de exemplo usam a senha `ufvet-exemplo`. Estas duas mostram o mesmo site pelos dois lados:

| E-mail                | Perfil      |
| --------------------- | ----------- |
| `victor@example.com`  | Veterinário |
| `beatriz@example.com` | Tutora      |

No perfil de outro tutor, o veterinário vê o contato, e a tutora só pode pedir a liberação. A lista completa de contas está no [README do back-end](backend/README.md#contas-de-exemplo). No computador, os e-mails de confirmação não são enviados: eles viram arquivos em `backend/emails-locais/`, para abrir no navegador.

## Testes

```bash
npm test   # na pasta backend: as regras da API, num banco só para os testes
npm test   # na pasta frontend: as regras que rodam no navegador
```

Além deles, os [roteiros de navegador](testes-navegador/README.md) usam o site como uma pessoa faria, com o Playwright, numa cópia isolada do sistema.

## Tecnologias

| Parte          | Tecnologias                                                                   |
| -------------- | ----------------------------------------------------------------------------- |
| Site           | React, Vite, Tailwind CSS e React Router                                      |
| API            | Node.js, Express e Zod                                                        |
| Banco de dados | PostgreSQL, com o Prisma                                                      |
| Testes         | Vitest, Supertest, Playwright e axe-core                                      |
| Publicação     | Render (site e API), Neon (banco), Google Apps Script (e-mails) e UptimeRobot |

## Segurança e privacidade

- As senhas são guardadas com bcrypt, e o login expira em oito horas.
- O e-mail e o telefone ficam cifrados no banco (AES-256-GCM).
- O portal não pede CPF, CEP nem localização exata: só a cidade e o bairro.
- As fotos são gravadas sem os dados de localização do arquivo original.
- Há limite de tentativas, bloqueio de pedidos vindos de outros sites e cabeçalhos de segurança.

Os detalhes estão no [README do back-end](backend/README.md#segurança).

## Estrutura do repositório

| Pasta                                  | O que tem                                                      |
| -------------------------------------- | -------------------------------------------------------------- |
| [frontend/](frontend/)                 | O site, em React                                               |
| [backend/](backend/)                   | A API, o banco de dados e o passo a passo da publicação        |
| [testes-navegador/](testes-navegador/) | Os roteiros que usam o site como uma pessoa faria              |
| [docs/](docs/)                         | Os requisitos, os casos de uso e a modelagem do banco de dados |
