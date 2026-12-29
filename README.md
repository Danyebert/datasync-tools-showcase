# DataSync Tools

**Aplicação desktop para manutenção, recuperação e higienização de dados.**

O DataSync Tools reúne, em uma única interface, rotinas que antes exigiam ferramentas separadas e intervenções manuais. Seu objetivo é facilitar operações técnicas sobre bases de dados, reduzir retrabalho e tornar a execução de tarefas de suporte mais organizada e rastreável.

A solução é voltada para equipes de suporte técnico, implantação, administração de bancos de dados e profissionais responsáveis por manutenção de sistemas de gestão.

## Principais funcionalidades

| Módulo | Finalidade |
| --- | --- |
| Arquivo Morto | Organizar o histórico de informações e reduzir o volume de dados operacionais, preservando uma base histórica para consulta. |
| Recuperação de Dados | Recuperar e transferir informações disponíveis em arquivos de armazenamento local, facilitando a recomposição de registros após falhas ou interrupções. |
| Higienização Fiscal | Apoiar a revisão de informações tributárias por meio de planilhas, validação dos dados recebidos e identificação de pendências. |
| Logs e Diagnóstico | Acompanhar o andamento das operações e consultar informações de execução para facilitar o diagnóstico técnico. |
| Manutenção da Aplicação | Apoiar a preparação do ambiente de trabalho e a atualização da ferramenta. |

## Tecnologias

A solução utiliza tecnologias consolidadas para aplicações desktop e processamento de dados:

| Tecnologia | Aplicação |
| --- | --- |
| Python | Desenvolvimento da aplicação e automação de rotinas de processamento. |
| Qt / PySide | Interface gráfica desktop. |
| Microsoft SQL Server, Microsoft Access, SQLite e SQL Server Compact | Interação com formatos e ambientes de dados utilizados nas operações de manutenção e recuperação. |
| ODBC | Conectividade com fontes de dados compatíveis. |
| OpenPyXL e bibliotecas de planilhas | Leitura, escrita e tratamento de arquivos Excel. |
| PyInstaller | Empacotamento da aplicação desktop. |

## Fluxo conceitual de funcionamento

O operador seleciona a rotina desejada e fornece as informações necessárias. A aplicação realiza verificações, conduz o processamento e apresenta o resultado da operação.

```mermaid
flowchart LR
    U[Operador autorizado] --> A[Interface desktop]
    A --> M[Seleção da rotina]
    M --> V[Verificação dos dados]
    V --> P[Processamento]
    P --> R[Resultado e diagnóstico]
    R --> U
```

O diagrama representa a experiência geral de uso, sem reproduzir a implementação interna.

## Capturas de tela

Espaço reservado para imagens demonstrativas da interface. As capturas devem utilizar exclusivamente dados fictícios e ocultar informações de ambientes reais antes da publicação.

| Tela | Captura |
| --- | --- |
| Interface principal | _Inserir imagem — visão geral dos módulos._ |
| Arquivo Morto | _Inserir imagem — configuração demonstrativa da rotina._ |
| Recuperação de Dados | _Inserir imagem — acompanhamento de uma operação fictícia._ |
| Higienização Fiscal | _Inserir imagem — exemplo fictício de revisão de dados._ |
| Logs e Diagnóstico | _Inserir imagem — painel com mensagens demonstrativas._ |

## Documentação complementar

- [Arquitetura conceitual](docs/arquitetura-conceitual.md) — visão macro das responsabilidades e do fluxo de informações.
- [Módulos funcionais](docs/modulos.md) — descrição das rotinas e exemplos de uso fictícios.
- [Segurança e boas práticas](docs/seguranca-e-boas-praticas.md) — cuidados operacionais e diretrizes de proteção das informações.

## Sobre este repositório

Este repositório é exclusivamente uma **vitrine pública e documentação funcional** do DataSync Tools, destinada à apresentação do projeto e de suas capacidades técnicas.

O código-fonte de produção é privado. Este material não inclui a aplicação executável, dados operacionais, configurações internas ou instruções para reproduzir a solução.

O conteúdo está disponível para consulta e apresentação. Consulte o [aviso de direitos de uso](LICENSE).
