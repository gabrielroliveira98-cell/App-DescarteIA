# Glossário do DescarteIA

Os termos técnicos usados no projeto, explicados em palavras simples.

| Termo | O que significa |
|---|---|
| **Front-end** | A parte que a pessoa vê e toca: telas, botões e cores. No DescarteIA é o app feito em React. |
| **Back-end** | A parte dos bastidores, que o usuário não vê. Recebe os pedidos do app e fala com a IA e com o banco de dados. O nosso é em Python. |
| **API** | Funciona como um garçom entre o app e o servidor: o app faz o pedido, a API leva até a "cozinha" e traz a resposta pronta. |
| **Rota (endpoint)** | Cada pedido que a API sabe atender. Ex.: `/api/classificar` classifica um resíduo; `/api/historico` cuida do histórico. |
| **GET, POST, DELETE** | Tipos de pedido. GET busca algo, POST envia ou cria algo e DELETE apaga algo. |
| **JSON** | Formato de texto organizado que os programas usam para trocar informação. Ex.: `{"nome": "Pilha", "reciclavel": false}`. |
| **Banco de dados** | Onde as informações ficam guardadas de forma organizada. No DescarteIA, guarda o histórico. |
| **Tabela** | Uma "aba de planilha" dentro do banco. A nossa se chama `historico`. |
| **SQL** | A linguagem usada para conversar com bancos de dados. |
| **PostgreSQL** | O banco de dados que usamos na nuvem, hospedado no Supabase. |
| **SQLite** | Um banco que é só um arquivo. Usamos no computador para testar. |
| **IA (Inteligência Artificial)** | Programa que aprende padrões e consegue entender e escrever textos. |
| **Modelo de linguagem (LLM)** | Um tipo de IA treinada com muito texto. Usamos o modelo `gpt-oss-20b`, pelo Groq. |
| **Groq** | Empresa que roda modelos de IA na nuvem com muita velocidade e tem plano gratuito. |
| **Prompt** | As instruções que mandamos para a IA, explicando o que ela deve fazer e como deve responder. |
| **Temperatura** | O nível de "criatividade" da IA. Usamos um valor baixo (0.2) para as respostas serem mais precisas. |
| **Chave de API** | Uma senha que dá direito de usar um serviço, como a IA do Groq. Não pode ficar exposta. |
| **Variável de ambiente** | Um lugar seguro para guardar configurações e senhas fora do código. |
| **Nuvem** | Computadores de empresas que ficam ligados 24 horas e rodam sistemas pela internet. |
| **Hospedagem** | O serviço que deixa o sistema rodando na nuvem. Usamos Render, Supabase e GitHub Pages. |
| **Deploy** | O ato de "colocar no ar": pegar o código e fazer ele funcionar na nuvem. |
| **Render** | A plataforma onde a nossa API está hospedada. |
| **Supabase** | A plataforma onde o nosso banco PostgreSQL está hospedado. |
| **GitHub Pages** | Hospedagem gratuita de sites do GitHub. É onde o app está publicado. |
| **Free tier** | O plano gratuito de uma plataforma. O projeto inteiro usa só planos gratuitos. |
| **SaaS** | Software como Serviço: o usuário usa pela internet sem instalar nem manter servidor. Ex.: Gmail, Netflix e o DescarteIA. |
| **CORS** | Regra de segurança do navegador. A API precisa autorizar o site do app a conversar com ela. |
| **Framework** | Um kit pronto que facilita programar. Ex.: FastAPI (back-end) e React (front-end). |
| **React** | Biblioteca para criar telas a partir de pedaços reutilizáveis, chamados componentes. |
| **Vite** | Ferramenta que roda o app durante o desenvolvimento e gera a versão final. |
| **FastAPI** | Framework em Python usado para criar a nossa API. |
| **Componente** | Um pedaço de tela reutilizável. Ex.: o cartão que mostra o resultado (`CardResultado`). |
| **Git** | Programa que guarda o histórico de todas as mudanças no código. |
| **GitHub** | Site onde o código fica guardado e onde o grupo trabalha junto. |
| **Repositório** | A pasta do projeto no GitHub, com todo o código e a documentação. |
| **Commit** | Um "salvamento" de uma mudança, com uma mensagem explicando o que foi feito. |
| **Branch** | Uma cópia de trabalho do código, para cada pessoa mexer na sua parte sem atrapalhar as outras. |
| **Pull Request (PR)** | O pedido para juntar o trabalho de uma branch no código principal. |
| **Merge** | O ato de juntar uma branch no código principal. |
| **Issue** | Uma tarefa ou um problema registrado no GitHub. |
| **Kanban** | Quadro com colunas (A fazer, Em andamento, Feito) que mostra o andamento das tarefas. |
| **ODS** | Objetivos de Desenvolvimento Sustentável da ONU. O DescarteIA atende o ODS 12. |
