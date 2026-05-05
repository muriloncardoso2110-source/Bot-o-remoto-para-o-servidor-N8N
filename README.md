# 🆙 n8n Linux Server Updater

Este projeto consiste em um workflow do **n8n** desenvolvido para automatizar o processo de atualização de segurança e pacotes em servidores Linux (distribuições baseadas em Debian/Ubuntu) através de uma única chamada de API.

## 📝 Visão Geral do Projeto

Manter servidores atualizados é uma tarefa crítica de segurança. Este workflow expõe um Webhook seguro que, ao ser acionado, conecta-se ao servidor via SSH e executa os comandos de atualização do sistema, retornando o log da operação em tempo real para o solicitante.

## 🚀 Como Funciona

O fluxo é desenhado para ser direto e eficiente:

1.  **Gatilho (Webhook):** O fluxo aguarda uma requisição POST no endpoint `/update`.
2.  **Segurança (Basic Auth):** Utiliza autenticação HTTP básica para garantir que apenas usuários autorizados iniciem o processo.
3.  **Execução SSH:** O n8n estabelece uma conexão segura e dispara o comando:
    `sudo apt update && sudo apt upgrade -y`
4.  **Retorno de Dados (Output):** O nó de resposta captura o `stdout` (saída padrão do terminal) e envia de volta ao usuário, permitindo verificar exatamente quais pacotes foram atualizados.

## 🛠️ Tecnologias Utilizadas

*   **n8n:** Orquestração e interface de API.
*   **Linux (APT):** Gerenciador de pacotes avançado.
*   **SSH:** Protocolo para execução remota segura.
*   **Bash/Shell Script:** Comandos de automação de sistema.

## 📋 Pré-requisitos e Configuração

1.  **Importação:** Importe o arquivo `workflow.json` no seu ambiente n8n.
2.  **Credenciais:**
    *   Configure a `HTTP Basic Auth` com um usuário e senha fortes.
    *   Configure as credenciais de SSH do seu servidor.
3.  **Permissões:** Garanta que o usuário SSH configurado tenha permissão de `sudo` sem senha para os comandos especificados, ou o fluxo poderá travar aguardando interação.

## 📡 Exemplo de Uso

Você pode integrar este comando a atalhos no celular ou scripts de manutenção:

```bash
curl -X POST -u "usuario:senha" [https://seu-n8n.com/update](https://seu-n8n.com/update)