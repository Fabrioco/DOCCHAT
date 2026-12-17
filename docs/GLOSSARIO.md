# Glossário (DocChat)

Termos técnicos usados no projeto, em linguagem simples (1–2 linhas).

- **NestJS**: framework Node.js para criar APIs/back-ends com organização em módulos, controladores e serviços (usa TypeScript).
- **TypeScript**: JavaScript com tipos; ajuda a evitar erros antes de rodar o programa.
- **Variáveis de ambiente (.env)**: arquivo com configurações (portas, senhas, URLs) lidas pelo app; não deve ir para o Git com valores reais.
- **.env.example**: modelo do `.env` sem segredos, para você saber quais variáveis preencher.
- **Docker**: ferramenta para rodar programas em “caixas” isoladas (contêineres), igual em qualquer máquina.
- **Docker Compose**: arquivo que descreve vários contêineres (ex.: banco) e como subir tudo junto.
- **Postgres (PostgreSQL)**: banco de dados relacional (tabelas) usado para guardar dados do sistema.
- **pgvector**: extensão do Postgres que permite guardar e buscar **vetores** (números que representam significado de textos) para RAG.
- **Endpoint /health**: rota HTTP simples para verificar se o serviço está no ar (retorna um JSON de status).
- **Validação de configuração**: checar na inicialização se variáveis obrigatórias existem e têm formato correto; se não, o app pode parar com erro claro.