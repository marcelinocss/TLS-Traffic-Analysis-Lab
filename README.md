# DIO | Simulação segura de coleta de dados

## Objetivo

Este projeto demonstra, de forma segura e controlada, como um programa poderia registrar eventos e por que a coleta não autorizada de informações representa um risco.

A demonstração usa exclusivamente eventos e valores fictícios. Ela não coleta teclas, senhas, dados pessoais, tráfego de rede ou conteúdo de outros programas.

## Escopo de segurança

O simulador:
- gera eventos fictícios no próprio computador;
- grava um arquivo local de demonstração;
- não monitora teclado, tela, navegador ou área de transferência;
- não acessa a rede nem envia dados;
- não instala persistência, não se oculta e não executa ações em segundo plano.

## Como executar

Requisitos: Python 3.

```bash
sniffer_metadata_lab.py
