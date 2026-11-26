# FLutter

# Receitas Radiantes!

# Descrição: 
Um simples app desenvolvido em flutter com o objetivo de ser um "livro de receitas" no celular, utilizando a api dummyjson Recipes, o aplicativo pega os dados da api via internet e mostra todas as receitas na aba principal, com o usuario podendo clicar em uma das receitas para abrir o card completo dela.

# Funcionalidades:
Listagem de Conteudos via API por ID com o botão "carregar mais" dando get na api para carregar mais receitas
Campo de Pesquisa para o usuario procurar uma receita especifica, esse campo é rejeitado caso o usuario apenas clique no botão de pesquisar ou use somente a barra de espaço.

Detalhe da Receita: Mostra todos os detalhes mais importantes providos da API diretamente pro card da receita escolhida, como tempo de preparo, porções etc

Favoritos: Deixa o usuario favoritar telas enquanto em sessão no app, todas controlados por um controller

Tratamento dos Erros para não quebrar o App:
Caso a API pegue dados nulos, eles serão substituidos por placeholders como "Receita sem nome"
Caso ocorra erro nas imagens, o app mostrará uma imagem alternativa
Tempo total de preparo só aparece uma vez que ambos tempo de cozimento e tempo de preparo estejam presentes

# SDK e Dependencias:

Flutter 3.22^
Dart 3.4^
Package Flutter e Material
http
Api DummyJSON Recipes

# Como Executar:

Instale o Flutter
Baixe o Arquivo "App.zip" e extraia ele na pasta de projetos do AndroidStudio
Instale todas as dependencias
garanta que os arquivos dart estejam na pasta /lib


⚠️ IA foi utilizada na adição da API Json, e ajudou a documentar o código, além de ajudar a criar receitas_api entre outras partes de códigos que envolviam o uso da API em si.
