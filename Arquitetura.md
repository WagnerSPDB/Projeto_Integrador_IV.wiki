## Visão Geral

O sistema será composto por três componentes principais:<br>

* Frontend: Interface gráfica onde o usuário faz o upload das imagens e visualiza os resultados.
* Backend: Responsável por processar as imagens, aplicar o modelo de IA e retornar os resultados.
* Banco de Dados: Armazena o histórico das imagens processadas e suas informações.

## Diagrama de Arquitetura

<div align="center">
  <img src= "https://github.com/user-attachments/assets/bdf6d276-6db0-441e-8a9a-8922b6e8fbdb" width="300">
</div>

## Tecnologias Utilizadas

<div align="center">
  <img src= "https://github.com/user-attachments/assets/b1909e9e-471e-48e4-a168-c1d8600ea022" width="400">
</div>

##  Fluxo de Funcionamento

1. Upload da Imagem: O usuário faz o upload da imagem através da interface do sistema.
2. Processamento Backend: A imagem é enviada para o backend, onde: <br>
   1. A imagem é pré-processada (ajuste de tamanho, escala, etc.).
   2. O modelo de IA analisa a imagem e classifica o erro (ex: warping, stringing, etc.).
3. Retorno do Resultado: O sistema retorna o tipo de erro detectado ao usuário junto com a imagem.
4. Armazenamento no Banco de Dados: A imagem, data/hora e o resultado são salvos no banco de dados.
5. Histórico: O usuário pode acessar a lista de imagens já processadas com os resultados.

## Protótipo do Sistema:

[Protótipo Figma](https://www.figma.com/design/4sxiPECkz39Ytw3ib2dErr/PI-IV?node-id=1-2&p=f&t=azj2M6qWjOhn4dDz-0)


