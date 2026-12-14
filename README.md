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

Para carregar a imagem desejada, basta informar o caminho local do arquivo no computador (deve estar no mesmo diretório em que está a pasta do programa) ou colar uma URL diretamente da web.

## Exemplos
| Original | Escala de Cinza | Preto e Branco | Cartoon |
| :---: | :---: | :---: | :---: |
| <img width="200" alt="Gato molhado dentro de uma banheira." src="https://github.com/user-attachments/assets/4e5b0c90-3264-4d1f-adcd-5933a9a08707" /> | <img width="200" alt="Gato molhado dentro de uma banheira, em escala de cinza." src="https://github.com/user-attachments/assets/1520f028-4ee9-483e-86dd-2601482c2303" /> | <img width="200" alt="Gato molhado dentro de uma banheira, em preto e branco." src="https://github.com/user-attachments/assets/e4bdc444-3f8d-4f7e-bdbc-3995b85cc956" /> | <img width="200" alt="Gato molhado dentro de uma banheira, cartoon." src="https://github.com/user-attachments/assets/2aca47cc-56a6-45de-b7fa-fd4536b07715" /> |

| Foto Negativa | Contorno | Desfoque / Blurred |
| :---: | :---: | :---: |
|<img width="200" alt="Gato molhado dentro de uma banheira, foto negativa." src="https://github.com/user-attachments/assets/f3ef297b-8d21-4c32-a607-3bbb5de461a5" /> | <img width="200" alt="Gato molhado dentro de uma banheira, com efeito contorno." src="https://github.com/user-attachments/assets/64de45a0-82d0-4f7e-a65c-3f6ec638b48d" /> | <img width="200" alt="Gato molhado dentro de uma banheira, desfocado." src="https://github.com/user-attachments/assets/a612df6c-29eb-4d63-a3c4-71e5f7bd813f" /> |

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

## Desenvolvedores

| [<img src="https://github.com/flavorlesstree.png" width="80" style="border-radius:50%"><br><sub><b>Dusty Lune</b></sub>](https://github.com/flavorlesstree)<br><sub>Aplicação dos filtros.</sub> | [<img src="https://github.com/filletoo.png" width="80" style="border-radius:50%"><br><sub><b>Carlos</b></sub>](https://github.com/filletoo)<br><sub>Download via URL e por caminho local + validações.</sub> | [<img src="https://github.com/Gustavo-nascimento-sousa.png" width="80" style="border-radius:50%"><br><sub><b>Carlos</b></sub>](https://github.com/Gustavo-nascimento-sousa)<br><sub>Menu e suas funções.</sub> | [<img src="https://github.com/guilhermecampelo-source.png" width="80" style="border-radius:50%"><br><sub><b>Guilherme</b></sub>](https://github.com/guilhermecampelo-source)<br><sub>Abrir imagem e suas validações.</sub> |
| :---: | :---: | :---: | :---: |
