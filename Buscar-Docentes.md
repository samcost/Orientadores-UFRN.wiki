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
