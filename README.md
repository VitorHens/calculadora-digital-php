# 🧮 Calculadora Digital

Aplicação web desenvolvida em **PHP** para praticar **Programação Orientada a Objetos**, formulários HTML, rotas com Slim Framework e estilização com Bootstrap.

O projeto reúne diferentes módulos em uma única aplicação, cada um resolvendo um problema específico.

## Funcionalidades

- 🧍 **IMC:** calcula e classifica o Índice de Massa Corporal a partir de peso e altura
- 📦 **Estoque:** registra produtos, entradas e saídas e calcula quantidades e valores
- 🎓 **Média escolar:** calcula a média de notas e apresenta a situação do aluno
- 💰 **Salário:** calcula o salário considerando horas trabalhadas e horas extras
- 📐 **Triângulos:** valida os lados, classifica o triângulo e calcula perímetro e área

## Tecnologias

- PHP
- HTML5
- Bootstrap
- Slim Framework 4
- Composer
- Programação Orientada a Objetos

## Conceitos praticados

- Classes e objetos
- Encapsulamento
- Atributos e métodos
- Validação de dados
- Formulários HTML
- Rotas HTTP com `POST`
- Separação da lógica em classes

## Estrutura principal

```text
├── public/          # Formulários e ponto de entrada da aplicação
├── src/             # Classes PHP com a lógica dos módulos
├── composer.json    # Dependências do projeto
└── composer.lock    # Versões das dependências
```

## Executar localmente

Na raiz do repositório, com PHP e Composer disponíveis, execute:

```bash
composer install
php -S localhost:8080 -t public
```

Abra [a página inicial](http://localhost:8080/index.html). Os formulários usam caminhos relativos, sem depender do nome da pasta de instalação.

## Exemplo de uso

Em **Triângulo**, informe os lados `3`, `4` e `5`. A área esperada é 6, o perímetro é 12 e a classificação é escaleno. Com `1`, `2` e `3`, a aplicação informa que os lados não formam um triângulo.

[Formulário](public/Triangulo.html) · [Rotas](public/index.php) · [Classe Triangulo](src/Triangulo.php)

## 🎯 Objetivo

Praticar a integração entre **interface web e lógica orientada a objetos**, utilizando PHP para processar os dados enviados pelos formulários.

---

Desenvolvido por **Vitor Hens**.
