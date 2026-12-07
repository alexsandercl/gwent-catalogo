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

