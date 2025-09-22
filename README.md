# Resumo AWS Step Functions

AWS Step Functions é um serviço da Amazon Web Services (AWS) que permite orquestrar fluxos de trabalho compostos por diversos serviços AWS, como Lambda, ECS, etc. 
Ele serve para automatizar processos com múltiplos passos, ajuda a coordenar tarefas distribuídas, criar processos de longa duração e gerenciar lógicas de decisão complexas, tudo isso com alta disponibilidade. 
Possui integração nativa com serviços AWS: Lambda, ECS, SNS, SQS etc.
Exemplo prático:
Processamento de uma imagem: recebe imagem via S3; chama função Lambda para redimensionar; salva nova imagem em outro bucket e notifica o usuário via SNS.
