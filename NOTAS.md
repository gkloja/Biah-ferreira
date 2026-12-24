# Notas do site

## Autorização de imagens Sekey (2026-12-22)
O Gabriel relatou em 2026-12-22 que a marca Sekey/Hust, por ser um programa de afiliados/revendedores novo e ainda sem material de mídia separado, disse que podem pegar as imagens do site oficial mesmo. Com base nesse relato, as fotos oficiais dos produtos (potes Day Berry e Night Chocolate Belga, preparo do Day e bebida do Night), baixadas das páginas oficiais dos produtos em sekeyoficial.com.br, foram otimizadas e incorporadas em `img/*.svg` (webp embutido em SVG, pois o fluxo de publicação aceita arquivos de texto).

Se a marca um dia revogar ou enviar material próprio, substituir/remover essas imagens.

## Upgrade v4 (2026-12-22)
Novas fotos oficiais incorporadas com a mesma autorização: lifestyle Day Berry, preparo do Day com mixer, Night ao lado de livro, coqueteleira Sekey e lifestyle Night Chocolate Belga — baixadas das páginas oficiais dos produtos Day/Night em sekeyoficial.com.br, otimizadas e embutidas em `img/*.svg`. Nenhum banner com promessa de resultado foi usado.

## Guia Oficial da Parceira Hust (2026-12-22)
Gabriel enviou o guia oficial de parceiras. Aproveitado no site, reescrito: sabores completos da linha (Day morango/melancia/limão; Night chocolate belga/maracujá/abacaxi), compra pela loja oficial com entrega/rastreio e acompanhamento da Biah, marca criada por mulheres e perfil oficial @eisekey. NÃO publicado: comissões, carreira, premiações, scripts/ganchos internos e alegações de resultado do guia — o site mantém o padrão honesto (rotina, composição, experiência, cuidados), alinhado à regra de comunicação responsável do próprio guia.

## Link de compra de parceira (2026-12-22)
Gabriel enviou o link oficial de compra da parceira Biah (loja oficial via B4You): https://pv.b4you.com.br/pages/7622e6c3-ff9f-4cfc-802b-09aa9a764492/qEMtVMqiC9 — a pessoa escolhe o produto e compra direto. Botões "Quero comprar agora"/"Comprar na loja oficial" adicionados ao site com rel="noopener sponsored", ao lado do caminho do grupo de WhatsApp (dúvidas/acompanhamento). Sem preço, promessa ou urgência falsa no texto ao redor.

## Verificação do link de compra + polish v5 (2026-12-22)
Gabriel suspeitou que o botão não usava o link de afiliada. Verificação caractere a caractere nos arquivos locais e no HTML ao vivo: todos os botões de compra já apontavam exatamente para https://pv.b4you.com.br/pages/7622e6c3-ff9f-4cfc-802b-09aa9a764492/qEMtVMqiC9 (8 botões; nenhum href b4you divergente; grupo WhatsApp separado e correto). Polish v5: brilho animado no botão de compra, hover com elevação nos cards, divisor dourado nos títulos de seção, rodapé profissional completo (navegação, compra/grupo, sociais, avisos) nas 6 páginas + 404 — com isso, 15 botões de compra no total, todos no link exato.

## Botão de compra + flutuante WhatsApp (2026-12-22)
Gabriel relatou um "Quero comprar agora" levando para /como-tomar-sekey e achou o flutuante do grupo ruim. Auditoria completa de CTAs (texto + href de todos os links das 6 páginas + 404, local e ao vivo): nenhum botão de compra apontava para destino interno — os 15 já estavam no link exato de afiliada. Causa provável da confusão: o flutuante antigo era uma barra verde de largura total no rodapé da tela, cobrindo conteúdo/CTAs de baixo (inclusive cards de leitura), e o card-guia principal falava em "como comprar" sendo link de leitura. Correções: flutuante redesenhado compacto (pílula no canto inferior direito, ícone em círculo branco, "Dúvidas e relatos / Grupo no WhatsApp", safe-area, sem pulso, some quando o rodapé aparece), brilho do botão de compra com pointer-events:none e texto do card-guia sem a palavra comprar. Reauditoria: compra exata por página raiz 3, /sekey 3, guias 2 cada, 404 1; zero compra para destino interno.

