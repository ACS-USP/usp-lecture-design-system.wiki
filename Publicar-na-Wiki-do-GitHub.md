# Publicar na Wiki do GitHub

Esta pasta (`docs/wiki/`) está formatada como um bundle de conteúdo de GitHub Wiki e é a fonte da verdade da wiki.

## 1) Garantir que a Wiki está habilitada

Nas configurações do repositório no GitHub, habilite **Wiki** (ou `gh repo edit ACS-USP/usp-lecture-design-system --enable-wiki`).

Se a wiki estiver desabilitada, clonar ou fazer push de `https://github.com/ACS-USP/usp-lecture-design-system.wiki.git` falha com `repository not found`. O GitHub só cria o repositório `.wiki.git` quando a primeira página é criada pela interface web.

## 2) Sincronizar o bundle local com o repositório da wiki

```bash
# escolha owner/repo
OWNER=ACS-USP
REPO=usp-lecture-design-system

rm -rf /tmp/${REPO}.wiki

git clone https://github.com/${OWNER}/${REPO}.wiki.git /tmp/${REPO}.wiki
rsync -av --delete --exclude .git docs/wiki/ /tmp/${REPO}.wiki/

cd /tmp/${REPO}.wiki
git add .
git commit -m "docs: atualiza a wiki do projeto"
git push origin master
```

Nota: o branch padrão de wikis do GitHub costuma ser `master`.

## 3) Verificar

Abra:

`https://github.com/ACS-USP/usp-lecture-design-system/wiki`

Confira:

1. A navegação lateral aparece
2. Os diagramas Mermaid renderizam
3. Os links internos entre páginas resolvem

## Páginas relacionadas

- [Home](Home)
- [Testes e Artefatos Gerados](Testes-e-Artefatos-Gerados)
