# City Poster Studio — pôster de mapa

Este aplicativo do Windows transforma uma cidade em um pôster de ruas para pendurar na parede. Ele desenha com dados reais de ruas, água, parques e ferrovias: as ruas são graduadas por classe, a água e as áreas verdes recebem cor, e o papel traz o nome da cidade, o país e as coordenadas. Dezesseis modelos cuidadosamente ajustados dão às mesmas ruas dezesseis temperamentos — do minimalismo nórdico à porcelana azul e branca, da tinta à noite de neon. Explorar, visualizar e ajustar é gratuito; exportar exige uma assinatura mensal, cancelável a qualquer momento. Os pôsteres são renderizados no seu próprio computador.

## Início rápido

1. **Busque uma cidade**: digite um nome (ex.: Shanghai, Paris) e escolha um resultado. O banco de dados offline contém cerca de 34.000 cidades e aceita nomes chineses e apelidos.
2. **Escolha um estilo**: porcelana, vintage, aquarela, cerejeira, neve de inverno, Ano Novo e mais — um clique basta, e o modo pôster mostra o resultado a qualquer momento.
3. **Enquadre o mapa**: no modo mapa, arraste e amplie para abranger as poucas ruas desejadas; o controle «Ajustar alcance» refina a extensão em terra.
4. **Exporte**: PNG / PDF / SVG, todos com qualidade de impressão. Sem assinatura, o PNG tem marca d'água; com assinatura, você obtém imagens de alta resolução e arquivos vetoriais sem marca.

## Modo mapa e modo pôster

O modo mapa serve para encontrar o lugar e definir o alcance: mova e amplie como num mapa comum. O modo pôster mostra o resultado final — proporção do papel, cores e texto são atualizados em tempo real. Qualquer alteração em um modo aparece imediatamente no pôster, e alternar entre eles preserva o estado.

As setas à esquerda da barra de título funcionam como voltar/avançar do navegador: **Alt+←** e **Alt+→**, ou os botões laterais do mouse. Uma página reaberta mantém o estado em que você a deixou.

## Modelos de estilo

Dezesseis modelos, cada um com sua paleta, camadas e moldura: minimalismo nórdico, preto e ouro, azul meia-noite (grátis); blueprint, vintage, aquarela, lembrança rosada, tinta, vermelho do Ano Novo, porcelana azul e branca, noite de neão, Morandi, neve de inverno, cerejeira na primavera, cinábrio e ouro, Bauhaus (desbloqueados com assinatura).

O modelo define a espessura e as cores das linhas, os tons da água e das áreas verdes e a moldura. Recolorações individuais no painel de camadas substituem os valores padrão do modelo. Trocar de modelo não perde o lugar nem o alcance escolhidos.

## Tamanhos de papel

| Papel | mm | Papel | mm |
| --- | --- | --- | --- |
| A4 | 210×297 | A1 | 594×841 |
| A3 | 297×420 | A0 | 841×1189 |
| A2 | 420×594 | 50×70 | 500×700 |

Também é possível escolher medidas personalizadas entre 50 e 2000 mm. O papel define a proporção do pôster e o tamanho físico do PDF; as exportações PNG têm 1500 ou 3000 pixels de largura. Papel pequeno com alcance grande produz linhas muito densas — confira a prévia antes de decidir.

## Escala e extensão em terra

Escala = largura do papel ÷ largura em terra. Um A2 cobrindo 21 km é impresso em cerca de 1:50.000; a 1:500, o mesmo A2 cobre apenas 210 m e as ruas ficam bem mais marcantes. O menor alcance no aplicativo é 1 km.

Assim, a escala não é um número digitado: ela resulta do alcance enquadrado e do papel escolhido. Amplie o alcance para uma cidade inteira; reduza-o para capturar a textura de poucas ruas. As teselas vêm de dados z12–z14; ampliar mais não cria detalhes que o mapa não tem.

## Camadas e cores

Fundo, água, áreas verdes, prédios, ferrovias e cada classe de via podem ser recoloridos e exibidos ou ocultados separadamente; a escala de espessura ajusta todas as ruas de uma vez. Escolhas comuns: ocultar prédios para uma folha mais limpa, manter apenas as vias principais para dar ritmo às linhas, ou afastar a cor da água do tom do papel.

## Título e texto

Título, subtítulo, coordenadas e data são editáveis. O nome da cidade e do país vêm por padrão da busca; as coordenadas, do centro da área enquadrada. Um texto personalizado altera apenas a tipografia, nunca o mapa em si.

## Assinatura e marca d'água

Até você assinar, a prévia do pôster traz uma marca d'água em mosaico e a exportação de arquivos (PNG de 1500/3000 px e PDF vetorial) fica bloqueada; ao assinar, a marca desaparece e a exportação é liberada. Buscar cidades, ver o mapa, definir o alcance, trocar de modelo e ajustar camadas e cores continua sempre gratuito — a assinatura afeta apenas a marca d'água da prévia e a exportação. Ela é gerenciada pela Microsoft Store; o aplicativo não armazena contas nem senhas próprias.

## Perguntas frequentes

**Cidade não encontrada?** O gazetteiro vem da GeoNames — tente o nome em inglês ou romanizado. Cidades muito pequenas podem não estar entre as cerca de 34.000 entradas.

**O PDF não corresponde ao papel?** O PDF é gerado no tamanho físico do papel escolhido. Imprima em «Tamanho real / 100%», não em «Ajustar à página».

**Uma alteração de cor não apareceu?** Troque de estilo uma vez para resincronizar: a troca de modelo redesenha todo o pôster com as configurações atuais de camadas.

## Fontes de dados e agradecimentos

Ruas, água e áreas verdes vêm dos colaboradores do **OpenStreetMap**, via serviço de teselas **OpenFreeMap**; nomes de cidades e coordenadas de um gazetteiro **GeoNames** offline (CC BY 4.0). Ao usar o aplicativo, poucas teselas públicas são baixadas sob demanda e armazenadas em cache local, com limite de tamanho e sem envio a servidores. O aplicativo em si não coleta dados, não tem contas nem telemetria.

Precisa de ajuda? Escreva para **gaqo@outlook.com**.
