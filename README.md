# Place + Bosque em 3D

Maquete navegável do condomínio Place + Bosque: os 3 blocos, os 264 apartamentos, as vagas numeradas e as áreas comuns. Dá para entrar caminhando em qualquer apartamento e montar os móveis.

Cada pessoa edita a própria cópia: os móveis e o número do apartamento ficam salvos só no navegador de quem usou.

Modelo feito a partir das plantas e do Book do empreendimento. Cores e acabamentos são ilustrativos. A página pede aos buscadores para não ser indexada.

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub, por exemplo `placebosque`.
2. Envie esta pasta para ele:

   ```bash
   git remote add origin https://github.com/opedrosobrinhos/placebosque.git
   git push -u origin main
   ```

3. No repositório, abra **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Depois de um ou dois minutos, o site fica em `https://opedrosobrinhos.github.io/placebosque/`.

Para atualizar, troque o `index.html` e envie de novo com `git push`.
