# 📱 Aplicativo Mobile de Operação em Campo (Flutter + API ERP)

> **Repositório de Portfólio (Higienizado):** Código-fonte modular em **Flutter/Dart** com endpoints, credenciais e identificadores corporativos anonimizados.

---

## 🎯 Visão Geral & Arquitetura
Aplicativo Android multiplataforma desenvolvido em **Flutter/Dart** para equipes técnicas em campo, integrado diretamente ao **ERP corporativo via APIs OData/REST em tempo real**.

A arquitetura separa claramente **camada de rede/API**, **motor de sincronização offline-first**, **armazenamento seguro**, **regras de negócio por feature** e **testes automatizados**:

```text
lib/
├── main.dart
├── app/                   # Bootstrap, injeção de dependências e shell
└── core/
    ├── network/           # Cliente HTTP (Dio), gateway abstrato e keep-alive de sessão
    ├── sync/              # SyncEngine com fila persistente e SerialAsyncLock
    ├── security/          # Bloqueio do app e guardrails de permissão
    ├── storage/           # Cofre local, cache de mídia e cookies seguros
    └── geo/               # Utilitários geográficos e cálculo de regiões
test/
├── helpers/               # FakeIfsGateway para testes determinísticos sem rede
└── *_test.dart            # Testes de arquitetura offline, segurança e concorrência
```

## 🛠️ Stack Tecnológica
- **Dart / Flutter** (`>=3.0.0`)
- **Rede & APIs:** `dio`, `dio_cookie_manager`, `cookie_jar` (OData / REST)
- **Recursos Nativos:** `geolocator`, `image_picker`, `flutter_inappwebview`, `shared_preferences`
- **Qualidade:** `flutter_test` + `flutter_lints`
