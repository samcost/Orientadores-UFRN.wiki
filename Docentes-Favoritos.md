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
