# Plano de Modernização: Remoção do Boost

Este documento descreve as etapas para a remoção completa das bibliotecas do Boost do client, modernizando a base de código com C++ moderno e alternativas leves. A validação do projeto deverá ser feita de uma única vez ao final de todas as etapas, conforme solicitado.

## Etapa 1: Substituição de Utilitários de String e Casting
O Boost é amplamente usado para formatação, busca e conversões em strings. Iremos substituir por funcionalidades nativas do C++17/20 e pela biblioteca `fmt`.

*   **Formatação de Strings (`fmt`)**:
    *   Utilizar a biblioteca leve e moderna **`fmt`** para substituir formatações complexas e concatenações que usavam `boost::format` ou conversões manuais pesadas. Ela é extremamente rápida, moderna (base para o `std::format` do C++20) e muito eficiente.
*   **Manipulação de Strings (`boost/algorithm/string.hpp`)**:
    *   Substituir chamadas como `boost::split`, `boost::trim`, `boost::to_lower` e `boost::starts_with` por funções equivalentes que usem `std::string_view`, `fmt` ou métodos nativos do `std::string`.
    *   *Arquivos alvo:* `win32platform.cpp`, `net.cpp`, `string.cpp`, `uri.cpp`, `uitranslator.cpp`.
*   **Conversões de Tipo (`boost/lexical_cast.hpp`)**:
    *   Substituir por `std::stoi`, `std::stod`, `fmt::to_string` ou as funções de conversão eficientes do `<charconv>` (C++17).
    *   *Arquivos alvo:* `net.cpp`.
*   **Tokenização (`boost/tokenizer.hpp`)**:
    *   Substituir o parser do OTML por implementações usando `std::stringstream`, `std::string_view` ou utilitários customizados simples.
    *   *Arquivos alvo:* `otmlparser.cpp`.

## Etapa 2: Substituição de Criptografia, Hashing e UUIDs
O Boost fornece geradores de identificadores únicos e funções de hash que não existiam em versões antigas do C++.

*   **Geração de UUIDs (`boost/uuid`)**:
    *   Substituir a biblioteca de UUID do boost por uma alternativa *header-only* leve, como a [stduuid](https://github.com/mariusbancila/stduuid), ou usar a API nativa do sistema (`CoCreateGuid` no Windows, `libuuid` no Linux).
    *   *Arquivos alvo:* `crypt.cpp`, `crypt.h`.
*   **Hashing (`boost/functional/hash.hpp`)**:
    *   Substituir `boost::hash` por `std::hash`.
    *   *Arquivos alvo:* `crypt.cpp`.

## Etapa 3: Migração de Rede para Standalone Asio
O módulo de rede é a parte mais crítica. Vamos migrar do `Boost.Asio` para o **Standalone Asio**, que não requer a compilação do Boost.

*   **Headers e Namespaces**:
    *   Mudar includes de `#include <boost/asio.hpp>` para `#include <asio.hpp>`.
    *   Substituir o namespace `boost::asio` por `asio` e `boost::system::error_code` por `std::error_code`.
*   **Tratamento de WebSockets / HTTP (`Boost.Beast`)**:
    *   O `Boost.Beast` depende fundamentalmente do Boost. Como substituição, precisaremos adotar uma biblioteca HTTP/WebSocket alternativa (como `uwebsockets` ou remover a funcionalidade caso não seja vital/encontrar versão isolada).
    *   *Arquivos alvo:* `connection.cpp`, `pch.h`, `proxy_client.h`.

## Etapa 4: Otimização de Includes e PCH (Precompiled Headers)
Para garantir que o tempo de compilação seja reduzido drasticamente, vamos auditar onde as bibliotecas externas estão sendo incluídas.

*   **Auditoria de Arquivos `.h` e `.cpp`**:
    *   Verificar todos os arquivos modificados e garantir que bibliotecas externas pesadas (`asio`, `fmt`, `nlohmann/json`, etc.) **não** estejam sendo incluídas desnecessariamente em arquivos `.h` regulares.
*   **Centralização no `pch.h`**:
    *   Mover os includes dessas bibliotecas de terceiros exclusivamente para o arquivo precompiled header (`pch.h`). Isso evitará que cada modificação em um `.cpp` do projeto force a recompilação e análise demorada dos headers externos.
*   **Forward Declarations**:
    *   Usar *forward declarations* em arquivos de cabeçalho (`.h`) onde a estrutura completa de classes do `asio` (ex: referências e ponteiros para sockets) não seja estritamente necessária.

## Etapa 5: Configuração de Build (CMake e vcpkg.json)
Para finalizar, é preciso limpar o sistema de build e atualizar os gerenciadores de pacotes.

*   **Atualizar o `vcpkg.json`**:
    *   Remover a dependência do `boost` do arquivo de manifesto `vcpkg.json`.
    *   Adicionar as dependências do `asio` (standalone) e `fmt` no `vcpkg.json`.
*   **Remover Boost do CMake**:
    *   No arquivo `CMakeLists.txt`, remover `find_package(Boost ...)` e remover `Boost::boost` e afins de `target_link_libraries`.
*   **Adicionar Novas Dependências no CMake**:
    *   Garantir que as bibliotecas `asio` e `fmt` (via `find_package(fmt CONFIG)`) sejam adicionadas corretamente no CMake.

## Etapa 6: Validação Global
Após todas as substituições e remoção do Boost:
1.  Limpar o cache de compilação.
2.  Compilar o projeto inteiro do zero para encontrar e corrigir erros de interface e tipo.
3.  Executar o client para testar:
    *   Conexão com o servidor.
    *   Login, movimentação e recepção de pacotes.
    *   Funcionalidades de interface que dependem da leitura do OTML e manipulação de strings.
