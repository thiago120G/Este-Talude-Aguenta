Este Talude Aguenta

Aplicação web educativa de Cálculo Numérico aplicado à engenharia de minas e geotecnia. O projeto foi concebido para permitir que o usuário insira valores simples e visualize diretamente o resultado final e a orientação prática, sem a necessidade de interpretar fórmulas extensas ou tabelas de iteração.

Disponibilidade online: O projeto está publicado e acessível na Vercel em: https://este-talude-aguenta.vercel.app

O que foi feito e o que o projeto entrega

O sistema reúne três ferramentas interativas em uma interface única e direta, voltada ao apoio didático e à visualização rápida de cenários:

O talude aguenta?

Função: Avalia a estabilidade do talude utilizando o método de Bishop nos bastidores e apresenta o resultado de segurança junto ao desenho da superfície de ruptura mais crítica.

Distância segura do degrau

Função: Calcula e indica o afastamento mínimo recomendado (entre 5 m e 18 m) e orienta o posicionamento adequado da pessoa em relação ao degrau.

Quanto a bomba entrega

Função: Estima a vazão entregue pela bomba em uma tubulação de PEAD de 8 polegadas a partir dos parâmetros informados.

Estrutura e o que compõe o repositório

index.html: Aplicação completa em arquivo único (HTML, CSS e JavaScript integrados, com recursos visuais embutidos).

assets/: Cópias das imagens em formato WebP, organizadas para facilitar a substituição por fotos de campo caso você queira personalizar.

.nojekyll: Arquivo auxiliar para publicação estática direta sem processamento Jekyll.

README.md: Documentação do projeto, funções, estrutura e orientações de acesso/deploy.

Como usar e acessar

1. Acesso online (Vercel)

Acesse https://este-talude-aguenta.vercel.app, preencha os campos de entrada da ferramenta desejada e consulte imediatamente o resultado exibido e a recomendação prática.

2. Execução local no computador

Dê dois cliques em index.html para abrir diretamente no navegador (não requer servidor local). A conexão com a internet é utilizada apenas para carregar as fontes Figtree e JetBrains Mono; sem internet, a página utiliza as fontes padrão do sistema.

Publicação e atualização contínua (GitHub + Vercel)

O código-fonte é mantido neste repositório do GitHub com index.html na raiz.

O projeto está integrado à Vercel com o nome este-talude-aguenta.

Sempre que um novo commit ou git push é enviado para a branch principal no GitHub, a Vercel atualiza automaticamente a versão publicada em https://este-talude-aguenta.vercel.app.

Avisos importantes

Finalidade didática: Os valores de solo, bomba e distância são exemplos educativos e não substituem o laudo ou a avaliação de um profissional/responsável técnico habilitado.

Critérios e normas: O critério de segurança do talude tem como referência Read & Stacey (2009). A NRM-02 (ANM) e a NR-22 não fixam um valor numérico único, exigindo estabilidade comprovada por critérios de engenharia; referências como 5 m e 45° representam práticas conservadoras de campo, e não limites fixados em lei.

Imagens e privacidade: As imagens ilustrativas foram geradas por IA a partir de descrições, sem coordenadas, textos ou marcas. A aplicação não coleta dados, não exige cadastro e não possui cobranças ou compras.
