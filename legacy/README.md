# Treino em Dia

App de treinos para aluno e personal: fichas com séries e timer de descanso, agenda, controle de líquidos e carboidratos, evolução corporal com mapa do corpo, alertas de conquista e banco com 900 exercícios com demonstração em foto.

## Recursos de treino

- Carga e repetições registradas em cada série, já preenchidas com a última sessão
- Sugestão de progressão dupla: avisa quando subir a carga
- Recordes pessoais detectados durante o treino e 1RM estimado (fórmula de Epley) com gráfico
- Calculadora de anilhas por lado, com as anilhas que a academia tem
- Mapa muscular com três modos: volume (7 dias), recuperando (48 h) e destreinado (10+ dias)
- Mapa de frequência das últimas 26 semanas
- Modelos prontos: Push/Pull/Legs, Superior/Inferior, Full Body A/B e Força 5×5
- Remarcar um treino para outro dia sem mexer no resto da agenda
- Tela acesa durante o treino e aviso visual no fim do descanso
- Peso com linha de meta e ritmo por semana
- Backup dos dados (copiar, salvar e restaurar)

Vários desses recursos foram inspirados no [openGym](https://github.com/DuarteSantos8/openGym). Nenhum código ou mídia do openGym foi copiado: tudo foi escrito do zero para este projeto, e por isso a licença do openGym (AGPL-3.0) não se aplica aqui.

## Estrutura

| Pasta | O que tem |
|---|---|
| `web/` | O app completo em um único `index.html`, mais o banco de exercícios (`exercicios-free.json`) e as fotos de demonstração (`fotos/`). |
| `android/` | Projeto Android que empacota a pasta `web/` num WebView. |
| `.github/workflows/android.yml` | Gera o APK automaticamente a cada push na `main`. |

## Como baixar o APK

1. Abra a aba **Actions** do repositório e espere o fluxo **Gerar APK** terminar (cerca de 5 minutos).
2. Vá em **Releases** e baixe o arquivo `TreinoEmDia-v1.0.X.apk`.
3. No celular Android, abra o arquivo e permita a instalação de fontes desconhecidas.

Para gerar de novo sem alterar código: **Actions → Gerar APK → Run workflow**.

## Versão Claude × versão APK

O app foi criado como artefato no Claude, onde usa recursos da plataforma. No APK ele roda sozinho no celular:

| Recurso | No Claude | No APK |
|---|---|---|
| Treinos, séries, timer, agenda, evolução, conquistas | ✅ | ✅ |
| Líquidos e carboidratos (lista de alimentos e digitação) | ✅ | ✅ |
| Banco de 900 exercícios com fotos animadas | ✅ | ✅ |
| Sincronização entre personal e alunos, cadastro com código | ✅ | ❌ (dados ficam só no aparelho) |
| Carboidratos pela foto do prato, tradução automática | ✅ | ❌ |
| Gravação de vídeo dos exercícios | ✅ | ❌ |

Para ter sincronização no APK, o próximo passo é ligar o app a um backend próprio (por exemplo, Supabase ou Firebase).

## Testar no computador

```bash
cd web
python3 -m http.server 8000
# abra http://localhost:8000
```

## Créditos

Exercícios e fotos: [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (domínio público, Unlicense). Nomes traduzidos para o português.
