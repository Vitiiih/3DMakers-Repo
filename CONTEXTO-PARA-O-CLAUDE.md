# Contexto do projeto (para continuar em outra conversa)

## Quem somos
3D Makers Labz: impressão 3D de peças decorativas e presentes (porta-panetones de Natal, suporte com laços, chaveiro Jesus articulado, espiral hipnótica, cubo infinito, suporte de celular). WhatsApp (11) 98374-3091, Instagram/TikTok @3dmakerslabz.
Regras do dono: não gastar dinheiro e não infringir regras de nenhum serviço.

## Site / portfólio (`index.html` na raiz)
- Arquivo único: as fotos estão embutidas em base64 (por isso tem ~5 MB). Abre direto no navegador.
- Bibliotecas por CDN: three.js r128, GSAP 3.12.5 + ScrollTrigger, Lenis 1.1.13. Fontes: Outfit, Inter e Cormorant Garamond (Google Fonts).
- Abertura: impressora 3D em three.js. Ao rolar, a câmera entra na impressora e ela imprime um vaso camada por camada (carretel de filamento girando em cima). Frases em serifa trocando no centro.
- Seções: Quem somos → Trabalhos (galeria em colunas, foto inteira sem corte, preço em selo, toque abre ficha com fotos e detalhes) → Detalhes (faixa escura com recortes) → Processo (4 passos) → O que fazemos → rodapé com WhatsApp/Instagram/TikTok.
- É PORTFÓLIO, não página de vendas: mostra preços, mas sem "compre", "faça seu orçamento" ou botões de contato chamativos.
- Identidade: fundo branco (como o cartão de visita), laranja #e8692a, roxo #3a2c74 / #2a1f5c, listras diagonais laranja/roxo.
- Preços: Árvore Real R$150, Presépio Nobre R$150, Tampa Imperial R$130, Papai Noel R$80, Suporte com laços R$120 (sem atacado), Espiral a partir de R$30 (2 cores R$42), Suporte de celular a partir de R$30 (3 cores R$39), Chaveiro Jesus R$15, Cubo infinito R$25.

## App Prospecta 3D (`prospecta3d/`)
- `prospecta3d/index.html`: app de prospecção (HTML/JS, dados no localStorage). Mesmo visual do site, com tema claro/escuro.
- `prospecta3d/android/`: WebView Android (com.prospecta3d.app). `MainActivity.java` tem ponte JS `Android.*` (openUrl, copy, saveFile, setTheme, http para requisições sem CORS).
- `prospecta3d/Prospecta3D.apk`: v1.7 assinado. A chave de assinatura (prospecta3d.jks + senha) NÃO está no repositório; fica guardada com o dono. Sem ela não dá para atualizar o app por cima.
- Busca de empresas: OpenStreetMap. Tenta Overpass (2 servidores, 15 s cada) e cai para o Nominatim (1 pedido/segundo). Nichos: floriculturas, presentes/decoração, padarias/confeitarias, festas/lembrancinhas, artigos religiosos, brinquedos/geek, papelarias, gráficas/brindes.

## Pendências
- Publicar no GitHub Pages: repositório github.com/Vitiiih/3DMakers-Repo, branch main, pasta root → https://vitiiih.github.io/3DMakers-Repo/
- Ideias: legenda do "potencial" (barrinhas) no app; fotos reais da dupla e da impressora trabalhando no site.
