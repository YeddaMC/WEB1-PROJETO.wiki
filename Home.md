WEB1-PROJETO wiki 
# PAGINA INICIAL

## tabela JS da pagina inicial
| HTML                                           | CSS                        | JavaScript                               |
|------------------------------------------------|----------------------------|------------------------------------------|
| `<button class="botao-menu" onclick="alternarMenu()">MENU</button>` | `.botao-menu { ... }`      | `function alternarMenu() {`              |
| `<div class="menu">...</div>`                  | `.menu { display: none; }`| `const menu = document.querySelector('.menu');` |
| `<div class="menu">...</div>`                  | `.menu.ativa { display: block; }` | `menu.classList.toggle('ativa');` |

## tabela geral da pagina inicial
| Seção                | HTML                                                         | CSS                                                                 | JavaScript                                                                  |
|----------------------|--------------------------------------------------------------|---------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **HTML e Body**      | `<body id="PROJETO">`                                        | `body { font-family: Arial, sans-serif; background-color: #f0f8ff; }` | -                                                                           |
| **Cabeçalho (Header)**| `<header> <nav class="barra-nav">`                          | `.barra-nav { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; overflow: hidden; }` | -                                                                           |
| **Logo**             | `<a href="index.html" class="logo"><img src="..."></a>`      | `.logo img { height: 80px; border: 5px double #072f60; }`           | -                                                                           |
| **Título do Site**   | `<h1 class="titulo-site">GTI Tool Box</h1>`                  | `.titulo-site { color: #072f60; font-size: 2rem; font-weight: bold; margin-left: 1rem; display: inline-block; vertical-align: middle; }` | -                                                                           |
| **Botão do Menu**    | `<button class="botao-menu" onclick="alternarMenu()">MENU</button>` | `.botao-menu { background-color: #155cb4; color: white; border: none; padding: 10px 20px; font-size: 16px; cursor: pointer; transition: background-color 0.6s ease; border: 5px double #072f60; } .botao-menu:hover { background-color: #A9A9A9; }` | `function alternarMenu() { const menu = document.querySelector('.menu'); menu.classList.toggle('ativa'); }` |
| **Menu**             | `<div class="menu"> <a href="FERRAMENTAS.html" class="botao-nav">Ferramentas</a> <a href="LISTA.html" class="botao-nav">Lista</a> <a href="CONTATO.html" class="botao-nav">Contato</a> </div>` | `.menu { display: none; } .menu.ativa { display: block; } .botao-nav { display: block; padding: 10px; margin: 5px 0; text-decoration: none; color: #094ca3; background-color: white; border: 5px double #072f60; transition: background-color 0.8s ease; } .botao-nav:hover { background-color: #c4cbd3; color: rgb(94, 3, 251); }` | -                                                                           |
| **Conteúdo Principal**| `<main> <div class="conteudo"> <img src="C:\Users\marya\OneDrive\Documentos\2-YMC\WEB1\WEB 1 . PROJETO\imagens\imagens\image.png" alt="Imagem com texto" class="imagem-central"> </div> </main>` | `.conteudo { text-align: center; } main img { border: 5px double #072f60; max-width: 100%; height: auto; display: block; }` | -                                                                           |
| **Rodapé (Footer)**  | `<footer> <ul class="nav-rodape"> <li><a href="SOBRE.html">Sobre</a></li> <li><a href="LGPD.html">Políticas de Privacidade</a></li> <p>&copy; 2024 Todos os direitos reservados.</p> </ul> </footer>` | `footer { background-color: #d3d3d3; border: 5px double #072f60; text-align: center; padding: 10px; } .nav-rodape { list-style-type: none; padding: 0; margin: 0; } .nav-rodape li { display: inline; margin: 0 10px; } .nav-rodape a { color: #072f60; text-decoration: none; } .nav-rodape a:hover { color: #2323FF; text-decoration: underline; }` | -                                                                           |






