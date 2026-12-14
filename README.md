# filtros-de-fotos
![Python](https://img.shields.io/badge/python-%233670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54)

Aplicação via terminal em Python para baixar e aplicar diferentes filtros visuais em imagens locais ou diretamente da web.

## Descrição
O programa oferece um menu interativo para aplicar os seguintes filtros em uma imagem:
- Escala de Cinza
- Preto e Branco
- Cartoon
- Foto Negativa
- Contorno
- Desfoque (*Blurred*)

Para carregar a imagem desejada, basta informar o caminho absoluto do arquivo no computador ou colar uma URL diretamente da web.

## Como iniciar

### Pré-requisitos
Certifique-se de ter o [Python](https://www.python.org/) instalado em sua máquina.

### Instalação e execução
1. Clone o repositório no seu terminal:
   ```bash
   git clone https://github.com/flavorlesstree/filtros-de-fotos.git
(Caso não utilize o Git, clique no botão verde <> Code no topo desta página, selecione Download ZIP e extraia os arquivos).

2. Acesse a pasta do projeto e instale as dependências:
  ```bash
  cd filtro-de-fotos
  pip install -r requirements.txt
```
3. Execute o programa
```bash
python main.py
```
### Tecnologias Utilizadas:
- Python 3
- Pillow (PIL): processamento e aplicação dos filtros nas imagens.
- Requests: download de imagens a partir de links da web.
- Módulos nativos: pathlib, mimetypes, re e sys para validação de caminhos, tipos de arquivo e controle de execução.
