# Mapa-UFABC

A implementação presente neste repositório corresponde ao projeto do Mapa Interativo da UFABC, realizado para a disciplina Interação Humano Computador

# Modelagem do mapa
A modelagem do mapa foi feita no formato GeoJson, utilizando o site geojson.io. Por não termos acesso aos mapas detalhadas e já pré modelados da universidade, o mapa foi modelado de maneira simplificada, utilizando pontos geográficos aproximados e feitos a mão do campus de Santo André.
O arquivo "ufabc_campus.geojson" contem os pontos e poligonos que representam todo o campus, enquanto o arquivo "caminhos.geojson" contem os caminhos que podem ser seguidos dentro de cada andar, servindo como base para o algoritmo de busca utilizado.

# Funcionamento

Os arquivos "MainActivity" e "MainFragment" contem toda a logica por traz do funcionamento do app. A biblioteca "Maplibre" foi utilizada como base para todo o funcionamento, sendo a leitura do geojson para a exibição do mapa em tela, rotação, zoom e seleção de andares.

Para que seja possível roda o aplicativo, é necessário importar o projeto no Android Stuid e realizar o build dele para que seja gerado um APK executável. Por conta deste processo todo, foi disponibilizado um vídeo na documentação enviada mostrando o funcionamento deste protótipo inicial.
