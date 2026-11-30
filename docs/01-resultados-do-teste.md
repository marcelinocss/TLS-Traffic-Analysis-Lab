# 01 — Resultados do teste

## Objetivo

Verificar se o monitor de metadados exibe tráfego gerado intencionalmente entre o Kali Linux e a VM Metasploitable 2 do laboratório.

## Configuração

- Interface: `eth0`
- Rede filtrada pelo script: `172.16.224.0/24`
- Duração configurada: 30 segundos
- Modo: metadados de pacotes; sem gravação de captura

## Tráfego observado

Durante a execução, foram observados:

- **ICMP:** pedidos e respostas de ping entre Kali e Metasploitable 2.
- **TCP para a porta 80:** estabelecimento e encerramento de uma conexão HTTP de teste.
- **TCP para a porta 445:** tráfego de uma conexão de teste com o serviço SMB.

A saída exibiu endereços, portas, tamanhos dos pacotes e flags TCP. O conteúdo dos pacotes não foi exibido nem salvo pelo script.

## Interpretação

O teste demonstra que o script consegue apresentar alguns metadados do tráfego gerado no próprio laboratório. **Não demonstra captura de todo o tráfego da sub-rede, descriptografia TLS, coleta de credenciais ou análise do conteúdo das comunicações.**

Em uma rede virtual comutada, a interface de uma VM normalmente não recebe todo o tráfego unicast das outras máquinas. O resultado depende também do modo de rede e da interface selecionada.

## Evidência

Adicionar uma captura da saída do terminal em `evidencias/`, revisando-a antes para garantir que não mostre dados pessoais ou informações de outras redes.

## Limitações

O script é um monitor didático de metadados, não um malware funcional nem uma ferramenta de análise completa de TLS. O teste foi limitado à rede virtual autorizada e ao tráfego gerado durante a demonstração.

