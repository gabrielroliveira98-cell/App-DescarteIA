# Registro de decisões técnicas – DescarteIA

Este documento registra as principais escolhas que o grupo fez ao longo do semestre: o que decidimos, por quê e o que mudou com isso.

---

## 1. Usar Inteligência Artificial em vez de uma lista fixa de resíduos

- **Decisão:** a classificação é feita por uma IA de linguagem, e não por uma lista de palavras.
- **Por quê:** numa lista fixa, a pessoa teria que saber o nome "certo" do resíduo. Com a IA, ela escreve do jeito dela ("pet de coca", "pilha do controle"), inclusive com erro de digitação.
- **Consequência:** o app depende de um serviço externo de IA, e precisamos tratar respostas erradas ou fora do formato.

## 2. Trocar de IA até chegar no Groq

- **Decisão:** usar o Groq com o modelo `openai/gpt-oss-20b`.
- **Histórico:** o protótipo usava a Anthropic, que é paga. Passamos para o Gemini, que começou a devolver erro 503 de "alta demanda". Fechamos com o Groq.
- **Por quê:** é gratuito, rápido e estável, e segue o mesmo formato de pedido da OpenAI. Isso facilita trocar de modelo no futuro.

## 3. Back-end em Python com FastAPI (no lugar de C#)

- **Decisão:** reescrever o back-end, que tinha começado em C#, em Python com FastAPI.
- **Por quê:** Python era a linguagem que estávamos usando na disciplina e a maioria do grupo dominava melhor. O FastAPI valida os dados sozinho e gera a documentação automática em `/docs`.
- **Consequência:** perdemos o código inicial em C#, mas o projeto ficou mais fácil de manter para todo o grupo.

## 4. Ter um back-end entre o app e a IA

- **Decisão:** o app não chama a IA direto. Ele chama a nossa API, e a API chama a IA.
- **Por quê:** segurança. Se a chave da IA ficasse dentro do app, qualquer pessoa poderia copiá-la. Na API, a chave fica guardada numa variável de ambiente no servidor.
- **Consequência:** a API também passou a validar as respostas e a cuidar do banco de dados.

## 5. Limitar a IA a 16 categorias fixas

- **Decisão:** a IA só pode responder uma de 16 categorias (Papel, Plástico, Eletrônico, Pilha ou bateria, Outro etc.). Se ela devolver uma categoria fora da lista, a API troca por "Outro".
- **Por quê:** a IA às vezes inventava categorias. Com a lista fixa, o app sempre sabe que cor e ícone usar.
- **Reforços:** temperatura baixa (0.2) para respostas mais precisas, resposta obrigatória em JSON e a instrução de não inventar informação e pedir mais detalhes quando a descrição for vaga.

## 6. Front-end em React com Vite

- **Decisão:** fazer o app em React, usando o Vite.
- **Por quê:** o React é muito usado no mercado e trabalha com componentes reutilizáveis (o cartão de resultado aparece nas duas telas). O Vite deixa o desenvolvimento rápido.
- **Organização:** separamos o código em arquivos (`api.js`, telas e componentes), e cada integrante conseguiu trabalhar na sua parte sem conflito no Git.

## 7. Dois bancos: SQLite no computador, PostgreSQL na nuvem

- **Decisão:** usar SQLite para rodar no computador e PostgreSQL (Supabase) na nuvem, com o mesmo código, graças ao SQLAlchemy.
- **Por quê:** o SQLite é só um arquivo, então cada integrante roda o projeto sem instalar banco nenhum. O PostgreSQL é um banco profissional, gratuito no Supabase.
- **Problema que apareceu:** no PostgreSQL, textos maiores que o tamanho da coluna quebravam o salvamento. Mudamos os campos longos para o tipo `text`.

## 8. Hospedagem só em planos gratuitos

- **Decisão:** API no Render, banco no Supabase e app no GitHub Pages, todos no plano gratuito.
- **Por quê:** o professor pediu para não gastar dinheiro, e essas plataformas têm planos grátis suficientes para o projeto.
- **Limitação aceita:** o Render "dorme" depois de uns 15 minutos sem uso. O primeiro acesso depois disso demora de 30 segundos a 1 minuto.

## 9. Senhas fora do código

- **Decisão:** as chaves da IA e do banco ficam só em variáveis de ambiente (o arquivo `.env` local e o painel do Render), nunca no GitHub.
- **Por quê:** o repositório é público, e qualquer senha publicada ali poderia ser usada por outras pessoas.

## 10. Testes com uma IA falsa

- **Decisão:** os testes automáticos usam uma IA de mentira, que sempre devolve a mesma resposta.
- **Por quê:** os testes não gastam chamadas, não dependem da internet e sempre dão o mesmo resultado. Testamos a nossa lógica (validação, banco e rotas), não o Groq.

## 11. Organização do trabalho pelo GitHub

- **Decisão:** cada parte de cada entrega virou uma issue no Kanban, feita numa branch própria e entregue por Pull Request.
- **Por quê:** a nota é individual e baseada em commits, issues e PRs. Além disso, o PR permite revisar antes de juntar e evita que um integrante quebre o trabalho do outro.

## 12. Deixar funcionalidades para depois

- **Decisão:** não fazer, neste semestre, o login de usuário, o mapa de pontos de coleta nem a classificação por foto.
- **Por quê:** preferimos entregar bem a função principal, que é classificar o resíduo com IA, a entregar várias coisas pela metade.
- **Situação:** essas ideias estão na seção "O futuro do DescarteIA", no README.
