Requisitos Funcionais
------
versão 1.0

Código Requisito | Descrição
----------------|----------
RF-01| Realizar o armazenamento das credenciais do usuário para obtenção das informações disponibilizadas pelo componente que faz comunicação com o WebService do DataSUS relacionado ao CNES (Cadastro Nacional de Estabelecimentos de Saúde).
RF-02| Poder realizar a especificação de um limite máximo de registros devolvidos pelo componente, diante de uma pesquisa escolhida pelo usuário. 
RF-03| Para cada requisição, ser possível trazer dados do estabelecimento assim como dados complementares do mesmo, se estes existirem.
RF-04| Para cada requisição, disponibilizar a opção para o usuário se o mesmo deseja a obtenção dos dados complementares do estabelecimento ou não.
RF-05| Consultar os estabelecimentos de saúde por município. (Nome do município, IBGE -> opcional).
RF-06| Consultar os dados do profissional, assim como detalhes do seu vínculo com o estabelecimento.
RF-07| Consultar os leitos de um estabelecimento, com a possibilidade de especificar leitos do SUS, particulares, ou todos(Página 49 documento do CNES).
RF-08| Consultar dados dos equipamentos de um estabelecimento de saúde.
RF-09| Consultar um equipamento contido em um estabelecimento passando a localização do usuário com limitação para kilometragem (definir kilometragem na implementação).
RF-10| Consultar um determinado profissional da saúde em um estabelecimento passando a localização do usuário com limitação para kilometragem (definir kilometragem na implementação).
RF-11| Verificar status de um estabelecimento pré cadastrados.


Requisitos Não Funcionais
------

Código Requisito | Descrição
----------------|----------
RNF-01| Verificar se serviço de internet está disponível.
RNF-02| Verificar se serviço do Data Sus está disponível.
RNF-03| Segurança para armazenamento da credencial.
RNF-04| Informação deve fazer cache de informações imutáveis e pesadas (Analisar período de armazenamento: ex: 1 hora, 24 horas, etc).