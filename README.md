# Projeto base para aula de Acessibilidade
## Atividade 1
### Passo a passo para o Desafio 1 — Aumentar/Diminuir Fonte
ATVIDADE 01
Identificar os elementos de texto

Determinar quais partes da página terão o tamanho da fonte ajustado (por exemplo: todo o corpo do texto ou apenas áreas específicas).
Definir um tamanho de fonte inicial

Estabelecer um valor padrão que será usado como base para os ajustes.
Criar controles de interação

Adicionar dois botões ou links visíveis:
Um para Aumentar o tamanho da fonte.
Outro para Diminuir o tamanho da fonte.
Armazenar o tamanho atual da fonte

Manter um valor que represente o tamanho atual, para que os ajustes sejam feitos de forma incremental.
Ação de Aumentar

Quando o botão de aumento for acionado:
Incrementar o valor do tamanho da fonte.
Aplicar o novo valor aos elementos de texto selecionados.
Ação de Diminuir

ATIVIDADE 02
Guia de Contraste de Cores (Acessibilidade)
Este guia explica como garantir que o texto e os elementos visuais de uma página HTML sejam legíveis para todos os usuários, incluindo pessoas com baixa visão ou daltonismo, seguindo as diretrizes WCAG.
📝 Passo a Passo para Contraste Acessível
Entenda a Regra Básica (WCAG AA):
Texto Normal (< 24px ou < 18.5px em negrito): Razão de contraste mínima de 4.5:1 entre texto e fundo.
Texto Grande (≥ 24px ou ≥ 18.5px em negrito): Razão de contraste mínima de 3:1.
Componentes Gráficos (Ícones/Bordas): Razão mínima de 3:1.
Escolha as Cores (Fundo e Texto):
Utilize combinações de alto contraste: texto escuro em fundo claro ou texto claro em fundo escuro.
Evite combinar cores que causam baixa legibilidade, como vermelho/verde ou azul/amarelo, especialmente para daltônicos.
Use Ferramentas de Verificação:
Inspetor do Navegador: No Chrome/Firefox, use o inspetor de elementos para checar o contraste na aba de estilos.
WebAIM Contrast Checker: Use sites como o WebAIM para colar os códigos hexadecimais (ex: #FFFFFF) e verificar se passa nos testes AA ou AAA.
Plugins de Design: No Figma, use plugins de contraste para validar a paleta antes de codificar.
Ajuste o Contraste:
Se o contraste for baixo, aumente a luminosidade do texto claro ou diminua a luminosidade do texto escuro.
Se a combinação não passar, procure uma tonalidade similar, mas mais clara ou escura, que atenda à proporção 4.5:1.
Valide o Resultado Final:
Use extensões como WAVE ou Axe DevTools para validar a página inteira de uma vez e identificar automaticamente problemas de contraste.



- 
