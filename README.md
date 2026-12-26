# Treino em Dia — nova base (openGym)

Esta branch usa o [openGym](https://github.com/DuarteSantos8/openGym) (de Duarte Santos, licença
AGPL-3.0) como base do Treino em Dia, com o app em português do Brasil por padrão e o nome
"Treino em Dia". O código original do openGym continua sob a AGPL-3.0 (ver `LICENSE` e
`NOTICE.md`); qualquer versão publicada desta base tem que manter o código aberto.

As animações dos exercícios são licenciadas da Gym visual para o openGym (ver
`catalogue/media/NOTICE.md` no repositório do openGym). Elas não ficam neste repositório: o build do
APK baixa a versão de 180 px do openGym na hora de compilar.

O app anterior (HTML único com personal/aluno, líquidos, carboidratos e mapa do corpo) está em
`legacy/` e será portado para esta base.

## APK de teste

Cada push na branch `opengym-base` gera um APK em Releases (pré-lançamento `og-teste-N`). Ele
instala ao lado do app atual como "Treino em Dia (teste)" e guarda os dados só no aparelho.

O README original do openGym está em `docs/README-openGym.md`.
