# Este Talude Aguenta

Site educativo de **Cálculo Numérico aplicado à engenharia de minas**. O usuário digita valores simples e o site mostra só o resultado final e o que fazer, sem fórmulas nem tabelas de iteração.

**Três ferramentas:**
- **O talude aguenta?** nota de segurança do talude (método de Bishop, nos bastidores) e desenho da superfície de ruptura mais fraca.
- **Distância segura do degrau:** afastamento mínimo recomendado (de 5 a 18 m) e posição da pessoa.
- **Quanto a bomba entrega:** vazão da bomba em um cano de PEAD de 8 polegadas.

## Como publicar no GitHub Pages (pelo navegador, sem instalar nada)

1. Entre em [github.com](https://github.com) e clique em **New repository**. Em **Repository name** escreva `Este Talude Aguenta` (o GitHub troca os espaços por hífen e o nome fica `Este-Talude-Aguenta`), deixe **Public** e clique em **Create repository**.
2. Na página do repositório, clique em **uploading an existing file**.
3. Arraste para lá **o conteúdo desta pasta** (`index.html`, `README.md`, `.nojekyll` e a pasta `assets`) e clique em **Commit changes**. O `index.html` precisa ficar na raiz do repositório.
4. Vá em **Settings > Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch **main** e a pasta **/ (root)**, e clique em **Save**.
5. Espere cerca de um minuto. O site fica em `https://SEU-USUARIO.github.io/Este-Talude-Aguenta/`.

Pelo terminal, se preferir (com o [GitHub CLI](https://cli.github.com) o repositório é criado e enviado em um comando: `gh repo create Este-Talude-Aguenta --public --source=. --push`):

```bash
git init && git add . && git commit -m "Este Talude Aguenta"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/Este-Talude-Aguenta.git
git push -u origin main
```

## Como abrir no computador

Dê dois cliques em `index.html`. Ele funciona sem servidor. A internet só é usada para carregar as fontes (Figtree e JetBrains Mono); sem ela, o site usa fontes do sistema.

## Estrutura

```
index.html   site completo (HTML, CSS e JavaScript no mesmo arquivo, com as imagens embutidas)
assets/      cópias das imagens em WebP, para trocar por fotos de campo se quiser
.nojekyll    avisa o GitHub Pages para publicar o arquivo como está
```

## Avisos

- Os valores de solo, bomba e distância são **exemplos didáticos**. Este site **não substitui o laudo** de um responsável técnico habilitado.
- O critério de segurança do talude vem de Read & Stacey (2009). A NRM-02 (ANM) e a NR-22 não fixam um valor numérico: exigem estabilidade comprovada por critérios de engenharia. As referências de 5 m e 45° são práticas conservadoras de campo, não valores fixados em lei.
- As imagens são ilustrativas, geradas por IA a partir de descrições, sem coordenadas, textos ou marcas.
- O site não coleta dados, não tem cadastro, preços nem compras.
