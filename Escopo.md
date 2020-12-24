# Escopo Mosaic

Esse documento descreve o escopo do projeto de TCC2 para montagem de lâminas histopatológicas digitalizadas que estarão em conformidade com o padrão DICOM.

## Escopo do Problema

As lâminas virtuais ou WSI são responsáveis por representar lâminas digitalizadas. Para que isso seja possível, existem equipamentos chamados scanners WSI, que possuem um alto valor de aquisição, em torno de $ 50.000,00. Como o campo de visão é aumentada em lentes microscópicas, é necessário utilizar da técnica de Image Stitching, a qual consiste em compor uma imagem completa a partir dos fragmentos de imagem.

### Objetivo 

Esse projeto trata-se do desenvolvimento de um sistema de software composto por um aplicativo iOS e um servidor backend em Flask com o intuito de montar uma imagem a partir de amostras de fragmentos de uma lâmina analisada em microscópio e ser validada a partir do padrão DICOM. A responsabilidade de cada componente do sistema são:

* Aplicativo iOS: responsável por obter os fragmentos imagens a partir de um microscópio e enviá-las para compor uma imagem completa de terminado campo da lâmina;

* Servidor Flask: recebe os fragmentos de imagem e aciona o algoritmo de Image Stitching, gerando como saída uma imagem completa a partir de seus fragmentos e adicionando dados para que seja validada ao padrão DICOM.

## Perfil do Cliente

Médicos e residentes da área de anatomia patológica que podem utilizar as imagens para diagnósticos secundários, ensino e compartilhamento entre colegas de trabalho. 

## Funcionalidades

### Aplicativo Mobile

* Obter fragmentos de imagens da lâmina histopatológica (limitada a uma área de amostra 3x3);

* Obter dados relevantes para os metadados DICOM;

* Enviar fragmentos de imagens e os dados para o servidor.

* Retornar resultado da imagem composta.

* Salvar Imagem Composta

### Servidor Backend

* Receber os fragmentos de imagem a partir do aplicativo mobile;

* Acionar algoritmo Image Stitching para compor a imagem completa da área dos fragmentos das imagens;

* Adicionar metadados à imagem para validar ao padrão DICOM;

* Enviar imagem composta gerada para o aplicativo mobile;


