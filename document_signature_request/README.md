# Módulo de Assinatura de Documento (document_signature_request) para Odoo 19

## Visão Geral

Este módulo adiciona uma funcionalidade de solicitação de assinatura de documentos ao Odoo 19. Ele permite que usuários criem solicitações, anexem um documento do módulo `documents`, adicionem múltiplos signatários e acompanhem o status de cada assinatura.

## Funcionalidades

- Criação de solicitações de assinatura de documentos.
- Integração com o módulo de Documentos do Odoo para selecionar o arquivo a ser assinado.
- Gestão de múltiplos signatários por solicitação.
- Acompanhamento de status (Rascunho, Enviado, Assinado, Recusado).
- Histórico de ações e comunicação através do chatter do Odoo.
- Envio de notificação por e-mail para os signatários.

---

## Como Instalar o Módulo

Siga os passos abaixo para instalar o módulo em sua instância Odoo.

### 1. Copiar os Arquivos do Módulo

- Copie a pasta `document_signature_request` para dentro do diretório de `addons` da sua instância Odoo. O caminho geralmente é `/mnt/extra-addons` em Odoo.sh ou um diretório customizado em instalações locais.

### 2. Reiniciar o Serviço do Odoo

- Após copiar os arquivos, é necessário reiniciar o servidor do Odoo para que ele reconheça o novo módulo.
  ```bash
  sudo service odoo-server restart
  ```
  (O comando pode variar dependendo da sua configuração de servidor).

### 3. Instalar via Interface do Odoo

- Ative o **Modo de Desenvolvedor** (Vá em `Configurações` > `Geral` e clique em `Ativar o modo de desenvolvedor`).
- Vá para o menu `Aplicativos`.
- Clique em `Atualizar Lista de Aplicativos`.
- Remova o filtro padrão "Aplicativos" da barra de pesquisa e procure por `Assinatura de Documento` ou `document_signature_request`.
- Clique no botão `Instalar`.

### 4. Instalar via Linha de Comando (Opcional)

- Você também pode instalar o módulo diretamente pelo terminal:
  ```bash
  ./odoo-bin -d <nome_do_seu_banco> -i document_signature_request --stop-after-init
  ```

---

## Como Atualizar o Módulo

Se você recebeu uma nova versão do módulo, siga estes passos para atualizá-lo.

1.  **Substitua os Arquivos**: Substitua a pasta `document_signature_request` antiga no seu diretório de `addons` pela nova versão.
2.  **Reinicie o Serviço**: Reinicie o servidor do Odoo.
3.  **Atualize via Interface**:
    - Vá para `Aplicativos`, procure pelo módulo `Assinatura de Documento`.
    - A página do módulo mostrará a opção de `Atualizar`. Clique nela.
4.  **Atualize via Linha de Comando**:
    ```bash
    ./odoo-bin -d <nome_do_seu_banco> -u document_signature_request --stop-after-init
    ```

---

## Sugestões de Melhorias Futuras

Este módulo é uma base funcional que pode ser expandida com diversos recursos avançados:

-   **Portal do Cliente**: Desenvolver uma interface pública (portal) para que signatários externos possam visualizar e assinar o documento sem precisar de uma conta de usuário no Odoo.
-   **Assinatura Digital Real**: Integrar com provedores de assinatura digital (como DocuSign, Clicksign) ou utilizar bibliotecas criptográficas para gerar assinaturas com validade jurídica.
-   **Posicionamento da Assinatura**: Permitir que o solicitante arraste e posicione campos de assinatura, rubrica e data diretamente no preview do documento (PDF).
-   **Ordem de Assinatura**: Implementar uma lógica para definir uma ordem sequencial de assinatura, onde o próximo signatário só é notificado após a assinatura do anterior.
-   **Webhooks e Automações**: Enviar notificações para sistemas externos (via webhooks) quando um documento for completamente assinado ou recusado.
-   **Templates de Solicitação**: Criar modelos de solicitações para documentos usados com frequência.
