# Simulador de Memória Cache

## Descrição do Projeto
Este projeto consiste no desenvolvimento de um simulador de memória cache projetado para processar sequências de acessos à memória RAM e determinar o comportamento do sistema passo a passo. O software calcula os campos de endereço (bloco, índice, tag e offset) e identifica a ocorrência de acertos (hits) ou erros (misses), atualizando o estado interno da cache conforme as regras de mapeamento estabelecidas.

O simulador foi desenvolvido como requisito avaliativo para a disciplina de Arquitetura de Computadores.

## Funcionalidades
* **Mapeamento Direto:** Associação de cada bloco da memória a uma linha específica da cache.
* **Totalmente Associativo:** Alocação de qualquer bloco da memória em qualquer linha disponível.
* **Associativa por Conjunto (N-way):** Divisão da cache em conjuntos matemáticos, permitindo que o bloco ocupe qualquer linha dentro do conjunto mapeado.
* **Política de Substituição:** Implementação obrigatória do algoritmo FIFO (First-In, First-Out) para as organizações totalmente associativa e associativa por conjunto.
* **Relatório Estatístico:** Exibição detalhada de cada acesso em formato tabular e cálculo final do total de hits, misses, taxa de acerto e taxa de erro.

## Estrutura do Repositório
* `/src`: Código-fonte do simulador.
* `/docs`: Relatório descritivo e documentação dos testes realizados.
* `README.md`: Instruções gerais de configuração e execução do projeto.

## Requisitos de Sistema
* [Inserir o ambiente aqui, por exemplo: Python 3.10 ou superior / Node.js v18 ou superior]

## Como Executar

1. Clone o repositório para o ambiente local:
```bash
git clone [https://github.com/usuario/nome-do-repositorio.git](https://github.com/usuario/nome-do-repositorio.git)
