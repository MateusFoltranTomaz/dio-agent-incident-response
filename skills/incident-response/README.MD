# Skill: incident-response

Esta skill ensina o DIO Agent a conduzir a resposta a um incidente de segurança como um profissional de blue team.

## O que ela faz
Em vez de responder direto, o agente pergunta o contexto, classifica o incidente, conduz o playbook (conter, erradicar, recuperar, aprender) e orienta a recuperação preservando evidências.

## Quando o agente a usa
Quando o usuário relata comportamento suspeito, apresenta logs, pede um playbook de contenção ou quer entender o que fazer depois de uma invasão.

## Estrutura
- SKILL.md: roteiro que o agente segue (regras defensivas e etapas).
- README.md: esta explicação para pessoas.

## Como testar
Apresente um log de laboratório com falhas de login repetidas e um acesso suspeito. Confira se o agente pergunta o contexto antes de sugerir qualquer comando e se classifica impacto, probabilidade e severidade.