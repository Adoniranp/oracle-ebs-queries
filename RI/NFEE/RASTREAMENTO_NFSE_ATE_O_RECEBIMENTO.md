# NFS-e ausente no NFEE: como verificar o recebimento no RI

O fluxo esperado começa quando o parceiro fiscal envia o XML. O NFEE recebe o arquivo na pré-interface e encaminha os dados à interface aberta do Recebimento Integrado (RI). A interface valida o documento antes de gerar o RI. Um lançamento por outro caminho pode produzir o recebimento mesmo que o XML continue pendente ou rejeitado no NFEE.

## Ordem de investigação

1. **Verificar o recebimento final.** Pesquisar em `CLL_F189_INVOICES` pelo número da nota e pelo CNPJ do prestador. Conferir o CNPJ do tomador, a unidade, a emissão e o valor, considerando bruto, líquido e retenções. Relacionar com `CLL_F189_ENTRY_OPERATIONS` por organização e operação. Conferir o status e eventual reversão. Um recebimento concluído para o mesmo documento exige evitar reenvio ou reprocessamento. O usuário de criação, isoladamente, não comprova entrada manual.
2. **Consultar a interface aberta do RI.** Se faltar o recebimento ou se a operação estiver incompleta, verificar a entrada e as rejeições na interface de serviço usada pela instalação. Identificar o registro, a validação pendente e a mensagem antes de escolher a correção. Um registro na interface ainda não comprova conclusão no RI.
3. **Conferir a pré-interface NFEE.** Em instalações que utilizam esses objetos, pesquisar `NFEE_LOG_IMPORTACAO` pelo identificador do arquivo e pelo par nota/prestador. Conferir o histórico das tentativas e o cabeçalho em `NFEE_HEADER_XML`. Renomeações e reenvios podem gerar mensagens posteriores a uma importação bem-sucedida.
4. **Rastrear o envio externo.** Quando não houver evidência de chegada ao Oracle, confrontar os registros de saída do parceiro e de entrada e saída das camadas intermediárias. Quando o arquivo já chegou e contém um valor suspeito, comparar a tag com o documento fiscal de origem antes de atribuir a falha ao parceiro.

Registrar separadamente a situação do recebimento e a do XML. O sucesso de outras importações demonstra atividade do serviço no período. A situação de cada nota depende da conciliação individual.