# Metro Last Light Redux — legendas pt-BR

Tradução para **português brasileiro** do *Metro Last Light Redux* (Steam / Linux nativo), via substituição de `content/localization/stable_us.lng`.

A tradução PT-BR foi obtida (e pode ser baixada) em [tribogamer.com/traducoes](https://tribogamer.com/traducoes/).

## Conteúdo do repositório

| Ficheiro | Função |
|----------|--------|
| [`stable_pt-BR.json`](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/blob/traducao_tribo_gamer/stable_pt-BR.json) | Traduções em Unicode (editável) |
| [`stable_us.lng`](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/raw/traducao_tribo_gamer/stable_us.lng) | Localização já codificada no formato do jogo |
| [`content/localization/content_mod.vfs0`](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/raw/traducao_tribo_gamer/content/localization/content_mod.vfs0) | Arquivo de mod com o `.lng` |
| [`content/localization/content.vfx`](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/raw/traducao_tribo_gamer/content/localization/content.vfx) | Catálogo VFX apontando o idioma para o mod |

Ferramenta auxiliar (outro repositório): [Metro-Redux-Tools](https://github.com/carvaldo/Metro-Redux-Tools) — exportar/importar `.lng` ↔ JSON e gerar o mod.

Repositório desta tradução: [carvaldo/Metro-Last-Light_legendas_pt-BR](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/tree/traducao_tribo_gamer) (branch `traducao_tribo_gamer`).

## Instalação rápida

### Encontrar a pasta do jogo

Na biblioteca Steam, abra a página de *Metro Last Light Redux* → ícone de **engrenagem** → **Gerenciar** → **Explorar arquivos locais**:

![Steam: Gerenciar → Explorar arquivos locais](https://raw.githubusercontent.com/carvaldo/Metro-Last-Light_legendas_pt-BR/traducao_tribo_gamer/docs/steam-explorar-arquivos-locais.jpg)

### Passos

1. Faça **backup** dos ficheiros originais na pasta do jogo (recomendado):
   - `content.vfx` → `content.vfx.vanilla.bak`  
   *(ou use a [alternativa pelo terminal](#alternativa-instalar-pelo-terminal))*
2. Copie para a pasta do jogo Steam:

   ```text
   …/steamapps/common/Metro Last Light Redux/
   ```

   - [`content/localization/content.vfx`](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/raw/traducao_tribo_gamer/content/localization/content.vfx) → `content.vfx` (substitui o existente)
   - [`content/localization/content_mod.vfs0`](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/raw/traducao_tribo_gamer/content/localization/content_mod.vfs0) → `content_mod.vfs0` (novo ficheiro na raiz do jogo)  
   *(idem — ver [alternativa pelo terminal](#alternativa-instalar-pelo-terminal))*
3. No Linux, lance o jogo com **Steam Linux Runtime 1.0 (scout)** (build nativo), não Proton.  
   Propriedades do jogo → **Compatibilidade** → ferramenta **Padrão (Steam Linux Runtime 1.0)**:

   ![Steam: Compatibilidade → Steam Linux Runtime 1.0](https://raw.githubusercontent.com/carvaldo/Metro-Last-Light_legendas_pt-BR/traducao_tribo_gamer/docs/steam-compatibilidade-runtime-1.0.jpg)
4. No jogo, mantenha o idioma **English** nas opções — a tradução substitui o ficheiro `stable_us.lng` (inglês).

### Alternativa: instalar pelo terminal

Em vez dos passos 1–2, na raiz deste repositório:

```bash
GAME="$HOME/.local/share/Steam/steamapps/common/Metro Last Light Redux"
# Se a pasta for outra, use a aberta em «Explorar arquivos locais».

cp -n "$GAME/content.vfx" "$GAME/content.vfx.vanilla.bak"
cp content/localization/content.vfx "$GAME/content.vfx"
cp content/localization/content_mod.vfs0 "$GAME/content_mod.vfs0"
```

`cp -n` não sobrescreve um backup já existente. Depois continue no passo 3.

## Reverter

- Restaure o backup: `content.vfx.vanilla.bak` → `content.vfx` e apague `content_mod.vfs0`, **ou**
- Steam → propriedades do jogo → **Verificar integridade dos ficheiros**.

## Editar a tradução

Use o [Metro-Redux-Tools](https://github.com/carvaldo/Metro-Redux-Tools) (fork Linux / Steam nativo). No README do programa:

- [Quick Start](https://github.com/carvaldo/Metro-Redux-Tools#quick-start) — instalação e arranque
- [Fluxo de mod](https://github.com/carvaldo/Metro-Redux-Tools#fluxo-de-mod--mod-workflow) — extrair, editar, Build Mod e Install
- [Formato `.lng`](https://github.com/carvaldo/Metro-Redux-Tools#lng-localization-format) — export/import JSON e tabela de caracteres

Resumo para esta tradução:

1. Altere as strings em [`stable_pt-BR.json`](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/blob/traducao_tribo_gamer/stable_pt-BR.json) (UTF-8).
2. No Metro Redux Tools:
   1. Abra a pasta do jogo (instalação Steam atual).
   2. **Localization** → Import JSON → escolha `stable_pt-BR.json` e o `stable_us.lng` **vanilla** da mesma instalação como referência.
   3. Guarde o `.lng` gerado em `content/localization/stable_us.lng` (estrutura de pastas do jogo).
   4. **Mod Builder** → Scan → Build Mod → gera `content_mod.vfs0` + `content.vfx`.
   5. Instale na pasta do jogo (botão *Install* ou cópia manual).

Ao reconstruir, use sempre o `stable_us.lng` **vanilla da mesma instalação Steam** como referência da tabela de caracteres.

## Requisitos

- Metro Last Light Redux (Steam)
- Build **nativo Linux** + Steam Linux Runtime 1.0 (scout)
- Para editar a tradução: [Metro-Redux-Tools](https://github.com/carvaldo/Metro-Redux-Tools) com **Python 3.9+**, `customtkinter` e `lz4` (ver [Quick Start](https://github.com/carvaldo/Metro-Redux-Tools#quick-start))

## Licença

Ver [LICENSE](https://github.com/carvaldo/Metro-Last-Light_legendas_pt-BR/blob/traducao_tribo_gamer/LICENSE).

## Changelog

- **2026-12-13** — Reconstruído o `.lng` com a tabela de caracteres vanilla da instalação Steam atual (corrige texto embaralhado no ecrã).
