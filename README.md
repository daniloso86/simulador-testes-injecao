# Simulador de Testes de Injeção Multifásica

Simulador analítico para análise de testes de pressão em cenários de injeção com múltiplas vazões e múltiplos fluidos (água e gás), desenvolvido como parte da dissertação de mestrado/tese de doutorado de Danilo Sousa de Oliveira na PUC-Rio.

## Descrição

Este simulador implementa solução semi-analítica baseada na integração da Lei de Darcy e princípio de superposição de vazões para modelar:
- Injeção de água em múltiplas vazões
- Injeção alternada de água e gás (WAG)
- Períodos de falloff
- Correção da derivada da pressão em tempos longos

## Requisitos

- MATLAB R2020a ou superior
- Nenhuma toolbox adicional necessária

## Instalação

1. Clone este repositório:
```bash
git clone https://github.com/daniloso86/simulador-testes-injecao.git
