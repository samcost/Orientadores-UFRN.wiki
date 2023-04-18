# Buscar Docentes (CSU01)

**Sumário:** O discente utiliza o aplicativo para buscar docentes da UFRN.

**Ator Primário:** Discente

**Atores Secundários:** API de sistemas da UFRN

**Fluxo Principal:**
1. O discente inicia o aplicativo.
2. O aplicativo exibe a tela com um campo para busca e as opções de filtros que o usuário pode selecionar.
3. O discente seleciona um filtro e digita um valor no campo de busca.
4. O aplicativo retorna os resultados encontrados.
5. O Discente seleciona um dos resultados.
6. O aplicativo exibe o perfil completo do docente.

**Fluxo de Exceção (3): Violação de RN01**

a. Se o discente digitar um valor no campo de busca e não selecionar um filtro para definir o tipo da busca (RN01), o aplicativo irá retornar uma mensagem informando que ele deve selecionar um filtro para realizar a busca, e o caso de uso retorna ao passo 3 do fluxo principal.

**Pós-condições:**

Foram retornados na tela os resultados encontrados com base na busca realizada pelo discente.

**Regras de Negócio:** RN01

# 

# Visualizar Perfil de Docente (CSU02)

**Sumário:** O discente clica em um docente listado nas telas de busca de docente ou docentes favoritos.

**Ator Primário:** Discente

Atores Secundários: API de Sistemas da UFRN

**Precondições:** O discente buscou um docente através do caso de uso Buscar Docentes (CSU01), ou salvou o perfil de um docente através do caso de uso docentes favoritos (CSU03).

**Fluxo Principal:**

1. O discente seleciona um docente listado na tela.
2. O aplicativo exibe a tela com o perfil completo do docente (nome, foto, projetos de pesquisa, projetos de extensão, orientações anteriores).

**Pós-condições:**

A tela do perfil do docente foi exibida com todas as informações do perfil do docente que estão cadastradas no sistema acadêmico da UFRN.

# 


# Docentes favoritos (CSU03)

Sumário: O discente encontrou um docente específico, e deseja salvar o perfil do docente na aba Docentes Favoritos para acessar o perfil posteriormente, sem a necessidade de buscar pelo docente novamente.

**Ator Primário:** Discente

**Precondições:** O discente buscou por um docente através do caso de uso Buscar Docentes (CSU01) ou está visualizando o perfil completo de um docente através do caso de uso Visualizar Perfil de Docente (CSU02).

**Fluxo Principal:**

1. O discente clica na opção Salvar que aparece no perfil do docente nas telas de Buscar Docentes ou Visualizar Perfil de Docente.
2. O aplicativo salva o perfil do docente na lista de Docentes Favoritos.
3. Ao selecionar a aba Docentes Favoritos todos os docentes que já foram salvos pelo discente são listados.

**Fluxo Alternativo (3): Retirar o docente da lista de Docentes Favoritos**

Ao clicar novamente na opção Salvar o docente é excluído da lista de Docentes Favoritos, e não aparecerá mais na aba Docentes Favoritos, a menos que o fluxo principal seja executado novamente para o docente.

**Pós-condições:**

Os docentes salvos pelo discente são exibidos na aba Docentes Favoritos sempre que o discente acessar essa aba no aplicativo.
Após excluir o docente da lista de Docentes Favoritos o docente não é mais exibido na aba Docentes Favoritos.
