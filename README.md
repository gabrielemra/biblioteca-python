# 📚 Sistema de Gerenciamento de Biblioteca

Aplicação de linha de comando desenvolvida em **Python** para praticar lógica de programação, organização de dados e persistência em arquivos.

O programa permite manter um pequeno acervo, acompanhar a disponibilidade dos livros e registrar empréstimos e devoluções.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-555555)

## ✨ Funcionalidades

- Cadastrar livros com código, título e autor.
- Impedir códigos duplicados e campos vazios.
- Listar o acervo e consultar a situação de cada livro.
- Registrar empréstimos e identificar quem está com o livro.
- Registrar devoluções.
- Salvar os dados automaticamente em arquivo JSON.

## 🛠️ Tecnologias e conceitos

- Python 3
- Módulos `json` e manipulação de arquivos
- Funções, condicionais e estruturas de repetição
- Validação de entradas
- Persistência local de dados

## ▶️ Como executar

1. Instale o Python 3.
2. Clone este repositório.
3. No terminal, acesse a pasta do projeto e execute:

```bash
python biblioteca.py
```

O arquivo `biblioteca.json` é criado automaticamente para armazenar os registros.

## 📖 Aprendizados

Este projeto ajudou a praticar persistência de dados e validação de entradas. Durante os ajustes, foram considerados detalhes como remover espaços extras com `.strip()` e preservar caracteres acentuados no JSON com `ensure_ascii=False`.

## ℹ️ Sobre

Projeto de estudo desenvolvido durante minha formação em Engenharia de Software. O foco é exercitar fundamentos de Python; não se trata de um sistema de biblioteca pronto para produção.

---
**Autoria:** [Gabriele Moreira Pereira](https://github.com/gabrielemra)
