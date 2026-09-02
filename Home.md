# 📚 Wiki do Projeto: Frase do Dia

Bem-vindo à documentação técnica do aplicativo **Frase do Dia**. Abaixo detalhamos a arquitetura, os componentes principais e o funcionamento interno das notificações e gerenciamento de memória.

---

## 📄 Sumário
1. [Arquitetura Geral](#1-arquitetura-geral)
2. [Gerenciamento de Frases e JSON (`GerenciadorFrases`)](#2-gerenciamento-de-frases-e-json-gerenciadorfrases)
3. [Sistema de Notificações (`ServicoNotificacoes`)](#3-sistema-de-notificações-serviconotificacoes)
4. [Interface do Usuário e Animações (`TelaFraseDoDia`)](#4-interface-do-usuário-e-animações-telafrasedodia)

---

## 1. Arquitetura Geral

O aplicativo adota uma separação simples e desacoplada entre a **Camada de Dados/Serviços** (`Funcoes.dart`) e a **Camada de Apresentação** (`main.dart`).

```
[ Asset JSON ] ──> [ GerenciadorFrases ] ──> [ SharedPreferences ]
                            │
                            ▼
                  [ ServicoNotificacoes ]
                            │
                            ▼
                   [ UI: main.dart ]
```

---

## 2. Gerenciamento de Frases e JSON (`GerenciadorFrases`)

### Isolates e Desempenho
Para prevenir engasgos na interface (*jank*) durante a leitura de arquivos JSON grandes, o parsing é feito através da função `compute()` do Flutter:
- `_normalizarJsonAssetEmBackground`: Converte e padroniza o JSON de assets em uma estrutura uniforme.
- `_decodificarSalvoEmBackground`: Decodifica a string salva do `SharedPreferences`.
- `_codificarParaSalvarEmBackground`: Prepara o mapa de frases para persistência em JSON.

### Compatibilidade Web
Em vez de manipular o sistema de arquivos diretamente via `dart:io` (o que gera falha em navegadores), toda a persistência utiliza `SharedPreferences`.

---

## 3. Sistema de Notificações (`ServicoNotificacoes`)

O serviço utiliza a biblioteca `flutter_local_notifications` integrada com o fuso horário real do dispositivo via `flutter_timezone`.

### Fluxo de Agendamento
1. **Obtenção do Fuso:** `FlutterTimezone.getLocalTimezone()` define o fuso real (evitando o fallback para UTC).
2. **Checagem de Permissões:**
   - Permissão padrão de notificação (Android 13+ / iOS).
   - Permissão de **Alarme Exato** (`canScheduleExactNotifications`) para Android 12+.
3. **Cálculo de Próxima Ocorrência:** `_proximaOcorrencia()` verifica se o horário escolhido (ex: 09:00) já passou no dia atual. Se sim, agenda para o dia seguinte.
4. **Persistência:** O histórico é atualizado automaticamente a cada nova frase agendada.

---

## 4. Interface do Usuário e Animações (`TelaFraseDoDia`)

### Efeito 3D da Carta
A virada de carta utiliza um `AnimationController` acoplado a um `Transform` com matriz 3D (`Matrix4.identity()..setEntry(3, 2, 0.0015)`).

### Identidade Visual (Paleta de Cores)
- **Fundo:** `#10141F` (Azul-noite profundo)
- **Superfície:** `#1B2233` (Superfície Envelope)
- **Destaques:** `#D4AF37` (Dourado - Selo de cera)
- **Contadores:** `#7C9885` (Verde Sage)
