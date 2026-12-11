# Cobblemon dos Cria — Modpack & Site de Download

Site estático (GitHub Pages) + guia rápido para baixar o modpack `Cobblemon-dos-Cria.mrpack`.

- **Página do servidor:** `https://tiagogranelli.github.io/cobblemon-dos-cria/`
- **Download direto do release:** `https://github.com/TiagoGranelli/cobblemon-dos-cria/releases/latest/download/Cobblemon-dos-Cria.mrpack`
- **IP do servidor:** `br-ultra-6.enxadahost.com:10091`

## Como publicar (quando autorizado)

```bash
cd /home/tiago/Projects/Github/cobblemon-dos-cria

# 1. Criar o repositório público e enviar a branch main
gh repo create TiagoGranelli/cobblemon-dos-cria --public --source=. --remote=origin --push

# 2. Publicar o Release v1.0.0 com os .mrpack gerados em cobblemon-server/dist/
gh release create v1.0.0 \
  ../cobblemon-server/dist/Cobblemon-dos-Cria.mrpack \
  ../cobblemon-server/dist/Cobblemon-dos-Cria-1.0.0.mrpack \
  --title "Cobblemon dos Cria v1.0.0" \
  --notes "Baseado em COBBLEVERSE 1.8.1 (1.21.1 Fabric) + Simple Voice Chat + Battle Tower + Team Preview + PT-BR + AutoModpack."

# 3. Ativar GitHub Pages na branch main (pasta raiz /)
gh api repos/TiagoGranelli/cobblemon-dos-cria/pages -X POST -f source[branch]=main -f source[path]=/
```
