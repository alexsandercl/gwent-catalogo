# Catálogo de Cartas Gwent

Aplicação web em grupo que conecta três peças:

1. **API pública** [api.gwent.one](https://api.gwent.one/) — fonte dos dados (somente leitura);
2. **MongoDB**, banco NoSQL orientado a documentos, exposto como API REST pelo **RESTHeart**;
3. **Frontend** em HTML/CSS/JavaScript que importa as cartas, permite listar, buscar, filtrar, cadastrar, editar, favoritar e excluir, e mostra um **painel** calculado com os dados do banco.

**Tema:** catálogo de cartas do jogo **Gwent: The Witcher Card Game**.

## Integrantes e papéis

| Integrante | Papel |
|---|---|
| Alexsander Carlos de Lima | Infraestrutura (Docker, MongoDB, RESTHeart e ambiente local) |
| Gregory Guths | Modelo de dados, integração com a API gwent.one, CRUD e painel analítico |
| Renan Franco Ramos | Interface e experiência do usuário, catálogo, busca e filtros, responsividade, testes HTTP e documentação |

> **Nota sobre o histórico:** os commits deste branch foram reconstruídos em 07/12/2026 a partir dos arquivos atuais e das contribuições relatadas pela equipe. As datas dos commits indicam a reconstrução, não as datas originais de implementação.

## Tecnologias

- Docker e Docker Compose
- MongoDB (`mongo:latest`)
- RESTHeart (`softinstigate/restheart:latest`, versão 9.x; testado com a 9.12.1) — API REST sobre o MongoDB
- Frontend em HTML, CSS e JavaScript puros (módulos ES), **sem bibliotecas**: os gráficos são desenhados em SVG
- nginx (`nginx:alpine`) para servir o frontend no Docker
- Postman ou Insomnia (coleção em `testes/`) e `curl`

## Estrutura

```
gwent-catalogo/
├── .github/
│   └── workflows/
│       └── deploy.yml                  # publica somente frontend/ no GitHub Pages
├── .gitignore                          # ignora binários, logs e configuração de produção gerada
├── docker-compose.yml                  # MongoDB + RESTHeart + frontend (nginx)
├── ambiente-local/                     # alternativa sem Docker (Windows)
│   ├── iniciar.ps1                     # inicia MongoDB, RESTHeart e servidor do frontend
│   ├── parar.ps1
│   ├── servidor-frontend.ps1           # servidor estático para frontend/
│   ├── bin/                            # executáveis baixados localmente; não versionados
│   └── logs/                           # logs locais; gerados durante a execução
├── dados/
│   └── carta-modelo.json               # documento de referência para testes e cadastro
├── frontend/                           # interface web (http://localhost:3000 e GitHub Pages)
│   ├── index.html
│   ├── css/
│   │   └── estilos.css
│   └── js/
│       ├── config.js                   # carrega a configuração conforme o ambiente
│       ├── config.local.example.js     # exemplo sem credenciais para configuração local
│       ├── config.local.js             # cópia local ignorada pelo Git; não publicada
│       ├── config.producao.js          # gerado pelo workflow; ignorado pelo Git
│       ├── api.js                      # operações HTTP no RESTHeart e tratamento de erros
│       ├── importador.js               # importa e mapeia cartas da API gwent.one
│       ├── painel.js                   # indicadores, gráficos, ranking e agrupamento
│       ├── app.js                      # listagem, busca, filtros, formulário e ações
│       └── util.js
├── testes/
│   ├── executar-testes.ps1             # testes HTTP via curl (Windows/PowerShell)
│   └── gwent.postman_collection.json   # coleção de testes para Postman/Insomnia
└── README.md
```

`ambiente-local/bin/`, `ambiente-local/logs/` e `frontend/js/config.local.js` são itens locais ignorados pelo Git. Para criar a configuração local, copie `frontend/js/config.local.example.js` para `frontend/js/config.local.js`. O workflow também remove esse arquivo antes da publicação e gera `frontend/js/config.producao.js` no ambiente do GitHub Actions; o arquivo gerado não é versionado.

## Como funciona

```
Navegador (http://localhost:3000)
 ├── GET  https://api.gwent.one/?key=data&language=pt  → só quando o usuário clica em "Importar da API"
 └── GET/POST/PUT/PATCH/DELETE http://localhost:8080/gwent/cartas  (RESTHeart → MongoDB)
```

- O frontend é só um conjunto de arquivos estáticos. Ele **não tem proxy**: o navegador chama o RESTHeart direto.
- **CORS:** o RESTHeart 9 já responde com `Access-Control-Allow-Origin` para origens `http://localhost:*` e libera `Authorization`, `PUT`, `PATCH` e `DELETE` (conferido com uma requisição `OPTIONS`). A API gwent.one responde com `Access-Control-Allow-Origin: *`. Por isso nenhuma configuração extra foi necessária. Abra a aplicação por `http://localhost:3000`, e não por `127.0.0.1`, porque a liberação do RESTHeart vale para `localhost`.
- O painel e a listagem leem **sempre do banco**. A API pública só é chamada na importação.
- Toda criação, edição e exclusão acontece no banco local. A gwent.one é somente leitura.

