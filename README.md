RPA SIDA: Automação de Consulta Processual e Gestão de Documentos
Descrição do Projeto
Este projeto é uma solução de RPA (Robotic Process Automation) desenvolvida para automatizar o fluxo de trabalho entre o sistema SIDA (PGFN) e o Google Drive. O robô elimina a necessidade de busca manual, download e organização de processos jurídicos, garantindo maior agilidade e reduzindo o erro humano no tratamento de dados sensíveis.

O sistema lê uma base de dados em Excel, realiza a navegação web para extração de documentos PDF e organiza os arquivos automaticamente em pastas específicas na nuvem.

Funcionalidades
Leitura de Base de Dados: Integração com Excel via Pandas para processamento em lote.

Navegação Inteligente: Utiliza Selenium para interagir com elementos web e PyAutoGUI para lidar com janelas de impressão do sistema operacional.

Tratamento de Exceções: Lógica robusta para identificar se um processo possui um ou múltiplos registros, adaptando o clique e o fluxo de download dinamicamente.

Gestão de Upload: Automação do upload de documentos para links específicos do Google Drive mapeados na planilha.

Interface de Clipboard: Uso de Pyperclip para garantir que números extensos de processos sejam inseridos sem erros de digitação.

Stack Tecnológica
Linguagem: Python

Automação Web: Selenium WebDriver

Automação Desktop: PyAutoGUI

Manipulação de Dados: Pandas & Openpyxl

Utilidades: Pyperclip (Gestão de área de transferência) e Time (Controle de sincronismo).

Estrutura do Projeto
Entrada: O script busca o arquivo sida_hoje.xlsx na raiz do projeto.

Processamento: * O robô abre o Chrome e aguarda a autenticação do usuário.

Itera sobre cada linha da planilha, buscando o processo no SIDA.

Trata o modal de impressão e gera o arquivo PDF.

Saída: O arquivo é carregado no Google Drive no diretório correspondente informado na planilha.

Nota: Este projeto foi desenvolvido para fins de otimização de processos internos, respeitando os fluxos de segurança e autenticação dos sistemas acessados.
