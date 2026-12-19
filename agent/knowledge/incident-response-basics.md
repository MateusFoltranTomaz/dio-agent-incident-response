# Fundamentos de Resposta a Incidentes

## Conceitos
- Incidente: evento que compromete ou ameaça a confidencialidade, integridade ou disponibilidade.
- Blue team: equipe que defende, detecta e responde.
- Playbook: roteiro de passos para um tipo de incidente.
- Evidência: registro que permite entender o que aconteceu, nunca deve ser apagado durante a resposta.

## Fases da resposta (NIST)
1. Preparação: ter monitoramento, backup e contatos definidos.
2. Detecção e análise: identificar o que aconteceu e classificar.
3. Contenção: isolar o ambiente sem destruir evidências.
4. Erradicação: remover a causa.
5. Recuperação: restaurar e validar.
6. Lições aprendidas: registrar e melhorar o processo.

## Sinais comuns de incidente
- Muitas falhas de login seguidas de um sucesso.
- Acesso em horário incomum.
- Comandos de leitura de arquivos sensíveis, como /etc/shadow.
- Criação de usuários ou chaves sem autorização.
- Tráfego de saída inesperado.

## Boas práticas
- Preservar logs antes de qualquer limpeza.
- Trocar credenciais comprometidas assim que possível.
- Isolar o ambiente afetado da rede.
- Restaurar de backup confiável e validar antes de reconectar.
- Manter backup 3-2-1: três cópias, em duas mídias, uma fora do local.
- Ativar autenticação multifator (MFA).
- Revisar permissões e aplicar o princípio do menor privilégio.
- Registrar o que aconteceu para melhorar o processo.