## Domínio próprio (2026-12-22)
Domínio biahferreira.com.br instalado na Vercel; biahferreira.vercel.app redireciona para https://www.biahferreira.com.br (base canônica). Canonical, Open Graph/Twitter, JSON-LD, sitemap.xml e robots.txt migrados para a nova base em 2026-12-22, prontos para cadastro no Google Search Console (propriedade de domínio, verificação por DNS TXT no registro.br).

## Página de resultados (2026-12-22)
Gabriel enviou antes/depois da Biah e fotos de clientes. Criada /resultados-sekey com slider antes/depois da Biah (leitura visual: blusa vermelha = antes, top preto = depois — confirmar com ela), galeria de 3 relatos de clientes sem nome/kg/prazo inventados e avisos de resultado variável. Uma foto de cliente (1001469916) NÃO foi publicada: pessoa aparenta ser muito jovem, idade incerta — publicar só com confirmação de maioridade e autorização. Sem promessa de resultado em nenhum texto.

## Página de receitas (2026-12-23)
Gabriel enviou pacote .rar com 43 fotos disponibilizadas pela marca. Criada /receitas-sekey só com as 6 fotos de receitas (drink refrescante de morango com Sekey Day e panqueca proteica com calda de Sekey Night chocolate), transcritas em texto com aviso para conferir a dose no rótulo (material usa 2 scoops). NÃO publicados: stories com preço/urgência, cards "ANOTA AÍ" de outros produtos com alegações fortes e cards de produto com promessas embutidas.

## Arte de resultados 24h (2026-12-23)
Gabriel enviou arte chamativa do antes/depois da Biah. Corrigida antes de publicar: pote vermelho Berry como Sekey DAY (estava Night), chocolate como Night, checks de resultado trocados por perguntas (“Será que funciona?”, “Menos inchaço?”, “Minha experiência”), ordem antes top preto → depois blusa vermelha conferida. Publicada em destaque em /resultados-sekey como `img/sekey-antes-e-depois-24-horas-biah-ferreira.svg` (webp embutido), com alt, legenda de relato pessoal e ImageObject schema para Google Imagens.

## Página do grupo (2026-12-23)
Nova página /grupo-sekey apresentando o Grupo Vip De Promoções no WhatsApp (dicas, relatos, receitas, Celeste, regras), SEO para "grupo Sekey no WhatsApp". Link de divulgação recomendado: https://www.biahferreira.com.br/grupo-sekey no lugar do convite cru. Sem preço, sem promessa, sem urgência inventada.

## Página do cupom (2026-12-23)
Gabriel informou o cupom BIAHSEKEY10 (10% de desconto, sem validade). Criada /cupom-sekey mostrando o código direto, com botão copiar e passo a passo, SEO para "cupom Sekey"; grupo como convite depois do cupom, sem trancar o código. Aviso honesto de conferir condições/acúmulo no carrinho da loja oficial.

## Página de composição (2026-12-23)
Gabriel enviou foto da tabela nutricional. Conferida: é do Sekey Day (cafeína 200 mg, Laranja Moro 300 mg, L-Carnitina 450 mg por porção de 10 g) e bate com a página oficial do Day. Criada /composicao-sekey com tabela Day completa em texto + foto de apoio otimizada e tabela do Night Chocolate Belga transcrita da página oficial, com aviso para conferir o rótulo por possíveis diferenças entre sabores/lotes. Sem alegação de queima/emagrecimento; aviso de cafeína para sensíveis.

## Página de sabores (2026-12-24)
Criada /sabores-sekey com os seis sabores oficiais (Day morango berry/melancia/limão; Night chocolate belga/maracujá/abacaxi), cards visuais, como escolher pelo paladar, FAQ schema, sitemap 12 URLs, menu/footer em todas as páginas e links internos reforçados (composição→cupom/grupo/receitas/sabores). Sem promessa de resultado; compra só pela foto do pote com selo Comprar + CTA final no link afiliado exato. Checagem site:biahferreira.com.br na ferramenta de busca em 24/12 não retornou resultados (limitação da ferramenta); busca pelo domínio mostrou /composicao-sekey — Search Console continua sendo a fonte da verdade sobre indexação.
