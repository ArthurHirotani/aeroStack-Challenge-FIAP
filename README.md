# aeroStack · Previsão de capacidade e copiloto de embarque

Plataforma web para o terminal de cargas da Azul em Viracopos prever quanto de carga cabe em cada voo, priorizar o embarque e resolver os cortes de capacidade de última hora.

Projeto do **Challenge FIAP + Azul Logística (2026)**, curso de Análise e Desenvolvimento de Sistemas. **Sprint 1: nota 9,8/10.**

> **Status:** Sprint 1 (problema, solução, regras de negócio e protótipo de telas) concluída. A implementação em HTML, CSS, JavaScript e Tailwind está prevista para a Sprint 2.

![Jornada do protótipo](imagens/07-jornada.jpg)

---

## O problema: Cascata de Desvio Operacional

A capacidade de carga de cada voo só é liberada **3 a 4 horas antes** da decolagem. Quando ela vem menor que o esperado, o operador decide na hora o que fica no chão, sem critério definido. A carga desviada precisa ser reenviada, a Premium pode ficar para trás enquanto a Standard embarca, e as entregas atrasam.

## A solução

Uma torre de controle web que junta o que hoje está separado: o que tem dentro de cada bag, quanto vai caber em cada voo e o que fazer quando cabe menos.

| Funcionalidade | O que faz |
|---|---|
| **Previsão de capacidade por voo** | Prevê com 12 a 24h de antecedência o peso livre para carga, com faixa pior/melhor cenário e risco de corte, e mostra os fatores que pesaram na previsão |
| **Plano de embarque com prioridade** | Cada bag recebe uma classe (Crítica, Prioritária ou Flexível) e uma pontuação; o sistema traça a linha de corte e sugere voos alternativos para as Flexíveis |
| **Copiloto de corte (IA generativa)** | O controlador escreve "AD 4520 cortou para 600 kg" e recebe o plano pronto, com o motivo de cada bag retida, para aplicar, ajustar ou descartar |

**Quem decide é o motor de regras, que é auditável.** O copiloto é só a camada de conversa: ele não inventa a decisão, explica a que as regras tomaram. A palavra final é sempre do operador.

![Arquitetura](imagens/01-arquitetura.jpg)

## Regras de negócio

Sete regras (RN1 a RN7) definem fechamento da bag, classe de urgência, pontuação, trava de capacidade, retenção com alternativa, redistribuição antecipada e o fluxo de status. Exemplo, a pontuação de prioridade:

```
Pontuação = 100 × (0,6 × %Premium + 0,4 × (1 − folga/72))
```

![Regras de negócio](imagens/03-regras-de-negocio-1.jpg)

## Protótipo: 8 telas, uma história

As telas contam a jornada de um voo fictício, o **AD 4520 Viracopos → Manaus**, do alerta da manhã ao corte da noite.

| | |
|---|---|
| ![Torre de controle](imagens/tela-1-torre-de-controle.jpg) | ![Previsão do voo](imagens/tela-2-previsao-do-voo.jpg) |
| ![Corte e copiloto](imagens/tela-5-corte-e-copiloto.jpg) | ![Dashboard gerencial](imagens/tela-8-dashboard-gerencial.jpg) |

Todas as telas estão na pasta [`imagens/`](imagens/).

## Indicadores (no cenário simulado)

| Indicador | Antes (hipótese) | Meta | No protótipo |
|---|---|---|---|
| Carga Premium deixada no chão no corte | 30% | < 5% | **0%** |
| Acerto da previsão de capacidade | não existia | ≥ 85% | **5 de 5 voos** |
| Tempo do aviso de corte ao plano aplicado | ~10 min | < 2 min | **1 min 30 s** |
| Peso realocado com antecedência | 0 kg | +10% | **301 kg** |

> Todos os dados do protótipo são **fictícios**. A previsão e as respostas do copiloto são simuladas, e cada simulação aparece identificada nas telas com o selo "Simulado".

## Próximos passos (Sprint 2)

Implementar a jornada em HTML, CSS, JavaScript e Tailwind: motor de regras em JS, dados mockados em JSON (voos, bags, AWBs e previsão), copiloto com respostas programadas e todas as validações e mensagens de erro.

## Equipe: Os Humildes da AeroStack

Alice Lopes Pereira · Arthur Hirotani · Ares Oliveira · Juliana Alves Vaz Cunha · Leandro Simões

**Minha parte:** a ideia (junção da minha proposta, o PrioriCargo, com o Porão+ do Leandro), a pesquisa, o protótipo e a apresentação, junto com os colegas.
