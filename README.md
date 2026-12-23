<h1 align="center">💡 Repositiva</h1>

<p align="center">App Android que mostra conselhos aleatórios, permite buscá-los e guarda os favoritos no aparelho.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/UNIR%20·%20PDM-2e8b57?style=flat-square" alt="UNIR · PDM"/>
</p>

<details>
<summary>🇺🇸 English summary</summary>

Repositiva is an Android app written in Java for the Mobile Device Programming (PDM) course at UNIR. It consumes the public Advice Slip API (`api.adviceslip.com`) with Retrofit to show a random piece of advice, search by ID or by text, and save favorites in a local SQLite database. The Android Studio project is in the `Repositiva/` folder.

</details>

## 📌 Sobre

Projeto final da disciplina de Programação para Dispositivos Móveis (PDM) da UNIR. O app consulta a API pública Advice Slip, exibe conselhos e permite salvar os preferidos em um banco SQLite local.

## ✨ O que tem aqui

| Tela / classe | O que faz |
|---|---|
| `MainActivity` | Tela inicial com quatro botões: Conselho Aleatório, Favoritos, Buscar por ID e Buscar por Nome |
| `ConselhoAleatorioActivity` | Busca e mostra um conselho aleatório |
| `BuscarConselhoActivity` | Busca de conselhos por ID ou por texto |
| `FavoritosActivity` + `ConselhosAdapter` | Lista os conselhos salvos |
| `ConselhoDatabaseHelper` | Banco SQLite (tabela `conselhos`) para guardar favoritos |
| `AdviceService` / `RetrofitClientInstance` | Interface Retrofit com os endpoints `advice`, `advice/{id}` e `advice/search/{query}` |

## 🛠 Tecnologias

- Java e Android (minSdk 24), Gradle Kotlin DSL
- Retrofit 2.9.0 com conversor Gson
- SQLite (`SQLiteOpenHelper`)
- API [Advice Slip](https://api.adviceslip.com/)

## ▶ Como rodar

1. Abra a pasta `Repositiva/` no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Execute em um emulador ou aparelho com acesso à internet (o app usa a permissão `INTERNET`).

## 📂 Estrutura

```
Repositiva/                 projeto Android Studio
└── app/src/main/java/com/example/repositiva/
    ├── Activity/           telas
    ├── Adapter/            ConselhosAdapter
    ├── Helper/             ConselhoDatabaseHelper (SQLite)
    └── AdviceService, RetrofitClientInstance, Conselho, AdviceResponse, SearchResponse
Repositiva.zip              cópia compactada do projeto
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)
