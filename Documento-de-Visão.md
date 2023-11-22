# [1. Introdução](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Visao#1-introdu%C3%A7%C3%A3o)
## [1.1 Propósito](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Visao#11-prop%C3%B3sito)
Este documento tem como objetivo organizar e estabelecer um controle das chaves da instituição.

## [1.2 Escopo](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Visao#12-escopo)
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento das chaves da instituição, facilitando a logística de retirada e reposição das chaves na guarita da instituição.

Os servidores buscam uma solução em software para ter um maior controle sobre as chaves da instituição, sendo que, deve possuir como característica fundamental a usabilidade.

O software, a ser implementado, deve monitorar o status das chaves, como "onde está?", "foi devolvida?", etc...

## [1.3 Visão geral](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Visao#13-vis%C3%A3o-geral)
Este documento descreve os detalhes sobre as características do software Controle de Chaves a ser desenvolvido, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas, e por fim todos os recursos, restrições e requisitos do produto são apresentados.

# [2. Posição](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Visao#2-posi%C3%A7%C3%A3o)
## [2.1 Oportunidade de Negócios](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Visao#21-oportunidade-de-neg%C3%B3cios)
A forma como se dá o controle e organização das chaves, principalmente na instituição atualmente, não se adequa às necessidades dos servidores. Isso ocorre devido a um controle rudimentar e, em alguns casos, ineficiente em manter os dados relacionados e informar os responsáveis.

Nosso projeto visa solucionar este problema por meio da informatização do sistema de identificação de retirada das chaves por determinada pessoa cadastrada no sistema.

## [2.2 Instrução do problema](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Visao#22-instru%C3%A7%C3%A3o-do-problema)
| O problema seria  | Controle das Chaves |
| ---               | ---       |
| que afeta         |  Alunos e servidores     |
| cujo o impacto é  | Perda de aula, falta de manutenção e limpeza       |
| e uma boa solução seria | Criar uma aplicação web para ter o controle da situação        |

## 2.3 Instrução de posição do produto
| Para | os Alunos e Servidores |
| --- | --- |
| que | necessitam de uma ferramenta para o controle das chaves |
| o(a) | Controle-de-chaves é uma aplicação Web |
| que | faz o controle e organiza as chaves da instituição, mantendo os responsáveis cientes da importância da organização da instituição |
| diferente do | método tradicional feito manualmente registrado apenas no papel |
| nosso produto | é uma alternativa gratuita e funcional para o problema existente. |

# 3 Descrições da parte interessada e do usuário
## 3.1 Resumo da parte interessada
| Nome                        | Descrição      | Responsabilidade   |
| :---                        |     :---:      |    :---:    |
| Equipe de desenvolvimento   | Estudantes do Instituto Federal de Ciência e Tecnologia do Piauí - IFPI | Desenvolver e Implementar o software. |
| Equipe de Gestão de Projeto | Estudantes do Instituto Federal de Ciência e Tecnologia do Piauí da Disciplina de APS. | Gerir o desenvolvimento do produto identificando o problema e apontando caminhos e soluções.     |
| Clientes                    | Alunos e Servidores do IFPI Campus Angical | Utilizar as chaves de forma organizada. |

## 3.2 Principais necessidades da parte interessada
| Necessidade  | Prioridade     | Interesses    | Solução atual  | Solução proposta |
| :---         |     :---:      |     :---:     |      :---:     |      :---:       |
| Identificar a posse das chaves  | Alta | Manter o controle sobre a movimentação das chaves | Método manual e ineficiente, utilizando escrita no papel | Exercer uma gerência mais eficiente das chaves com o auxílio de um software com maior confiabilidade que o método atual. |
| Notificar sobre a devolução das chaves | Alta | Notificar os responsáveis para devolução das chaves | É registrado a retirada das chaves mas não possuem uma forma digital de alertar sobre a devolução das chaves | Os responsáveis receberão uma notificação no e-mail avisando sobre a pendência na devolução das chaves. |
# 4 Visão geral do produto
## 4.1 Perspectiva do produto
O sistema irá oferecer uma maneira informatizada e eficiente de controlar a entrada e saída das chaves registrando no sistema. O software vai fazer o registro de identificação do responsável da atual retirada, dessa forma os respectivos responsáveis receberão uma notificação no e-mail informando o horário de retirada da chave e para a devolução após um período considerável de tempo. Cada responsável terá acesso a aplicação para repasse de chave para outra pessoa também registrada no sistema, para uma maior fluidez no fluxo das chaves, assim tornando confiável e eficiente o uso consciente das chaves. 