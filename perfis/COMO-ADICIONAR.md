# Como adicionar gravações de outra empresa

## Estrutura

```
perfis/
  VOZES-IA.md            quem é FOLA (feminino) e ELIO (masculino)
  vozes.json             mesma info em JSON
  diana/                 Casa de Carnes Diana
    perfil.json          empresa, vozes, lista de locuções + texto de cada uma
    audio/               os MP3 gravados
    textos/              transcrição + texto limpo pra regravar
  <slug-da-empresa>/     nova empresa (nunca mistura com diana)
    perfil.json
    audio/
    textos/
```

## Fluxo pra empresa nova

1. Manda a pasta (ou os arquivos soltos) aqui na conversa e diz o nome da empresa.
2. Eu crio `perfis/<slug>/audio/` e `perfis/<slug>/textos/` e **movo os arquivos
   pra lá** — nada fica na raiz nem na pasta de outra empresa.
3. Rodo a transcrição, gero `textos/TEXTOS-<EMPRESA>.md` (limpo, pra copiar) e
   `textos/transcricoes.json` (com timestamps).
4. Escrevo o `perfil.json` com empresa, vozes usadas e a lista de locuções.
5. Registro a voz em `VOZES-IA.md` / `vozes.json` se for uma voz nova.

## Slug das empresas

| Empresa | Slug |
|---|---|
| Casa de Carnes Diana | `diana` |
| (próximas) | nome curto, sem acento, minúsculo |

## Regra de não misturar

- Nome do arquivo pode continuar o original; a separação é pela **pasta**.
- Se o mesmo assunto existir em duas empresas, os arquivos ficam em pastas
  diferentes e com o nome da empresa no `perfil.json`.
- Ao abrir um perfil, o `perfil.json` é a fonte da verdade: empresa + voz + texto.

## Template pra copiar

`perfis/_MODELO/perfil.json` — copie, renomeie a pasta com o slug e preencha.
