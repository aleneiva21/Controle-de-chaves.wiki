# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade organizar o controle de chaves da Instituição, desenvolvido na disciplina de Analise e projeto de sistemas, que possui como cliente principal o IFPI Angical.
## 1.2 Escopo
Este documento tem como objetivo documentar os aspectos relacionados às visões de casos de uso e lógica do projeto de controle de chaves do IFPI Angical.
# 2. Visão dos Casos de Uso
![Visão de caso de uso drawio](https://github.com/aleneiva21/Controle-de-chaves/assets/144693855/c4bae3b2-f8d8-4c64-9765-72896670ecf1)
# 2.1 Atores de Casos de Uso
| identificador | historia | Pontuação |
| :---         |     :---:      |          ---: |
| Servidor administrador  | O servidor administrador vai pesquisa a chave e gerenciar o cadastro das chaves |10  |
| Diretor | O diretor irá gerenciar a organização das chaves |10 |
| Sistema | O sistema vai cadastrar a posse das chaves e registrar com quem está a chave | 10   |
| Servidor   | O servidor irá notificar as entregas atrasadas  | 10   |
| Vigilante  | O vigilante irá ter o controle das chaves | 10   |

# 2.2 Descrições de Casos de Uso
| identificador | historia | Pontuação |
| :---         |     :---:      |          ---: |
| Pesquisar e Gerenciar Chaves  |pesquisa e gerencia chaves, incluindo adição, atualização e remoção no sistema. |10  |
|   Cadastrar Posse das Chaves    | cadastra a posse das chaves em tempo real, mantendo informações atualizadas sobre a localização das chaves.|10    |
| Registrar Entregas Atrasadas   |  Notificações alerta sobre entregas atrasadas, acionando medidas corretivas.  | 10   |

# 3. Visão Lógica
## 3.1 Diagrama de Classes
![Diagrama 2](https://github.com/aleneiva21/Controle-de-chaves/assets/144694258/8811df44-0a58-4e15-b222-fae929fd9af6)
# 3.2 Colaboração entre Classes
  ● O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartão CRC

**Classe Posse**

![gaf](https://github.com/aleneiva21/Controle-de-chaves/assets/144693855/8bec4e45-0b83-4efe-bb0e-994ffb664041)
### 3.2.2 Lógica das Responsabilidades

**Classe**: Posse

**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
 * Criar um objeto usuário com os dados com os dados repassados.  

 * Criar um objeto chave com os dados repassados.  

 * Verificar se o usuário existe  

 * Verificar se a chave está disponivel  

 * Verificar autorização do usuário para posse da chave  

**Responsabilidade**: emberto() - Listar as chaves não devolvidas.
 * Verificar as posses sem data de devolução
 * Criar uma lista de posses em abertos 
 * Exibir os dados dos usuários e das chaves da lista de posses em abertos

